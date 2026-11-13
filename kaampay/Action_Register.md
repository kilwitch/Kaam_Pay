# Action Register

## [2026-11-13] Kafka & Redis Resilience Implementation & Backend Startup

- **Dev Mode Fallback Architecture for Real-Time Chat & Notifications**:
  - Implemented graceful dev-mode resilience in [kafka.ts](file:///f:/Repo/Kaam_Pay/backend/src/config/kafka.ts) and [redis.ts](file:///f:/Repo/Kaam_Pay/backend/src/config/redis.ts) to prevent the Express server from throwing top-level missing env exceptions when Kafka brokers or Redis are not configured.
  - Exported safe mock implementations for `kafkaProducer` and `kafkaConsumer` when `isKafkaConfigured` is `false`.
  - Configured [chat.socket.ts](file:///f:/Repo/Kaam_Pay/backend/src/socket/chat.socket.ts) to automatically fall back to Socket.io's built-in in-memory adapter when Redis is not detected, while preserving seamless attachment of `@socket.io/redis-adapter` when Redis is configured.
  - Routed message payloads in [chat.socket.ts](file:///f:/Repo/Kaam_Pay/backend/src/socket/chat.socket.ts) directly to `handleChatMessage` (persisting to PostgreSQL and broadcasting in real-time) in dev fallback mode, and into Kafka topic `kaampay.chat.messages` when Kafka is active.
  - Updated [notification.service.ts](file:///f:/Repo/Kaam_Pay/backend/src/modules/notifications/notification.service.ts) to fallback to direct DB persistence and in-app Socket.io dispatching via `getGlobalIo()` when Kafka offline queues are not configured.
  - Refactored [server.ts](file:///f:/Repo/Kaam_Pay/backend/src/server.ts) startup sequence to conditionally launch Kafka consumers and ensure safe cleanup during shutdown.
  - Verified server startup: Express boots cleanly on `http://localhost:5000` with passing `/api/health` and database `/api/client/categories` query responses.

## [2026-09-18] Real-Time Chat Debugging & Media Download Enhancements

- **Chat Window Responsiveness & Scroll Overflow ([ChatWindow.tsx](file:///e:/New%20folder/Kaam_Pay/components/chat/ChatWindow.tsx), [page.tsx](file:///e:/New%20folder/Kaam_Pay/app/messages/page.tsx))**:
  - Eliminated flex column infinite expansion bug by inserting `min-h-0` throughout the container hierarchy.
  - Pinned chat header and input controls with responsive viewport bounds (`100dvh`).
  - Constrained message history scrolling to inner message list regardless of message volume.
- **Counterparty Online Presence Sync ([chat.socket.ts](file:///e:/New%20folder/Kaam_Pay/backend/src/socket/chat.socket.ts), [useChat.ts](file:///e:/New%20folder/Kaam_Pay/hooks/useChat.ts), [page.tsx](file:///e:/New%20folder/Kaam_Pay/app/messages/page.tsx))**:
  - Emitted `room_presence` event directly to joining socket with active online status of the other party by inspecting connected socket pools.
  - Synchronized real-time online green dots in both the chat header and conversation list sidebar.
  - Guarded against false offline broadcasts on tab refresh by verifying remaining user sockets upon disconnect.
- **Universal Attachment Downloads (Images, PDFs, CSVs, Videos) ([lib/download.ts](file:///e:/New%20folder/Kaam_Pay/lib/download.ts), [chat.controller.ts](file:///e:/New%20folder/Kaam_Pay/backend/src/modules/chat/chat.controller.ts), [chat.routes.ts](file:///e:/New%20folder/Kaam_Pay/backend/src/modules/chat/chat.routes.ts), [AttachmentPreview.tsx](file:///e:/New%20folder/Kaam_Pay/components/chat/AttachmentPreview.tsx))**:
  - Identified root cause of non-image download error: Cloudinary blocks public unauthenticated delivery of `raw` files (e.g. PDFs/CSVs) with HTTP 401 Unauthorized.
  - Resolved by signing raw media requests on the backend with `cloudinary.utils.private_download_url` and streaming them directly to the client.
  - Implemented in `downloadFile`: fetches the stream via authenticated Axios `api.get('/chat/download', { responseType: 'blob' })` and triggers native browser save as `Blob`, making non-image downloads **instant** and seamless without opening broken tabs.
  - Added dedicated download buttons and hover overlay for images, enabling receiver downloads.
  - Built interactive download cards with spinner states for non-image files (PDF, CSV, spreadsheets).
- **Typing Indicator Receiver Isolation ([chat.socket.ts](file:///e:/New%20folder/Kaam_Pay/backend/src/socket/chat.socket.ts), [useChat.ts](file:///e:/New%20folder/Kaam_Pay/hooks/useChat.ts), [ChatWindow.tsx](file:///e:/New%20folder/Kaam_Pay/components/chat/ChatWindow.tsx))**:
  - Enforced strict filtering in `useChat`: typing indicator only activates when `typingUserId === otherUserId && typingUserId !== currentUserId`.
  - Guaranteed sender never sees typing bubbles on their own screen.

## [2026-09-18] Real-Time Messaging, Notification Integration & Messages Page

- **Messages Page ([app/messages/page.tsx](file:///e:/New%20folder/Kaam_Pay/app/messages/page.tsx))**:
  - Implemented the `/messages` route resolving the navbar dead link.
  - Built responsive split-view interface with searchable conversation list, online presence indicators, and integrated `ChatWindow`.
- **Gig Detail Contact & Order Integration ([GigDetailPanel.tsx](file:///e:/New%20folder/Kaam_Pay/components/find-work/GigDetailPanel.tsx), [FullModal.tsx](file:///e:/New%20folder/Kaam_Pay/components/find-work/FullModal.tsx))**:
  - Connected "Contact Seller" and "Order Now" buttons to `POST /api/chat/init`.
  - Automatically initializes an order chat room between client and freelancer for the gig, redirecting the user immediately to `/messages?orderId=${orderId}`.
  - Rendered `FullModal` when expanded from the detail panel.
- **Backend Chat API Extensions ([backend/src/modules/chat](file:///e:/New%20folder/Kaam_Pay/backend/src/modules/chat))**:
  - Added `GET /api/chat/conversations` to list active order chats for the logged-in user with counterparty info and latest messages.
  - Added `POST /api/chat/init` to initialize or retrieve order chat rooms.
  - Connected configured Cloudinary client in `upload.middleware.ts`.
- **Frontend Networking & Notifications ([hooks/useChat.ts](file:///e:/New%20folder/Kaam_Pay/hooks/useChat.ts), [hooks/useNotifications.ts](file:///e:/New%20folder/Kaam_Pay/hooks/useNotifications.ts), [components/AppNavbar.tsx](file:///e:/New%20folder/Kaam_Pay/components/AppNavbar.tsx))**:
  - Replaced raw relative `axios` calls with `api` (`@/lib/axios`) to resolve cross-origin 404s.
  - Mounted `<NotificationBell />` in `<AppNavbar />` with updated light theme styling and badge alerts.
- **Environment & Build Validation**:
  - Provisioned Kafka topics `kaampay.chat.messages` and `kaampay.notifications` on Aiven broker.
  - Cleaned `.env` and updated `eslint.config.mjs` ignores.
  - Seeded initial order and chat room in database ([scripts/seed-chat-order.ts](file:///e:/New%20folder/Kaam_Pay/scripts/seed-chat-order.ts)).
  - Updated graphify AST knowledge graph.


- **Agent Framework Migration ([.agents/](file:///d:/Repo/kaampay/.agents))**:
  - Integrated custom agent framework containing always-on rules (`agent.md`, `rules.md`, `stack.md`, `context.md`, `workflow.md`), workflows (`bug-fixing.md`, `deployment-flow.md`, `feature-development.md`, `hotfix-rollback.md`), and 12 helper skills.
  - Updated [.graphifyignore](file:///d:/Repo/kaampay/.graphifyignore) to ignore the `.agents/` folder.
- **Client Discovery Module ([backend/src/modules/client](file:///d:/Repo/kaampay/backend/src/modules/client))**:
  - Created a new Express sub-module for client-side queries.
  - **Service Layer ([client.service.ts](file:///d:/Repo/kaampay/backend/src/modules/client/client.service.ts))**: Implemented static methods for querying gig and freelancer search with dynamic text matching, relational filters (user profiles, categories), price range filtering, skill tagging, and pagination.
  - **Validation Layer ([client.validation.ts](file:///d:/Repo/kaampay/backend/src/modules/client/client.validation.ts))**: Defined strict Zod schemas for query parameters, using `z.preprocess` to coerce parameters into their correct primitive types.
  - **Controller Layer ([client.controller.ts](file:///d:/Repo/kaampay/backend/src/modules/client/client.controller.ts))**: Implemented handlers utilizing standard helpers `catchAsync`, `safeParse`, and `sendSuccess`.
  - **Routing Layer ([client.routes.ts](file:///d:/Repo/kaampay/backend/src/modules/client/client.routes.ts))**: Exposed 5 public GET routes: `/gigs`, `/gigs/:id`, `/freelancers`, `/freelancers/:id`, and `/categories`.
  - **Module Entry Point ([backend/src/modules/index.ts](file:///d:/Repo/kaampay/backend/src/modules/index.ts))**: Mounted the client router under the `/client` prefix.

## [2026-05-29] Freelancer Profile Page Redesign & Git Setup Fixes

- **Freelancer Profile Layout ([app/profile/page.tsx](file:///d:/Repo/kaampay/app/profile/page.tsx))**: Refactored top header into a compact 3-column grid. Left card shows profile, bio, tags, and reviews/edit button. Right card replaces rate and resume upload with social links (GitHub, LinkedIn, Portfolio). Adjusted margins/paddings to prevent vertical stretching.
- **Navigation & Footer ([app/profile/page.tsx](file:///d:/Repo/kaampay/app/profile/page.tsx))**: Replaced inline header with the modular `<AppNavbar />` component (featuring "Find Work", "Deliver", and "Messages" on the left; search bar, notifications, and avatar dropdown on the right). Added the consistent landing page `<Footer />` component to the bottom, which was compacted (reduced padding, spacing, and element sizes) to fit neatly.
- **ESLint Config ([eslint.config.mjs](file:///d:/Repo/kaampay/eslint.config.mjs))**: Ignored `kaampay/**` to prevent linting of Obsidian files and plugins.
- **Git Setup ([.gitignore](file:///d:/Repo/kaampay/.gitignore))**: Removed `.agents/` and `.graphifyignore` from ignores to ensure they are tracked.

## [2026-05-29] Gig & Project Creation Feature (Backend, Cloudinary, and Frontend)

- **Database Updates ([prisma/schema.prisma](file:///d:/Repo/kaampay/prisma/schema.prisma))**: Added `images String[]` to `Gig` and `education String?` to `Profile`. Synced Postgres with `npx prisma db push` and regenerated typescript definitions.
- **Backend API & Cloudinary Configuration ([backend/src/modules/gig](file:///d:/Repo/kaampay/backend/src/modules/gig))**:
  - Configured Cloudinary SDK inside [cloudinary.ts](file:///d:/Repo/kaampay/backend/src/config/cloudinary.ts).
  - Created validation schemas (Zod), controllers, and services inside the new `gig` module to process, validate, upload base64 images to Cloudinary, and persist gig records with the returned URLs.
  - Implemented the `createGigRateLimiter` middleware on the API route to throttle creations to 3 requests per minute per IP.
  - Added query methods to retrieve a freelancer's own gigs (`GET /api/gigs/my-gigs`) and all active gigs (`GET /api/gigs`).
- **Frontend Implementation & Gig Rendering**:
  - Built a premium creation form incorporating drag-and-drop file inputs, base64 reader hooks, validation warnings, and publish triggers inside [create-gig/page.tsx](file:///d:/Repo/kaampay/app/dashboard/create-gig/page.tsx). Added the "Create Gig" CTA to the main [dashboard/page.tsx](file:///d:/Repo/kaampay/app/dashboard/page.tsx).
  - Updated [profile/page.tsx](file:///d:/Repo/kaampay/app/profile/page.tsx) to query the database and render the user's real gigs (showing Cloudinary-stored portfolio images) with a fallback to mock gigs if none are found.
- **Type Safety & Linter Fixes**: Removed caught `: any` types and implemented robust `unknown` type-checking/narrowing in [create-gig/page.tsx](file:///d:/Repo/kaampay/app/dashboard/create-gig/page.tsx) and [gig.service.ts](file:///d:/Repo/kaampay/backend/src/modules/gig/gig.service.ts) to satisfy ESLint. Escaped raw JSX double quotes on line 221 of [create-gig/page.tsx](file:///d:/Repo/kaampay/app/dashboard/create-gig/page.tsx) to resolve the `react/no-unescaped-entities` rule.
- **Payload Limit Increase ([backend/src/app.ts](file:///d:/Repo/kaampay/backend/src/app.ts))**: Increased Express body parsing limit to `10mb` (from `10kb`) for JSON and URL-encoded payloads to support uploading base64 gig portfolio images.
- **Git Hooks**: Moved the automatic graphify rebuild to the `pre-commit` hook (in [.husky/pre-commit](file:///.husky/pre-commit)) and configured it to automatically run `git add graphify-out/` right after updating. Overwrote `.husky/post-commit` and `.husky/post-checkout` with empty shims. This ensures the graph updates are included in the same commit, resolving the dirty working directory and double-push issues.
- **OAuth Error Handling Fix ([hooks/useAuth.ts](file:///d:/Repo/kaampay/hooks/useAuth.ts))**: Fixed `loginWithSocial` by capturing the returned result of `signIn.social` and throwing if `result?.error` is present. Included a `finally` block to reset the loading state, allowing the error to render in a toast and unlock the button.
