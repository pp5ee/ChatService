# Ask Codex Input

## Question

Context: Spring Boot chat app (REST, token auth, SockJS/STOMP at /chat), Postgres. Goal: rewrite backend in Go keeping same REST routes, Auth-Token header/cookie, and STOMP compatibility.

Draft:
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

Critique assumptions, find missing requirements, propose stronger plan directions. Respond with EXACT sections:
CORE_RISKS:
MISSING_REQUIREMENTS:
TECHNICAL_GAPS:
ALTERNATIVE_DIRECTIONS:
QUESTIONS_FOR_USER:
CANDIDATE_CRITERIA:


## Configuration

- Model: gpt-5
- Effort: high
- Timeout: 3600s
- Timestamp: 2026-04-21_21-56-32
