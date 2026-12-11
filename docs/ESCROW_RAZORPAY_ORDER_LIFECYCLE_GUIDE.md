# KaamPay: Escrow-Based Razorpay Payment & Order Lifecycle Guide

A complete technical walkthrough of the **Escrow Payment Integration (Razorpay)** and **Order Lifecycle State Machine** in KaamPay, covering end-to-end flow, core backend/frontend logic, database design, and high-signal interview questions.

---

## 1. Architecture & Graphify Overview

From the project's Graphify knowledge graph (`graphify-out/GRAPH_REPORT.md`), **`OrderService`** is a core hub (21 edges) bridging the checkout/payment flow, order state machine, deliverables, chat provisioning, and freelancer earnings.

### Key Files & Responsibilities

| Layer                           | File                                                                         | Responsibility                                                                                                                                  |
| :------------------------------ | :--------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Config**                      | `backend/src/config/razorpay.ts`                                             | Initializes the `Razorpay` SDK from `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET`; exposes `isRazorpayConfigured` for mock-mode fallback.           |
| **Database Schema**             | `prisma/schema.prisma`                                                       | Defines `OrderStatus`, `EscrowStatus`, `Order`, `Payment`, `Deliverable`, and `ChatRoom` models.                                                |
| **Order Routes & Controller**   | `backend/src/modules/order/order.routes.ts`, `order.controller.ts`           | Exposes REST endpoints for order creation, status transitions, deliverables, disputes, cancellations, and earnings.                             |
| **Order Service**               | `backend/src/modules/order/order.service.ts`                                 | Enforces server-authoritative pricing, idempotency, `ALLOWED_ORDER_TRANSITIONS` state machine, escrow updates, and virtual wallet math.         |
| **Order Cron**                  | `backend/src/modules/order/order.cron.ts`                                    | Auto-completes `SUBMITTED` orders after 3 days of client inactivity (`AUTO_COMPLETE_INACTIVITY_DAYS = 3`), releasing escrow.                    |
| **Payment Routes & Controller** | `backend/src/modules/payment/payment.routes.ts`, `payment.controller.ts`     | Exposes `POST /api/payments/razorpay/create-order` and `POST /api/payments/razorpay/verify` (restricted to `CLIENT`).                           |
| **Payment Service**             | `backend/src/modules/payment/payment.service.ts`                             | Creates Razorpay gateway orders in paise and verifies HMAC-SHA256 payment signatures before locking funds in escrow.                            |
| **Frontend Checkout**           | `app/checkout/[gigId]/page.tsx`, `components/checkout/PaymentActionCard.tsx` | Generates client idempotency key, orchestrates `/orders` -> `/payments/razorpay/create-order` -> Razorpay modal -> `/payments/razorpay/verify`. |

---

## 2. End-to-End Escrow Payment Flow

### Escrow Payment Flow Diagram (Funds & Verification)

```mermaid
flowchart LR
    A["Client Checkout<br/>POST /api/orders<br/>(Idempotent, Paise Snapshot)"] --> B["Order Created<br/>status = PENDING"]
    B --> C["Create Razorpay Order<br/>POST /api/payments/razorpay/create-order<br/>(PENDING -> PAYMENT_PENDING)"]
    C --> D["Razorpay Checkout Modal<br/>(UPI / Cards / NetBanking)"]
    D -->|Payment Success| E["Verify Signature<br/>POST /api/payments/razorpay/verify<br/>HMAC-SHA256 Check"]
    D -->|Modal Dismissed| C
    E -->|Signature Mismatch| F["Order -> PAYMENT_FAILED<br/>(Client Can Retry)"]
    F -->|Retry| C
    E -->|Signature Valid| G["Escrow Locked<br/>Order -> PAID<br/>Payment.escrowStatus = HELD<br/>ChatRoom Provisioned"]
    G --> H{"Order Outcome"}
    H -->|"Client Approves OR<br/>3-Day Auto-Complete Cron"| I["Escrow Released<br/>Order -> COMPLETED<br/>Payment.escrowStatus = RELEASED<br/>90% Freelancer Wallet / 10% Fee"]
    H -->|"Order Cancelled /<br/>Dispute Refunded"| J["Escrow Refunded<br/>Order -> CANCELLED<br/>Payment.escrowStatus = REFUNDED"]
```

### API & Gateway Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant UI as CheckoutPage (Next.js)
    participant OrderAPI as OrderService (/api/orders)
    participant PayAPI as PaymentService (/api/payments/razorpay)
    participant RZP as Razorpay Gateway
    participant DB as PostgreSQL (Prisma)

    Client->>UI: Clicks "Confirm & Pay"
    UI->>OrderAPI: POST /api/orders { gigId, quantity, idempotencyKey }
    OrderAPI->>DB: Transaction: Check idempotencyKey & Gig, lock price in paise
    DB-->>OrderAPI: Order created (status = PENDING)
    OrderAPI-->>UI: 201 Created { order, pricing }

    UI->>PayAPI: POST /api/payments/razorpay/create-order { orderId }
    PayAPI->>OrderAPI: Transition PENDING -> PAYMENT_PENDING
    PayAPI->>RZP: razorpay.orders.create({ amount, currency: "INR", receipt: orderId })
    RZP-->>PayAPI: { id: razorpayOrderId, amount, currency }
    PayAPI-->>UI: 201 Created { razorpayOrderId, keyId, amount, customer }

    UI->>RZP: Open window.Razorpay(options) modal
    Client->>RZP: Completes UPI / Card / NetBanking payment
    RZP-->>UI: handler({ razorpay_order_id, razorpay_payment_id, razorpay_signature })

    UI->>PayAPI: POST /api/payments/razorpay/verify { orderId, razorpayOrderId, razorpayPaymentId, razorpaySignature }
    PayAPI->>PayAPI: Compute HMAC-SHA256(razorpayOrderId + "|" + razorpayPaymentId, keySecret)
    alt Signature Valid
        PayAPI->>OrderAPI: markPaid(orderId, clientId, { razorpayOrderId })
        OrderAPI->>DB: Transaction: Order -> PAID, Upsert Payment(escrowStatus = HELD), Create ChatRoom
        PayAPI-->>UI: 200 OK { order, payment: { escrowStatus: "HELD" } }
        UI->>Client: Redirect to /orders/:id
    else Signature Mismatch
        PayAPI->>OrderAPI: failPayment(orderId, clientId, "Invalid payment signature")
        OrderAPI->>DB: Order -> PAYMENT_FAILED
        PayAPI-->>UI: 400 Validation Error
    end
```

### Step-by-Step Breakdown

1. **Order Initiation (`POST /api/orders`)**
   - The client frontend generates a per-session `idempotencyKey` and sends it in both the `Idempotency-Key` header and request body.
   - `OrderService.initiateOrder` runs inside `prisma.$transaction`:
     - Checks if `idempotencyKey` already exists. If it belongs to the same client with matching `gigId` and `quantity`, returns the existing order (`200 OK`, `isExisting: true`). If it belongs to another client or has mismatched parameters, throws `409 Conflict`.
     - Verifies the gig is `ACTIVE` and `gig.freelancerId !== clientId` (prevents self-ordering).
     - Computes **server-authoritative pricing in paise**:
       - `unitPrice = Math.round(gig.price * 100)`
       - `subtotal = unitPrice * quantity`
       - `platformFee = Math.round((subtotal * 10) / 100)` (`PLATFORM_FEE_PERCENT = 10`)
       - `total = subtotal + platformFee`
     - Saves the `Order` in `PENDING` status with all pricing fields snapshotted.

2. **Razorpay Gateway Order Creation (`POST /api/payments/razorpay/create-order`)**
   - Protected by `requireAuth` and `authorize('CLIENT')`.
   - `PaymentService.createPaymentOrder` verifies `order.clientId === clientId` and checks `order.status` is `PENDING` or `PAYMENT_PENDING`.
   - If `PENDING`, it transitions the order to `PAYMENT_PENDING`.
   - Calls `razorpay.orders.create({ amount: Math.round(order.amount), currency: 'INR', receipt: order.id, notes: ... })`.
   - If Razorpay keys are missing/placeholder (`!isRazorpayConfigured`), it falls back to a mock `order_<hex>` ID and `rzp_test_mock_key` so local development works without live credentials.

3. **Client Checkout & Modal (`app/checkout/[gigId]/page.tsx`)**
   - Loads `https://checkout.razorpay.com/v1/checkout.js` dynamically.
   - Opens `window.Razorpay` with the server-returned `razorpayOrderId`, `amount`, and `keyId`.
   - If the user closes the modal (`modal.ondismiss`), `isProcessing` resets and the user can retry without creating duplicate orders.
   - If `window.Razorpay` is unavailable (e.g., adblocker) or in mock mode, it falls back to posting a mock signature to `/payments/razorpay/verify`.

4. **Cryptographic Verification & Escrow Lock (`POST /api/payments/razorpay/verify`)**
   - `PaymentService.verifyPayment` verifies ownership (`order.clientId === clientId`).
   - When configured, it computes:
     ```ts
     const generatedSignature = crypto
       .createHmac('sha256', keySecret)
       .update(`${razorpayOrderId}|${razorpayPaymentId}`)
       .digest('hex');
     ```
   - On mismatch, it transitions the order to `PAYMENT_FAILED` via `OrderService.failPayment` and throws a `400` error.
   - On match, it calls `OrderService.markPaid(order.id, clientId, { razorpayOrderId })`, which atomically:
     1. Transitions `Order.status` from `PAYMENT_PENDING` to `PAID`.
     2. Upserts the `Payment` record with `escrowStatus: 'HELD'`, `amount`, and `platformFee`.
     3. Provisions a `ChatRoom` for `orderId` if one does not already exist.

---

## 3. Order Lifecycle State Machine & Escrow Logic

All status transitions are centralized in `OrderService.transitionStatus` (`backend/src/modules/order/order.service.ts`) using an explicit transition matrix (`ALLOWED_ORDER_TRANSITIONS`) and role-based guards.

### Order Lifecycle Flow Diagram

```mermaid
flowchart TD
    Start(["Client Initiates Order"]) --> PENDING["PENDING<br/>(Price Locked in Paise)"]
    PENDING -->|"Client Launches Pay"| PAYMENT_PENDING["PAYMENT_PENDING"]
    PENDING -->|"Client Cancels"| CANCELLED["CANCELLED<br/>(Escrow: REFUNDED)"]
    PENDING -->|"Gateway Error"| PAYMENT_FAILED["PAYMENT_FAILED"]

    PAYMENT_PENDING -->|"HMAC Verified"| PAID["PAID<br/>(Escrow: HELD + ChatRoom)"]
    PAYMENT_PENDING -->|"Signature Mismatch / Fail"| PAYMENT_FAILED
    PAYMENT_PENDING -->|"Client Cancels"| CANCELLED

    PAYMENT_FAILED -->|"Client Retries"| PAYMENT_PENDING
    PAYMENT_FAILED -->|"Client Cancels"| CANCELLED

    PAID -->|"Freelancer Starts"| IN_PROGRESS["IN_PROGRESS<br/>(Escrow: HELD)"]
    PAID -->|"Client Cancels"| CANCELLED

    IN_PROGRESS -->|"Freelancer Submits"| SUBMITTED["SUBMITTED<br/>(Deliverable Saved)"]
    IN_PROGRESS -->|"Client Approves"| COMPLETED["COMPLETED<br/>(Escrow: RELEASED)"]
    IN_PROGRESS -->|"Client Cancels"| CANCELLED
    IN_PROGRESS -->|"Client or Freelancer"| DISPUTED["DISPUTED<br/>(Escrow: HELD)"]

    SUBMITTED -->|"Client Requests Changes"| REVISION["REVISION<br/>(Escrow: HELD)"]
    SUBMITTED -->|"Client Approves OR<br/>3-Day Inactivity Cron"| COMPLETED
    SUBMITTED -->|"Client or Freelancer"| DISPUTED

    REVISION -->|"Freelancer Resubmits"| SUBMITTED
    REVISION -->|"Client Approves"| COMPLETED
    REVISION -->|"Client or Freelancer"| DISPUTED

    DISPUTED -->|"Resolved for Freelancer"| COMPLETED
    DISPUTED -->|"Resolved for Client"| CANCELLED
```

### Formal State Transition Diagram (`ALLOWED_ORDER_TRANSITIONS`)

```mermaid
stateDiagram-v2
    [*] --> PENDING: Client initiates order

    PENDING --> PAYMENT_PENDING: Client launches Razorpay
    PENDING --> PAYMENT_FAILED: Payment error
    PENDING --> CANCELLED: Client cancels

    PAYMENT_PENDING --> PAID: Signature verified (Escrow = HELD)
    PAYMENT_PENDING --> PAYMENT_FAILED: Signature mismatch / failure
    PAYMENT_PENDING --> CANCELLED: Client cancels (Escrow = REFUNDED)

    PAYMENT_FAILED --> PAYMENT_PENDING: Client retries payment
    PAYMENT_FAILED --> CANCELLED: Client cancels

    PAID --> IN_PROGRESS: Freelancer starts work
    PAID --> CANCELLED: Client cancels (Escrow = REFUNDED)

    IN_PROGRESS --> SUBMITTED: Freelancer submits deliverable
    IN_PROGRESS --> COMPLETED: Client approves (Escrow = RELEASED)
    IN_PROGRESS --> CANCELLED: Client cancels (Escrow = REFUNDED)
    IN_PROGRESS --> DISPUTED: Client or Freelancer disputes

    SUBMITTED --> REVISION: Client requests changes
    SUBMITTED --> COMPLETED: Client approves OR 3-day Cron (Escrow = RELEASED)
    SUBMITTED --> DISPUTED: Client or Freelancer disputes

    REVISION --> SUBMITTED: Freelancer resubmits deliverable
    REVISION --> COMPLETED: Client approves (Escrow = RELEASED)
    REVISION --> DISPUTED: Client or Freelancer disputes

    DISPUTED --> COMPLETED: Resolved in favor of Freelancer (Escrow = RELEASED)
    DISPUTED --> CANCELLED: Resolved in favor of Client (Escrow = REFUNDED)

    COMPLETED --> [*]
    CANCELLED --> [*]
```

### Role-Based Transition Guards

| Target Status                                    | Allowed Role(s)                                      | Escrow Side Effect                                                      |
| :----------------------------------------------- | :--------------------------------------------------- | :---------------------------------------------------------------------- |
| `PAYMENT_PENDING`, `PAYMENT_FAILED`, `CANCELLED` | `CLIENT` only                                        | `CANCELLED` sets `Payment.escrowStatus = 'REFUNDED'`                    |
| `PAID`                                           | `CLIENT` (via payment verification)                  | Upserts `Payment` with `escrowStatus = 'HELD'`, creates `ChatRoom`      |
| `IN_PROGRESS`, `SUBMITTED`                       | `FREELANCER` only                                    | `SUBMITTED` creates a `Deliverable` row with `revisionCount`            |
| `REVISION`, `COMPLETED`                          | `CLIENT` only (or Cron acting with `order.clientId`) | `COMPLETED` sets `Payment.escrowStatus = 'RELEASED'`                    |
| `DISPUTED`                                       | `CLIENT` or `FREELANCER`                             | Holds funds while disputed until resolved to `COMPLETED` or `CANCELLED` |

### Auto-Completion Cron (`backend/src/modules/order/order.cron.ts`)

- **Trigger:** Runs 30 seconds after server boot, then every **6 hours** (`CHECK_INTERVAL_MS = 6 * 60 * 60 * 1000`), and can also be triggered via `POST /api/orders/auto-complete`.
- **Rule:** Finds all orders in `SUBMITTED` status whose `updatedAt <= now - 3 days` (`AUTO_COMPLETE_INACTIVITY_DAYS = 3`).
- **Action:** Calls `OrderService.completeOrder(order.id, order.clientId)` in a loop, transitioning each to `COMPLETED` and releasing escrow to the freelancer's virtual wallet.

### Revenue Split & Virtual Wallet (`OrderService.getFreelancerEarnings`)

- **Net Payout per Order:** `netPayout = order.subtotal ?? (order.amount - (order.platformFee ?? 0))`
- **Released Balance (`walletBalancePaise`):** Sum of `netPayout` for all `COMPLETED` orders.
- **In-Escrow Balance (`pendingEscrowPaise`):** Sum of `netPayout` for orders in `PAID`, `IN_PROGRESS`, `SUBMITTED`, or `REVISION`.

---

## 4. Core Engineering Logic & Patterns to Highlight

1. **Paise Integer Math:** Prices are converted from INR to paise (`Math.round(gig.price * 100)`) because Razorpay expects integer paise and integer arithmetic avoids IEEE-754 floating-point rounding bugs (e.g., `0.1 + 0.2 !== 0.3`).
2. **Locked Pricing Snapshots:** `Order` stores `unitPrice`, `quantity`, `subtotal`, `platformFee`, and `amount` at creation time. If a freelancer later edits the gig's price, existing orders remain unaffected.
3. **Dual-Layer Idempotency:**
   - **Order Creation:** Unique `idempotencyKey` column + `Prisma.PrismaClientKnownRequestError` (`P2002`) catch block handles concurrent double-clicks gracefully.
   - **State Transitions:** If `order.status === targetStatus`, `transitionStatus` returns `alreadyInState: true` instead of throwing an error, making retries safe.
4. **Atomic Side Effects:** Moving to `PAID` updates `Order`, upserts `Payment`, and creates `ChatRoom` inside a single `prisma.$transaction`, preventing partial states (e.g., paid order with no escrow record).
5. **Known Trade-offs / Production Hardening Opportunities (Great for Senior Interviews):**
   - **Webhooks vs. Client Callback:** Currently verification happens via the client's `handler` callback (`/payments/razorpay/verify`). If the user's browser crashes or closes right after UPI payment, the order stays `PAYMENT_PENDING`. Adding a **Razorpay Webhook** (`payment.captured` / `order.paid`) verified with `RAZORPAY_WEBHOOK_SECRET` makes payment capture resilient.
   - **Virtual Ledger vs. Real Payouts:** `EscrowStatus` (`HELD` / `RELEASED` / `REFUNDED`) currently tracks ledger state in Postgres (`walletBalancePaise`), rather than calling Razorpay Route / RazorpayX Payouts or Razorpay Refunds APIs directly.
   - **Transaction Nesting in `submitDeliverable`:** `submitDeliverable` wraps `this.transitionStatus(...)` inside `prisma.$transaction`, but `transitionStatus` calls `prisma.$transaction` on the global `prisma` client rather than passing `tx`. Passing `tx` down would make the status update and `Deliverable` creation truly atomic.
   - **Timing-Safe Signature Comparison:** Using `crypto.timingSafeEqual` instead of `!==` prevents timing side-channel attacks on HMAC comparison.

---

## 5. Important Interview Questions & Answers

### A. Escrow & Razorpay Security

**Q1. Why do we create a Razorpay Order on the backend first instead of just opening Razorpay Checkout from the frontend with the amount?**

> **Answer:** Never trust client-supplied prices. Creating the Razorpay order server-side lets the backend compute `amount` in paise from the database (`Gig.price * quantity + 10% platformFee`), bind it to our internal `order.id` (`receipt`), and lock the exact amount with Razorpay. A malicious user cannot tamper with the checkout amount in DevTools.

**Q2. How does payment verification work, and why can't we just trust Razorpay's frontend `handler` callback?**

> **Answer:** The frontend `handler` only receives `{ razorpay_order_id, razorpay_payment_id, razorpay_signature }` from the browser, which an attacker could spoof. The backend recomputes `HMAC-SHA256(razorpayOrderId + "|" + razorpayPaymentId, RAZORPAY_KEY_SECRET)` using the secret key that never leaves the server. Only if the signatures match do we mark the order `PAID` and set `Payment.escrowStatus = 'HELD'`.

**Q3. What happens if a user pays via UPI, but their internet drops or they close the tab before `/payments/razorpay/verify` executes?**

> **Answer:** Right now, our system relies on the client callback, so the order would remain in `PAYMENT_PENDING`. In production, we solve this by implementing a **Razorpay Webhook endpoint** listening for `payment.captured` / `order.paid` events (verified via `X-Razorpay-Signature` and `RAZORPAY_WEBHOOK_SECRET`). Because `OrderService.markPaid` is idempotent (`alreadyInState: true`), both the client callback and the webhook can safely race without double-crediting.

**Q4. Why store monetary amounts in paise instead of rupees (`Float` / `Decimal`)?**

> **Answer:** Razorpay's API requires amounts in the smallest currency subunit (paise, where ₹1 = 100 paise). Working in integer paise avoids binary floating-point precision errors during fee splits (`10%` platform fee) and comparisons.

---

### B. Concurrency, Idempotency & Database Integrity

**Q5. How do you prevent duplicate orders if a user double-clicks "Confirm & Pay" or retries on a slow network?**

> **Answer:** `Order.idempotencyKey` has a `@unique` constraint in Prisma. The frontend generates one `idempotencyKey` per checkout session and sends it on `/api/orders`. Inside `prisma.$transaction`, `OrderService.initiateOrder` checks for an existing order with that key. If two requests arrive simultaneously and both pass the initial read before either commits, PostgreSQL throws a unique constraint violation (`P2002`). We catch `P2002` on `idempotencyKey`, fetch the winning order, and return it with `200 OK` (`isExisting: true`).

**Q6. What if someone reuses an `idempotencyKey` with a different `gigId` or `quantity`, or from a different user?**

> **Answer:** `initiateOrder` validates both `existingOrder.clientId === clientId` and `existingOrder.gigId === input.gigId && existingOrder.quantity === input.quantity`. If either differs, it throws `409 Conflict` so a key cannot be hijacked or silently return the wrong order.

**Q7. Why use `prisma.$transaction` when marking an order as `PAID`?**

> **Answer:** Marking an order `PAID` requires three state changes: updating `Order.status = 'PAID'`, upserting `Payment` (`escrowStatus = 'HELD'`), and creating the `ChatRoom`. Wrapping them in `prisma.$transaction` guarantees atomicity—either all three succeed or all three roll back.

---

### C. Order Lifecycle State Machine & Authorization

**Q8. How do you prevent invalid state jumps (e.g., jumping directly from `PENDING` to `COMPLETED`, or a freelancer marking their own order `COMPLETED`)?**

> **Answer:** Two layers in `OrderService.transitionStatus`:
>
> 1. **Role-based guards:** Only `CLIENT` can trigger `CANCELLED`, `PAYMENT_PENDING`, `PAYMENT_FAILED`, `REVISION`, or `COMPLETED`; only `FREELANCER` can trigger `IN_PROGRESS` or `SUBMITTED`.
> 2. **State machine matrix (`ALLOWED_ORDER_TRANSITIONS`):** Every `OrderStatus` maps to an explicit array of valid next states. Any transition not in that array throws a `400 Validation Error`.

**Q9. How does the revision loop work?**

> **Answer:** Once `IN_PROGRESS`, the freelancer calls `POST /api/orders/:id/deliver` (`submitDeliverable`), which transitions the order to `SUBMITTED` and creates a `Deliverable` record with `fileUrls`, `textProof`, and `revisionCount`. If the client wants changes, they call `POST /api/orders/:id/revision` (`SUBMITTED -> REVISION`). The freelancer can then resubmit (`REVISION -> SUBMITTED`), incrementing the deliverable count.

**Q10. What happens if a client ghosts the freelancer after work is submitted?**

> **Answer:** `order.cron.ts` runs every 6 hours (`startOrderCronJobs`) and queries for `SUBMITTED` orders where `updatedAt` is at least `3 days` old (`AUTO_COMPLETE_INACTIVITY_DAYS = 3`). It calls `OrderService.completeOrder` for each, moving the order to `COMPLETED` and setting `escrowStatus = 'RELEASED'` so the freelancer's virtual wallet is credited.

---

### D. System Design & Scaling Follow-Ups

**Q11. What happens if you scale the backend to 3 server instances—won't `startOrderCronJobs()` run on all 3 instances simultaneously?**

> **Answer:** Yes, an in-process `setInterval` will run on every instance. While `transitionStatus` is idempotent, concurrent cron sweeps could cause redundant DB work or race conditions. To scale horizontally, we should either move the sweep to a single-leader job queue (e.g., BullMQ / Redis repeatable job) or claim orders atomically using `UPDATE ... WHERE status = 'SUBMITTED' AND updated_at <= ...` / PostgreSQL `FOR UPDATE SKIP LOCKED`.

**Q12. How would you evolve this from a virtual wallet ledger to real automated bank payouts?**

> **Answer:** Integrate **Razorpay Route** (linked accounts + transfers on `PAID` with `on_hold: true`, releasing hold on `COMPLETED`) or **RazorpayX Payouts** (triggering an IMPS/NEFT/UPI payout when the freelancer requests a withdrawal from `walletBalancePaise`), backed by an append-only ledger table (`CREDIT`, `DEBIT`, `PLATFORM_FEE`, `REFUND`) for financial auditability.
