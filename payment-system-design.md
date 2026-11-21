# Payment System Design

A payment system lets merchants create payment attempts, authorize or capture funds through external processors, record resulting money movement in an auditable ledger, settle captured funds, and notify merchants about state changes. This design covers payment intents, authorization, capture, refunds, balances, reserves, disputes, payouts, webhooks, reconciliation, and the distributed consistency problems around them. Card-network implementation, wallet UX, foreign-exchange trading, and a full ERP are outside the scope.

## 1. Clarify the product

### Functional requirements

- Create and manage payment intents.
- Support automatic and manual capture, partial capture, cancellation, refunds, and off-session retries.
- Support processor-required customer authentication such as 3-D Secure.
- Route operations through one or more external processors while exposing stable internal states.
- Maintain merchant balances, fees, reserves, refunds, disputes, and payouts in an auditable ledger.
- Deliver signed webhooks and APIs that expose current state and replay missed events.
- Ingest processor events, settlement files, and bank statements to reconcile every external money movement.

### Non-functional requirements

- **Exactly-once financial effect:** retries must not charge, refund, or pay out twice.
- **Auditability:** accepted movements have immutable, balanced history and stable references.
- **Explicit uncertainty:** a timeout is not a decline and remains `PROCESSING` or `UNKNOWN`.
- **Low-latency admission:** normal responses complete within seconds, without holding database locks over network calls.
- **Tenant and currency isolation:** merchant records, idempotency keys, payment methods, and ledger accounts are scoped correctly.
- **Recoverable delivery:** webhooks, settlement ingestion, and reconciliation may lag, but must be replayable and deduplicated.

The binding constraint is that the processor is outside our database transaction. We can commit a local payment record, but we cannot atomically commit both that record and the processor's charge.

## 2. Capacity estimation

At 100 million requests per day and a 10-times peak:

```text
100M / 86,400 ~= 1,160 requests/second
Peak traffic ~= 11,600 requests/second
```

The transactional request path must be horizontally scalable, but throughput is not the only cost. If 70% of attempts succeed and a lifecycle emits about 20 ledger postings across capture, fees, availability, refunds, disputes, settlement, and payouts, the system produces approximately `1.4B` postings per day. At 500 bytes before indexes, that is about 700 GB/day or 1.79 PB over seven years.

That volume implies append-only, time-partitioned ledger storage, tiering of old records, and asynchronous reporting copies rather than scans of the primary transaction store. If each successful payment emits two merchant events, webhooks average about 1,620 deliveries/second. A single unreachable merchant can create retry amplification, so delivery requires bounded queues, per-endpoint isolation, and backoff with jitter.

## 3. API

```http
POST /v1/payments
Idempotency-Key: payment-order-123
{
  "amount_minor": 10000,
  "currency": "USD",
  "payment_method_token": "pm_123",
  "capture": "automatic"
}

POST /v1/payments/{payment_id}/confirm
Idempotency-Key: confirm-payment-123

POST /v1/payments/{payment_id}/capture
Idempotency-Key: capture-payment-123
{
  "amount_minor": 10000
}

POST /v1/refunds
Idempotency-Key: refund-payment-123
{
  "payment_id": "pay_123",
  "amount_minor": 2500
}

GET /v1/payments/{payment_id}
GET /v1/balance_transactions?cursor=bt_123&limit=100
GET /v1/payouts/{payout_id}
POST /v1/payouts
POST /v1/webhook_endpoints
```

Important response states:

```json
{
  "id": "pay_123",
  "status": "PROCESSING"
}
```

`PROCESSING` is a valid response. It means the external processor has not yet given us a definitive answer. It is not the same as `FAILED`.

Idempotency is scoped to a merchant and endpoint:

```text
UNIQUE (merchant_id, operation, idempotency_key)
```

Store a hash of the request body with the key. If the key is reused with the same body, return the original operation or current result. If it is reused with different parameters, return a conflict.

Idempotency records need an explicit retention policy. Keep unresolved operation identities and financial references indefinitely, while response snapshots can expire after the documented window. The processor's idempotency behavior is a separate contract: when its retention window expires, query or reconcile an ambiguous operation rather than assuming a reused external key is still safe.

## 4. Data model

```text
Payment
- payment_id
- merchant_id, amount_minor, currency, status
- authorized_amount_minor, captured_amount_minor, refunded_amount_minor
- processor_name, processor_reference
- version

PaymentAttempt
- attempt_id, payment_id, merchant_id
- processor, processor_reference, processor_operation_id
- requested_amount_minor, status, authentication_state
- recovery_point, request_hash, failure_code

PaymentOperation
- operation_id
- payment_id, merchant_id
- type: AUTHORIZE | CAPTURE | REFUND | CANCEL | DISPUTE | PAYOUT
- amount_minor, idempotency_key, processor_operation_id
- status: PENDING | SUCCEEDED | FAILED | UNKNOWN
- ledger_status

IdempotencyRecord
- merchant_id, operation, idempotency_key
- request_hash, operation_id, response
- recovery_point, expires_at

LedgerEntry
- entry_id, payment_operation_id, reference

LedgerPosting
- posting_id, entry_id, account_name
- direction: DEBIT | CREDIT
- amount_minor, currency

OutboxEvent
- event_id
- aggregate_id
- event_type
- payload
- published_at

ReconciliationFile
- file_id, processor, settlement_date, sequence, checksum
- object_uri, status

ReconciliationRow
- row_id, file_id, processor_reference
- amount_minor, currency, matched_reference, match_status
```

The `Payment` table is the workflow view. Ledger entries are the accounting view:

- `Payment.status` answers: *What is happening to this checkout?*
- Ledger postings answer: *Which accounts gained or lost value?*

## 5. High-level architecture

Start with a modular monolith and one transactional database. Do not introduce a service per box unless a measured bottleneck requires it.

```mermaid
flowchart LR
    C["Merchant"] --> API["Payment API"]
    API --> PS["Payment Service"]
    PS --> DB[("Payment DB")]
    PS --> PA["Processor Adapter"]
    PA --> P["External Processor"]
    P --> WI["Webhook Ingest"]
    WI --> PS
    DB --> OB["Outbox Publisher"]
    OB --> Q["Event Queue"]
    Q --> WH["Webhook Worker"]
    WH --> C
    P --> SF["Settlement Files"]
    SF --> RC["Reconciliation Job"]
    RC --> DB
```

The database contains payments, operations, idempotency records, ledger postings, reconciliation records, and outbox events. Payment workflow and ledger writes are atomic while they share this database. At sufficient scale, workflow state and ledger state may move to separate services; that boundary is discussed later because it removes the convenience of a single local transaction.

## 6. Core flow

### Payment authorization

1. The merchant calls `POST /payments/confirm` with an idempotency key.
2. The payment service checks or inserts the idempotency record.
3. In one database transaction, it creates a `PaymentOperation` with a stable `processor_operation_id` and stores an outbox event if the payment state changes.
4. The service calls the processor with that operation ID as the processor idempotency key.
5. The processor returns a definitive result or times out.
6. The service stores `SUCCEEDED`, `FAILED`, or `UNKNOWN`.
7. A merchant-visible event is published from the outbox.

```mermaid
sequenceDiagram
    participant M as Merchant
    participant S as Payment Service
    participant DB as Payment DB
    participant P as Processor
    M->>S: Confirm payment with idempotency key
    S->>DB: Create operation and stable processor ID
    S->>P: Authorize using processor ID
    P-->>S: Result or timeout
    alt Definitive result
        S->>DB: Store result and outbox event
        S-->>M: AUTHORIZED or FAILED
    else Timeout
        S->>DB: Store PROCESSING
        S-->>M: 202 PROCESSING
        Note over S,P: Query or wait for processor webhook
    end
```

For automatic capture, authorization and capture may be exposed as one merchant API call while remaining two distinct processor operations internally. Separating them keeps retries and partial capture understandable.

### Retry after a timeout

Suppose the processor authorizes the payment, but the response is lost.

The local operation is `UNKNOWN`. A retry must:

1. Resolve to the same `PaymentOperation`.
2. Reuse the same `processor_operation_id`.
3. Query the processor or retry the original operation according to its API contract.
4. Never create a new processor operation for the same idempotency key.

This is the central payment-system invariant:

> A timeout means the result is unknown, not that the operation failed.

Processor webhooks provide a second recovery path. They are validated, deduplicated by provider event ID, and matched to the stable processor reference.

## 7. What the ledger is

The term **ledger** means a specialized, append-only accounting log that records money movement. It is not the same as the payment state table and it is not merely another balance column.

A ledger has three basic concepts:

- **Account:** a bucket whose value can increase or decrease, such as merchant balance or processor receivable.
- **Posting:** one debit or credit to one account.
- **Ledger entry:** one complete business transaction containing multiple postings.

Every ledger entry has a rule:

```text
For a given currency, total debits = total credits.
```

Amounts are stored as integer minor units, such as cents, not floating-point values.

### Example: a $100 capture with a $3 fee

When a processor confirms that it captured $100:

```text
Ledger entry: CAPTURE pay_123

Debit   ProcessorReceivable        $100
Credit  MerchantPendingBalance      $97
Credit  PlatformFeeRevenue            $3
```

This says:

- The processor owes us $100.
- $97 belongs to the merchant but is not yet available to withdraw.
- $3 is platform revenue.

The postings balance because $100 of debits equals $100 of credits.

Later, when the processor settles the captured payment:

```text
Debit   PlatformBankCash            $100
Credit  ProcessorReceivable         $100
```

When merchant funds become available:

```text
Debit   MerchantPendingBalance       $97
Credit  MerchantAvailableBalance     $97
```

For a $25 refund from available funds:

```text
Debit   MerchantAvailableBalance     $25
Credit  ProcessorReceivable          $25
```

In a complete product, fee reversal and processor refund fees may require additional postings. Those policy details are made explicit in separate ledger entry templates.

### Why the ledger is useful

A single `balance` column can answer the current value, but it cannot explain:

- How that value was formed
- Which funds are pending, available, or reserved
- Which processor receivable created it
- How a refund or adjustment changed it
- Whether two concurrent updates lost money

Ledger history is append-only. A mistake is corrected with a reversing entry, not by changing an old posting.

### Deriving balances

An account balance is the sum of its postings. Scanning all historical postings on every request is too slow, so the system maintains a balance snapshot:

```text
AccountBalance
- account_name
- balance_minor
- last_posting_id
```

Postings and the snapshot update in the same database transaction. Periodic jobs can recompute the balance from ledger history and compare it with the snapshot. If they differ, the postings are the source of truth.

### Idempotent ledger writes

Give every expected ledger entry a unique business reference, for example:

```text
capture:{payment_operation_id}
refund:{payment_operation_id}
```

If a worker retries a ledger write, that reference returns the existing entry instead of posting money twice. If the same reference is used with different postings, the request is rejected as a conflict.

## 8. State machine

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PROCESSING: confirm
    PROCESSING --> REQUIRES_ACTION: processor requires authentication
    REQUIRES_ACTION --> PROCESSING: customer completes action
    PROCESSING --> AUTHORIZED: authorization succeeds
    PROCESSING --> FAILED: definitive failure
    AUTHORIZED --> CAPTURING: capture requested
    CAPTURING --> SUCCEEDED: capture succeeds
    CAPTURING --> FAILED: definitive failure
    SUCCEEDED --> PARTIALLY_REFUNDED: partial refund
    SUCCEEDED --> REFUNDED: full refund
    PARTIALLY_REFUNDED --> REFUNDED: remaining amount refunded
```

The database enforces amount guards:

```text
captured + capture_pending <= authorized
refunded + refund_pending <= captured
```

These checks must run atomically with creation of the capture or refund operation. Ledger idempotency alone cannot stop two external refund calls from being sent.

## 9. Webhooks and asynchronous delivery

Publishing a webhook directly after a database commit is unsafe because the process can crash after the commit and before sending the request.

Instead:

1. Update payment state, ledger records, and an `OutboxEvent` in one local transaction.
2. A publisher reads unpublished outbox rows and sends them to a queue.
3. A webhook worker delivers an event to each merchant endpoint.
4. The worker retries timeouts and non-2xx responses with backoff.

Delivery is at least once, so:

- Events have stable event IDs.
- Merchants deduplicate by event ID.
- Event payloads include the aggregate version.
- Merchants can query the payment for the latest state.

Webhook requests are signed. They do not contain raw card details or reusable credentials.

## 10. Reconciliation

Processor callbacks are not final settlement evidence. The reconciliation job:

1. Stores the original file immutably.
2. Parses and deduplicates its rows.
3. Matches them to processor references, amounts, currencies, and operation IDs.
4. Posts settlement or adjustment ledger entries.
5. Creates an operations task for unmatched or mismatched rows.

Reconciliation never rewrites payment or ledger history. If the processor changes an amount or fee, it is recorded as a new adjustment entry.

## 11. Advanced topics

### 11.1 Recovery points and unknown processor outcomes

A distributed payment operation is a resumable workflow, not one function call. Before network I/O, persist the idempotency record, payment attempt, selected processor, request hash, and stable processor operation ID. Each completed local step can advance a recovery point:

```text
attempt_created
risk_checked
processor_requested
processor_authorized
processor_captured
ledger_pending
ledger_posted
completed
```

A worker resumes after the last durable recovery point. A retry after `processor_authorized` must not authorize again. A retry after `ledger_posted` must not create a second ledger entry. A recovery point only proves local progress; it cannot prove a remote result that was never recorded.

If a processor supports idempotency keys, pass the stable operation ID on every request and reject responses that do not correspond to it. If it supports lookup by operation reference, recovery queries first. If neither primitive exists, serialize attempts for the same payment method or intent, wait for webhook or settlement evidence, and require manual resolution after a threshold rather than blindly retrying.

Failover from Processor A to Processor B is safe before A receives the request, after a definitive rejection, or after the original authorization has been neutralized. It is unsafe while A's outcome is unknown because both processors could charge the customer.

### 11.2 Exactly-once effect across the payment and ledger databases

At larger scale, the ledger can become a separate service. There is then no transaction that atomically updates the payment and ledger databases:

1. Commit the processor-confirmed operation with `ledger_pending` and an outbox command.
2. A worker submits the ledger entry using the operation's immutable business reference.
3. The ledger atomically commits all postings and remembers that reference.
4. Query the ledger again if the acknowledgement is lost.
5. Record the confirmed ledger entry ID in the payment database and publish the merchant event.

The ledger request is idempotent by business reference. A retry returns the existing entry only when the payload matches; reusing a reference with different postings is a conflict. This produces exactly-once economic effect from durable intent, idempotent requests, and reconciliation, not from exactly-once messaging.

### 11.3 Atomic ledger rules

Every ledger entry must:

- Contain two or more postings.
- Balance signed amounts to zero for each currency.
- Use minor units and an explicit currency.
- Reference exactly one valid business event.
- Be immutable after commit.
- Update affected balance snapshots in the same serializable transaction.

Posting direction is interpreted by the account's normal balance type; application code should not infer balance semantics from a display label. Account models should carry the legal entity, account type, owner, currency, and any partition identifier.

Typical account types include:

```text
ProcessorReceivable
PlatformBankCash
MerchantPending
MerchantAvailable
MerchantReserve
PlatformFeeRevenue
RefundClearing
PayoutPayable
DisputeReceivable
```

Foreign exchange is not hidden in rounding. A conversion uses explicit source and destination entries, a rate captured at the effective time, and a balancing FX account so both currency groups remain auditable.

### 11.4 Balance snapshots and concurrency

Balances are derived from postings, but summing years of history on a request is too slow. Maintain a sequence-numbered balance snapshot:

```text
AccountBalance
- account_id
- posted_balance_minor
- available_balance_minor
- last_posting_sequence
```

Postings, the account sequence, and the snapshot update atomically. A balance decision is optimistic-concurrency guarded:

```sql
UPDATE account_balance
SET available_balance_minor = available_balance_minor - :amount
WHERE account_id = :account
  AND available_balance_minor >= :amount
```

The update must reserve funds before an external payout or refund. If the external operation is ambiguous, keep the reservation until the outcome is resolved. Release it only after definitive failure. Periodic jobs recompute balances from postings and compare them with snapshots; postings remain authoritative.

### 11.5 Hot accounts and throughput

Merchant accounts naturally distribute by merchant. Platform-wide accounts such as `ProcessorReceivable:USD` and `PlatformFeeRevenue:USD` receive every capture and can become hot rows.

Do not weaken serializability around one account. Instead, partition platform accounts by:

- Legal entity
- Currency
- Processor
- Merchant cohort
- Settlement date or time bucket

Every journal entry can post to a particular partition. A control account asynchronously rolls the partitions up for reporting, but no partition is updated by more than the bounded traffic it is assigned. This preserves the balancing invariant and avoids serializing every platform payment on one row.

### 11.6 Reserves, payouts, and disputes

A reserve delays or restricts merchant availability:

```text
Capture:
Debit  ProcessorReceivable                  $100
Credit MerchantPending                       $97
Credit PlatformFeeRevenue                     $3

Availability with a 10% reserve:
Debit  MerchantPending                       $97
Credit MerchantAvailable                    $87.30
Credit MerchantReserve                       $9.70
```

A payout reserves funds before the bank call:

```text
Debit  MerchantAvailable
Credit PayoutPayable
```

The external payout has its own operation and processor/bank reference. When bank evidence confirms the transfer:

```text
Debit  PayoutPayable
Credit PlatformBankCash
```

A timeout keeps the payout `PROCESSING` and the payable reservation intact. A later refund or dispute cannot spend the same available funds.

For a dispute, preserve the original capture and create a new dispute operation. A processor chargeback can move value from merchant available balance or reserve into a dispute receivable or clearing account. Winning the dispute creates a reversal entry; it does not edit the original postings. If no policy-reserved funds remain, a negative balance and recovery process is explicit rather than silently hidden.

### 11.7 Payment methods with delayed finality

Card authorization is often fast, while bank debits and buy-now-pay-later rails may settle or return days later. The common pattern remains unchanged:

- Authorize or accept the operation.
- Record a pending receivable and any reserve.
- Expose a rail-specific pending state.
- Delay merchant availability according to a return window.
- Reconcile later settlement or return files.
- Post adjustment entries for definitive changes.

Do not mark a delayed rail as succeeded merely because the initial request was accepted. Finality rules are an explicit property of the processor and payment method.

### 11.8 Reconciliation controls

Balanced postings can still be wrong if an expected producer never submitted them or submitted them late. Reconciliation therefore checks more than double-entry arithmetic:

- **Completeness:** every expected operation has the required ledger references.
- **Timeliness:** no expected transition remains unposted beyond its SLA.
- **Clearing:** processor receivable and payout payable accounts clear within expected windows.
- **External matching:** processor or bank rows match by reference, amount, currency, and date.
- **Fee validation:** callback fees equal final settlement fees or have adjustment entries.
- **Sequence continuity:** processor files are not missing a sequence or checksum.

Unmatched rows become owned discrepancy work items with age and severity. Automatic retries are separated from manual operations actions, and nothing changes an immutable source file or historical entry.

### 11.9 Webhook delivery at scale

Webhook delivery is endpoint-partitioned so one unavailable merchant cannot fill a global retry queue. Use a two-stage model:

1. Publish the committed domain event.
2. Materialize one delivery task per subscribed endpoint.

Each task records the endpoint ID, attempt count, next attempt time, last status, and terminal state. Sign the exact serialized body and include event ID, creation time, aggregate version, and a compact snapshot. Retryable failures use capped exponential backoff with jitter. A merchant can inspect failed deliveries, rotate secrets with an overlap window, and request replay by time range or event IDs.

Out-of-order delivery is allowed. Consumers deduplicate by event ID and fetch the current payment state; global delivery ordering would unnecessarily couple independent endpoints.

### 11.10 Multi-region deployment

The safe default is home-region ownership for a merchant or payment:

- Stateless API replicas can run globally.
- The routing layer sends all writes for one payment to its home region.
- Idempotency and amount guards are serializable inside that home region.
- Another region can serve read replicas.

True active-active writes for the same payment make capture limits, idempotency, and ledger ordering much harder. They require a distributed consensus boundary or a global serializable transaction database. Regional failover must prove that the old region has stopped accepting writes for the payment before the new region becomes its owner.

For regulatory separation, use independent legal-entity and regional ledgers. Cross-region movements become explicit intercompany transfers and reconciliation entries rather than a single globally contended balance.

### 11.11 Security and isolation

- Keep raw card data with a PCI-scoped tokenization provider; the payment workflow stores only tokens.
- Encrypt secrets and token metadata, rotate keys, and restrict access by merchant and internal role.
- Sign, timestamp, and deduplicate processor webhooks; guard against replay attacks.
- Redact payment method details from logs, traces, and merchant webhooks.
- Scope idempotency records, processor references, and ledger accounts by merchant and legal entity.
- Separate duties for refunds, ledger adjustments, reconciliation resolution, and payout approvals.
- Emit security and audit events to an append-only control log.

### 11.12 Observability and operations

Core signals include:

- `PROCESSING` operation age and count
- Processor timeout, decline, and webhook-ingest rates
- Retry count per idempotency key
- Duplicate key conflicts and mismatched bodies
- Outbox lag and oldest unpublished event
- Webhook delivery success, retry, and terminal-failure rates
- Ledger write latency and rejected imbalanced entries
- Balance snapshot drift
- Settlement unmatched and mismatched row age
- Payout and receivable clearing age
- Reconciliation completeness by processor and settlement date

Dashboards and alerts should distinguish external uncertainty from internal failure. A processor timeout storm is not solved by aggressively increasing worker concurrency because that can amplify duplicate-risk and overload the provider.

## 12. Scaling

At larger scale, preserve the same components and add only the partitions that the measured bottleneck requires:

- **API:** run multiple stateless instances behind a load balancer.
- **Database:** shard by `merchant_id`; keep each merchant's payments, operations, and idempotency records together.
- **Workers:** partition processor and webhook traffic so one slow dependency does not block unrelated payments.
- **History:** archive old postings while serving current balances from snapshots.
- **Hot accounts:** split a global account by processor, currency, or legal entity if it becomes a bottleneck.
- **Reporting:** consume committed outbox events into a separate analytical store instead of scanning payment primaries.

Only split the ledger into a separate service when volume or ownership requires it. Cross-service retries must still use the same unique business reference.

At 10 times the initial traffic, or roughly 1 billion attempts/day, the peak reaches about 115,700 requests/second. Payment admission, idempotency, outbox streams, webhook queues, and reconciliation workers then need explicit partitioning. Synchronous authorization capacity must be isolated from slower reporting, webhook backlogs, and settlement-file processing with bounded queues.

## 13. Design review

The central invariant is that a timeout is unknown, not failed. Durable idempotency records, stable external operation IDs, recovery points, and guarded state transitions prevent duplicate financial effects. The payment workflow describes the merchant-visible lifecycle; the ledger records immutable economic effects using balanced postings and derived account snapshots. Transactional outbox delivery makes notifications recoverable, while settlement and bank-statement reconciliation independently verify external clearing, fees, and cash movement.

At higher scale, the same model remains valid. Workflow and ledger storage can be split, but then their retry boundary must be made explicit. Hot accounts, global traffic, delayed payment finality, reserves, disputes, and payouts are handled with additional account partitions and operation types rather than weakening the core accounting invariants.

## Sources

| Source | Why it matters |
|---|---|
| [Stripe: Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency) | Ambiguous network failures and replaying idempotent requests |
| [Airbnb: Avoiding double payments in a distributed payments system](https://medium.com/airbnb-engineering/avoiding-double-payments-in-a-distributed-payments-system-2981f6b070bb) | Durable operation identity and retry-safe payment workflows |
| [Stripe: Ledger](https://stripe.com/blog/ledger-stripe-system-for-tracking-and-validating-money-movement) | Modeling and validating money movement |
| [Square: Books, an immutable double-entry accounting database service](https://developer.squareup.com/blog/books-an-immutable-double-entry-accounting-database-service/) | Append-only accounting records and auditability |
| [Modern Treasury: How We Built Ledgers for High Throughput](https://www.moderntreasury.com/journal/behind-the-scenes-how-we-built-ledgers-for-high-throughput) | Hot-account partitioning and balance performance |
| [Uber: Building High Throughput Payment Account Processing](https://www.uber.com/us/en/blog/high-throughput-processing/) | Strict consistency and burst handling for financial accounts |
| [Stripe: Idempotent requests](https://docs.stripe.com/api/idempotent_requests) | Parameter matching and idempotency retention |
