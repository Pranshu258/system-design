# Distributed Key-Value Store System Design

A distributed key-value (KV) store saves a value under a key and returns it later, spreading the data across many machines because one machine cannot hold it or serve it. Keys and values are byte strings; the store does not interpret values.

There are two broad families of KV store, and the first requirement you state decides which one you are building:

- **Strongly consistent, range-partitioned:** each key has one authoritative owner at a time, writes are ordered by consensus, and conditional updates are safe. Production examples: Meta's ZippyDB, TiKV, and the KV layer underneath CockroachDB.
- **Highly available, leaderless:** any replica accepts writes, and conflicts are reconciled later. Production examples: Amazon's original Dynamo and Apache Cassandra.

This walkthrough builds the first kind and treats the second as a variant (Section 7.1). Every number below is either derived from earlier numbers, an assumption that is labeled as one, or cited to a production system or primary source. Where an assumption matters, the text shows what would change if it were wrong.

## 1. Requirements

### 1.1 Functional requirements

The core API is deliberately small. Each operation is included because a common use case breaks without it.

- **Get, put, and delete a key** within a named table.
- **Conditional writes:** put or delete only if the key is still at the version the caller read, or create only if the key is absent. Without this, two clients doing read-modify-write on a counter or an inventory record silently lose one update. ZippyDB exposes the same capability as test-and-set and conditional writes.
- **Ordered range scans** over a key interval or prefix, paginated. This serves "all items for user 42" as one request when keys are laid out as `user42#...`. ZippyDB supports prefix iteration for the same reason.
- **Atomic batch write** of several keys, limited to keys that live together (Section 3.2 explains the limit).
- **Per-key expiration (TTL).** Common for sessions and caches of derived data, and cheap to support in the storage engine chosen in Section 6.3.

Deliberately **out of the core**, because each needs cross-partition coordination that the core does not otherwise pay for: consistent table-wide snapshots, backup and restore, change streams, multi-key transactions across arbitrary keys, secondary indexes, and accepting writes in several regions. Section 6.4 shows what snapshots, backups, and change streams add; Section 7 covers the rest.

### 1.2 Non-functional requirements

The targets below are chosen for this exercise. They are listed with the mechanism each one forces, so that changing a target visibly changes the design.

| Requirement | Target | What it forces |
|---|---|---|
| Consistency | Single-key operations are **linearizable** by default: every read and write appears to take effect at one instant between its request and its response, and that order respects real time across all clients. Callers may opt into bounded-staleness reads. | One ordering authority per key at any moment; consensus-based replication (Section 5). |
| Durability | An acknowledged write survives the permanent loss of any one availability zone (AZ). | Replicas in three AZs; a write is acknowledged only after a majority stores it. |
| Availability | Survive one AZ loss with every key still readable and writable. If a range's leader fails, that range resumes within **10 s**. A network-partitioned minority rejects writes rather than accepting conflicting ones. | Leader leases sized against the 10 s budget (Section 6.2). |
| Latency | p99 point read ≤ **10 ms**, p99 write ≤ **25 ms**, measured at the gateway inside one region. | Reads served locally by a leaseholder; no per-write clock wait (Section 6.4). |
| Scale | **1 PB** of logical data; peaks of **5M reads/s** and **1M writes/s**. These are interviewer-style inputs, not measurements. | Node count and range size (Section 2). |
| Recovery | Re-replicate a failed node's data in **under 30 minutes**, so the window in which a second failure could cost quorum stays short. | Many small replication units instead of node-level mirroring (Section 2.4). |
| Tenant isolation | One tenant's hot key or large scan cannot starve other tenants. | Per-tenant and per-range admission control. |

### 1.3 The binding constraint

**Linearizable conditional updates need exactly one ordering authority per key, but 1 PB and millions of operations per second need thousands of authorities working independently.** The design therefore splits the keyspace into many small ranges, each ordered by its own consensus group.

That split has a direct consequence. Anything inside one range is cheap. Anything that spans ranges (scans, batches, snapshots, transactions) is where cost and complexity live. A second constraint emerges from the arithmetic in Section 2: this workload is **storage-bound**, so how quickly data can be moved and re-replicated matters more than raw per-node throughput.

## 2. Back-of-the-envelope estimation

### 2.1 Inputs

| Quantity | Value | Basis |
|---|---|---|
| Logical data | 1 PB | Given (Section 1.2). |
| Average item (key + value) | 1 KB | Assumption, giving `10^15 / 10^3 = 10^12` items. |
| Peak traffic | 5M reads/s, 1M writes/s | Given. |
| Replicas | 3, one per AZ | Derived: tolerating one AZ loss with a majority needs `2f + 1 = 3` replicas for `f = 1`. |
| LSM space amplification | ≈1.15 | RocksDB's tuning guide works through a leveled-compaction example with space amplification of 1.14. |
| Usable disk per node | 16 TB NVMe, filled to ≤60% → 9.6 TB | Assumption. The 40% headroom covers compaction scratch space, rebalancing, and receiving re-replicated data after a failure. |

### 2.2 Storage sets the node count

```text
On-disk bytes = 1 PB × 3 replicas × 1.15 = 3.45 PB
Nodes         = 3.45 PB / 9.6 TB ≈ 360 nodes (120 per AZ)
```

With 360 nodes, the per-node load from peak traffic is:

```text
Strong reads   (served by one leaseholder per range): 5M / 360 ≈ 14K reads/s per node
Replica writes (each write lands on 3 nodes):          3M / 360 ≈ 8.3K writes/s per node
Leader proposals:                                      1M / 360 ≈ 2.8K writes/s per node
```

If one AZ fails, its 120 nodes stop serving and their leases move to the remaining 240. Reads per node rise to `5M / 240 ≈ 21K/s`. Writes per node stay near 8.3K/s, because each write now lands on two replicas instead of three (`2M / 240`). **The benchmark target for one node is therefore about 21K point reads/s plus 8.3K replicated writes/s, sustained alongside compaction.**

Whether that is easy depends on hardware and engine tuning, and this document does not claim a per-node ceiling. The useful conclusion is a test: if a benchmarked node sustains those rates with p99 headroom, **storage, not traffic, determines the fleet size**. If it cannot, traffic determines it, and the node count becomes `max(360, peak_load / per_node_capacity)`.

### 2.3 The disks wear out before they get slow

**The short version:** the storage engine writes each byte to disk dozens of times. That is fast enough, but SSDs can only be written a limited number of times before they wear out. So the extra writing decides which drives to buy.

**Why each byte is written many times.** Each node receives about `8.3K writes/s × 1 KB ≈ 8.3 MB/s` of new data. The storage engine chosen in Section 6.3 (RocksDB-style) never edits a file in place. Instead:

1. New writes collect in memory and are saved to disk as a small sorted file.
2. In the background, the engine repeatedly merges small files into bigger ones. This keeps reads fast and throws away overwritten values.
3. The files are arranged in tiers, each about 10× larger than the one above it. Data moves down one tier at a time. Each move rewrites the data, and merging into a tier 10× larger costs roughly 10 bytes of writing per byte moved.

The ratio of bytes written to disk to bytes the application wrote is called **write amplification**. The RocksDB tuning guide works an example for a 500 GB database: about 1 (first save) + 2 (first merge) + 10 + 10 + 10 (three deeper tiers) ≈ **33**.

**Applying it here.** Each node holds about 8.3 TB, roughly 16× more than the guide's example, so its data needs one more 10× tier:

```text
Write amplification ≈ 1 + 2 + 10 × 4                    ≈ 43
Disk writes         ≈ 8.3 MB/s × (43 + 1 for the replication log)
                    ≈ 365 MB/s ≈ 31.5 TB per day
Drive wear          ≈ 31.5 TB/day ÷ 16 TB drive          ≈ 2 full drive rewrites per day
```

This is a rule-of-thumb model, not a measurement; real engines often do somewhat better.

**What it means.** 365 MB/s is easy for a modern NVMe SSD, so speed is not the problem. Wear is. SSD makers rate drives in **drive writes per day (DWPD)**: how many times you can overwrite the whole drive every day for its warranty period. Assume the cheapest drives are rated around 1 DWPD (check the actual datasheet). At about 2 rewrites per day, those drives would wear out early. The RocksDB guide gives the same warning: high write amplification "also decreases flash lifetime."

That leaves two choices:

- buy higher-endurance drives, or
- tune the engine to rewrite less, which uses more disk space (trade-offs in Section 6.3).

### 2.4 Range size sets metadata size, Raft group count, and move time

A **range** is a contiguous interval of keys that is replicated and moved as one unit. Its target size is a tunable setting, and production systems choose very different values. CockroachDB defaults to a 512 MiB maximum, TiKV's raftstore splits at 256 MiB (10 GiB in its newer raftstore v2), and ZippyDB physical shards are 50–100 GB.

The table applies those sizes to 1 PB and 360 nodes. It assumes about 200 bytes per routing entry and a 100 MB/s per-node throttle on data movement.

| Target range size | Ranges | Replicas per node | Full routing table | Avg ops/s per range | Time to move one range |
|---|---|---|---|---|---|
| 512 MiB | ~1.9M | ~15.5K | ~370 MB | ~3 | ~5 s |
| **4 GB (chosen)** | **250K** | **~2.1K** | **~50 MB** | **~24** | **~40 s** |
| 64 GB | ~15.6K | ~130 | ~3 MB | ~380 | ~11 min |

Small ranges mean more Raft groups per node, each with its own log, heartbeats, and lease to maintain. Large ranges mean slow moves: an 11-minute move cannot relieve a burst of traffic that lasts five minutes. **This design targets ~4 GB** and splits smaller when load requires it (Section 6.1). At that size, the full routing table fits in every router's memory, which keeps the request path free of metadata lookups.

The same arithmetic shows why the unit of replication should be a range, not a whole node:

```text
Node-level mirror: one peer re-copies 9.6 TB at 100 MB/s            ≈ 27 hours
Range-level:       ~2.1K ranges re-replicate onto ~119 peers in the same AZ
                   9.6 TB / 119 ≈ 81 GB each at 100 MB/s            ≈ 14 minutes
```

Only the range-level layout meets the 30-minute recovery target in Section 1.2. The replacement replicas must land in the failed node's AZ to keep one replica per AZ, which is why the fan-in is the ~119 surviving peers in that AZ.

### 2.5 Retry deduplication is cheap

Section 6.2 stores the outcome of each write for a 10-minute retry window:

```text
1M writes/s × 600 s × ~64 B per record ≈ 38 GB per copy, ≈115 GB with 3 replicas
```

The ~64 B is an assumption: a 16 B request ID, a 16 B truncated request hash, the version, the expiry, and a status. Even at 10× that size (about 1.2 TB), the conclusion holds. At 64 B, the total is about 0.003% of the 3.45 PB on disk. Exactly-once retry semantics do not need a special storage tier.

**What the numbers decide:**

- Storage sets the node count, so spend design effort on movement and recovery, not on squeezing more throughput from each node.
- Write amplification decides the SSD class and the compaction tuning.
- ~4 GB ranges keep metadata small enough to cache everywhere and moves fast enough to rebalance load.

## 3. API design

### 3.1 Operations

The API uses HTTP for illustration. A production client would use a binary RPC protocol, but the semantics would be the same.

```http
PUT /v1/tables/{table}/keys/{key}
If-Match: "<version>"            # optional: only if the current version matches
If-None-Match: *                 # optional: only if the key is absent
Idempotency-Key: <uuid>
{ "value": "<base64>", "ttlSeconds": 3600 }

GET /v1/tables/{table}/keys/{key}?consistency=strong
GET /v1/tables/{table}/keys/{key}?consistency=bounded&maxStalenessMs=5000

DELETE /v1/tables/{table}/keys/{key}
If-Match: "<version>"
Idempotency-Key: <uuid>

GET /v1/tables/{table}:scan?start=<key>&end=<key>&limit=500&pageToken=<token>

POST /v1/tables/{table}:batchWrite
Idempotency-Key: <uuid>
{ "mutations": [ { "op": "put", "key": "...", "value": "...", "ifMatch": "..." } ] }

POST /v1/tables/{table}:batchGet
{ "keys": ["..."], "consistency": "strong" }
```

Keys in URLs are base64url-encoded. Reads return the version in the `ETag` header. A failed precondition returns `412`, and throttling returns `429` with a retry hint. A range with no reachable majority returns `503 RANGE_UNAVAILABLE`. Reusing an idempotency key with different parameters returns `422`. `If-Match` and `If-None-Match: *` follow their HTTP meanings from RFC 9110.

### 3.2 Client-visible semantics

**Versions.** A version is the commit timestamp the range assigns to a write. It strictly increases per key, including across delete and re-create, so a stale `If-Match` can never match a re-created key that happens to reuse an old counter value (the ABA problem). Clients treat versions as opaque.

**Conditional writes.** Two clients read version `v7` and both send `If-Match: "v7"`. Exactly one succeeds and produces a new version; the other receives `412` and must re-read. A GET followed by an unconditional PUT gives no such protection.

**Read consistency.** `strong` is the default and is linearizable. `bounded` may return data up to `maxStalenessMs` old and can be served by any replica. It is cheaper and spreads hot reads (Section 6.1), but successive bounded reads may go backwards in time if they hit different replicas. ZippyDB uses a pattern worth copying for callers that need read-your-writes on followers: the client caches the latest version returned by its own writes and passes it with the read, and a replica serves the read only if it has applied at least that version.

**Scans.** Each page is read at a single point in time within one range, and the server ends a page at a range boundary. A page token holds the last key returned, and the next page resumes strictly after it. A multi-page scan is **not** a snapshot: later pages may reflect writes made after earlier pages were returned. A table-wide snapshot needs cross-range timestamps, which the core does not have (Section 6.4).

**Batches.** `batchWrite` is atomic only when every key is in the same range. Otherwise it returns `CROSS_RANGE_BATCH` and applies nothing. Because ranges split on their own, a table that relies on batches declares a **split prefix length**, and splits never cut inside a key prefix of that length. A batch over keys sharing that prefix then always lands in one range. The cost is that one prefix can never be split, so it can never exceed a single range's size or throughput. DynamoDB makes the same trade-off: a local secondary index prevents partition splits within an item collection. `batchGet` is not atomic; it returns per-key results, each individually linearizable.

**Retries.** A timeout does not mean the write failed. Retrying with the same `Idempotency-Key` returns the original outcome, including the original success of a conditional write whose expected version is no longer current. Keys are honored for **at least 10 minutes after the first attempt is sent** (Section 6.2 shows how the server guarantees that). DynamoDB uses a similar 10-minute window for `ClientRequestToken` on `TransactWriteItems`. After the window, the client must reconcile by reading the key, not by retrying.

**TTL.** An expired key reads as absent immediately, even though its bytes are removed later. An expired key counts as absent for `If-None-Match: *`.

### 3.3 Limits and why they exist

- **Value size** is capped, for example at 1 MB. Every write is a replicated log entry, and a large entry delays every later write in the same range. Large objects belong in a blob store, with the KV value holding a pointer.
- **Batch size and scan page size** are capped, so that one request cannot hold a range's latches or I/O for long.
- **Per-tenant and per-range rates** are enforced by admission control (Section 5, Fix 6).

The specific values are configuration choices, not results of the sizing arithmetic.

## 4. Data model

### 4.1 Logical model

```text
Table
- table_id, tenant_id
- split_prefix_len            # 0 = split anywhere
- quotas: storage_bytes, read_ops, write_ops, scan_bytes

Item
- key: bytes                  # ordered lexicographically
- value: bytes | tombstone
- version: commit timestamp   # strictly increasing per key
- expires_at: timestamp | null
- checksum
```

The core needs only the latest version of each key. **Multi-version history is not required** until a feature has to read the past: snapshots, backups, and change-stream bootstrap (Section 6.4). Bounded-staleness reads do not need it either. A follower's applied state is always a consistent prefix of its range's log, so the follower only needs proof of how far behind that prefix is.

That proof is a **closed timestamp**. The leaseholder periodically replicates a promise: "no write in this range will ever get a version at or below `T`." A follower that has applied everything up to that promise is complete as of `T`. The follower's applied index alone is not enough proof, because it cannot tell an idle range apart from being partitioned away from new writes.

Closed timestamps are therefore part of the core. Multi-version history is not.

### 4.2 Physical encoding

Each replica stores its ranges in a local LSM engine under an encoded key: `table_id | user_key`. Range-local system records sit beside user data, so that they split and move with it automatically:

- **Dedup records** (`Idempotency-Key` → outcome, version, request hash, expiry), stored under a reserved suffix of the affected user key. For a batch, the record goes under the first key.
- **Range state:** the descriptor, the last applied log index, the current lease, and the highest version issued so far.

### 4.3 Range descriptors and routing

```text
RangeDescriptor
- range_id, table_id
- start_key (inclusive), end_key (exclusive)
- replicas: [{node_id, az, role: voter | learner}]
- generation                  # bumped on every split, merge, or replica change
- leaseholder_hint
```

The authoritative descriptor for a range is stored **inside that range**, so it changes in the same replicated log as the range's data. A copy of every descriptor is also kept in a **meta range**, which is replicated like any other range. At ~250K ranges × ~200 bytes, the meta range is about 50 MB, so every gateway caches all of it.

The meta copy may briefly lag a split or a move. That is safe: a request routed with stale information fails with `RANGE_KEY_MISMATCH` or `NOT_LEASEHOLDER`, the error carries the current descriptor, and the gateway updates its cache and retries. CockroachDB uses the same scheme with a two-level meta index (`meta1` → `meta2` → data). At this scale, one meta level is enough.

## 5. High-level design

The simplest design is one primary database with two replicas for failover.

```mermaid
flowchart LR
    C["Client"] --> A["API server"]
    A --> P[("Primary")]
    P --> R1[("Replica")]
    P --> R2[("Replica")]
```

This design fails in two ways. **Capacity:** each node would have to hold a full copy, about 1.15 PB on disk, which is roughly 120× a 9.6 TB node. **Correctness:** if replication is asynchronous, promoting a replica after the primary dies loses acknowledged writes. If replication is synchronous to both replicas, any single replica failure blocks all writes.

### Fix 1: Partition the keyspace into ordered ranges

Split each table's sorted keyspace into `[start, end)` ranges of about 4 GB (Section 2.4). Ordered ranges keep `user42#...` together, so a prefix scan touches one or a few ranges. Hash partitioning would spread point traffic more evenly but would scatter every scan across all partitions.

There is a common hybrid, and a table can opt into it: hash a leading part of the key and keep the rest ordered. This is DynamoDB's partition-key-plus-sort-key model. Scans then work within one hashed prefix, and different prefixes spread out.

### Fix 2: Replicate each range with Raft across three AZs

Each range is a **Raft** group: a consensus protocol in which one leader appends commands to a log, and a command commits once a majority of replicas have stored it durably. The three replicas sit in three different AZs. Losing any one replica or AZ leaves two of three, still a majority, so the range keeps committing writes. A replica cut off on the minority side of a partition cannot assemble a majority, so it cannot commit conflicting writes.

Each range orders only its own writes. A write to `dog` in `[a, m)` and a write to `sun` in `[m, z)` proceed in parallel on different leaders.

### Fix 3: Serve strong reads from a leaseholder

Confirming leadership with a majority on every read would add a cross-AZ round trip to 5M reads/s. Instead, one replica (the leader) holds a time-bounded **lease**. While its lease is valid, no other replica can commit writes for the range, so the leaseholder can serve linearizable reads from local state. ZippyDB serves strong reads from its lease-holding primary for the same reason. Section 6.2 covers lease safety and failover.

### Fix 4: Route with cached descriptors and fence with generations

Gateways cache all descriptors (Section 4.3) and send each request straight to the leaseholder. Every request carries the descriptor generation it was routed with. A replica rejects keys outside its current bounds and requests that hit a non-leaseholder, and the error includes the newer descriptor. Correctness comes from the range's own log, not from the cache: any write after a split is evaluated against the post-split bounds.

### Fix 5: Add a placement driver

A controller service (the **placement driver**) watches range sizes, per-range load, and node utilization. It initiates splits, replica moves, and lease transfers, enforcing one replica per AZ. It runs as a small Raft-replicated service. It is not on the request path, so a slow placement driver delays rebalancing but never blocks reads or writes.

### Fix 6: Admission control

Gateways enforce per-tenant quotas. Leaseholders enforce per-range concurrency limits and give point operations priority over scans and compaction. This keeps one tenant's burst from becoming another tenant's latency (Section 6.1).

### Putting it together

```mermaid
flowchart LR
    C["Client SDK"] --> G["Gateway: auth, quotas, cached routing"]
    G --> L["Range leaseholder (AZ 1)"]
    L --> F1["Follower (AZ 2)"]
    L --> F2["Follower (AZ 3)"]
    G -.->|bounded-staleness reads| F1
    L --> E1[("LSM engine + Raft log")]
    F1 --> E2[("LSM engine + Raft log")]
    F2 --> E3[("LSM engine + Raft log")]
    PD["Placement driver"] --> L
    PD --> MR["Meta range (descriptors)"]
    G -.->|refresh on stale-route error| MR
```

**Write path** (for example, `PUT key=k If-Match: v7`):

1. The gateway authenticates the request, checks the tenant's quota, and sends it to the cached leaseholder for `k`.
2. The leaseholder checks that its lease is valid and that `k` is within the range's bounds. It takes a **latch** (an in-memory lock) on `k`, which it holds until this write is applied.
3. Under the latch, it checks the dedup record for the idempotency key, then evaluates `If-Match` against the latest applied value, treating expired values as absent. A failed condition returns `412` immediately, with no replication.
4. It assigns a version (Section 6.2) and proposes the mutation, together with its dedup record, as one Raft entry.
5. Once a majority has stored the entry durably, the entry commits. The leaseholder applies it to its engine, releases the latch, and responds.

The latch is what makes step 3 safe. Two CAS requests against `v7` cannot both evaluate before either applies, because the second waits for the first to release `k`.

**Strong read path:** the gateway sends the read to the leaseholder. The leaseholder confirms its lease is still valid, waits for any latch on the key, and reads local state.

**Latency check against the targets.** AWS describes its AZs as within 100 km of each other, with networking sufficient for synchronous replication. Light in fiber covers about 200 km per millisecond, so the round-trip floor between AZs 100 km apart is about 1 ms. A write therefore costs one round trip to the nearest follower, plus fsyncs on the leader and that follower, plus queueing. That fits within a 25 ms p99 with room to spare, provided nothing else is added to every write (Section 6.4 rules out one such addition). A strong read is local to the leaseholder.

**Why this scales:** each range has exactly one ordering authority, and ranges are independent. Adding nodes adds ranges' worth of capacity. Adding nodes does nothing for a single hot key, which Section 6.1 handles separately.

## 6. Deep dives

### 6.1 Splits, rebalancing, and hot keys

**Question.** A product launch sends 80,000 strong reads/s to one item, and 20,000 writes/s to new keys under the prefix `launch#2026-12-03#`, each key ending in a timestamp. Which of split, move, cache, coalesce, or throttle fixes which part?

<details><summary>Answer</summary>

Treat the two loads separately.

**The reads** all target one key, so splitting cannot help: the key stays whole in one child range. Coalesce identical concurrent reads at the leaseholder. If callers can accept slightly stale data, serve them with bounded-staleness reads from followers or from a cache. Make sure the leaseholder's node is not also carrying other hot ranges.

**The writes** go to ever-increasing keys, so every new write lands at the right edge of the newest range. Splitting just moves that edge into a new child range. Spread the writes by changing the key design: prefix each key with a small hash bucket. If the writes are still above what one range can absorb, throttle them.

</details>

#### Load-based splitting and its limits

The placement driver splits a range when it exceeds about 4 GB, or when its load exceeds a fixed share of one node's benchmarked capacity. Keeping every range well below one node's capacity means any range can be moved to a node with headroom. DynamoDB enforces the same idea with explicit numbers: each partition is designed to deliver at most 3,000 read units/s and 1,000 write units/s, and hotter partitions are split or throttled.

For load splits, the split key comes from sampled request keys, not from the midpoint of the data, so that each child receives roughly half the traffic.

Splitting has two documented blind spots, and both appear in the launch example:

- **One hot key** cannot be divided.
- **Monotonically increasing keys** keep all new writes at the last range's edge. AWS's split-for-heat write-up describes exactly this case: an ever-increasing sort key makes splitting "not beneficial … because no matter the chosen cut point, all new writes … will be on the second partition."

The fix for the second is in the key design. AWS's write-sharding guidance prefixes keys with a random or computed suffix bucket: `bucket = hash(item_id) % 16`, then `bucket#launch#timestamp#item_id`. Writes spread over 16 key intervals that can live on different nodes. The cost is that a time-ordered scan must now read 16 intervals and merge them.

#### Splitting in place

A split does **not** copy data. All replicas of the parent already hold every key, so the split is a single command in the parent's Raft log:

1. The placement driver chooses a split key `s` and asks the leaseholder to split.
2. The leaseholder takes latches over `[s, end)` and waits for in-flight writes in that span to apply. Writes to that span pause briefly; writes to the left side continue.
3. It proposes a `Split(s)` command. When each replica applies it, that replica atomically shrinks the left descriptor to `[start, s)` and creates a right-hand range `[s, end)`. The new range is a new Raft group on the **same replicas**, inheriting the parent's leaseholder and highest issued version. Dedup records under the right-hand keys move with their keys, because they are stored under those keys (Section 4.2).
4. Both generations are bumped, and the meta range is updated afterward.

CockroachDB documents the same approach: "the node creates a new Raft group containing all of the same members as the range that was split." The new range is cheap to create. It can be moved to other nodes later, through ordinary rebalancing.

**Fencing old writers.** No write to `[s, end)` can commit in the parent after the split, because the split is ordered in the parent's log and every later command is evaluated against the shrunken bounds. A stale gateway that still routes to the parent gets `RANGE_KEY_MISMATCH` with both new descriptors. No separate fencing protocol is needed.

#### Moving a replica

To move the AZ-1 replica of a range from node A to node D (also in AZ 1):

1. Add D as a **learner**, a non-voting replica. The leaseholder streams D a snapshot of the range (throttled to the movement budget), then the log entries since that snapshot.
2. Once D has caught up, swap A for D in one **joint-consensus** configuration change. The Raft paper's joint consensus requires a majority of both the old voter set `{A, B, C}` and the new set `{D, B, C}` during the transition.

The tempting alternative, adding D as a voter and then removing A, passes through a four-voter configuration `{A, B, C, D}` with two voters in AZ 1. Four voters need three for a majority, so losing AZ 1 during that window would leave only B and C, and the range would stop. Under joint consensus, losing AZ 1 still leaves B and C, which is a majority of both the old set and the new set.

#### Merging

Merging two cold adjacent ranges reduces the Raft group count. It requires first moving their replicas onto the same nodes, then committing a merge in both logs. DynamoDB states that its partitions are "only split, never merged," which shows merging is optional. Here it is worth automating only if the ~2.1K replicas per node (Section 2.4) grows enough to strain heartbeats or memory.

#### Hot-key reads

80K reads/s on one key is about four times the 21K reads/s per node that the AZ-failure case already requires (Section 2.2). Whether that overloads the leaseholder depends on the node's benchmarked ceiling. The mitigations, cheapest first:

1. **Coalesce at the leaseholder.** Concurrent strong reads of the same key that are all waiting can share one read. The read executes at an instant after every waiting request arrived and before any of them is answered, so each request's [arrival, response] interval contains that instant, and the result is linearizable for all of them. A request that arrives after the read executes must wait for the next one. Discord's data services coalesce requests for the same data in production to protect hot partitions.
2. **Bounded-staleness reads from followers** spread one key's reads across all three replicas. That is at most 3× headroom.
3. **A cache tier** for callers that can accept staleness; see [Distributed Cache](./distributed-cache-system-design.md).
4. **Isolate the range:** move other ranges' leases off the hot range's node.
5. **Throttle,** per tenant first.

#### Hot-key writes and CAS contention

Two ceilings apply to writes on a single key:

- **Plain writes.** The per-key latch (Section 5) is held until each write applies, so writes to one key run one at a time. That caps them at about `1 / commit latency`. At 1–2 ms per commit (one cross-AZ round trip plus fsyncs), that is roughly 500–1,000 writes/s, far below what the range as a whole can absorb across many keys.
- **Conditional writes** go lower. Each client's update loop is: read, compute, send a CAS. If `k` clients contend for one key, roughly one CAS per loop succeeds, and the rest get `412` and retry. Successful updates per second are therefore bounded by about `1 / loop latency`, **regardless of how many clients try**. With a 5 ms loop, that is about 200 updates/s.

To go beyond these, change the operation, not the infrastructure:

- **Shard** the logical value across N keys and sum them on read (write sharding). This multiplies the ceiling by N.
- **Add a server-side increment**, so clients make no read round trip. On its own, it still runs into the latch ceiling. To exceed it, the leaseholder must combine many pending increments into one Raft entry.

Signals worth watching: per-range ops/s and bytes, top-k keys per range, split and move queue depth, stale-route error rate, and per-tenant throttling.

> **Strong-answer criteria.** Separate too-big from too-hot. Explain why splitting helps a hot prefix but not a hot key or a monotonically increasing key. Show that splits are in-place log commands, which removes the need for a copy-and-freeze protocol. Justify joint consensus by naming the AZ-failure window it closes. Derive the CAS contention ceiling.

| Level | Approach | Why |
|---|---|---|
| Bad | "Use consistent hashing; it balances load." | Breaks scans, and still leaves a hot key on one node. |
| Good | Size- and load-based splits; learner-then-swap moves. | Handles growth and hot prefixes without downtime. |
| Great | In-place splits fenced by the range log, joint-consensus swaps, key-design fixes for monotonic keys, coalescing, and the CAS ceiling. | Each mitigation matches a distinct failure, with known limits. |

### 6.2 Replication, leases, failover, and retries

**Question.** The leaseholder for a range loses power mid-write. The client times out. What does the client see over the next few seconds, and is it safe for it to retry?

<details><summary>Answer</summary>

**During the outage.** The range cannot serve strong reads or writes until the old lease expires and a new leader acquires a lease. With the numbers below, that takes about 6.5 s, inside the 10 s target. Requests in the meantime fail with retryable errors.

**Whether the write happened.** Either outcome is possible. If the entry reached a majority before the crash, the new leader has it and it will commit. If it reached only a minority, it may still commit: a follower that holds it can win the election and commit it in the new term. It may also be discarded. The client cannot tell which, which is why retries must be idempotent.

**Retrying.** It is safe with the same idempotency key. The dedup record was replicated in the same log entry as the mutation, so the new leaseholder returns the original outcome if the write committed, or executes the write once if it did not.

</details>

#### Leases and their clock assumption

A lease is a time interval during which only one replica of a range may serve reads and evaluate writes. Lease grants and transfers are themselves Raft log entries, so they are ordered relative to writes.

The safety rule is that a new lease may not start until the previous lease has expired **plus the maximum clock offset between nodes**. The Raft paper flags this: lease-based reads "rely on timing for safety (it assumes bounded clock skew)." A node whose measured clock offset from its peers exceeds the configured bound must stop serving its leases. Continuing would risk two leaseholders at once.

The fallback is Raft's **read-index** protocol. The leader confirms with a majority that it is still leader, then serves the read at the current commit index. It is safe with any clock, but costs a cross-AZ round trip per batch of reads. ZippyDB combines the two: normally it serves strong reads under the lease, and "in certain outlier cases, where the primary hasn't heard about the lease renewal, strong reads on primary turn into a quorum check and read."

**Renewal cost.** A node holds about 2.1K ranges, roughly a third of them as leaseholder. Renewing each lease separately every few seconds would add hundreds of Raft writes per second per node, against only about 2.8K user proposals. Instead, tie range leases to one **node-liveness** record that each node heartbeats. A single heartbeat then keeps all of a node's leases alive.

The liveness records live in a dedicated system range. To take over a dead node's leases, another node must first mark that node's liveness record expired, which is a write to the liveness range. That creates a hidden dependency: if the liveness range's own leaseholder was on the dead node, the liveness range must fail over first.

To keep the two failovers overlapping instead of happening one after the other, give the liveness range its own expiration-based lease that is **shorter** than the 6 s liveness expiry, for example 3 s. It then recovers in about `3 s + offset + election ≈ 3.5 s`, before the dead node's liveness record expires at 6 s.

#### Failover timeline

When a leaseholder dies, its ranges are unavailable for roughly:

```text
liveness expiry + max clock offset + Raft election + first commit + lease acquisition
```

The Raft paper's example election timeout is 150–300 ms. With a 6 s liveness expiry and a 250 ms offset bound (the CockroachDB clock write-up puts NTP-synchronized offset at 100–250 ms), worst-case unavailability is about 6.5 s, which meets the 10 s target.

Shortening the lease shortens failover. The costs are more liveness traffic, and spurious failovers when a healthy node pauses for a few seconds, for example during a garbage-collection pause or a brief network blip.

A newly elected leader must commit an entry in its own term before serving reads. The Raft paper does this with a no-op entry, because until then the new leader does not know which earlier entries are committed.

#### Assigning versions

Versions must strictly increase per key, even across lease changes. The leaseholder assigns:

```text
version = max(local hybrid clock now, highest version issued in this range + 1)
```

It persists the highest issued version as part of range state. A new leaseholder therefore continues above the old one even if its clock is behind. These versions are comparable across ranges only within the clock-offset bound, which matters in Section 6.4.

#### Retries and deduplication

The Raft paper's prescription for exactly-once commands is: "clients assign unique serial numbers to every command," and "the state machine tracks the latest serial number processed for each client, along with the associated response."

This design uses the same idea with idempotency keys. The dedup record is written in the same log entry as the mutation, so the two can never disagree. A retry is matched against that record **before** its condition is evaluated. Otherwise a retry of a CAS that succeeded would re-check `If-Match: v7`, now find `v8`, and falsely report `412`.

Each dedup record expires at `version + 10 minutes + margin`. Expiry is judged by the replicated version timestamp, so every replica expires the same records.

On the client side, the SDK stops retrying 10 minutes after it **sent** the first attempt, measured on its own monotonic clock. Because that window is a duration, no wall clock on the client is ever compared with one on the server.

The server's side of the guarantee comes from the margin. The version is assigned after the first attempt is sent, so it can be earlier than that send time only through the leaseholder's clock error. Setting the margin to at least the maximum clock offset (250 ms) therefore keeps every record alive past the client's deadline. A 1-minute margin adds negligible storage. Section 2.5 shows this costs about 115 GB cluster-wide.

#### Network partitions

During a partition that splits replicas two-to-one, only the side with two replicas can elect a leader and commit. The isolated replica rejects writes with `RANGE_UNAVAILABLE`. It serves bounded-staleness reads only while its last closed timestamp is recent enough for the caller's limit. Its own clock can be off by the maximum offset, so it must treat its data as `offset` older than it appears. In practice, `maxStalenessMs` must exceed the closed-timestamp interval plus the clock-offset bound. This is the CP choice from Section 1.2. Section 7.1 explains what giving it up would cost.

#### Testing

Consensus code fails on schedules of events, not on individual operations. FoundationDB's technical overview describes running the real database code under deterministic simulation, injecting faults such as crashes and network partitions. Apply the same approach here: simulate leaseholder crashes between commit and response, splits racing with writes, lease transfers during clock-offset spikes, and AZ loss during a joint-consensus change. Check the recorded operation histories for linearizability.

Signals worth watching: lease transfers and expirations, failover duration, clock-offset alarms, read-index fallback rate, follower apply lag, and requests rejected for lack of a majority.

> **Strong-answer criteria.** State the lease safety rule, including the clock-offset term, and compute the failover time from it. Explain why the dedup lookup must precede the condition check. Explain why the retry window can be a duration and avoid any comparison of clocks across machines.

| Level | Approach | Why |
|---|---|---|
| Bad | Async primary-replica; read from any replica. | Stale reads, and failover loses acknowledged writes. |
| Good | Raft per range; read-index on every read. | Correct, but every read pays a cross-AZ round trip. |
| Great | Leader leases with a clock-offset bound and self-fencing, node-level liveness, read-index fallback, dedup in the same log entry, and simulation testing. | Local reads, a computed failover time, and exactly-once retries. |

### 6.3 Storage engine: LSM, write amplification, deletes, and TTL

**Question.** A key holds `v1` with no TTL. It is overwritten by `v2` with a 1-hour TTL. Two hours later, compaction finds `v2` expired and drops it. What does the next read return?

<details><summary>Answer</summary>

It may return `v1`, a value that was overwritten two hours ago. If `v1` still sits in an older file that this compaction did not touch, nothing hides it any more.

The expiration filter must therefore **turn an expired value into a tombstone** (a deletion marker), unless the compaction is writing the bottommost level, where no older version can exist below it.

</details>

#### Why an LSM

A **log-structured merge tree (LSM)** buffers writes in memory, flushes them as immutable sorted files, and merges those files in the background (**compaction**). The choice here follows from Section 2: this workload is storage-bound, so **space efficiency is node count**. Meta reports that moving a database tier from compressed InnoDB (a B-tree engine) to MyRocks (RocksDB-based) used "50 percent less storage for the same amount of data … half as many … servers."

The choice also has production precedent: ZippyDB and TiKV run on RocksDB, and CockroachDB on Pebble, a RocksDB-inspired LSM. A B-tree remains reasonable for small, read-dominated datasets. At 3.45 PB, storage efficiency dominates the decision.

#### What the LSM costs

- **Read amplification.** A point lookup may have to check several files. Per-file Bloom filters let it skip files that definitely do not contain the key, so most lookups touch at most about one data block per level.
- **Write amplification.** About 365 MB/s per node, or ~2 drive writes per day by the tuning guide's model (Section 2.3). The levers, each with its cost:
  - **Universal compaction:** lower write amplification. RocksDB warns it "may temporarily increase size amplification by a factor of two," which collides with the 60% disk-fill target.
  - **Larger memtables and fewer levels:** less rewriting, at the cost of more memory and longer recovery.
  - **Key-value separation** (RocksDB's integrated BlobDB): stores large values outside the LSM so compaction moves only keys and pointers. This pays off for values much larger than 1 KB.
  - **Higher-endurance drives:** pay for endurance instead of tuning around it.
  - Whichever lever you pull, measure: RocksDB reports actual write amplification in its statistics.
- **One durable log, not two.** Raft already persists every command before it commits, so writing the engine's own write-ahead log as well doubles log writes. Instead, record the applied Raft index inside the engine's flushed state, and after a crash replay the Raft log from that index.

#### Deletes

A delete writes a tombstone. Compaction may drop the tombstone only when it reaches the bottommost level, because only then is it certain that no older version of the key remains below it.

Raft simplifies this compared with Cassandra. Cassandra replicas exchange data during repair, so a replica that missed a delete can bring the deleted value back unless tombstones are kept for a grace period. A Raft follower never merges data from its peers. It catches up only from the leader's log or from a fresh snapshot, so tombstone retention is a purely local LSM concern.

Dropping a whole table uses a range-delete tombstone rather than one tombstone per key.

#### TTL

- **Logical expiry.** Every read path treats a value with `expires_at ≤ now` as absent. Strong reads use the leaseholder's clock, so expiry can be off by at most the clock-offset bound. Bounded-staleness reads evaluate expiry at the time their data is current as of.
- **Physical removal.** A compaction filter removes expired values without any replicated delete. Replicas may hold different physical bytes for a while, but every read sees the same logical state, so they never disagree on an answer. The filter must follow the tombstone rule from the question above.
- **Why not delete through Raft?** Issuing a replicated delete for every expired key would add write traffic proportional to the expiration rate. With 10^12 keys, that can rival user writes.

#### Isolating background work

Rate-limit compaction I/O, and give foreground reads and writes priority. Cap per-tenant scan bytes. Watch the count of unflushed level-0 files: when compaction falls behind, the engine slows writes to let it catch up, and that shows up directly as write latency.

Signals worth watching: measured write and space amplification, pending compaction bytes, level-0 file count and write stalls, Bloom filter false-positive rate, tombstone ratio per range, and disk wear (bytes written vs. drive rating).

> **Strong-answer criteria.** Justify the LSM by space efficiency at storage-bound scale, citing evidence. Turn write amplification into an endurance figure. Explain the tombstone rule and how a TTL filter can resurrect an old value. Explain why Raft followers, unlike Cassandra replicas, cannot resurrect deletes.

| Level | Approach | Why |
|---|---|---|
| Bad | "Use RocksDB," with no reason or costs. | Cannot answer what breaks at PB scale. |
| Good | LSM with Bloom filters and tombstones. | Correct basics. |
| Great | LSM chosen for space at storage-bound scale; write amplification turned into DWPD; a single durable log; TTL by compaction filter that writes tombstones above the bottom level. | Every trade-off is quantified, and the resurrection traps are closed. |

### 6.4 Beyond one range: snapshots, backups, and change streams

**Question.** The team now wants nightly consistent backups of a table, and a change feed to bootstrap a search index. What must be added to the core, and what does it cost?

<details><summary>Answer</summary>

The core already provides comparable hybrid-clock versions (Section 6.2) and per-range closed timestamps (Section 4.1). Three things must be added:

1. **Coordination across ranges:** pick one `T` and wait until every range has closed it.
2. **Retained version history** back to the oldest snapshot still in use.
3. **A per-range event stream** taken from the Raft log.

Bootstrapping the search index is then: take a snapshot at `T`, then consume events after `T`. The main costs are retained history, which is bounded by keeping retention short, and the choice of timestamp scheme, which is below.

</details>

#### Choosing a timestamp scheme

Per-range Raft indices are not comparable across ranges: entry 51 in one range has no relation to entry 51 in another. A cross-range snapshot needs comparable timestamps. There are three established ways to get them, each with a cost:

| Scheme | How it orders writes | Cost | Guarantee | Precedent |
|---|---|---|---|---|
| **Timestamp oracle (TSO)** | A central, replicated service hands out increasing timestamps in batches. | An extra round trip to the oracle on the write path, plus a central dependency that must be highly available. | Strict real-time order across all keys. | Percolator: "Our oracle serves around 2 million timestamps per second from a single machine." TiDB's placement driver plays the same role. |
| **Hybrid logical clocks (HLC)** | Each node combines its wall clock with a logical counter and carries timestamps on messages. | No extra hop and no wait. Reads that find a value inside the clock-uncertainty window may have to restart. | Serializable. Not real-time order across unrelated keys: CockroachDB names this the "causal reverse" anomaly. | CockroachDB. |
| **Bounded clocks with commit wait** | Each write waits until its timestamp is certainly in the past across all clocks. | Every write waits out the clock uncertainty. Google has cited an upper bound of 7 ms for TrueTime. | External consistency (linearizable across keys). | Spanner TrueTime. AWS ClockBound exposes an (earliest, latest) interval on EC2. |

**Recommendation for this design: HLC.** Versions in Section 6.2 are already hybrid-clock timestamps. A nightly backup or a search-index bootstrap needs a consistent cut of the table, not real-time ordering across unrelated keys.

Commit wait would add up to several milliseconds to **every** write to serve a nightly job, eating into the 25 ms write budget. Choose a TSO, or commit wait if bounded clocks are available, only if a new requirement demands real-time order across ranges. Section 7.2's transactions are such a requirement.

#### Closed timestamps and snapshots

The core's closed timestamps (Section 4.1) already let a replica that has applied everything up to `T` serve the range's current state as of `T`. Cockroach Labs' follower-reads write-up explains this mechanism and its "resolved" counterpart for change streams.

Snapshots need more than that: they must read the range as of an **older** `T`, after newer writes have been applied on top. That is what requires retained history.

A table snapshot at `T` waits until every range has closed `T`, then reads each range as of `T`. One unavailable range delays the whole snapshot.

#### The real cost: retained history

Reading as of `T` requires the old versions that existed at `T`, so the engine now keeps multiple versions of each key (MVCC) until a garbage-collection threshold. Assume, pessimistically, that every write overwrites an existing key. Then:

```text
Retention needed for a nightly backup: 24 h between backups + ~1 h for the job to run = 25 h

1 GB/s of overwrites × 25 h retention ≈ 90 TB logical ≈ 310 TB on disk (×3 replicas × 1.15)
That is ≈9% more disk, or ≈32 more nodes.

With 1 h default retention: ≈3.6 TB logical, ≈0.4% more disk.
```

So keep default retention short. Let a backup or bootstrap job register a **protected timestamp** that holds back garbage collection only for the ranges it covers, only while it runs, and with an expiry, so a crashed job cannot pin history forever.

#### Backups

Take a snapshot at `T`. Export each range's data as of `T` as immutable files to object storage, and write a manifest listing the ranges, checksums, and `T`. Mark the backup complete only after the manifest is durable. Restore into a new table and verify the checksums.

A backup at `T` restores exactly `T`. Recovering to any point after `T` additionally requires archiving every range's log, which is a separate requirement with its own storage cost.

#### Change streams

Emit events from each range's **applied Raft log**, not from compaction, because compaction discards intermediate versions.

- Each event carries `(range_id, log_index)` and the new value or tombstone.
- Delivery is at-least-once, and events for a given key arrive in order.
- Each range also publishes a **resolved timestamp**: all of its events at or below it have been emitted. A consumer can treat the stream as complete through the minimum resolved timestamp across ranges.
- On a split, the parent's stream ends with a split marker, and the child's stream starts at the split's log index.

**Bootstrap without gaps:** snapshot at `T`, then consume events with version greater than `T`. Discard any event whose version is at or below the copied value's version, so duplicates are harmless.

Signals worth watching: closed-timestamp lag per range, snapshot wait time, protected-timestamp age, retained-history bytes, change-stream lag, and backup age and restore-test results.

> **Strong-answer criteria.** Explain why log indices cannot order across ranges. Compare TSO, HLC, and commit wait by cost and guarantee, and pick one from the actual requirement. Quantify the history-retention cost. Describe a gap-free snapshot-to-stream handoff.

| Level | Approach | Why |
|---|---|---|
| Bad | Copy each range's latest state, then start a stream. | Mixes points in time, and misses writes made during the copy. |
| Good | One timestamp across ranges, with retained history. | A consistent cut, but nothing connects it to the stream. |
| Great | HLC with closed timestamps, short GC plus protected timestamps, log-derived streams with resolved timestamps, and verified restores. | Consistent and gap-free, with a bounded storage cost, and no cost on writes that do not need it. |

## 7. Variants

### 7.1 Accept writes on both sides of a partition (AP)

This variant gives up the Section 1.2 requirement that a minority rejects writes. Amazon's Dynamo paper describes the design:

- Any of `N` replicas accepts a write. The write succeeds after `W` acknowledgements, and a read consults `R` replicas.
- **Sloppy quorums** and **hinted handoff** keep writes flowing during failures, by temporarily storing a replica's writes on another node.
- **Vector clocks** detect concurrent versions, which are reconciled on read or by the application.
- **Merkle-tree anti-entropy** repairs replicas that diverge.

`R + W > N` makes read and write sets overlap for a fixed membership. With sloppy quorums, the members can change, so it does not by itself give linearizability.

What is lost is the conditional write. Cassandra illustrates the cost: its `IF NOT EXISTS` and other conditional updates run Paxos, and its documentation warns of "a non-negligible performance cost … so this should be used sparingly."

Also note that DynamoDB the service is not Dynamo the paper. DynamoDB's 2022 USENIX paper describes partitions replicated with Multi-Paxos.

### 7.2 Multi-key transactions across ranges

Remove the single-range batch limit only by adding a distributed commit protocol. The usual shape is Percolator-style two-phase commit: lock each key with a pointer to a primary lock, commit the primary, then resolve the other locks asynchronously, all ordered by oracle timestamps.

This is the requirement that justifies a TSO (or commit wait) from Section 6.4. Coordinator failure and uncertain commit outcomes now become part of correctness. DynamoDB's transactions paper describes how it added this without slowing single-item operations.

### 7.3 Multiple regions

**One home region per range** keeps the core's guarantees. Remote clients pay WAN latency on writes and cannot write while partitioned from the home region.

Placing replicas in three regions instead of three AZs survives a region loss, but turns every write's majority round trip into a cross-region one. That breaks the 25 ms write target for most region pairs. ZippyDB offers per-use-case "stickiness" constraints, which place replicas near the writers to control this cost.

**Accepting writes in several regions** during WAN partitions is the AP variant (7.1) with defined conflict resolution. Deploying the core design in several regions does not provide it.

### 7.4 10× scale (10 PB)

Repeat Section 2 with 10× the data: about 3,600 nodes. At 4 GB ranges, that is 2.5M ranges and a routing table of about 500 MB.

The 500 MB routing table is where the design changes. Gateways stop caching all descriptors, and use a two-level meta index, as CockroachDB does, caching only the ranges they actually touch. Alternatively, raise the target range size toward TiKV v2's 10 GiB or ZippyDB's 50–100 GB, accepting slower moves (Section 2.4).

The placement driver's work grows with range count, so shard it by table or key interval.

### 7.5 Read-heavy derived data

A feature store or recommendation store fed by batch jobs may need no linearizable writes at all. LinkedIn's Venice serves this kind of data: bulk-ingested and asynchronously replicated, with BatchGet-heavy reads.

Dropping consensus from the write path is legitimate there, because the requirement changed. It is not a shortcut for the core design.

## 8. The transferable pattern

Split a large keyspace into units small enough to move quickly. Give each unit exactly one ordering authority, enforced by consensus and a lease. Put every change of ownership (split, move, lease transfer) into the same ordered log as the data, so fencing falls out of log order rather than needing a separate protocol.

Then run the arithmetic before adding machinery. Here it showed a storage-bound fleet, write amplification that is really an endurance cost, and a range size chosen to meet a recovery target. It also showed that cross-range time is an add-on to buy only when a feature needs it.

The same shape appears in [Ticketmaster](./ticketmaster-system-design.md) seat inventory, where there is one authority per seat and conditional updates under contention, and in [Pub-Sub / Message Queue](./pub-sub-message-queue-system-design.md) partitions, where there is one leader per partition and ownership moves through an ordered log.

## Review

Two questions explain the architecture:

- **How do unrelated keys scale?** They live in different ranges, with different leaders, on different nodes.
- **How do updates to one key stay correct?** One leaseholder evaluates them under a latch, a majority stores them before acknowledgement, and ownership changes are ordered in the same log.

Everything else follows from the numbers. Storage sets the node count. Recovery time sets the range size. Write amplification sets the drive class. The latency budget rules out paying for cross-range time on every write.

### Check your understanding

1. Why does storage, not traffic, set the node count in this design, and what measurement would overturn that?
   <details><summary>Answer</summary>

   3.45 PB on disk at 9.6 TB per node needs about 360 nodes. At 360 nodes, peak traffic is about 14K strong reads/s and 8.3K replicated writes/s per node, rising to about 21K reads/s after an AZ loss. If a benchmarked node cannot sustain that load with p99 headroom, traffic becomes the binding constraint, and the node count is `peak_load / per_node_capacity` instead.

   </details>

2. Why are splits done in place, and what stops the parent from writing keys that now belong to the new range?
   <details><summary>Answer</summary>

   Every replica of the parent already holds all of its keys, so the new range can be created on the same replicas with no data copy. Moving it elsewhere is a separate, ordinary rebalance. The split is a command in the parent's log: every later command is evaluated against the shrunken bounds, and a stale router gets `RANGE_KEY_MISMATCH` together with the new descriptors.

   </details>

3. Why swap a replica with joint consensus instead of adding the new voter and then removing the old one?
   <details><summary>Answer</summary>

   Add-then-remove passes through four voters with two in the same AZ. A majority of four is three, so losing that AZ during the window leaves only two voters, and the range becomes unavailable. Joint consensus requires a majority of the old set and of the new set; either AZ's loss still leaves two of three in both sets.

   </details>

4. Many clients CAS the same counter. Why doesn't adding clients increase the update rate, and what does?
   <details><summary>Answer</summary>

   Each round of read-then-CAS lets roughly one client win, so successful updates per second are about `1 / loop latency` no matter how many clients compete. With a 5 ms loop, that is about 200/s. To go faster, change the operation: shard the counter across several keys and sum them on read, or add a server-side increment evaluated at the leaseholder under its latch.

   </details>

5. Why doesn't the core design need multi-version history, and what is the cost when snapshots bring it in?
   <details><summary>Answer</summary>

   Strong reads need only the latest value. Bounded-staleness reads use a follower's applied state, which is always a consistent prefix of the range's log, plus a closed timestamp that proves how current that prefix is. Snapshots, backups, and change-stream bootstrap need old versions. If every write is an overwrite, 25 hours of history costs about 310 TB more disk (about 9%), so keep default retention short and protect history only for the jobs that need it.

   </details>

## Sources and further reading

| Source | Article | Why it matters |
|---|---|---|
| Meta | [How we built a general purpose key value store for Facebook with ZippyDB](https://engineering.fb.com/2021/08/06/core-infra/zippydb/) | The closest production analogue: 50–100 GB shards, Multi-Paxos on RocksDB, lease-based strong reads with a quorum fallback, test-and-set conditional writes, read-your-writes via versions, and placement "stickiness." |
| Cockroach Labs | [Distribution Layer](https://www.cockroachlabs.com/docs/stable/architecture/distribution-layer) | Two-level meta index for routing, and in-place splits that create a new Raft group on the same members. |
| Cockroach Labs | [Configure Replication Zones](https://www.cockroachlabs.com/docs/stable/configure-replication-zones) | Default 512 MiB maximum range size, one data point for the range-size trade-off. |
| TiKV | [raftstore coprocessor config](https://github.com/tikv/tikv/blob/master/components/raftstore/src/coprocessor/config.rs) | Region split size of 256 MiB (10 GiB in raftstore v2), another data point. |
| AWS | [Best practices for designing and using partition keys effectively](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html) | Per-partition caps of 3,000 read units and 1,000 write units per second: an explicit per-unit load budget. |
| AWS | [Using write sharding to distribute workloads evenly](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-sharding.html) | Suffix-bucket key design for hot write prefixes. |
| AWS | [Scaling DynamoDB: partitions, hot keys, and split for heat](https://aws.amazon.com/blogs/database/part-3-scaling-dynamodb-how-partitions-hot-keys-and-split-for-heat-impact-performance/) | Splits never merge; LSIs block splits within an item collection; split-for-heat cannot help ever-increasing sort keys. |
| AWS | [TransactWriteItems API reference](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_TransactWriteItems.html) | A 10-minute idempotency-token window as production precedent. |
| Raft authors | [In Search of an Understandable Consensus Algorithm](https://raft.github.io/raft.pdf) | Majority commit, no-op on election, the lease clock-skew caveat, client serial numbers for exactly-once, joint consensus, and the 150–300 ms election timeout example. |
| RocksDB | [RocksDB Tuning Guide](https://github.com/facebook/rocksdb/wiki/RocksDB-Tuning-Guide) | Per-level leveled write-amplification model (500 GB example: space amplification 1.14, write amplification ≈33; scaled to ≈43 for the ~8 TB per-node database here), flash-lifetime impact, and universal compaction's 2× temporary space. |
| Meta | [MyRocks: A space- and write-optimized MySQL database](https://engineering.fb.com/2016/08/31/core-infra/myrocks-a-space-and-write-optimized-mysql-database/) | 50% less storage than compressed InnoDB; evidence that an LSM's space efficiency becomes server count. |
| Apache Cassandra | [Tombstones](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/compaction/tombstones.html) | Why repair-based replication must retain tombstones to prevent resurrection; the contrast with Raft followers. |
| Apache Cassandra | [CQL data manipulation](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/dml.html) | Conditional writes in a leaderless store run Paxos and carry a "non-negligible performance cost." |
| Google | [Large-scale Incremental Processing Using Distributed Transactions and Notifications (Percolator)](https://www.usenix.org/legacy/event/osdi10/tech/full_papers/Peng.pdf) | Timestamp oracle at ~2M timestamps/s from one machine, and the two-phase commit used in Section 7.2. |
| Cockroach Labs | [Living without atomic clocks](https://www.cockroachlabs.com/blog/living-without-atomic-clocks/) | HLC with uncertainty intervals instead of commit wait; NTP offsets of 100–250 ms; the "causal reverse" anomaly; TrueTime's cited 7 ms bound. |
| Cockroach Labs | [An epic read on follower reads](https://www.cockroachlabs.com/blog/follower-reads-stale-data/) | Closed and resolved timestamps for follower reads and change streams. |
| Google Cloud | [TrueTime and external consistency](https://cloud.google.com/spanner/docs/true-time-external-consistency) | Commit wait and the external-consistency guarantee it buys. |
| AWS | [ClockBound](https://github.com/aws/clock-bound) | Bounded-uncertainty clock intervals on EC2, making commit wait an option outside Google. |
| AWS | [Regions and Availability Zones](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/) | AZs within 100 km, with networking sufficient for synchronous replication; basis for the ~1 ms round-trip floor. |
| Discord | [How Discord Stores Trillions of Messages](https://discord.com/blog/how-discord-stores-trillions-of-messages) | Request coalescing in data services to protect hot partitions. |
| Amazon | [Dynamo: Amazon's Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) | The AP design in Section 7.1: sloppy quorums, hinted handoff, vector clocks, and Merkle-tree anti-entropy. |
| Amazon / USENIX | [Amazon DynamoDB: A Scalable, Predictably Performant, and Fully Managed NoSQL Database Service](https://www.usenix.org/conference/atc22/presentation/elhemali) | DynamoDB uses Multi-Paxos replication groups, unlike the Dynamo paper. |
| Amazon / USENIX | [Distributed Transactions at Scale in Amazon DynamoDB](https://www.usenix.org/system/files/atc23-idziorek.pdf) | Adding cross-item transactions without slowing single-item operations. |
| Apple / FoundationDB | [Technical Overview](https://apple.github.io/foundationdb/technical-overview.html) | Deterministic simulation testing with injected faults. |
| LinkedIn | [Open Sourcing Venice](https://www.linkedin.com/blog/engineering/open-source/open-sourcing-venice-linkedin-s-derived-data-platform) | Read-heavy derived-data KV store without linearizable writes (Section 7.5). |
| IETF | [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html#name-if-match) | `If-Match` and `If-None-Match` precondition semantics used by the API. |
