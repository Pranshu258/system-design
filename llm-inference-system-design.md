# LLM Inference System Design

An LLM inference system accepts prompts from many tenants, executes autoregressive Transformer forward passes across a fleet of accelerators, and streams generated tokens back as they are produced. Unlike stateless web services or traditional model-serving endpoints that run one fixed-cost forward pass per request, generative LLM serving is **stateful across steps**: every request builds up a per-token Key-Value (KV) state during an initial prompt pass (**prefill**) and reads that growing state back on every generated token (**decode**).

There are two broad families of LLM serving systems, and the latency contract decides which one you are building:

- **Interactive, SLO-bound online serving:** callers wait on a live stream with tight budgets on both Time-to-First-Token (**TTFT**) and Time-Per-Output-Token (**TPOT**). Production examples: DeepSeek's V3/R1 online API, Moonshot AI's Kimi (Mooncake), and OpenAI's and Anthropic's streaming APIs.
- **Throughput-bound offline batch serving:** callers submit files of prompts against a multi-hour completion window (for example, OpenAI's 24-hour Batch API at a 50% discount), trading latency for maximal batch sizes, prefix sorting, and off-peak GPU fill.

This walkthrough builds the first kind around a frontier **Mixture-of-Experts (MoE)** model, concretely parameterized on **DeepSeek-V3** (`671B` total parameters, `37.4B` active per token, Multi-head Latent Attention) served on 8-GPU Hopper (`H100`/`H800` 80 GB) nodes. Dense models (Llama-3-70B class), speculative decoding, offline batch, multi-LoRA, and reasoning/ultra-long-context workloads are covered in Section 7. Every number below is derived from earlier numbers, labeled as an assumption, or cited to a hardware datasheet, paper, or production engineering post. Where an assumption matters, the text shows what changes if it were wrong.

## 1. Requirements

### 1.1 Functional requirements

The core API is small, and each capability exists because a standard production workload breaks without it.

- **Streaming and non-streaming text/chat generation:** accept messages or token prompts and stream generated token deltas over Server-Sent Events (`SSE`) as each decode iteration finishes, or return a single response once generation terminates. Without streaming, a 500-token completion at 25 tokens/s leaves an interactive user staring at a blank screen for 20 seconds.
- **Automatic prefix KV caching:** reuse previously computed KV states across requests from the same tenant that share an exact token prefix (system prompts, tool schemas, RAG context, or prior chat turns) and report `cached_tokens` in usage metadata. Without prefix reuse, an $N$-turn chat re-prefills turns $1 \dots N-1$ on turn $N$ ($O(N^2)$ compute); DeepSeek's 24-hour V3/R1 production telemetry reports that **56.3%** of all 608B daily input tokens hit its prefix KV cache.
- **Sampling, stop conditions, and immediate cancellation:** support `temperature`, `top_p`, `max_completion_tokens`, stop sequences, best-effort `seed`, and immediate reclamation of GPU state when a client disconnects or cancels. Without disconnect reclamation, abandoned HTTP streams hold gigabytes of scarce GPU memory for hundreds of wasted decode steps.
- **Structured output constraints:** optionally constrain token generation to a JSON Schema or context-free grammar so tool calls and programmatic pipelines never fail on malformed output.
- **Token-accurate metering and admission control:** enforce per-tenant limits on requests per minute (`RPM`), input tokens per minute (`ITPM`), and output tokens per minute (`OTPM`), and emit an auditable token count even if a stream disconnects mid-way.

Deliberately **out of the core**, because each adds distinct scheduling or state machinery that interactive MoE serving does not otherwise pay for: asynchronous 24-hour batch queues, hosting thousands of fine-tuned LoRA adapters, server-side tool execution sandboxes, multimodal vision/audio encoders, and online RL weight updates. Section 7 covers how offline batch, dense models, speculative decoding, multi-LoRA, and long-horizon reasoning reshape the design.

### 1.2 Non-functional requirements

The targets below are chosen to match an enterprise streaming API at DeepSeek-V3 scale. Each target lists the architectural mechanism it forces.

| Requirement | Target | What it forces |
|---|---|---|
| First-token latency (**TTFT**) | p95 ≤ **1.0 s** for ≤4K-token prompts (p95 ≤ **3.0 s** at 32K) inside one region. | Prefill isolated from decode; tiered prefix KV cache; early rejection when queued prefill work already exceeds the caller's TTFT budget (Section 6.2). |
| Inter-token latency (**TPOT**) | p95 ≤ **40 ms/token** (≥ **25 tokens/s** per stream, faster than human reading). | Wide cross-node Expert Parallelism (`EP144`) so each GPU reads only 2 routed experts from HBM, plus Two-Batch Overlap (`TBO`) to hide RDMA behind compute (Sections 2.3–2.4). |
| Goodput under dual SLOs | ≥ **90%** of admitted requests satisfy *both* TTFT and TPOT at peaks of **10M input tokens/s** and **2.5M output tokens/s**. | Prefill-Decode disaggregation with asymmetric parallelism (`EP32` prefill vs. `EP144` decode) so neither phase degrades the other (DistServe). |
| Availability & blast radius | **99.9%** regional API availability; a GPU ECC error or node failure affects only one deployment unit and recovers capacity within **60 s**. | Multiple independent prefill and decode units (`N+1` spare units), host-DRAM weight caching for fast reload, and explicit mid-stream error events rather than silent truncation (Section 6.3). |
| Tenant & privacy isolation | **Zero cross-tenant KV leakage** (neither data nor cache-hit timing side channels) and bounded noisy-neighbor impact. | Cryptographic `tenant_id` salting on all prefix-cache keys (Section 4.2) and token-weighted admission quotas. |
| Hardware cost efficiency | Minimize GPU count per million goodput tokens. | Native FP8 (`e4m3`) weights and all-to-all dispatch, PagedAttention (<4% HBM waste), local DRAM/NVMe prefix caching, and redundant hot-expert placement (`EPLB`, Section 6.3). |

### 1.3 The binding constraint

**A single LLM request executes two physically incompatible workloads — compute-bound parallel prefill and memory/network-bound single-token decode — and 32:1 MoE sparsity (`8` of `256` experts active per token) makes them demand opposite cluster topologies.**

First, `671B` parameters take `~671 GB` even in 1-byte FP8, which exceeds the `8 × 80 GB = 640 GB` HBM of a single 8-GPU node before storing a single KV token. Second, during decode each active sequence contributes **one token per step**, and the router activates only `8 / 256 = 3.125%` of routed experts for that token. On a small GPU group, every GPU must stream dozens of gigabytes of expert weights out of HBM just to multiply each expert by a handful of tokens, wasting >98% of Tensor Core compute.

Reaching both ≥25 tokens/s per stream and high GPU efficiency during decode requires **wide cross-node Data + Expert Parallelism (`DP144 / EP144` across 18 nodes, 144 GPUs)**: each GPU holds only 2 routed experts (shrinking HBM reads), while 144 GPUs pool ~10,000+ concurrent decodes into one global MoE step so every expert receives hundreds of tokens. Prefill wants the opposite: a few 4K-token prompts already provide tens of thousands of tokens, so 18-node all-to-all only adds RDMA latency and straggler risk; prefill runs best on narrow 4-node units (`EP32`). **Colocating both phases on the same GPUs forces one compromise parallelism that breaks TTFT, TPOT, or cost.** Splitting prefill from decode and connecting them through a compact, paged KV cache is therefore the spine of the design.

## 2. Back-of-the-envelope estimation

### 2.1 Inputs

| Quantity | Value | Basis |
|---|---|---|
| Model architecture | **DeepSeek-V3**: `671B` total params (`37.4B` active/token), `61` layers (`3` dense + `58` MoE), `d = 7,168` | Cited: DeepSeek-V3 Technical Report and `config.json`. |
| MoE layer geometry | `1` shared + `256` routed SwiGLU experts (`d_ff = 2,048`), **top-8** routed per token; `44.04M` params/expert | Derived: `3 × 7,168 × 2,048 = 44,040,192` params (`~44 MB` in FP8). |
| Attention (**MLA**) geometry | `128` heads, `kv_lora_rank = 512`, `qk_rope_head_dim = 64`, `qk_nope = 128`, `v_dim = 128` | Cited: DeepSeek-V3 `config.json`. Core MLA and KV cache use BF16 (`2 B`/elem). |
| Accelerator node | **8× NVIDIA H100 SXM5**: `80 GB` HBM3, `3.35 TB/s` HBM, `989 TFLOP/s` dense BF16, `1,979 TFLOP/s` dense FP8 | Cited: NVIDIA H100 architecture whitepaper. (**Note:** NVIDIA's marketing table quotes `1,979` BF16 / `3,958` FP8 *with 2:4 structured sparsity*, which standard LLM weights do not use.) |
| Intra- / inter-node network | `900 GB/s` bidirectional NVLink per GPU; `8 × 400 Gbps` RDMA (`50 GB/s` wire, **`40 GB/s` effective goodput** per GPU) | H100 datasheet; `80%` RDMA goodput is an assumption accounting for headers and congestion control. |
| Workload & context lengths | Peak **10M input tok/s**, **2.5M output tok/s**; avg prompt `4,096` tok; avg decode KV context **`5,000` tok**; **`56%` prefix cache hit** | Peak traffic is an interviewer-style input (~1.4× DeepSeek's reported 24h average of `7.0M` in/s and `1.94M` out/s). `5,000` KV length and `56%` hit rate match DeepSeek's reported `4,989` tokens and `56.3%` hit rate. |

### 2.2 MLA turns the KV cache from a capacity wall into transferable state

In standard Multi-Head Attention (MHA), every layer caches separate keys and values for all 128 heads. DeepSeek's **Multi-head Latent Attention (MLA)** instead projects keys and values into a single shared compressed latent vector (`512` elements) plus one shared rotary-position key (`64` elements), caching `576` BF16 elements per layer per token:

```text
MLA KV bytes/token = 61 layers × (512 + 64) elements × 2 B (BF16)
                   = 70,272 B ≈ 70.3 KB/token (68.625 KiB)
```

Compare the three attention families at `5,000` tokens of context:

| Scheme | KV bytes / token | 5,000-token sequence | RDMA time to ship 4,096 prompt tokens (`40 GB/s` / GPU) |
|---|---|---|---|
| 128-head MHA (61 layers, BF16) | `5.00 MB` | `25.0 GB` | `512 ms` (`20.5 GB`) |
| 8-KV-head GQA (Llama-3-70B, 80 layers, BF16) | `327.7 KB` | `1.64 GB` | `33.6 ms` (`1.34 GB`) |
| **DeepSeek-V3 MLA (61 layers, BF16)** | **`70.3 KB`** | **`351.4 MB`** | **`7.2 ms` (`287.8 MB`)** |

Two architectural consequences fall straight out of that `71×` reduction versus MHA:

1. **High per-GPU concurrency:** `351 MB` per active sequence means `~46 GB` of free HBM holds **`~130` concurrent `5,000`-token sequences on one GPU**.
2. **Cheap disaggregation and SSD caching:** transferring a `4,096`-token prompt's KV cache from a prefill GPU to a decode GPU over one `400 Gbps` NIC takes **`7.2 ms`** — under 1% of the `1.0 s` TTFT budget, and easily hidden by streaming each layer's KV block as soon as that layer finishes prefill.

### 2.3 MoE sparsity forces asymmetric Prefill (`EP32`) and Decode (`EP144`) units

**The roofline ridge point.** Each FP8 matrix-multiply weight byte (`1 B`) performs `2` FLOPs (one multiply, one add) per token routed to it. To keep an H100's FP8 Tensor Cores (`1,979 TFLOP/s`) busy while streaming weights from HBM3 (`3.35 TB/s`), an operation needs an **arithmetic intensity** of at least:

```text
FP8 ridge point  = 1,979 TFLOP/s ÷ 3.35 TB/s ≈ 591 FLOPs/byte
Tokens / expert  = 591 FLOPs/byte ÷ 2 FLOPs/(byte·token) ≈ 296 tokens per expert per step
```

If an expert receives `m ≪ 296` tokens in a step, the GPU still has to read 100% of that expert's `44 MB` weights from HBM, so execution is **memory-bandwidth-bound** and Tensor Cores sit mostly idle.

**Why narrow parallelism (`EP32`, 4 nodes = 32 GPUs) works for prefill and fails for decode.** Follow DeepSeek's production layout and reserve `32` redundant expert slots per MoE layer for hot-expert load balancing (`256 + 32 = 288` physical routed-expert slots per layer):

- **On `EP32` (`32` GPUs):** each GPU hosts `288 / 32 = 9` routed experts plus `1` replicated shared expert per MoE layer, alongside replicated MLA, embeddings, and the 3 dense layers (`17.0B` non-routed params + `58 × 9 × 44.04M = 23.0B` routed params ≈ **`42.3 GB` of weights/GPU** in mixed FP8/BF16).
  - *During prefill:* `32` GPUs processing one `4,096`-token prompt per rank handle `131,072` tokens at once — `~3,640` tokens per expert slot, well above `296` (compute-bound, high utilization), while restricting all-to-all traffic to just 4 nodes.
  - *If misused for decode:* after reserving `~10 GB` for activations and communication buffers, only `80 − 42.3 − 10 ≈ 27.7 GB` remains for KV cache (`~78` sequences/GPU at `5,000` tokens). Across 32 GPUs, `32 × 78 = 2,496` tokens activate `8` experts each, giving only `2,496 × 8 / 288 ≈ 69` tokens per expert slot (<25% of the ridge point), while every GPU must read `42.3 GB` of weights + `27.4 GB` of KV = `69.7 GB` from HBM (`20.8 ms` ideal floor, `~32 ms` at 65% bandwidth efficiency *before* cross-node network).

- **On `EP144` (`18` nodes = `144` GPUs) for decode:** each GPU hosts only `288 / 144 = 2` routed experts + `1` shared expert per MoE layer, while MLA runs Data Parallel (`DP144`, each GPU holding the KV cache for its own local requests):

```text
Decode weights / GPU  ≈ 17.0B replicated + (58 × 2 × 44.04M = 5.1B routed) ≈ 24.3 GB
Free HBM for KV / GPU ≈ 80 GB − 24.3 GB weights − 10 GB buffers            ≈ 45.7 GB (up to ~130 seqs at 5K tok)
```

Choose a steady-state operating batch of **`b = 96` active sequences/GPU** (`33.7 GB` KV cache, leaving `12 GB` headroom for context growth spikes):

```text
Global MoE batch       = 144 GPUs × 96 tokens/GPU       = 13,824 tokens/step
Tokens / expert slot   = (13,824 × top-8) ÷ 288 slots   = 384 tokens/expert (> 296 FP8 ridge point)
HBM read / GPU / step  = 24.3 GB weights + 33.7 GB KV   = 58.0 GB
HBM time floor         = 58.0 GB ÷ 3.35 TB/s            = 17.3 ms (≈ 26.6 ms at 65% achieved MBU)
```

Widening decode from `EP32` to `EP144` simultaneously cuts per-GPU weight reads nearly in half, frees `18 GB` more KV memory per GPU, and lifts tokens per expert from `69` to `384`.

### 2.4 Cross-node RDMA equals compute time — forcing two-batch overlap

`EP144` is not free: at every one of the `58` MoE layers, each GPU sends its `b = 96` local tokens to `8` experts scattered across `18` nodes (`dispatch`, quantized to `1 B` FP8) and receives `8` expert outputs back (`combine`, in `2 B` BF16 to preserve accumulation precision, matching DeepSeek's production format). Roughly `17 / 18` of destinations sit on remote nodes:

```text
Dispatch / GPU / step = 58 layers × 96 tok × 8 experts × (17/18) × 7,168 B (FP8)  ≈ 302 MB
Combine  / GPU / step = 58 layers × 96 tok × 8 experts × (17/18) × 14,336 B (BF16) ≈ 603 MB
Unidirectional RDMA   ≈ 302 MB + 603 MB = 905 MB per GPU per decode step
RDMA time at 40 GB/s  = 905 MB ÷ 40 GB/s = 22.6 ms
```

Look at the two numbers side by side: **`26.6 ms` of local HBM/compute** and **`22.6 ms` of cross-node RDMA**.

- **Executed sequentially:** `26.6 + 22.6 = 49.2 ms/token` (~20.3 tok/s), **violating the 40 ms TPOT target** even with zero expert skew.
- **Overlapped via Two-Batch Overlap (`TBO`):** split the `96` local sequences into two microbatches of `48`. While microbatch A runs MLA and expert GEMMs on Tensor Cores, microbatch B executes RDMA `dispatch`/`combine` over the NICs. Step latency approaches `max(26.6, 22.6) + pipeline overhead ≈ 30–33 ms` (~30–33 tok/s on full-NVLink H100s). On bandwidth-constrained H800s (`400 GB/s` NVLink vs. `900 GB/s`), DeepSeek reports `20–22 tok/s` (`45–50 ms` TPOT) and `~14.8K` output tok/s per 8-GPU node (`~1,850` tok/s/GPU, corresponding to `~90` concurrent sequences/GPU).

### 2.5 Fleet and prefix-cache sizing

**Prefill ceiling vs. live SLO goodput.** An uncached `4,096`-token prompt performs `2 × 36.5B ≈ 73.0 GFLOP` of linear projections (excluding embedding lookup) plus `61 × 128 × 640 × (4,096 / 2) ≈ 10.2 GFLOP` of causal attention = **`83.2 GFLOP` per uncached token**. On an 8×H100 node (`8 × 1,979 TFLOP/s` FP8 linear + `8 × 660 TFLOP/s` achieved BF16 FlashMLA), the theoretical zero-headroom ceiling is `~153K` uncached tokens/s/node. In live serving, queueing headroom to keep p95 TTFT ≤ 1 s, variable prompt lengths across `DP32`, and non-GEMM ops cut sustained uncached goodput to ~35–40K tok/s/node — which rises to **`~73.7K` total input tok/s/node** at a `56%` prefix cache hit rate (DeepSeek's exact measured H800 production average).

Using those empirically grounded per-node goodputs (`73.7K` input tok/s/node and `14.8K` output tok/s/node) so our H100 fleet retains comfortable p95 latency margin:

```text
Prefill nodes needed = 10M input tok/s  ÷ 73.7K tok/s/node ≈ 136 nodes → 34 EP32 units (4 nodes each)
                     + 2 spare EP32 units (N+2 redundancy) = 36 EP32 units = 144 nodes (1,152 GPUs)

Decode nodes needed  = 2.5M output tok/s ÷ 14.8K tok/s/node ≈ 169 nodes → 10 EP144 units (18 nodes each = 180 nodes)
                     + 1 spare EP144 unit (N+1 redundancy)  = 11 EP144 units = 198 nodes (1,584 GPUs)

Total GPU fleet      = 144 + 198 = 342 nodes (2,736 GPUs)
```

**Sensitivity to the cache-hit assumption.** If the prefix cache hit rate fell from `56%` to `0%` (for instance, unique one-shot prompts or a cold region failover), prefill compute roughly doubles and the prefill pool grows from **`144` to `~280` nodes**, while decode node count is unchanged. Prefix caching pays for half the prefill cluster.

**Distributed prefix KV storage costs zero dedicated servers.** Standard 8-GPU HGX servers ship with `1–2 TB` of host DDR5 DRAM and `8–30 TB` of local NVMe scratch SSDs:

```text
Cluster local NVMe (at 12 TB usable/node × 342 nodes) ≈ 4.1 PB → holds ~58 billion MLA KV tokens
Cluster host DRAM  (at 512 GB usable/node × 342 nodes) ≈ 175 TB → holds ~2.5 billion hot MLA KV tokens
```

At `10M` input tok/s and a `44%` miss rate (`4.4M` new tokens/s), `58B` tokens holds **~3.7 hours of every unique prompt token entering the entire cluster** without buying a separate storage tier (Mooncake's core storage insight).

**What the numbers decide:**

- **Disaggregate prefill (`EP32`, 4 nodes) from decode (`EP144`, 18 nodes):** MoE sparsity (`8/256`) makes narrow decode bandwidth-starved and wide prefill communication-heavy.
- **Mandate Two-Batch Overlap (`TBO`):** `22.6 ms` of RDMA in series with `26.6 ms` of HBM/compute breaks the `40 ms` TPOT budget.
- **Pool existing host DRAM and local NVMe for prefix KV caching:** MLA (`70.3 KB/token`) shrinks KV state enough that local server disks hold hours of cluster-wide prefixes and cut prefill nodes in half.
- **Provision redundancy in whole deployment units (`18` nodes per decode unit):** inside one `EP144` unit, all 144 GPUs coupled on every layer form a single failure and straggler domain.

## 3. API design

### 3.1 Operations

The external contract uses HTTPS + JSON for control and **Server-Sent Events (`text/event-stream`)** for token streaming, matching the de facto industry standard (OpenAI and Anthropic). Internally between routers, tokenizers, and GPU workers, binary gRPC + GPUDirect RDMA avoids JSON serialization and token-array copies.

```http
POST /v1/chat/completions
Authorization: Bearer <api_key>
Idempotency-Key: <uuid>                 # safe retry only before first token is emitted
{
  "model": "deepseek-v3",
  "messages": [
    { "role": "system", "content": "You are..." },
    { "role": "user", "content": "Analyze..." }
  ],
  "stream": true,
  "max_completion_tokens": 2048,
  "temperature": 0.6,
  "top_p": 0.95,
  "seed": 42,
  "response_format": { "type": "json_schema", "json_schema": { ... } }
}
```

Streaming response (`200 OK`, `Content-Type: text/event-stream`):

```text
data: {"id":"req_9f2a","choices":[{"index":0,"delta":{"role":"assistant","content":"The"},"finish_reason":null}]}

data: {"id":"req_9f2a","choices":[{"index":0,"delta":{"content":" bottleneck"},"finish_reason":null}]}

data: {"id":"req_9f2a","choices":[{"index":0,"delta":{},"finish_reason":"stop"}],
       "usage":{"prompt_tokens":4120,"prompt_tokens_details":{"cached_tokens":3840},"completion_tokens":312},
       "system_fingerprint":"fp_v3_ep144_eplb91"}

data: [DONE]
```

Explicit cancellation (`DELETE /v1/chat/completions/{id}`) or closing the client TCP connection immediately aborts in-flight prefill or decode and releases reserved KV pages. Overload before prefill starts returns `429 Too Many Requests` with `Retry-After` and quota headers (`x-ratelimit-remaining-tokens`).

### 3.2 Client-visible semantics

**HTTP `200` does not mean the completion succeeded.** In SSE, headers flush as soon as the stream opens (or when token 1 arrives). If a decode unit fails at token 180, the status code cannot retroactively change to `503`. Instead, the gateway emits a typed terminal event (`event: error`, `{"code":"server_stream_interrupted","completion_tokens_emitted":180}`) and **omits** `data: [DONE]`. Well-behaved SDKs treat any stream that closes without `finish_reason` and `[DONE]` as an incomplete failure.

**Why mid-stream retries cannot transparently restart from token 0.** Even at `temperature: 0` with a fixed `seed`, changing batch composition across retries changes floating-point reduction order enough to flip tied `argmax` logits (Section 6.4). Re-running from token 0 on another unit and silently emitting token 181 onward would stitch together two divergent trajectories into gibberish. Therefore:

- **Before token 1 is flushed:** the gateway can transparently re-route on prefill timeout using `Idempotency-Key`.
- **After token 1 is flushed:** the server fails the stream cleanly; if the caller wants seamless resumption, the SDK explicitly submits `[original_prompt + streamed_assistant_prefix]` as a continuation prefill, which hits the prefix KV cache for almost the entire prompt.

**Prompt caching and tenant isolation.** Prefix matching happens automatically on exact token-ID prefixes at 64-token block boundaries (Section 4.2); callers may also attach `cache_control` hints (as in Anthropic's 5-minute default / 1-hour extended TTL tiers) to keep rarer prefixes warm in DRAM/NVMe. Crucially, `cached_tokens` and lower TTFT are visible to the caller: if Tenant B could hit Tenant A's cached blocks, Tenant B could binary-search Tenant A's proprietary system prompts or customer records token-by-token via `cached_tokens` counts. Every prefix key is therefore cryptographically scoped to `tenant_id` (except immutable platform-published templates).

**Token-budget reservation.** At request arrival, the gateway knows `prompt_tokens` (after tokenization) but cannot know how many tokens the model will emit before `EOS`. Admission control reserves `max_completion_tokens` (or a tenant-default cap if omitted) against the tenant's concurrent token budget and refunds `reserved − actual` when generation stops. Callers that lazily pass `max_completion_tokens: 128000` on tiny queries tie up their own concurrency quota, giving them a direct incentive to set realistic bounds.

### 3.3 Limits and why they exist

- **Maximum context length (`128K` tokens):** bounds single-sequence KV memory (`128K × 70.3 KB ≈ 9.0 GB`, still under one GPU's `45.7 GB` KV pool, whereas `1M` tokens would require `70.3 GB` and force cross-GPU Ring/Context Parallelism in decode).
- **Gateway per-stream SSE ring buffer (for example, `256 KB`):** decouples slow mobile/browser TCP readers from the GPU loop. A client reading at 1 token/s buffers tokens in cheap gateway RAM; if the buffer overflows after an idle timeout, the gateway aborts the request rather than backpressuring a 144-GPU decode step.
- **Schema size and compilation timeout (`≤ 64 KB` JSON Schema, `≤ 50 ms` compile):** prevents pathological nested regexes in `response_format` from exhausting CPU compilation pools.

## 4. Data model

An inference system has no durable user-data B-tree on the critical path; its hot "database" is **distributed virtual memory for KV tensors** plus cluster routing state, backed by an asynchronous usage ledger.

### 4.1 Request and quota state

```text
InferenceRequest (in-memory on Gateway + Scheduler)
- request_id, tenant_id, idempotency_key
- model_version, system_fingerprint
- token_ids: int32[]                    # tokenized once at CPU ingress
- sampling: { temperature, top_p, seed, stop_token_ids[], max_completion_tokens }
- grammar_compiled_id: sha256 | null
- state: QUEUED | PREFILLING | KV_TRANSFERRING | DECODING | COMPLETED | CANCELLED | FAILED
- metrics: { arrival_ns, first_token_ns, prompt_tokens, cached_tokens, completion_tokens }

UsageLedgerEvent (append-only Kafka / billing log, emitted once on terminal state)
- event_id (= request_id), tenant_id, timestamp
- model_version, terminal_state
- uncached_prompt_tokens, cached_prompt_tokens, completion_tokens
```

Billing and quota reconciliation consume `UsageLedgerEvent` asynchronously via `event_id` deduplication, keeping databases off the token-generation loop.

### 4.2 Paged KV blocks and chained prefix hashes

Borrowing OS virtual memory (vLLM's **PagedAttention**) and radix trees (SGLang's **RadixAttention**), KV memory on every GPU, host DRAM pool, and local NVMe drive is divided into fixed-size **64-token physical blocks**:

```text
KVBlock
- block_id: uint32
- tokens_per_block: 64                  # 64 × 70,272 B = 4,497,408 B (≈ 4.29 MiB across 61 MLA layers)
- tier: GPU_HBM | HOST_DRAM | LOCAL_NVME
- ref_count: uint16                     # >0 = pinned by active prefill/decode; 0 = evictable LRU cache
- last_access_ns: uint64
- block_hash: bytes32 | null            # set only once all 64 token slots are full and immutable

SequencePageTable (one per active request on its assigned DP rank)
- request_id
- logical_to_physical: uint32[]         # maps logical 64-token chunk i -> physical block_id
- num_computed_tokens: uint32
```

**Why `block_hash` must be chained from block 0.** Because of causal attention and Rotary Position Embeddings (RoPE), tokens `[64..127]` produce identical keys and values if and only if tokens `[0..63]` before them were *also* identical and at the exact same positions:

```text
block_hash[0] = HMAC_SHA256(tenant_secret, model_version || quant_epoch || tokens[0..63])
block_hash[i] = HMAC_SHA256(tenant_secret, block_hash[i-1] || tokens[64i .. 64i+63])
```

Chaining `block_hash[i-1]` turns a sequence of blocks into an implicit radix tree: any single token difference at index 5 changes `block_hash[0]` and every subsequent `block_hash[i]`, making stale suffix collisions cryptographically impossible while allowing $O(1)$ hash-table lookups per 64-token page. Partially filled tail blocks (`< 64` tokens) are mutable and private (`ref_count = 1`, or copy-on-write on `n > 1` parallel sampling); the moment decode fills token 64 of a block, its `block_hash` is computed and published to the cache.

### 4.3 Cluster topology and prefix directory

```text
DeploymentUnit
- unit_id, role: PREFILL_EP32 | DECODE_EP144
- dp_ranks: [{ rank_id, node_id, gpu_id, rdma_gid }]
- eplb_epoch: uint64, phy2log_expert_map: uint16[58][288]
- load_heartbeat (pushed every 50 ms):
    prefill: queued_uncached_tokens, est_drain_ms
    decode:  free_hbm_blocks_per_rank[], active_seqs_per_rank[], last_step_tpot_ms

PrefixDirectoryEntry (sharded in-memory index across Conductor routers)
- block_hash -> small set of { node_id, tier: GPU_HBM | HOST_DRAM | LOCAL_NVME, approx_expiry }
```

How big is the global `PrefixDirectoryEntry` map? `58 billion` cached tokens across `4.1 PB` of NVMe in 64-token blocks is `58B / 64 ≈ 906 million` blocks. At `~64 B` per directory entry (`32 B` hash + compact location list), the global directory is **`~58 GB` total** — trivially sharded by `block_hash` across 8–16 stateless router/directory instances in RAM, with best-effort hints (if an NVMe block was evicted milliseconds ago, the prefill worker simply treats that suffix as a cache miss and recomputes it; **correctness never depends on directory freshness**).

## 5. High-level design

Start with the naive architecture: an API gateway load-balancing round-robin across identical multi-node model replicas that run request-level static batching with contiguous KV pre-allocation.

```mermaid
flowchart LR
    C["Client"] --> GW["API Gateway (Round-Robin)"]
    GW --> R1["Homogeneous Model Replica 1 (Colocated Prefill + Decode, Static Batch)"]
    GW --> R2["Homogeneous Model Replica 2 (Colocated Prefill + Decode, Static Batch)"]
```

This baseline fails in four distinct, quantifiable ways:

1. **Static-batching bubbles:** if 31 requests in a batch of 32 emit `EOS` at 80 tokens and one request generates 2,048 tokens, 31 batch slots sit padded with zeros for 1,968 steps while new arrivals wait at the door.
2. **Contiguous KV fragmentation:** pre-allocating a contiguous `32K`-token buffer (`2.25 GB` even with MLA; `10.5 GB` with GQA) per request wastes **60%–80%** of KV memory on unused future slots and external fragmentation (vLLM, SOSP '23), starving the batch size MoE needs.
3. **Prefill-decode head-of-line blocking and parallelism mismatch:** injecting one `16K`-token prefill into an active decode batch pauses every streaming user on those GPUs for hundreds of milliseconds (breaking `40 ms` TPOT), while any single `EP` size either starves decode (`EP32`, Section 2.3) or over-communicates in prefill (`EP144`).
4. **Cache-blind routing and serialized RDMA:** round-robin discards `56%` prefix reuse, and running `22.6 ms` of cross-node MoE RDMA in series with `26.6 ms` of HBM/compute pushes TPOT near `50 ms`.

We fix one failure at a time.

### Fix 1: Iteration-level continuous batching

Replace request-level batching with **iteration-level scheduling** (Orca, OSDI '22). The scheduler re-evaluates the batch after *every single forward pass*: any sequence that just emitted `EOS` or was cancelled exits immediately, freeing its slot on the very next millisecond, and newly ready sequences join in flight. Anyscale's benchmarks measured up to **8×–23×** higher throughput alongside lower median latency from continuous batching + paged memory.

### Fix 2: Paged KV virtual memory and tiered Radix prefix caching

Manage GPU HBM in non-contiguous 64-token `KVBlock`s mapped through per-sequence page tables (**PagedAttention**), cutting HBM waste to **under 4%** (internal fragmentation in only the final block, on average `32 / 5,000 = 0.64%` here). Retain finished blocks in an LRU radix index (**RadixAttention**) backed asynchronously by each server's **host DRAM and local NVMe SSD** (Mooncake Store / DeepSeek's disk KV cache). On a cache hit, prefill DMA-loads matching blocks over PCIe Gen5 (`~64 GB/s` per GPU) instead of burning `83.2 GFLOP/token`.

### Fix 3: Disaggregate Prefill (`EP32`) and Decode (`EP144`) with pipelined RDMA KV transfer

Split the GPU fleet into **Prefill Units (`4` nodes = `32` GPUs, `EP32 / DP32`)** and **Decode Units (`18` nodes = `144` GPUs, `EP144 / DP144`)** (DistServe; Mooncake; DeepSeek V3/R1). Prefill never interrupts an ongoing decode iteration. Before prefill runs, the scheduler reserves destination `KVBlock` IDs on a specific decode DP rank; as each of the `61` layers finishes prefill, a background RDMA stream pushes that layer's `576`-element BF16 latent vectors directly into the decode GPU's page table via GPUDirect RDMA, so almost all of the `7.2 ms` transfer overlaps with prefill layers `2..61`.

### Fix 4: Hide cross-node MoE all-to-all with Two-Batch Overlap (`TBO` + `DeepEP`)

Inside both `EP32` and `EP144`, split each iteration's local batch into **two microbatches** and pipeline them so one microbatch's `DeepEP` InfiniBand/NVLink `dispatch` and `combine` execute simultaneously with the other microbatch's MLA and expert GEMMs (Section 6.3). This collapses the `26.6 ms + 22.6 ms` serial sum down to `~30–33 ms`.

### Fix 5: Three-tier load balancing (`Prefill LB`, `Decode LB`, and `EPLB`)

Because all GPUs inside an `EP` unit synchronize at every MoE layer, the slowest GPU sets the unit's clock:

- **Prefill LB** equalizes uncached token counts and $O(L^2)$ core-attention FLOPs across the `32` DP ranks of a prefill unit.
- **Decode LB** equalizes HBM KV-block occupancy (attention bandwidth) and active sequence counts (`dispatch` send volume) across the `144` DP ranks of a decode unit.
- **Expert-Parallel Load Balancer (`EPLB`)** tracks rolling per-expert activation counts, duplicates the `32` hottest routed experts per layer into the `288` physical slots, and packs them across GPUs so no single GPU becomes a `dispatch` receive bottleneck.

### Fix 6: Prefix-aware, SLO-guarded Conductor and CPU sidecars

Move tokenization, detokenization, SSE framing, stop-sequence matching, and JSON-Schema bitmask generation onto **CPU sidecar workers** so Python/CPU jitter never delays a GPU kernel launch. Above the units sits a stateless **Conductor** (router + sharded prefix directory) that picks `(prefill_unit, decode_rank)` to maximize cached prefix blocks *subject to* predicted TTFT and decode HBM watermarks, rejecting excess bursts early (`429`) when no unit can meet the TTFT SLO.

### Putting it together

```mermaid
flowchart TB
    Client["Client SDK (SSE)"] --> GW["API Gateway & CPU Ingress<br/>(Auth, Tokenize, Token Quotas, SSE Ring Buffer)"]
    GW --> Cond["Conductor Router<br/>(Prefix Lookup, TTFT/TPOT Admission, KV Lease)"]
    Cond -.-> Dir[("Sharded Prefix Directory<br/>(block_hash -> Node/DRAM/NVMe)")]

    subgraph PrefillPool["Prefill Pool (36 × EP32/DP32 Units, 4 Nodes = 32 GPUs each)"]
        PU["Prefill Unit (EP32, 9 Routed + 1 Shared Expert/GPU)<br/>Chunked Prefill + Dual-Batch Overlap"]
        Cache[("Local Host DRAM + NVMe<br/>Tiered MLA KV Pool")]
        PU <-->|PCIe Gen5 / RDMA| Cache
    end

    subgraph DecodePool["Decode Pool (11 × EP144/DP144 Units, 18 Nodes = 144 GPUs each)"]
        DU["Decode Unit (EP144, 2 Routed + 1 Shared Expert/GPU)<br/>PagedAttention + 5-Stage TBO + DeepEP"]
    end

    Cond -->|1. Reserve Decode KV Blocks| DU
    Cond -->|2. Dispatch Prompt + Prefix Locations| PU
    PU ==>|3. Layer-Pipelined GPUDirect RDMA KV Push| DU
    DU -->|4. Token IDs per Step| GW
    EPLB["EPLB & Telemetry Controller"] -.->|Rolling Expert Repack| PU
    EPLB -.->|Rolling Expert Repack| DU
    GW -.->|Terminal Usage Event| Ledger[("Async Billing Log (Kafka)")]
```

**End-to-end streaming request path:**

1. **Ingress & tokenization:** The gateway authenticates the tenant, tokenizes the prompt once on CPU (`4,120` tokens), computes chained 64-token `block_hash`es (`64` full blocks + `24` tail tokens), and checks `RPM`/`ITPM`/`OTPM` token buckets.
2. **Prefix lookup & dual reservation:** The Conductor queries the sharded `PrefixDirectory` for those 64 hashes, finding blocks `0..59` (`3,840` tokens) warm in Prefill Unit 7's host DRAM. It checks that Prefill Unit 7's queued drain time + `280`-token suffix prefill fits inside `1.0 s` TTFT, and acquires a **KV lease** (`65` initial pages + watermark headroom) on Rank 41 of Decode Unit 3 (chosen by `Decode LB` for lowest KV occupancy).
3. **Prefill & layered KV push:** Prefill Unit 7 loads the `3,840` cached MLA tokens (`270 MB`) from host DRAM into GPU HBM, prefills only the `280` uncached tokens across `EP32` using dual-batch overlap, samples **token 1**, immediately streams token 1 back to the gateway (flushing TTFT), and pipelines all `4,120` tokens' KV blocks (`289.5 MB`) over GPUDirect RDMA into Decode Unit 3 Rank 41's pre-allocated pages while asynchronously writing the newly filled blocks (`60..63`) to DRAM/NVMe.
4. **Autoregressive decode loop:** Decode Unit 3 enrolls the sequence on Rank 41's next iteration. Every `~32 ms`, `144` ranks step two microbatches through the 5-stage `TBO` pipeline (`MLA` locally on `DP144`, `DeepEP` FP8 `dispatch` / BF16 `combine` across `EP144`), appending one new KV slot (`70.3 KB`) per step and sending sampled token IDs to the CPU sidecar/gateway for UTF-8 detokenization and SSE flush.
5. **Termination & reclamation:** On `EOS`, `max_completion_tokens`, or TCP disconnect, Rank 41 decrements `ref_count` on the sequence's `KVBlock`s (publishing any newly completed 64-token blocks to the cache), refunds unused token reservation, and emits one idempotent `UsageLedgerEvent`.

## 6. Deep dives

### 6.1 KV-cache hierarchy, MLA absorption, prefix reuse, and HBM preemption

**Question.** A tenant sends two requests sharing a `16,000`-token system prompt and RAG document, except Request B prepends `"Current timestamp: 2026-12-10T21:19Z\n"` (`14` tokens) at token 0. How many of Request A's `16,000` cached KV tokens can Request B reuse, and why can't the engine just compute a new first block and splice the remaining `249` blocks?

<details><summary>Answer</summary>

**Zero blocks after token 0.** Two independent Transformer invariants forbid splicing cached suffix blocks:

1. **Causal attention propagation:** in layer $\ell \ge 2$, every token $t$'s hidden state attends to tokens $0 \dots t$ from layer $\ell - 1$. Prepending 14 tokens changes the attention denominator and weighted value sum of *every* later token across all 60 upper layers.
2. **Rotary Position Embeddings (RoPE):** keys carry position-dependent phase rotations $R_{\Theta, p}$. Shifting a token from position $p$ to $p + 14$ changes its rotated key $k_t^R$ in every layer.

Chained block hashing (`block_hash[i] = HMAC(key, block_hash[i-1] || tokens)`) enforces this automatically: changing token 0 invalidates `block_hash[0]` and cascades through all 250 hashes. The fix is API and prompt hygiene: put static system instructions, tool schemas, and RAG documents **first**, and append timestamps or per-user metadata immediately before the final user turn.

</details>

#### Why MLA must "absorb" projections during decode

Caching `576` BF16 elements/layer (`70.3 KB/token`) only saves HBM **bandwidth** if decode never decompresses those latents back into full 128-head keys and values (`128 × (128 + 128) = 32,768` elements/layer) in HBM. If a naive kernel up-projected all `5,000` cached tokens on every decode step, it would recompute or re-read gigabytes of uncompressed $K, V$ per sequence and lose the entire bandwidth advantage.

MLA avoids this by algebraic associativity (**matrix absorption**):

- In attention scores $q_t^\top K_c = (h_t W^{UQ}) (c^{KV} W^{UK})^\top = h_t (W^{UQ} (W^{UK})^\top) (c^{KV})^\top$, the per-head up-projection $W^{UK}$ folds directly into the query projection for the *single* current token $q_t$.
- Similarly, in attention output $\text{Attn} \cdot (c^{KV} W^{UV}) W^O$, $W^{UV}$ folds after the attention weighted sum over $c^{KV}$.

During decode, all `128` query heads of a sequence therefore attend directly against **one shared `512`-dim latent + `64`-dim RoPE vector** in HBM — the memory layout of Multi-Query Attention (MQA) with the representational capacity of 128 heads. Because 128 query heads reuse every byte of cached $c^{KV}$ read from HBM, decode attention reaches `~128×` higher arithmetic intensity than single-head vector reads, enabling `FlashMLA` to hit up to `660 TFLOP/s` on Hopper GPUs. During **prefill**, by contrast, prompt length $L$ is large and materializing uncompressed $K, V$ in tiles inside SRAM (`FlashAttention-3`) requires fewer FLOPs than absorbed queries, so prefill and decode deliberately run *different* mathematical factorizations of the exact same weights.

#### Page size trade-off (`16` vs. `64` vs. `256` tokens)

| Block size | Bytes / block (61 MLA layers) | Avg tail waste (`5,000`-tok seq) | Trade-off |
|---|---|---|---|
| 16 tokens | `1.07 MiB` | `8` tok (`0.16%`) | 4× larger page tables and directory; `1 MB` RDMA/NVMe scatter-gather IOPS overhead. |
| **64 tokens (chosen)** | **`4.29 MiB`** | **`32` tok (`0.64%`)** | **Aligns with FlashMLA tile sizes (`64`) and saturates NVMe / GPUDirect RDMA burst transfers (`>4 MB`).** |
| 256 tokens | `17.16 MiB` | `128` tok (`2.56%`) | Coarser prefix-hit granularity (loses hits on short chat turns `< 256` tokens). |

#### Decode HBM deadlock and preemption

Prefill memory is known before execution starts; **decode memory grows dynamically** by `70.3 KB` per sequence on every step until `EOS`. Suppose Rank 41 holds `110` reasoning requests that all happen to generate `16,000`-token chains of thought simultaneously: `110 × 16,000 × 70.3 KB ≈ 123.7 GB`, nearly `3×` Rank 41's `45.7 GB` KV budget. If all `110` sequences need one more page to continue and `0` pages are free, the rank deadlocks.

Three layered defenses prevent deadlock without dropping streams:

1. **Admission watermark (`≤ 80%` HBM committed at expected output length):** `Decode LB` stops assigning new requests to a rank once its current KV pages plus expected growth cross `80%` (`~36.5 GB`).
2. **Live intra-unit KV migration (`85%` soft watermark):** because all `144` GPUs in a decode unit share the same `EP144` expert weights and run independent `DP144` attention, moving one active request (`~350 MB`–`1 GB` KV) from overloaded Rank 41 to underloaded Rank 12 over NVLink/RDMA takes `< 25 ms` and needs zero client re-routing.
3. **LIFO swap-out to host DRAM (`95%` hard watermark):** if the *entire* 18-node decode unit fills simultaneously, preempt the most-recently-admitted sequence on the full rank by DMA-copying its pages to pinned host DRAM (`351 MB ÷ 64 GB/s PCIe Gen5 ≈ 5.5 ms`), let older sequences finish and free HBM, then swap it back in. Swap beats recompute here because MLA KV state (`70.3 KB/tok`) is tiny compared to re-running `83.2 GFLOP/tok` across 32 GPUs.

Signals worth watching: HBM KV block utilization per rank (mean and max-over-144), prefix hit ratio by tier (HBM / DRAM / NVMe), evicted-block age, live rank-to-rank migrations/s, and hard-watermark swap count.

> **Strong-answer criteria.** Prove from causal attention and RoPE why a prefix mutation invalidates every later block, and enforce it with chained HMAC hashes. Explain MLA matrix absorption during decode versus uncompressed prefill. Solve the dynamic decode OOM deadlock with watermarks, `DP` rank migration, and host-DRAM swap rather than letting streams crash.

| Level | Approach | Why |
|---|---|---|
| Bad | Cache full prompt responses by prompt hash; pre-allocate `max_tokens` KV per request. | Near-zero multi-turn hit rate, and 60%–80% HBM wasted on unused tail slots. |
| Good | PagedAttention with 64-token blocks and an in-HBM LRU Radix cache. | Eliminates fragmentation and reuses warm prefixes on the same GPU, but loses cold prefixes and can still OOM on synchronized long generations. |
| Great | Chained tenant-salted block hashes across HBM + host DRAM + local NVMe, absorbed MLA decode kernels, watermark admission, cross-rank KV migration, and LIFO host-DRAM preemption. | Preserves causal/tenant safety, turns server SSDs into a multi-hour cache, and prevents decode memory deadlocks. |

### 6.2 Disaggregated prefill-decode scheduling, chunked prefill, and RDMA backpressure

**Question.** Decode units still report free sequence slots, so the Conductor keeps admitting bursts of `32K`-token RAG prompts into the prefill pool. Within ten seconds, decode p99 TPOT spikes from `33 ms` to `130 ms`, and two prefill units crash with `CUDA out of memory` even though prompt arrival stayed below prefill FLOP capacity. Trace the failure chain and fix it.

<details><summary>Answer</summary>

Two coupled resource leaks caused the cascade:

1. **Unleased KV accumulation ("blocked prefill"):** a `32K`-token prompt produces `32,768 × 70.3 KB ≈ 2.30 GB` of KV state — `6.5×` an average `5K` request. Checking "free request slots" instead of **free destination KV blocks** let prefill finish prompts whose `2.30 GB` KV caches had nowhere to land on decode. Prefill had to pin those finished KV blocks in its own HBM waiting for decode space, exhausting prefill's smaller `~27.7 GB` HBM pool within a dozen stalled requests.
2. **RDMA rail/QoS contention with `DeepEP`:** when bursts of multi-gigabyte KV transfers finally streamed into decode nodes over the *same* InfiniBand queue pairs and traffic class as `EP144`'s sub-millisecond MoE `dispatch`/`combine`, bulk KV packets queued ahead of latency-critical MoE collectives on even a single NIC — stalling all `144` decode GPUs at the next layer barrier and spiking TPOT to `130 ms`.

**The fix:** (a) prefill may not start until the Conductor holds a **leased reservation of physical `KVBlock`s** on the target decode rank (not a mere request-count slot); (b) isolate KV-transfer RDMA from `DeepEP` all-to-all via separate InfiniBand Virtual Lanes (`VL` / RoCE DSCP priority queues) and per-rank ingress rate pacing; and (c) apply early `429` admission rejection when leased decode KV capacity or prefill drain time exceeds SLO.

</details>

#### Why colocation + chunked prefill is not enough for frontier MoE

On smaller dense models (`7B–70B`), **Sarathi-Serve** (OSDI '24) showed that colocating prefill and decode can work well using **chunked prefill**: slice a `4,096`-token prompt into `512`-token chunks and piggyback one chunk onto an ongoing decode batch so decode iterations stay near a uniform token budget without multi-hundred-millisecond stalls.

Chunked prefill alone still fails for `671B` MoE for two structural reasons:

- **Irreconcilable `EP` width:** as Section 2.3 proved, decode *must* run `EP144` (`24.3 GB` weights/GPU, `13,824`-token global batches) while prefill wants `EP32`. Running chunked prefill inside `EP144` would drag every `512`-token prompt chunk across `18` nodes of InfiniBand `58` times.
- **Coupled scaling under shifting I/O ratios:** RAG traffic is `20:1` input-to-output tokens; chain-of-thought reasoning (`R1`) is `1:10`. Disaggregation scales `EP32` units and `EP144` units independently.

We **still use chunked prefill inside the `EP32` prefill units themselves**: slicing a `64K`-token prompt into `4K`-token chunks stops one giant document from head-of-line blocking thirty short `1K`-token prompts that arrived `5 ms` later. The cost of chunking a long prompt of length $L$ into $C$ chunks is re-reading earlier chunks' KV cache from HBM on each later chunk (`~C/2 × L × 70.3 KB`), which at `L = 64K` and `C = 16` (`4K` chunks) is `8 × 4.5 GB = 36 GB` across 32 GPUs — `< 1 ms` on `3.35 TB/s` HBM3, negligible against seconds of attention FLOPs.

#### Layer-pipelined KV handoff protocol

1. **Lease before compute:** Conductor atomically reserves `ceil((prompt_len + safety_margin) / 64)` blocks on Decode Rank $r$ with a `5 s` lease TTL (if prefill crashes, the lease auto-expires and frees the blocks).
2. **Layer-by-layer RDMA write:** as Prefill finishes MLA layer $\ell \in [0..60]$ for the uncached suffix (and gathers cached prefix blocks), a non-blocking RDMA engine issues one-sided `RDMA WRITE`s into Rank $r$'s pre-registered `KVBlock` addresses on a **low-priority InfiniBand Virtual Lane**, keeping `DeepEP` collectives on the high-priority Virtual Lane completely uncontended.
3. **Commit & first-token overlap:** Prefill samples **token 1** on CPU sidecar, flushes token 1 to the gateway immediately (completing TTFT), and sends a tiny `(request_id, token_1, kv_commit_ok)` RPC to Decode Rank $r$ once layer 60's RDMA ACK arrives (`< 1 ms` after prefill completes). Rank $r$ generates token 2 on its very next `~32 ms` step.

#### Early overload rejection (Mooncake Conductor rule)

During a traffic spike, queueing a request that will wait `1.4 s` before prefill even starts wastes `340 GFLOP` on a caller whose `1.0 s` timeout has already fired. Each `EP32` unit continuously reports `est_drain_ms = queued_uncached_flops / achieved_unit_flops`. When *every* candidate unit satisfies:

```text
est_drain_ms + predicted_request_prefill_ms > request_ttft_slo_ms
```

and no overflow batch tier is requested, the Conductor rejects immediately at CPU ingress (`429`) before touching a single GPU or allocating a KV lease.

Signals worth watching: prefill-to-decode KV lease wait time, blocked-prefill HBM bytes (must stay near zero), RDMA Virtual Lane pause frames / queue depth on `DeepEP` vs. KV transfer, early-rejection rate, and active P:D node ratio vs. token I/O ratio.

> **Strong-answer criteria.** Distinguish Sarathi-Serve's chunked prefill (solves intra-prefill HOL blocking) from DistServe/Mooncake PD disaggregation (solves `EP32` vs. `EP144` structural conflict). Prevent blocked-prefill OOMs with pre-execution decode KV leases, and isolate bulk KV RDMA from latency-critical MoE collectives at the NIC Virtual Lane level.

| Level | Approach | Why |
|---|---|---|
| Bad | Colocate prefill and decode in one FIFO continuous batch. | Long prefills stall every active stream's TPOT by hundreds of milliseconds, and one `EP` size penalizes either prefill or decode. |
| Good | Separate prefill and decode pools; push KV cache over RDMA when prefill finishes. | Eliminates compute interference, but bursts of long prompts OOM prefill buffers when decode fills up and contend with MoE RDMA. |
| Great | Asymmetric `EP32`/`EP144` disaggregation, chunked prefill *inside* prefill units, pre-leased decode KV pages, QoS-isolated layer-pipelined RDMA, and TTFT-predictive early rejection. | Protects both TTFT and TPOT under bursty skew with zero wasted GPU compute on doomed requests. |

### 6.3 Cross-node Expert Parallelism: TBO overlap, `EPLB` hot experts, and blast radius

**Question.** On an 18-node (`144`-GPU) decode unit, cluster dashboards show **54% average GPU utilization** and normal request counts, yet p99 TPOT jumps from `32 ms` to `96 ms` every weekday morning when IDE code-completion traffic ramps up. Why is average utilization lying, why doesn't spreading requests evenly across `DP144` ranks help, and how do you bring TPOT back under `40 ms`?

<details><summary>Answer</summary>

**Domain-specific expert hot-spotting across a 144-GPU synchronous barrier.**

1. **Why average utilization lies:** every one of the `58` MoE layers ends with an all-to-all `combine` across all `144` GPUs before layer $\ell + 1$ can begin. Unit step time is $\sum_{\ell=1}^{58} \max_{g \in [1..144]} T_{\ell, g}$, **not** the mean across GPUs.
2. **Why `DP` balancing doesn't fix it:** `Decode LB` equalizes how many tokens each GPU *sends* (`b = 96`), not how many tokens each expert *receives*. MoE routing is semantic: a wave of Python/TypeScript prompts concentrates top-8 selections onto a few "syntax/code" experts. If Expert 17 receives `5×` the `384`-token average (`~1,920` tokens), the single GPU hosting Expert 17 takes `~5×` longer on both inbound RDMA (`dispatch` + `combine` NIC serialization) and expert GEMM FLOPs while the other 143 GPUs sit idle waiting at `combine` — producing **low average utilization (`54%`) and `3×` worse latency (`96 ms`) simultaneously**.
3. **The fix (`EPLB`):** track per-expert token histograms over a sliding window (for example, every 5–10 minutes), allocate the `32` redundant physical expert slots per layer to the hottest logical experts (giving Expert 17 three or four replicas on different nodes/GPUs and splitting routed traffic evenly across them), and swap expert weights hitlessly in the background.

</details>

#### Mechanics of Two-Batch Overlap (`TBO`) and SM partitioning

Hiding `22.6 ms` of RDMA behind `26.6 ms` of compute requires careful GPU scheduling because standard NCCL/RDMA kernels consume Streaming Multiprocessors (`SM`s) — stealing `SM`s slows Tensor Core GEMMs, and if both microbatches contend for HBM or `SM`s simultaneously, overlap gains vanish:

- **Prefill (`2`-microbatch ping-pong):** stage durations are balanced, so microbatch B's `DeepEP` `dispatch` + `combine` overlaps cleanly with microbatch A's `MLA` + `MoE GEMM`.
- **Decode (`5`-stage pipeline):** in decode, `MLA` (reading `33.7 GB` of KV cache per step across 61 layers) takes longer than a single `2`-expert local `MoE` GEMM. DeepSeek's production engine therefore **subdivides MLA into two sub-stages (`MLA-1`, `MLA-2`)**, forming a balanced 5-stage pipeline (`Dispatch` → `MoE GEMM` → `Combine` → `MLA-1` → `MLA-2`) across the two microbatches so NIC transfers stay continuously hidden behind either `MoE` or half of `MLA`.
- **`SM`-frugal RDMA (`DeepEP` + IBGDA):** `DeepEP` reserves a small fixed slice of Hopper `SM`s (for example, `16–24` of H100's `132` `SM`s) using InfiniBand GPUDirect Async (**IBGDA**, where GPU threads write InfiniBand work-queue descriptors directly without waking the host CPU), leaving `>80%` of `SM`s unimpeded for `FlashMLA` and FP8 GEMMs. Note the honest cost: `TBO` requires splitting `b = 96` into two microbatches of `48` (`192` tokens/expert per half-step instead of `384`), slightly lowering GEMM tile efficiency in exchange for cutting `22.6 ms` of serial network stall.

#### Hitless online `EPLB` weight reconfiguration

DeepSeek's open-source **`EPLB`** uses two placement policies matching our asymmetric units:

- **Hierarchical packing on Prefill (`EP32`, 4 nodes):** DeepSeek-V3's router is group-limited (`8` expert groups of `32` experts, each token selecting at most `4` groups). Because `4` nodes divide `8` groups (`2` groups/node), `EPLB` packs balanced pairs of groups onto each node first, replicates hot experts *within* that node, and balances across the node's 8 GPUs — bounding cross-node RDMA destinations per token.
- **Global packing on Decode (`EP144`, 18 nodes):** `18` does not divide `8` groups, so `EPLB` replicates the top `32` hot experts per layer globally (`288` slots) and bin-packs them across all `144` GPUs to minimize $\max_g \text{load}(g)$.

**Swapping weights without stopping decode:** each single routed expert is `44 MB` in FP8; even changing `32` expert slots on a GPU across all `58` layers is at most `~2.5 GB`. A background CUDA stream copies the new expert weights from host DRAM (where every server keeps a full `671 GB` FP8 model copy in its `1 TB` DDR5 RAM, or pulls from a peer GPU over NVLink) into a tiny `90 MB` staging buffer layer-by-layer, and at step boundary $N \to N+1$ all `144` ranks atomically flip `eplb_epoch` to the new `phy2log_expert_map` with **zero step downtime**.

#### Blast radius of an 18-node (`144`-GPU) failure domain

Inside one `EP144` unit, a single uncorrectable HBM ECC error, Xid crash, or InfiniBand port flap stalls all `144` GPUs (`~13,800` in-flight user streams, or ~9% of the cluster). Replicating every active decode KV cache onto a shadow unit would consume **2× decode HBM** (`+198` nodes = `+$4M+/month` at market GPU rates) to mask rare hardware faults — a bad trade. Instead:

1. **Fast collective watchdog (`500 ms` timeout):** `DeepEP` queue pairs enforce hardware/kernel timeouts rather than letting NCCL hang for minutes. On timeout, the unit controller immediately **cordons** the unit in the Conductor, emits clean mid-stream error events to affected streams (or triggers SDK continuation prefill from prefix cache on healthy units), and runs automated node health checks.
2. **Sub-30-second spare swap from host DRAM:** each `EP144` pool keeps **1 warm standby node per unit (or 1 spare 18-node unit, `N+1` in Section 2.5)** with CUDA contexts initialized and weights resident in host DDR5 DRAM. Evicting the faulty node, re-forming the `144`-rank communicator with the standby node, and DMA-loading `24.3 GB` of weights from local DDR5 (`24.3 GB ÷ 64 GB/s ≈ 0.38 s`) restores the entire 18-node unit in **15–30 seconds** rather than pulling `671 GB` from object storage over minutes.

Signals worth watching: max-to-mean expert token ratio per layer, straggler wait time at `combine`, `EPLB` rebalance frequency, `DeepEP` RDMA retransmit/timeout counters, and unit cordon/recovery duration.

> **Strong-answer criteria.** Explain why synchronous MoE barriers turn tail-expert skew into low-utilization latency spikes. Contrast prefill 2-microbatch overlap with decode's 5-stage subdivided-MLA pipeline and `IBGDA` SM partitioning. Detail hitless `EPLB` weight swaps and fast `18`-node unit recovery using host-DRAM weight caches without 2× KV replication.

| Level | Approach | Why |
|---|---|---|
| Bad | Shard `671B` across nodes with Pipeline Parallelism (`PP16`) or `TP128` across InfiniBand. | `PP16` suffers pipeline bubbles or massive single-stream latency; cross-node `TP` does `122` latency-bound all-reduces per token over RDMA. |
| Good | `DP + EP144` with static 1-expert-per-slot placement and standard NCCL all-to-all. | Right parallelism shape, but un-overlapped RDMA adds `22.6 ms` and hot experts stall 143 idle GPUs. |
| Great | `DP144 + EP144` with 5-stage `TBO` + `DeepEP` (`IBGDA`), `EPLB` redundant hot-expert replication with hitless epoch flips, and `500 ms` watchdog + host-DRAM standby node swap. | Hides cross-node RDMA, eliminates semantic expert stragglers, and bounds 144-GPU hardware failures to seconds. |

### 6.4 Correctness on the serving path: grammar bitmasks, batch non-invariance, and stream accounting

**Question.** Two enterprise customers send identical requests with `temperature: 0` and `seed: 42` five milliseconds apart and receive different completions starting at token 47. Meanwhile, a third customer enables `response_format: json_schema` on 20 requests, causing `EP144` decode TPOT across all `144` GPUs to jump from `32 ms` to `85 ms`. Diagnose both behaviors.

<details><summary>Answer</summary>

1. **Why `temperature: 0` diverged:** GPU kernels in standard inference engines are individually deterministic for a fixed input tensor, **not batch-invariant** (Thinking Machines Lab, 2025). Five milliseconds apart, Request 1 and Request 2 land in different continuous-batch sizes, different `TBO` microbatch sizes, different cached-vs-uncached KV split boundaries (`Split-KV` FlashMLA), and potentially different `EPLB` expert replicas. Because floating-point addition `(a + b) + c != a + (b + c)` is non-associative, changing split-reduction order alters BF16/FP8 logits by $\sim 10^{-3}$; whenever two candidate tokens at step 47 are within $10^{-3}$ in logit score, `argmax` flips and the whole suffix diverges.
2. **Why `json_schema` slowed all `144` GPUs:** evaluating a JSON grammar naively across `129,280` vocabulary tokens on the rank's Python loop (`20 × 129,280 ≈ 2.6M` checks per step!) delayed kernel submission on *one* `DP144` rank by `50 ms` — and because all `144` ranks synchronize at layer 1's `DeepEP` `dispatch`, **one slow CPU thread stalled 143 GPUs**. Fix structured decoding with precomputed context-independent token bitmasks (`XGrammar`) on asynchronous CPU threads overlapped with the *previous* GPU step.

</details>

#### Batch-invariance: be honest in the contract, offer an opt-in tier if required

In Thinking Machines Lab's benchmark on a `235B` MoE model at `temperature: 0`, `1,000` identical requests under varying batch load produced **80 distinct completions** solely from batch-size-dependent split reductions (`Split-K` matmuls, `Split-KV` decode attention with fixed split counts instead of fixed split sizes, and `RMSNorm` warp reductions).

- **Default online tier:** prioritize goodput and document `seed` + `temperature: 0` as **best-effort**, returning `system_fingerprint` (`model_version + quant_format + engine_build`) so callers can detect explicit config rollouts.
- **Deterministic / RL rollout tier (opt-in):** enforce **batch-invariant kernels** — data-parallel `RMSNorm` (one row per core), single-tile-config GEMMs without `Split-K`, and **fixed split-size** (for example, always `256`-token chunks regardless of cache state or batch size) in `FlashMLA` with fixed reduction trees. Thinking Machines Lab measured roughly a **~20% matmul/throughput overhead** for bitwise reproducibility, which is unacceptable as an unrequested tax on all traffic but essential for true on-policy RL sampling and regulated audit replays.

#### Zero-stall structured outputs (`XGrammar` vocabulary bitmasks)

DeepSeek-V3's vocabulary has `V = 129,280` tokens; a binary allow/deny bitmask for one constrained request is just `ceil(129,280 / 8) = 16,160 bytes` (**`15.8 KiB`**).

Following **XGrammar**, compile each JSON Schema (cached by `SHA-256(schema)`) into a pushdown automaton whose tokens at each stack-top state split into two sets:

- **Context-independent tokens (`> 99%` of vocabulary — XGrammar measured `126,866` of `128K` tokens for JSON):** validity depends *only* on the top automaton node and is **precomputed once at schema compile time** into an adaptive bitmask table.
- **Context-dependent tokens (`< 1%`, ~1,100 tokens):** checked against the full parser stack at runtime in **microseconds** on a C++ CPU worker thread.

Critically, once token $t-1$ is sampled, the CPU sidecar advances the automaton and prepares step $t+1$'s `15.8 KiB` bitmask *while the GPU executes layers `1..61`* (`~32 ms` window), copying at most `96 × 15.8 KiB ≈ 1.5 MB` over PCIe asynchronously before the final logit-mask kernel (`logits[masked] = -inf`). If a pathological grammar check ever exceeds a `2 ms` deadline on a rank, **skip that single sequence for one step** (masking it as a no-op token in the microbatch) rather than holding up 143 peer GPUs.

#### Multi-byte UTF-8, stop-sequence holdback, and crash-safe metering

- **UTF-8 split across BPE tokens:** an emoji or CJK character (`3–4` UTF-8 bytes) can span two BPE token IDs. CPU detokenizers buffer incomplete UTF-8 byte prefixes per stream and emit valid UTF-8 characters only once the trailing byte token arrives.
- **Stop-sequence lookahead holdback:** if `stop: ["</tool>"]` (`4` tokens) is configured and token 101 decodes to `"</"`, emitting `"</"` immediately would leak half the stop string to the client if tokens `102..104` complete `"tool>"`. Hold back partial prefix matches of any configured `stop` string in the gateway stream state; flush them if token 102 breaks the match, or truncate cleanly with `finish_reason: "stop"` if the match completes.
- **Crash-safe token accounting:** the gateway (not the ephemeral GPU worker) counts every prompt token admitted and every completion token flushed onto the SSE socket, emitting one `UsageLedgerEvent` keyed by `request_id` in a `finally` handler whether the stream ends via `EOS`, client `RST`, or decode-unit failover.

Signals worth watching: CPU kernel-launch gap between decode steps (must stay `< 100 µs`), grammar mask generation p99 latency, skipped-step rate for slow grammars, and billing-ledger reconciliation lag.

> **Strong-answer criteria.** Explain `temperature: 0` non-determinism via floating-point non-associativity under load-dependent `Split-K`/`Split-KV` reductions rather than blaming "GPU randomness." Show why one slow Python thread stalls `144` GPUs in `EP144`, and eliminate grammar overhead via precomputed context-independent `15.8 KiB` bitmasks overlapped with the forward pass.

| Level | Approach | Why |
|---|---|---|
| Bad | Promise exact determinism with `seed`; validate JSON at the end and retry on parse error. | Fails customer reproducibility tests under load, and retries burn 2×–3× tokens on complex schemas. |
| Good | Mask invalid tokens per step in Python; document `seed` as best-effort. | Valid JSON every time, but synchronous per-token checks create CPU launch bubbles that stall all `144` MoE GPUs. |
| Great | Best-effort `seed` + `system_fingerprint` (with optional batch-invariant kernel pool), `XGrammar` precomputed bitmasks overlapped on C++ sidecars with per-step skip guards, stop-string holdback, and gateway-side idempotent metering. | Sub-millisecond CPU overhead, zero cross-rank GPU stalls, clean SSE output, and exact billing on disconnects. |

## 7. Variants

### 7.1 Dense models (Llama-3-70B class)

Replace `671B` MoE with **Llama-3-70B** (`80` layers, `d = 8,192`, `64` query heads, `8` GQA KV heads, `head_dim = 128`, `70B` active = `70B` total parameters):

- **What gets simpler:** `70B` in FP8 is `~70 GB` (`~140 GB` in BF16) — the entire model fits inside **one 8×H100 node** (`640 GB` HBM) using intra-node **Tensor Parallelism (`TP8`)** over `900 GB/s` NVLink (`160` fast NVLink all-reduces per step, **zero cross-node `EP144` InfiniBand collectives**, no `EPLB` hot-expert skew, and failure blast radius shrinks from `18` nodes to `1` node).
- **What gets worse:** dense compute per token nearly doubles (`2 × 70B = 140 GFLOP` linear vs. DeepSeek-V3's `73 GFLOP`), and GQA-8 KV cache is `80 × 2 × 8 × 128 × 2 B = 327,680 B ≈ 328 KB/token` — **`4.7×` larger** than MLA's `70.3 KB/token`. A `5,000`-token sequence takes `1.64 GB` (though sharded 8-ways across `TP8` to `205 MB`/GPU), and shipping `4,096` prompt KV tokens across nodes grows from `288 MB` to `1.34 GB`, making **FP8 KV-cache quantization (`164 KB/token`)** a first-order win. On moderate traffic or looser SLOs, single-node `TP8` with Sarathi-Serve **chunked prefill** can even skip PD disaggregation; at high QPS with strict TTFT+TPOT targets, disaggregating `TP4`/`TP8` prefill nodes from `TP8` decode nodes (DistServe) still yields `1.8×–5.7×` higher goodput.

### 7.2 Speculative decoding and Multi-Token Prediction (`MTP`)

If a product requires **`70–100+ tokens/s` per stream** (for example, whole-file IDE code edits) or runs at low concurrency where `b` sits well below the `296`-token FP8 ridge point, decode steps have spare compute headroom on the flat roof of the roofline.

**Speculative decoding** (Leviathan et al., ICML '23) generates $\gamma$ draft tokens cheaply and verifies all $\gamma + 1$ positions in **one parallel target decode pass**, using exact rejection sampling (`min(1, p_target(x) / p_draft(x))`) that preserves the target model's output distribution bit-for-bit. DeepSeek-V3 builds this directly into the architecture via a **Multi-Token Prediction (`MTP`)** module (`1` lightweight additional layer trained natively to predict token $t+2$ with `85%–90%` acceptance on 1–2 tokens, adding `~1.8×` per-stream speed without deploying a separate draft model).

**When to turn it off:** speculative decoding trades **extra tokens per step** for fewer steps. When our `EP144` decode unit is already at peak load (`b = 96`, `384` tokens/expert > `296` ridge point, and `22.6 ms` RDMA saturated), multiplying active tokens per step by $(\gamma + 1) = 2$ doubles expert FLOPs *and* doubles `DeepEP` RDMA traffic (`45 ms`!), hurting cluster goodput. Enable `MTP` adaptively when unit concurrency is below ~50% of the ridge point, or on a dedicated premium low-TPOT pool.

### 7.3 Asynchronous 24-hour Batch API

Drop the interactive TTFT/TPOT contract (as OpenAI's Batch API does in exchange for a **50% price discount**). Three optimizations immediately unlock:

1. **Valley-filling off-peak GPUs:** interactive traffic peaks during business hours and drops `50%–70%` overnight. DeepSeek dynamically reallocates nighttime H800 nodes from online serving to training/research; a commercial API platform drains durable Kafka/S3 `.jsonl` batch queues onto those same idle nighttime nodes at near-zero marginal hardware cost.
2. **Global prefix sorting:** before scheduling a `100,000`-request evaluation batch, sort all prompts lexicographically by token IDs so every request sharing a system prompt or few-shot template executes consecutively on the same unit — pushing prefix KV hit rates toward `90%+` with minimal DRAM footprint.
3. **Throughput-saturated batching without queueing headroom:** online units must run at `~60%–75%` load so bursts don't blow p95 TTFT; offline workers run permanently full batches (`100%` queue occupancy) with checkpointed progress per `.jsonl` shard.

### 7.4 Multi-LoRA serving (thousands of tenant fine-tunes)

When thousands of tenants fine-tune rank-$r$ (`r = 16–64`) Low-Rank Adaptation (`LoRA`) adapters on a shared dense base (`8B–70B`), materialized checkpoints would consume terabytes of HBM. **S-LoRA** keeps a single frozen base weight $W$ in HBM and splits $Y = X W + s \cdot X A_i B_i$:

- All requests in the continuous batch share one dense `X W` GEMM at full Tensor Core efficiency.
- Adapter matrices $(A_i, B_i)$ are sliced into fixed-size pages stored in the **exact same unified paged HBM allocator as KV cache blocks**, fetched on demand from host DRAM, and applied via custom heterogeneous gather-GEMM kernels — serving **thousands of concurrent adapters** on one GPU pool with single-digit millisecond adapter swap overhead.

### 7.5 Reasoning models (`R1`-class) and ultra-long context (`128K–1M`)

- **Long-horizon reasoning (`DeepSeek-R1`):** prompts stay modest (`500–2,000` tokens) while completion chains stretch to `8,000–32,000` tokens (`1:10` input-to-output ratio instead of `4:1`). Decode units grow to **80%–90%** of the total GPU fleet, average KV residency lasts minutes per request (making Section 6.1's live rank migration and host-DRAM swap mandatory), and decode checkpointing to host DRAM every `2,048` tokens becomes worthwhile so a node fault on a 10-minute `32K`-token reasoning trace resumes from token `30,720` via prefix prefill rather than losing 10 minutes of work.
- **Ultra-long context (`128K–1M` tokens):** causal attention scales as $O(L^2)$ while linear projections scale as $O(L)$. At `L = 128K`, prefill attention reaches **`~328 GFLOP/token`** (`4.5×` the `73 GFLOP` linear work!), and at `L = 1M` a single sequence's MLA KV cache is **`70.3 GB`** (`> 45.7 GB` single-GPU KV budget). Prefill adds **Context Parallelism / Ring Attention** (sharding sequence chunks across GPUs within `EP32` with load-balanced causal zig-zag striping), and decode shards a single ultra-long request's KV cache across multiple GPUs using `FlashMLA` tree-reduced `Split-KV` attention.

## 8. The transferable pattern

Separate execution phases whose hardware bottlenecks conflict, connect them through compact virtualized state, and size every communication boundary from the roofline before choosing a topology:

1. **Phase splitting beats compromise colocations** whenever one request transitions from dense parallel work (prefill: compute-bound, wants narrow `EP32`) to sparse stateful steps (decode: HBM- and RDMA-bound, wants wide `EP144`).
2. **OS virtual memory + content-addressed page caching** (`PagedAttention` + chained `RadixAttention` hashes over HBM/DRAM/NVMe) eliminates memory fragmentation and turns idle local server SSDs into a cluster-wide computation cache.
3. **Synchronous parallel units fail at the tail, not the mean:** across `144` GPUs coupled 58 times per token, hiding average RDMA (`TBO`) and bounding maximum per-GPU skew (`EPLB` redundant experts + QoS-isolated NIC lanes) matter more than peak single-GPU kernel speed.

The same structural patterns appear in [Distributed Cache](./distributed-cache-system-design.md) (locality-aware routing, tiered DRAM/flash storage, tenant-scoped keys, and hot-key replication analogous to `EPLB`), [Distributed Job Scheduler](./distributed-job-scheduler-system-design.md) (leased capacity reservations, SLO-based admission, and valley-filling batch queues), and [Metrics Monitoring System](./metrics-monitoring-system-design.md) (tail-straggler and watermark observability).

## Review

Two questions explain the entire architecture:

- **Why not run one homogeneous pool of model replicas?** Because `8/256` MoE sparsity starves small decode batches while `18`-node `EP144` over-communicates during prefill — only asymmetric Prefill (`EP32`) + Decode (`EP144`) units keep both TTFT and TPOT inside SLO at high GPU efficiency.
- **What makes moving and caching state across thousands of GPUs affordable?** MLA (`70.3 KB/token`, `71×` smaller than MHA) shrinks a `4K` prompt transfer to `7.2 ms` over RDMA and lets existing server NVMe drives cache `58 billion` prefix tokens, cutting the prefill fleet in half.

Everything else follows from closing the tail-latency traps that `EP144` and streaming introduce: `TBO` hides `22.6 ms` of RDMA behind `26.6 ms` of HBM/compute, `EPLB` stops hot experts from idling 143 peers, pre-leased KV blocks prevent blocked-prefill OOMs, and `XGrammar` sidecars keep CPU parsing off the GPU barrier.

### Check your understanding

1. A `671B` FP8 MoE model (`~671 GB` weights) already fits across two 8×H100 nodes (`1,280 GB` HBM) or one 4-node `EP32` unit (`2,560 GB`). Why use an 18-node (`144`-GPU) unit for decode?
   <details><summary>Answer</summary>

   Because fitting weights in HBM solves **capacity**, not **bandwidth** or **arithmetic intensity**. Each token activates only `8` of `256` routed experts, while saturating H100 FP8 Tensor Cores requires `~296` tokens per expert (`591 FLOPs/byte`). On `EP32`, each GPU holds `9` routed experts (`42.3 GB` total weights, leaving `~27.7 GB` KV = `~78` seqs/GPU), giving only `~69` tokens/expert and `~32 ms` of local HBM reads *before* network. On `EP144`, each GPU holds `2` routed experts (`24.3 GB` weights, `~45.7 GB` KV), cutting weight reads nearly in half while pooling `144 × 96 = 13,824` tokens into `384` tokens per expert slot.

   </details>

2. Why does Multi-head Latent Attention (`MLA`) require **matrix absorption** during decode to actually speed up TPOT?
   <details><summary>Answer</summary>

   MLA stores a `576`-element BF16 latent (`70.3 KB/token`) in HBM instead of `128` full K/V heads (`5.0 MB/token`). If decode materialized uncompressed 128-head keys and values in HBM for all `5,000` past tokens on every step, HBM bandwidth and compute would blow back up. Folding $W^{UK}$ into $W^{UQ}$ (on the single current query token) and $W^{UV}$ after the attention sum lets all `128` query heads attend directly over the single shared `576`-element cached latent in HBM — raising arithmetic intensity ~128× while reading `71×` fewer KV bytes.

   </details>

3. What happens if prefill starts computing `32K`-token prompts whenever decode has free *request* slots rather than pre-leased *KV blocks*, and why must KV RDMA use a separate Virtual Lane from `DeepEP`?
   <details><summary>Answer</summary>

   A `32K` prompt generates `2.30 GB` of KV cache (`6.5×` a `5K` prompt). When decode HBM fills up, finished KV caches back up in prefill HBM ("blocked prefill") and crash prefill with `CUDA OOM`. Meanwhile, multi-gigabyte KV RDMA bursts sharing the same NIC queue/traffic class as `EP144`'s layer-by-layer MoE `dispatch`/`combine` delay even one GPU's collective by milliseconds, stalling all `144` decode GPUs across `58` barriers and spiking TPOT past `100 ms`. Pre-execution decode KV block leases and InfiniBand Virtual Lane / DSCP isolation prevent both failures.

   </details>

4. Why must prefix-cache `block_hash`es both chain `block_hash[i-1]` and include a `tenant_id` HMAC secret?
   <details><summary>Answer</summary>

   Chaining `block_hash[i-1]` enforces Transformer causality and RoPE positional identity: block `i` (`tokens[64i..64i+63]`) produces valid KV tensors only if every token in blocks `0..i-1` matched identically at the exact same positions. Keying the HMAC with a tenant secret prevents cross-tenant KV reuse, which would otherwise create a timing and `cached_tokens` billing side channel allowing an attacker to probe another tenant's private system prompts or documents 64 tokens at a time.

   </details>

5. Why do two identical `temperature: 0, seed: 42` requests sometimes diverge under load, and why can't a failed SSE stream at token 180 silently retry from token 0 on a healthy decode unit?
   <details><summary>Answer</summary>

   Floating-point addition is non-associative, and standard high-throughput kernels (`Split-K` GEMMs, `Split-KV` attention, chunked/cached prefill boundaries) change reduction order depending on batch size and cache state — nudging BF16/FP8 logits by $\sim 10^{-3}$ and flipping `argmax` on near-ties. Consequently, re-running from token 0 on another unit is not guaranteed to reproduce tokens `1..180`; emitting token 181 from a divergent run would corrupt the output stream. Mid-stream failures must emit an explicit SSE error event, after which the SDK can opt into re-prefilling `[prompt + already_emitted_tokens]` as a deterministic continuation of what the user already received.

   </details>

## Sources and further reading

| Source | Article | Why it matters |
|---|---|---|
| DeepSeek | [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437) | Defines the `671B`/`37B` MoE architecture, Multi-head Latent Attention (`MLA`), group-limited top-8 routing, native FP8 format, Multi-Token Prediction (`MTP`), and disaggregated deployment with IB/NVLink overlap. |
| DeepSeek | [Day 6: DeepSeek-V3/R1 Inference System Overview](https://github.com/deepseek-ai/open-infra-index/blob/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md) | Primary production blueprint: `EP32` prefill vs. `EP144` decode, 5-stage decode `TBO` overlap, 3-tier load balancing, and live 24h H800 telemetry (`608B` in / `168B` out tokens, `56.3%` KV cache hit rate, `73.7K` prefill and `14.8K` decode tok/s/node). |
| DeepSeek | [DeepEP: Efficient Expert-Parallel Communication Library](https://github.com/deepseek-ai/DeepEP) | Low-latency FP8 `dispatch` and BF16 `combine` kernels over NVLink and RDMA (`IBGDA`) with controlled `SM` footprint so communication overlaps cleanly with compute. |
| DeepSeek | [FlashMLA: Efficient MLA Decoding Kernel](https://github.com/deepseek-ai/FlashMLA) | Hopper-optimized paged `MLA` decoding kernels (`64`-token block size) reaching up to `660 TFLOP/s` on H800 SXM5 by exploiting absorbed latent KV reuse. |
| DeepSeek | [EPLB: Expert Parallelism Load Balancer](https://github.com/deepseek-ai/EPLB) | Hierarchical (group-aware for `EP32`) and global (for `EP144`) hot-expert replication and bin-packing algorithms that eliminate straggler GPUs across MoE barriers. |
| USENIX OSDI '22 | [Orca: A Distributed Serving System for Transformer-Based Generative Models](https://www.usenix.org/conference/osdi22/presentation/yu) | Introduces iteration-level scheduling (continuous batching) and selective batching, removing the early-EOS and arrival-wait bubbles of static request batching. |
| Anyscale | [How continuous batching enables 23x throughput in LLM inference while reducing p50 latency](https://www.anyscale.com/blog/continuous-batching-llm-inference) | Quantifies the `8×` continuous-batching and `23×` combined continuous-batching + paged-memory throughput gains over naive static serving. |
| vLLM / SOSP '23 | [vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention](https://vllm.ai/blog/2023-06-20-vllm) | Shows contiguous KV reservation wastes `60%–80%` of HBM and introduces OS-style fixed-block paging (`< 4%` waste) with copy-on-write sharing (`arXiv:2309.06180`). |
| LMSYS / SGLang | [Fast and Expressive LLM Inference with RadixAttention and SGLang](https://www.lmsys.org/blog/2024-01-17-sglang/) | Retains paged KV blocks in an LRU radix tree for automatic multi-turn, RAG, and few-shot prefix reuse alongside cache-aware routing. |
| USENIX OSDI '24 | [Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve](https://www.usenix.org/conference/osdi24/presentation/agrawal) | Introduces chunked prefill and stall-free scheduling, preventing giant prompts from head-of-line blocking short prompts inside prefill batches. |
| USENIX OSDI '24 | [DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving](https://www.usenix.org/conference/osdi24/presentation/zhong-yinmin) | Formalizes dual-SLO **goodput** (TTFT + TPOT) and proves why phase-specific parallelism and hardware allocation outperform colocated serving (`1.8×–7.4×` higher rate under SLO). |
| USENIX FAST '25 | [Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving](https://www.usenix.org/conference/fast25/presentation/qin) | Production Kimi architecture pooling underutilized host CPU DRAM, local SSDs, and multi-NIC RDMA for disaggregated KV caching plus TTFT-predictive early overload rejection. |
| Tri Dao et al. | [FlashAttention-3: Fast and Accurate Attention with Asynchrony and Low-precision](https://tridao.me/blog/2024/flash3/) | Explains Hopper `WGMMA`/`TMA` warp-specialized ping-pong scheduling and FP8 attention (`75%` FP16 utilization, `~1.2 PFLOP/s` FP8) used in prefill kernels. |
| NVIDIA | [NVIDIA H100 Tensor Core GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture/nvidia-h100-tensor-c) | Primary hardware specs (`80 GB` HBM3, `3.35 TB/s`, `989 TFLOP/s` dense BF16, `1,979 TFLOP/s` dense FP8, `900 GB/s` NVLink) grounding Section 2's roofline ridge points. |
| NVIDIA | [Mastering LLM Techniques: Inference Optimization](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/) | Covers TensorRT-LLM in-flight batching, Tensor vs. Pipeline Parallelism trade-offs, KV caching, quantization, and speculative inference. |
| Databricks | [LLM Inference Performance Engineering: Best Practices](https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices) | Empirical MBU/MFU measurements showing latency-vs-throughput batch curves, Tensor Parallelism scaling, and quantization trade-offs on A100 and H100 GPUs. |
| Thinking Machines Lab | [Defeating Nondeterminism in LLM Inference](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/) | Demonstrates that `temperature: 0` divergence comes from batch-size-dependent `Split-K`/`Split-KV` reductions (`80` unique outputs across `1,000` runs) and designs batch-invariant kernels. |
| MLC / XGrammar | [XGrammar: Flexible and Efficient Structured Generation Engine for Large Language Models](https://arxiv.org/abs/2411.15100) | Splits vocabulary into `>99%` precomputed context-independent bitmasks and `<1%` runtime pushdown checks so JSON Schema decoding never stalls GPU batch steps. |
| Anthropic | [Prompt Caching Documentation](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) | Production prompt-caching contract: prefix ordering rules, 5-minute refreshable vs. 1-hour extended TTLs, and write-premium vs. read-discount economics. |
| OpenAI | [Streaming API Responses](https://developers.openai.com/api/docs/guides/streaming-responses) and [Batch API](https://developers.openai.com/api/docs/guides/batch) | Production SSE delta streaming semantics and the 24-hour asynchronous Batch API contract (`50%` discount, separate token pools) used in Sections 3 and 7.3. |
| ICML '23 | [Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192) | Proves lossless target-distribution rejection sampling for parallel draft verification when decode sits in the memory-bound regime (Section 7.2). |
| S-LoRA | [S-LoRA: Serving Thousands of Concurrent LoRA Adapters](https://arxiv.org/abs/2311.03285) | Unified paging of KV cache and rank-`r` adapter weights in HBM with custom heterogeneous batching kernels (Section 7.4). |
| Meta | [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783) | Reference `70B` dense GQA-8 geometry (`80` layers, `328 KB/token` BF16 KV cache) contrasted against MoE + MLA in Section 7.1. |
