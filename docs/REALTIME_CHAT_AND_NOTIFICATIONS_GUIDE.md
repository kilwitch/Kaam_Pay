# KaamPay: Real-Time Chat & Notification Service Guide

A complete technical guide to KaamPay's **Real-Time Chat & Notification System**—built with **Socket.io**, **Redis Pub/Sub Adapter**, **Apache Kafka (Aiven)**, **PostgreSQL (Prisma)**, **Cloudinary**, and **Next.js**—including visual flow diagrams, core engineering logic, and the **top 20 interview questions**.

---

## 1. Architecture & Graphify Overview

In the project's Graphify knowledge graph (`graphify-out/GRAPH_REPORT.md`), **Community 79 (`chat.socket.ts`)** and **Community 70 (`notification.controller.ts`)** form the real-time communication backbone:

| Layer                             | File                                                                                  | Responsibility                                                                                                                                                                                              |
| :-------------------------------- | :------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Socket Gateway**                | `backend/src/socket/chat.socket.ts`                                                   | Initializes Socket.io, attaches Redis adapter, authenticates Better Auth cookies, manages `user_${userId}` & `order_${orderId}` rooms, presence, typing, and routes messages to Kafka (or direct fallback). |
| **Redis Config**                  | `backend/src/config/redis.ts`                                                         | Creates `pubClient` and `subClient` (`ioredis`) for `@socket.io/redis-adapter`; falls back to in-memory adapter if Redis is unreachable.                                                                    |
| **Kafka Config**                  | `backend/src/config/kafka.ts`                                                         | Configures `kafkajs` (SSL + SASL/PLAIN), auto-creates topics (`ensureKafkaTopics()`), and exposes `isKafkaAvailable()` for graceful dev fallback.                                                           |
| **Kafka Consumer**                | `backend/src/services/chat.consumer.ts`                                               | Consumes 3 Kafka topics, persists messages/notifications to PostgreSQL, broadcasts `receive_message`, and runs 3-way presence discrimination.                                                               |
| **Chat Service & Routes**         | `backend/src/modules/chat/chat.service.ts`, `chat.routes.ts`                          | Verifies order parties (`verifyOrderParty`), loads history, initializes order/inquiry chats (`initChat`), saves messages, and proxies Cloudinary downloads with SSRF checks.                                |
| **Notification Service & Routes** | `backend/src/modules/notifications/notification.service.ts`, `notification.routes.ts` | Queries/marks read notifications via REST, persists & emits `notification` events, and publishes to Kafka topics.                                                                                           |
| **Frontend Client**               | `lib/socket.ts`, `hooks/useChat.ts`, `hooks/useNotifications.ts`                      | Singleton Socket.io client (`withCredentials: true`, `autoConnect: false`), message deduplication, debounced typing, REST hydration, and toast alerts.                                                      |

---

## 2. System Flow Diagrams

### A. Real-Time Chat & Notification Architecture Flow

```mermaid
flowchart LR
    Client["Next.js Client<br/>(lib/socket.ts Singleton)"] <-->|"WebSocket / Polling<br/>(Better Auth Cookies)"| IO["Socket.io Gateway<br/>(chat.socket.ts)"]
    IO <-->|"Pub/Sub Sync<br/>(pubClient / subClient)"| Redis["Redis Adapter<br/>(@socket.io/redis-adapter)"]

    IO -->|"isKafkaAvailable() == true"| KP["Kafka Producer<br/>(kaampay.chat.messages)"]
    IO -->|"Dev Fallback<br/>(Kafka Unconfigured)"| Direct["Direct handleChatMessage()"]

    KP --> KC["Kafka Consumer<br/>(chat.consumer.ts)"]
    KC -->|"1. Save Message"| DB["PostgreSQL (Prisma)<br/>Message + Attachment"]
    KC -->|"2. Emit to order_orderId"| IO

    KC -->|"3. Presence Check"| Pres{"Recipient Presence?"}
    Pres -->|"In Chat Room"| Done["No Notification Needed"]
    Pres -->|"Online Elsewhere"| KNotif["Topic: kaampay.notifications<br/>-> persistAndDispatch() -> user_id"]
    Pres -->|"Completely Offline"| KOff["Topic: kaampay.notifications.offline<br/>-> persistAndDispatch() -> DB"]

    KNotif --> DB
    KOff --> DB
```

### B. Message, Presence & Notification Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Sender
    participant SUI as Sender UI (useChat)
    participant IO as Socket.io Server
    participant ChatSvc as ChatService / DB
    participant Kafka as Kafka (Chat & Notif Topics)
    participant Consumer as chat.consumer.ts
    actor Recipient

    Note over Sender,IO: Connection & Room Setup
    Sender->>IO: Connect with Better Auth Session Cookie
    IO->>IO: io.use() verifies session -> socket.join("user_" + senderId)
    IO-->>Sender: Broadcast "user_online"

    Sender->>IO: emit("join_room", { orderId })
    IO->>ChatSvc: verifyOrderParty(orderId, senderId)
    IO->>IO: socket.join("order_" + orderId)
    IO->>IO: fetchSockets() on user_{otherId} & order_{orderId}
    IO-->>Sender: emit("room_presence", { isOnline, inRoom })

    Note over Sender,Recipient: Sending a Message
    Sender->>IO: emit("send_message", { orderId, text, attachments })
    IO->>ChatSvc: verifyOrderParty(orderId, senderId)
    IO->>Kafka: Produce to "kaampay.chat.messages" (key = chatRoomId)

    Kafka->>Consumer: Consume message
    Consumer->>ChatSvc: saveIncomingMessage() -> PostgreSQL
    Consumer->>IO: io.to("order_" + orderId).emit("receive_message", savedMsg)
    IO-->>Sender: receive_message
    IO-->>Recipient: receive_message (if in room)

    Note over Consumer,Recipient: 3-Way Presence Discrimination
    Consumer->>IO: fetchSockets() in order_{orderId} & user_{recipientId}
    alt Recipient is in order_{orderId}
        Consumer->>Consumer: Skip notification (already reading chat)
    else Recipient is online (in user_{recipientId}, not in room)
        Consumer->>Kafka: Publish to "kaampay.notifications"
        Kafka->>Consumer: persistAndDispatch() -> DB + io.to("user_" + recipientId).emit("notification")
        IO-->>Recipient: Real-time Toast + Bell Badge Update
    else Recipient is completely offline
        Consumer->>Kafka: Publish to "kaampay.notifications.offline"
        Kafka->>Consumer: persistAndDispatch() -> Saved in DB for next login
    end
```

---

## 3. Core Engineering Logic & Design Patterns

### 1. Cookie-Based WebSocket Authentication

- On handshake, `io.use()` extracts cookies from `socket.request.headers` using `fromNodeHeaders(...)` and validates the session via Better Auth (`auth.api.getSession`).
- Unauthenticated sockets are rejected before any room or event listener is attached.
- The frontend (`lib/socket.ts`) sets `withCredentials: true` and `autoConnect: false` so the singleton socket only connects after auth succeeds.

### 2. Dual-Room Topology (`user_{id}` vs. `order_{id}`)

- **Personal Room (`user_${userId}`):** Joined automatically on `connection`. Used for:
  - Delivering real-time `notification` events regardless of which page the user is viewing.
  - Accurate multi-tab online/offline presence: on `disconnect`, the server checks `io.in("user_" + userId).fetchSockets()`. It only broadcasts `user_offline` when `remainingSockets.length === 0` (the user's **last** tab closed).
- **Order Chat Room (`order_${orderId}`):** Joined explicitly via `join_room` after `ChatService.verifyOrderParty(orderId, userId)` confirms the user is either `order.clientId` or `order.freelancerId`. Isolates `receive_message` and `user_typing` events strictly to the two order participants.

### 3. Horizontal Scaling with Redis Pub/Sub Adapter

- `backend/src/config/redis.ts` initializes two separate `ioredis` connections (`pubInstance` and `subInstance = pubInstance.duplicate()`), because `@socket.io/redis-adapter` requires dedicated publish and subscribe connections.
- When `io.to(room).emit(...)` or `io.in(room).fetchSockets()` is called on Instance A, Redis broadcasts it across all backend instances so a user connected to Instance B still receives the message and shows up in `fetchSockets()`.
- If `REDIS_URL` is missing or Redis is unreachable, `connectRedisClients()` cleanly disconnects and falls back to Socket.io's in-memory adapter.

### 4. Event-Driven Decoupling with Kafka (+ Graceful Dev Fallback)

- **Three Dedicated Topics** (`backend/src/config/kafka.ts`):
  1. `kaampay.chat.messages` — Chat messages keyed by `chatRoom.id` (preserves per-conversation message ordering).
  2. `kaampay.notifications` — In-app notifications keyed by `userId`.
  3. `kaampay.notifications.offline` — Notifications for offline recipients keyed by `userId` (ready for future email/push workers).
- **Resilience:** `ensureKafkaTopics()` auto-creates missing topics on boot. If Kafka is unconfigured or unreachable (`!isKafkaAvailable()`), `chat.socket.ts` and `NotificationService` seamlessly bypass Kafka and invoke `handleChatMessage()` / `persistAndDispatch()` directly in-process.

### 5. 3-State Presence Discrimination

In `handleChatMessage` (`backend/src/services/chat.consumer.ts`):

1. **In the same chat room (`recipientInRoom === true`):** Message is already delivered via `receive_message`; no notification is created.
2. **Online elsewhere on the site (`recipientIsOnline === true`):** Publishes to `kaampay.notifications` -> persists to DB + pushes live `notification` event to `user_${recipientId}`.
3. **Completely offline (`recipientIsOnline === false`):** Publishes to `kaampay.notifications.offline` -> persists to DB so `useNotifications` loads it via `GET /api/notifications` when they next open the app.

### 6. Secure File Attachments & SSRF Protection

- Files are uploaded via `POST /api/chat/upload` (Multer, max 5 files -> Cloudinary), returning metadata (`url`, `publicId`, `fileType`, `fileName`, `fileSize`) that the client sends over `send_message`.
- Downloads go through `GET /api/chat/download` (`ChatService.prepareAttachmentDownload`), which enforces **SSRF protection** (`parsed.hostname.endsWith('cloudinary.com')`) and generates time-limited signed URLs (`cloudinary.utils.private_download_url`, 1-hour expiry) for raw documents.

---

## 4. Top 20 Important Interview Questions & Answers

### A. WebSockets, Socket.io & Rooms

**Q1. Why use a Socket.io singleton (`lib/socket.ts`) with `autoConnect: false` instead of calling `io()` inside each React component?**

> **Answer:** Calling `io()` per component creates multiple WebSocket connections, causes constant connect/disconnect churn on route changes, and triggers false `user_online` / `user_offline` presence flickers. A singleton shares one authenticated connection across the entire app, while `autoConnect: false` prevents unauthenticated handshake attempts before Better Auth loads the session.

**Q2. How do you authenticate WebSocket connections in KaamPay?**

> **Answer:** During the Socket.io handshake, the browser sends HTTP-only session cookies (`withCredentials: true`). The server's `io.use()` middleware converts `socket.request.headers` via `fromNodeHeaders` and calls Better Auth's `auth.api.getSession()`. If invalid, it rejects the connection with `next(new Error('Authentication failed'))`.

**Q3. Why does a user join both `user_${userId}` and `order_${orderId}` rooms?**

> **Answer:** `user_${userId}` is a personal notification channel active across the entire site, whereas `order_${orderId}` scopes chat messages and typing indicators to a specific order. Separating them lets us push notifications to a user even when they aren't inside a chat room, and lets us check whether they are online globally vs. actively viewing that specific thread.

**Q4. How do you handle multi-tab presence so closing one tab doesn't mark a user offline?**

> **Answer:** Every tab's socket joins `user_${userId}`. On `disconnect`, `chat.socket.ts` runs `await io.in('user_' + userId).fetchSockets()`. It only emits `user_offline` if `remainingSockets.length === 0`, meaning no active tabs remain for that user.

**Q5. Why does `join_room` and `send_message` both call `ChatService.verifyOrderParty(orderId, userId)`?**

> **Answer:** Defense in depth. A malicious client could skip `join_room` and emit `send_message` with an arbitrary `orderId`. Verifying `order.clientId === userId || order.freelancerId === userId` on both events guarantees an unauthorized user can neither eavesdrop on a room nor inject messages into someone else's order.

---

### B. Redis Pub/Sub & Horizontal Scaling

**Q6. Why does `@socket.io/redis-adapter` require two separate Redis connections (`pubClient` and `subClient`)?**

> **Answer:** In Redis Pub/Sub, once a client enters `SUBSCRIBE` mode, it can only execute Pub/Sub commands (`SUBSCRIBE`, `UNSUBSCRIBE`, `PING`, `QUIT`) and cannot issue normal `PUBLISH` commands on the same connection. Therefore, Socket.io needs one connection dedicated to publishing events and a duplicated connection dedicated to subscribing.

**Q7. What problem does the Redis adapter solve when scaling Socket.io to multiple Node.js instances?**

> **Answer:** Without Redis, an in-memory Socket.io server only knows about sockets connected to that specific process. If User A is on Server 1 and User B is on Server 2, `io.to('order_123').emit(...)` on Server 1 wouldn't reach User B. The Redis adapter broadcasts events and `fetchSockets()` queries across all instances via Redis Pub/Sub.

**Q8. How does `redis.ts` handle Redis being down in local development?**

> **Answer:** `connectRedisClients()` attempts `pubInstance.connect()`, `subInstance.connect()`, and `ping()` with a short `connectTimeout: 2000`. If it fails, it logs a warning, disconnects both clients so they don't retry-spam in the background, and returns `false` so `initSocketServer` cleanly falls back to the in-memory adapter.

---

### C. Kafka Event Pipeline & Resilience

**Q9. Why put Apache Kafka between Socket.io and PostgreSQL instead of writing directly to Postgres inside `socket.on('send_message')`?**

> **Answer:** Decoupling ingestion from persistence provides:
>
> 1. **Backpressure & Spike Absorbing:** Sudden chat bursts buffer safely in Kafka without overwhelming Postgres connection pools.
> 2. **Ordering:** Keying messages by `chatRoom.id` guarantees messages in the same conversation are processed in order within a partition.
> 3. **Extensibility:** Multiple downstream consumers (analytics, push/email workers, moderation) can subscribe to `kaampay.chat.messages` or `kaampay.notifications.offline` without modifying the Socket gateway.

**Q10. Why do we use `chatRoom.id` as the Kafka message key for chat, and `userId` for notifications?**

> **Answer:** Kafka guarantees strict ordering **within a single partition**, and messages with the same key always hash to the same partition. Keying chat messages by `chatRoom.id` ensures messages in a conversation are persisted and broadcast in exact send order, while keying notifications by `userId` orders a user's notifications per user.

**Q11. Why does `kafkaConsumer.subscribe` set `fromBeginning: false`?**

> **Answer:** On server restart or new consumer startup, `fromBeginning: false` ensures the consumer only reads **new** messages (or resumes from its committed `kaampay-chat-group` offset) rather than replaying historical messages and re-emitting old notifications to users.

**Q12. How does the app stay runnable when Kafka is unavailable or unconfigured?**

> **Answer:** `kafka.ts` tracks both `isKafkaConfigured` and `kafkaReady` (`isKafkaAvailable()`), and exports no-op mock `producerInstance`/`consumerInstance` objects when unconfigured. When `isKafkaAvailable()` is `false`, `chat.socket.ts` directly calls `handleChatMessage()`, and `NotificationService` directly calls `persistAndDispatch()` using `getGlobalIo()`.

---

### D. Presence, Notifications & Frontend State

**Q13. Explain the 3-way presence logic when a chat message is processed.**

> **Answer:** In `handleChatMessage()`:
>
> 1. **In room (`recipientInRoom`):** Recipient is actively viewing `order_${orderId}`, so we only emit `receive_message`—no notification spam.
> 2. **Online elsewhere (`recipientIsOnline`):** Recipient has a socket in `user_${recipientId}` (e.g., on `/dashboard`), so we publish to `kaampay.notifications` to persist to DB and push a live toast + bell badge update.
> 3. **Offline:** Recipient has no active sockets, so we publish to `kaampay.notifications.offline` to persist to DB (and later trigger email/push).

**Q14. How does `useChat.ts` prevent duplicate messages on socket reconnects or race conditions?**

> **Answer:** Inside `onMessage`, `setMessages` checks `if (prev.some((m) => m.id === msg.id)) return prev;` before appending, ensuring idempotent UI updates even if a message is received both from initial REST history (`GET /api/chat/order/:orderId`) and a socket event.

**Q15. How does `useChat.ts` optimize typing indicators?**

> **Answer:** It wraps the `socket.emit('typing', ...)` call with `useDebouncedCallback` so the server receives at most one typing event per second instead of flooding the WebSocket on every keystroke.

**Q16. How does `useNotifications.ts` combine REST and WebSockets for notifications?**

> **Answer:** On mount, it hydrates persisted notifications via `GET /api/notifications` (so offline/past notifications appear immediately). Simultaneously, it subscribes to `socket.on('notification')` to prepend new real-time notifications and trigger a `react-hot-toast` popup. `markOneRead` uses an optimistic UI update before calling `PATCH /api/notifications/:id/read`.

---

### E. Security, Attachments & Production Trade-offs

**Q17. How do you prevent SSRF (Server-Side Request Forgery) on the attachment download endpoint?**

> **Answer:** `ChatService.prepareAttachmentDownload` parses the `url` query parameter with `new URL(url)` and enforces `parsed.hostname.endsWith('cloudinary.com')`, throwing `403 Forbidden` for any other host. For raw documents, it also generates a 1-hour signed `cloudinary.utils.private_download_url`.

**Q18. Why upload chat files via REST (`POST /api/chat/upload`) instead of sending binary buffers over Socket.io?**

> **Answer:** Sending large binary payloads over WebSockets blocks the event loop/frame pipeline and consumes Socket.io memory. Uploading via HTTP multipart (`multer` -> Cloudinary) leverages standard streaming, file-size/MIME validation (`upload.middleware.ts`), and CDN URLs, keeping Socket.io lightweight (JSON metadata only).

**Q19. What happens if `NotificationService.persistAndDispatch` saves a notification, and the user is connected to a different server instance when Kafka is off?**

> **Answer:** When Kafka is off (`!isKafkaAvailable()`), `getGlobalIo()` is used. If the Redis adapter is active, `io.to('user_' + userId).emit('notification')` still routes across instances via Redis. Without Redis, it only reaches sockets on the local instance.

**Q20. What improvements would you make before taking this chat & notification system to high-scale production?**

> **Answer:**
>
> 1. **Dead-Letter Queue (DLQ) & Retries:** In `chat.consumer.ts`, failed messages currently only `console.error`. Adding retry + a DLQ topic prevents silent message loss on transient DB errors.
> 2. **Pagination for Chat History:** `ChatService.getChatHistory` currently loads all messages (`findMany` without `take`/cursor). Adding cursor-based pagination avoids slow queries on long-lived order threads.
> 3. **Unread/Read Receipts & Offline Email/Push Worker:** Wire `kaampay.notifications.offline` to an email/web-push worker (currently it calls `persistAndDispatch` just like online notifications) and add `readAt` timestamps on `Message`.
> 4. **Kafka Partition Count:** `ensureKafkaTopics()` creates topics with `numPartitions: 1`; increasing partitions in production enables parallel consumer instances in `kaampay-chat-group`.
