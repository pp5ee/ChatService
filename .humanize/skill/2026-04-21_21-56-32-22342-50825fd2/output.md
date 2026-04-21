CORE_RISKS:
- STOMP/SockJS parity risk: Go lacks a mature, turnkey STOMP-over-SockJS server; gaps in heart-beats, ACK/NACK, and subscription semantics can break the existing JS client.
- Auth on WS handshakes: SockJS/STOMP often relies on CONNECT headers or cookies; cross-origin, SameSite, and header forwarding nuances can silently fail authentication.
- API compatibility drift: subtle differences in JSON shapes, status codes, timestamp formats, and error bodies will break the unchanged frontend.
- Data-model divergence: mismatched Postgres schema (types, cascades, indices) can cause integrity, performance, or migration issues.
- Ordering and delivery semantics: ensuring per-chat message ordering and avoiding duplicates on reconnect across WS reconnects and SUBSCRIBE churn.
- Horizontal scaling: in-memory broker won’t fan out across instances; without Redis/NATS or similar, subscriptions split across pods won’t receive messages.
- Backpressure and resource leaks: long-lived WS sessions, missed heart-beats, and per-room fanout can degrade without robust cleanup and limits.

MISSING_REQUIREMENTS:
- Complete REST contract: routes, methods, payloads, status codes, error shapes, and pagination/sorting conventions.
- Exact STOMP destinations and headers: e.g., `/topic/chat.{id}`, `/app/send`, whether client uses heart-beats and what ACK mode (auto/client/client-individual).
- Auth specifics: token format (opaque vs signed), issuance flow, lifetimes, renewal/refresh, revocation/blacklist behavior.
- Authorization rules: who can create/join/read/send in chats; admin/moderation actions; access to user lists.
- Feature surface: edits/deletes, typing indicators, read receipts, presence, attachments/uploads, reactions.
- Non-functional targets: expected concurrency, throughput, latency, and whether immediate multi-instance deployment is required.
- Static assets behavior: which resources are served, caching headers, and whether Go must serve them unchanged.
- Ops policies: logging formats, metrics, tracing, CORS config, cookie flags (Secure/SameSite), and deployment environment.

TECHNICAL_GAPS:
- STOMP server library: Go has clients (`go-stomp/stomp`) but limited server implementations; we’ll need to implement frame parsing + broker semantics or adopt a broker relay.
- SockJS server: viable options exist (`github.com/igm/sockjs-go`), but integration with a custom STOMP broker requires careful session lifecycle handling.
- Broker strategy: single-instance in-memory hub works short-term; scaling needs Redis/NATS pubsub bridging and subscriber rebalancing.
- DB migrations: current schema and data migration steps are unspecified; need ERD and explicit migration scripts to avoid drift.
- Contract testing: no defined suite to validate parity; need golden responses for REST and automated STOMP handshake/flow tests.

ALTERNATIVE_DIRECTIONS:
- Minimal STOMP server in Go:
  - `sockjs-go` for `/chat` endpoint.
  - Custom STOMP frame parser using `go-stomp/stomp/frame`.
  - In-memory topic broker per chat with optional Redis pub/sub for multi-instance.
  - Pros: Full control, single runtime; Cons: More custom code; must implement heart-beats, ACKs, and re-delivery.
- Broker-relay approach:
  - Use RabbitMQ with STOMP plugin as the broker.
  - Go service handles REST, auth, and SockJS endpoint that proxies STOMP frames to RabbitMQ.
  - Pros: Mature STOMP semantics, scaling built-in; Cons: Operates a message broker and proxy complexity; ensure SockJS compatibility at the edge.
- Phased delivery:
  - Phase 1: Single-instance Go STOMP+SockJS with in-memory broker; parity-first.
  - Phase 2: Introduce Redis-backed pub/sub and session coordination for horizontal scaling.
  - Pros: Faster path to parity; Cons: Requires careful refactor seam for broker interface later.
- Standalone real-time gateway:
  - Keep Go for REST/auth; use a dedicated real-time server that supports SockJS (e.g., custom Node SockJS + STOMP gateway).
  - Pros: Leverage richer ecosystem; Cons: Two runtimes, extra ops surface.

QUESTIONS_FOR_USER:
- Does the current client use STOMP heart-beats and which ACK mode is configured (auto, client, or client-individual)?
- Are chats private with access control, and how are permissions enforced (e.g., membership table, inviter-only)?
- Do messages support edits/deletes or attachments, or is it create-only text with server timestamps?
- Is horizontal scaling across multiple instances required at launch, or is a single instance acceptable for phase 1?
- Do we need to migrate existing Postgres data as-is, or can we initialize a fresh schema?

CANDIDATE_CRITERIA:
- API parity: identical REST routes, methods, payloads, status codes, and JSON field names; same `Auth-Token` header/cookie handling.
- STOMP/SockJS parity: `/chat` endpoint accepts STOMP over SockJS; supports CONNECT headers (including token), SUBSCRIBE/SEND to the same destinations, DISCONNECT, and heart-beats if used.
- Auth behavior: token validation matches current semantics (lifetime, revocation); applied to REST and WS/STOMP CONNECT.
- Delivery guarantees: messages ordered per chat; no duplicates during normal operation; reconnect resubscribes reliably.
- Persistence: Postgres schema compatible with existing data model; migrations documented and reproducible.
- Observability: structured logs for REST and WS, error shapes matching client expectations, basic metrics for connections, subscriptions, and publishes.
- Scale path: broker abstraction with optional Redis/NATS backend documented; config flags enable multi-instance without code changes.
- Tests and docs: contract tests for REST, STOMP integration tests with the existing JS client, and a root README with setup, env config, and usage.
