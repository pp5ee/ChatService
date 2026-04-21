# Go Rewrite Plan: Spring Boot Chat Backend Parity

## Goal Description
Rewrite the existing Spring Boot chat backend to Go while preserving API and client compatibility. Requirements:
- Keep the same REST routes, payloads, status codes, and JSON field names as the current Java controllers.
- Maintain token-based auth with the exact `Auth-Token` handling for REST and STOMP CONNECT headers/cookies.
- Expose a SockJS endpoint at `/chat` that speaks STOMP and mirrors the existing broker semantics: `/app` application destination prefix and `/topic` simple broker destinations (e.g., `/topic/chats/{id}`).
- Retain Postgres persistence with a schema compatible with the current data model for Users, Chats, and Messages.

## Acceptance Criteria

Following TDD philosophy, each criterion includes positive and negative tests for deterministic verification.

- AC-1: REST contract parity
  - Positive Tests (expected to PASS):
    - `GET /chats` returns 202 Accepted with a JSON array of `{id, name, creator}` matching current shapes.
    - `POST /chats` with `Auth-Token` and body `{name}` yields 201 Created; chat persists and appears in subsequent `GET /chats`.
    - `POST /chats/{chat-id}/messages` with valid token and body `{message}` yields 202 Accepted and publishes to `/topic/chats/{chat-id}`.
    - `GET /chats/{chat-id}/messages` with valid token returns 202 Accepted with message list in current DTO shape `{from, message}`.
    - `POST /users` registers a user and returns 200 OK with `UserDto`.
    - `POST /login` returns 200 OK and includes `Auth-Token` header.
  - Negative Tests (expected to FAIL):
    - Missing or empty `Auth-Token` on protected endpoints returns the same error semantics currently used (e.g., 400/401 with matching body if applicable).
    - Posting to `POST /chats/{chat-id}/messages` when the user is not a chat member is rejected and nothing is published.
    - Unknown routes or wrong methods return status codes identical to current behavior.
  - AC-1.1: HTTP shapes parity
    - Positive: Response bodies (fields, casing) and headers match existing frontend expectations; status codes are identical to Java app for all above routes.
    - Negative: Any extra fields, different casing, or status code mismatches are detected by contract tests.

- AC-2: STOMP over SockJS parity at `/chat`
  - Positive Tests:
    - STOMP CONNECT via SockJS to `/chat` succeeds when `Auth-Token` is provided as a native header (and cookie variant is accepted), and the server accepts `/app` and `/topic` semantics as in Spring config.
    - Client can `SUBSCRIBE` to `/topic/chats/{id}` and receive messages published by REST `POST /chats/{id}/messages`.
    - Heart-beat handling, if the client sends heart-beats, does not drop sessions under normal conditions.
  - Negative Tests:
    - CONNECT without `Auth-Token` or with invalid token is refused with a STOMP ERROR frame; no subscription or message delivery occurs.
    - SUBSCRIBE to unauthorized chat topics is refused or ignored according to current rules; no messages leak to unauthorized clients.

- AC-3: Auth behavior parity
  - Positive Tests:
    - REST requests with `Auth-Token` in header or cookie authenticate equivalently to the Java implementation.
    - STOMP CONNECT header `Auth-Token` is validated; authenticated identity is used for authorization checks (e.g., membership).
  - Negative Tests:
    - Empty or missing token paths raise errors consistent with `TokenUtils.verifyToken` behavior.

- AC-4: Persistence compatibility
  - Positive Tests:
    - The Go service reads/writes a Postgres schema that supports Users, Chats, Messages with relationships equivalent to current DAOs.
    - After sending messages via Go service, `GET /chats/{id}/messages` returns server timestamps/fields matching DTO shapes consumed by the frontend.
  - Negative Tests:
    - Invalid foreign keys or missing entities are rejected and do not corrupt data; transactions roll back appropriately.

- AC-5: Observability and operations
  - Positive Tests:
    - Logs include REST and WS connection events with structured fields (route, status, user id) and do not alter client-visible outputs.
    - CORS and cookie flags are configured so existing frontend pages can call the Go backend without changes.
  - Negative Tests:
    - Excessive connection leaks or missing heart-beat cleanup under load are detected with basic connection metrics.

## Path Boundaries

Path boundaries define the acceptable range of implementation quality and choices.

### Upper Bound (Maximum Acceptable Scope)
- Go service implements full REST parity, `/chat` SockJS endpoint with STOMP frame handling (CONNECT, SUBSCRIBE, SEND, DISCONNECT, optional heart-beats), per-chat topic routing `/topic/chats/{id}`, and token-auth on both HTTP and STOMP. Includes contract tests for REST and an integration test that uses the existing `src/main/resources/static/js/stomp_chat.js` in headless mode to verify end-to-end delivery. Provides a documented broker interface allowing future swap to Redis/NATS for horizontal scaling.

### Lower Bound (Minimum Acceptable Scope)
- Single-process Go service provides REST routes and `/chat` SockJS STOMP compatibility sufficient for the current frontend to operate unchanged in a single instance, with in-memory topic routing and Postgres persistence, matching request/response shapes and basic auth semantics.

### Allowed Choices
- Can use: Go 1.22+, Gin or Echo for HTTP; GORM or sqlx/sqlc for DB; `github.com/igm/sockjs-go` for SockJS; custom minimal STOMP frame handling using `github.com/go-stomp/stomp/frame` or a thin in-house parser; Redis/NATS adapter behind a broker interface (optional, feature-gated).
- Cannot use: Protocol changes that require frontend modifications; migration to non-Postgres datastores; removing `Auth-Token` header/cookie semantics.

> Note on Deterministic Designs: The draft requires zero frontend changes and mandates SockJS/STOMP and exact REST routes. Accordingly, choices are limited to Go library selection and internal architecture; protocol and route shapes are fixed.

## Feasibility Hints and Suggestions

> Note: This section is for reference and understanding only. These are conceptual suggestions, not prescriptive requirements.

### Conceptual Approach
- HTTP:
  - Mirror controller routes from `ChatsController.java` and `UsersController.java` using Gin/Echo.
  - Implement middleware that extracts `Auth-Token` from header or cookie and attaches identity to context; match Java filter behavior.
- STOMP over SockJS:
  - Terminate SockJS sessions at `/chat` using `sockjs-go`. Build a lightweight STOMP frame reader/writer on top of the SockJS session (CONNECT, SUBSCRIBE, SEND, DISCONNECT). Validate `Auth-Token` during CONNECT.
  - Implement a topic broker keyed by `/topic/chats/{id}`. On REST publish, enqueue to broker; on SUBSCRIBE, attach session to topic with membership checks.
- Persistence:
  - Define schema/tables equivalent to `Users`, `Chats`, `Messages`. Use transactions for message save+publish.
- Parity testing:
  - Write contract tests that hit REST endpoints and snapshot responses. Create a small Node/Go headless test that runs `stomp_chat.js` logic to verify live delivery through `/chat`.

### Relevant References
- src/main/java/ru/itis/config/StompWebSocketConfig.java — STOMP endpoints and prefixes
- src/main/java/ru/itis/security/interceptor/AuthInterceptor.java — STOMP CONNECT token validation
- src/main/java/ru/itis/security/filter/TokenAuthFilter.java — HTTP token extraction and protections
- src/main/java/ru/itis/controllers/ChatsController.java — Chat REST routes
- src/main/java/ru/itis/controllers/UsersController.java — User REST routes
- src/main/resources/static/js/stomp_chat.js — Client expectations for SockJS/STOMP
- src/main/java/ru/itis/service/ChatServiceImpl.java — Message save and broadcast to `/topic/chats/{id}`

## Dependencies and Sequence

### Milestones
1. Parity Contracts and Auth Middleware
   - Phase A: Extract and document REST contracts and status codes from Java controllers.
   - Phase B: Implement Go HTTP routes and token middleware matching `TokenUtils` semantics.
2. SockJS/STOMP Endpoint and Broker
   - Step 1: Implement `/chat` SockJS server and STOMP frame handling with CONNECT auth.
   - Step 2: Implement in-memory topic broker for `/topic/chats/{id}` with membership checks; wire REST publish.
3. Persistence and DAOs
   - Step 1: Define schema/models for Users/Chats/Messages compatible with current usage.
   - Step 2: Implement queries for membership, message save, and chat listing.
4. Tests and Observability
   - Step 1: REST contract tests and STOMP integration test using existing client logic.
   - Step 2: Basic metrics/logging for connections and publishes.

<Describe relative dependencies between components, not time estimates>
- SockJS/STOMP depends on auth middleware for CONNECT validation.
- REST publish must succeed independently but should enqueue to broker after DB commit.

## Task Breakdown

Each task must include exactly one routing tag:
- `coding`: implemented by Claude
- `analyze`: executed via Codex (`/humanize:ask-codex`)

| Task ID | Description | Target AC | Tag (`coding`/`analyze`) | Depends On |
|---------|-------------|-----------|----------------------------|------------|
| contract-docs | Extract REST/STOMP contracts from Java code into spec | AC-1, AC-2 | analyze | - |
| http-routes | Implement Go HTTP routes and token middleware | AC-1, AC-3 | coding | contract-docs |
| stomp-endpoint | Implement `/chat` SockJS and STOMP frame handling (CONNECT/SUBSCRIBE/SEND) | AC-2, AC-3 | coding | contract-docs |
| broker | In-memory topic broker keyed by `/topic/chats/{id}` with membership checks | AC-2, AC-4 | coding | stomp-endpoint, http-routes |
| persistence | Define schema/models and implement DAOs for Users/Chats/Messages | AC-4 | coding | http-routes |
| publish-wire | Wire REST message POST to broker publish after DB save | AC-2, AC-4 | coding | broker, persistence |
| tests-rest | Contract tests for REST routes and shapes | AC-1 | analyze | http-routes |
| tests-stomp | Integration tests verifying SockJS/STOMP delivery using client logic | AC-2 | analyze | stomp-endpoint, broker |
| observability | Add structured logs and basic connection metrics | AC-5 | coding | http-routes, stomp-endpoint |

## Claude-Codex Deliberation

### Agreements
- Parity-first approach with SockJS/STOMP preserved is feasible but requires careful STOMP semantics.
- Implementing a minimal in-memory broker first, with an abstraction layer for future scaling, balances speed and risk.

### Resolved Disagreements
- None; single Codex pass provided risk analysis and suggestions adopted in ACs and milestones.

### Convergence Status
- Final Status: `partially_converged` (direct mode; no iterative Codex convergence rounds executed).

## Pending User Decisions

- DEC-1: STOMP heart-beats and ACK mode
  - Claude Position: Support passive heart-beats; default ACK mode `auto` unless evidence shows client uses `client`.
  - Codex Position: Needs explicit confirmation of heart-beats and ACK mode to avoid subtle delivery issues.
  - Tradeoff Summary: Over-supporting adds complexity; under-supporting risks disconnects or missed ACK semantics.
  - Decision Status: `PENDING`
- DEC-2: Horizontal scaling at launch
  - Claude Position: Single instance acceptable for phase 1 with documented scale path.
  - Codex Position: Clarify if multi-instance is required immediately to choose broker strategy now.
  - Tradeoff Summary: Single instance is simpler; multi-instance requires Redis/NATS or external broker.
  - Decision Status: `PENDING`
- DEC-3: Data migration
  - Claude Position: Fresh schema acceptable unless migration of existing data is required.
  - Codex Position: Confirm whether to migrate existing Postgres data.
  - Tradeoff Summary: Migration adds scripts and verification steps.
  - Decision Status: `PENDING`

## Implementation Notes

### Code Style Requirements
- Implementation code and comments must NOT contain plan-specific terminology such as "AC-", "Milestone", "Step", "Phase", or similar workflow markers
- These terms are for plan documentation only, not for the resulting codebase
- Use descriptive, domain-appropriate naming in code instead

## Output File Convention

This document contains the structured plan followed by the original draft for traceability.

### Translated Language Variant

When `alternative_plan_language` resolves to a supported language, a translated variant of this file will be generated with the appropriate suffix. Identifiers (AC labels, task IDs, file paths) remain unchanged.

--- Original Design Draft Start ---

# Requirement

帮我把后端转写成go 语言

## Clarification Q&A



### Q1

I scanned the repo — the backend is a Spring Boot app (web + data-jpa + security + websocket/stomp) with Postgres and a token-based auth flow.
What I see:
- Domain: User, Chat, Message with DAOs and Services (ru/itis/model|dao|service/*).
- Security: custom token utilities/providers and a TokenAuthFilter; frontend sends Auth-Token in headers/cookies.
- Realtime: STOMP over SockJS at /chat (see src/main/resources/static/js/stomp_chat.js) and a legacy/raw WS handler at /authHandler referenced by chat.js.
- REST controllers for users/chats and static pages served from resources/static.
To rewrite in Go, we can mirror the APIs and realtime behavior. The biggest decision is realtime:
- Keep exact SockJS+STOMP compatibility (no frontend changes), which requires implementing a STOMP-over-WebSocket endpoint and header-based auth.
- Or switch to plain WebSocket channels (simpler in Go) and update the frontend to use chat.js instead of stomp_chat.js.
Two quick questions to lock scope:
1) Do you want a strict drop-in replacement for the current frontend (same REST routes and SockJS/STOMP behavior, same Auth-Token header/cookie), or is a switch to plain WebSocket acceptable with minor frontend changes?
2) Any Go stack preferences? For example: Gin vs Echo, ORM (GORM) vs sqlc/raw sqlx, and keep current opaque token format vs migrate to JWT.
Reply “start” or “proceed” after answering and I’ll generate a concrete Go implementation plan with mapping of endpoints, data models, auth, and realtime.



### A1

same REST routes and SockJS/STOMP behavior, same Auth-Token header/cookie，no preference

---

## Implementation Notes

- For any unspecified details (combat formulas, game balance, UI layout, tech choices, etc.), make reasonable decisions yourself and document them in the plan. Do NOT ask the user for clarification — proceed with sensible defaults.
- If referenced image files exist in the workspace, treat them as visual style references.

## Standard Deliverables (mandatory for every project)

- **README.md** — must be included at the project root with: project title & description, prerequisites, installation steps, usage examples with code snippets, configuration options, and project structure overview.
- **Git commits** — use conventional commit prefix `feat:` for all commits.

--- Original Design Draft End ---
