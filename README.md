# Real-Time Scoreboard Module

**Module ID:** scoreboard-service  
**Version:** 1.0.0  
**Status:** Ready for Implementation

## Business Objective
Provide a global Top 10 scoreboard on the website that updates in real-time whenever any authenticated user legitimately earns points, while being extremely resistant to cheating and score manipulation.

## Requirements

1. Receive authenticated score increment requests
2. Prevent all forms of cheating/manipulation
3. Update a global Top 10 leaderboard instantly
4. Broadcast changes to every running backend instance the moment the Top 10 list changes
5. Scale horizontally to thousands of RPS and hundreds of thousands of concurrent connections

## Tech Stack

- Language: Node.js (TypeScript)
- Web Framework: Express (Node.js) for `fast prototyping`
- Real-time transport: Server-Sent Events (SSE) – simpler and sufficient; fallback to WebSocket if needed
- Data store:
  - Redis → `ZSET leaderboard` (score DESC, user_id as member)
  - Redis → Pub/Sub channel `leaderboard_updates`
- Database: PostgreSQL 
- Authentication: JWT or session-based
- Rate limiting: Per-user and per-IP

**Core Principle**: The client NEVER tells the server "add X points".  
The client only reports "I completed action Y".  
The backend determines whether the action is valid and, if so, how many points (if any) to award.

This `eliminates 99 %` of cheating vectors from day one.

### 1.POST /api/v1/actions/complete
Report that the user completed a specific action.

**Request**
```json
{
  "action_id": "daily_login_20251125",
  "context": {
    "level": 42,
    "time_taken_seconds": 184,
    "device_id": "abc123"
  },
  "client_timestamp": 1737823491,
  "idempotency_key": "018c2f93-9a1f-701d-8f3a-2d1e6f8c9b5d"
}
```
**Important**: No "amount" field is allowed. Clients sending "amount" must be rejected with a 400 response.
**Backend Processing Rules (server decides everything to prevent abuse and cheating)**
1. JWT authentication → extract user_id
2. Rate limiting (Maximum 100 requests per minute per IP)
3. Idempotency key check (72 h TTL per user)
4. Look up action_id in the server-side Action Registry
5. Run server-side validation rules for that action (e.g., QUIZ_CORRECT, DAILY_LOGIN, WATCH_VIDEO, etc.)
6. If valid → award predefined points (or calculated points) for that action
7. Atomically increment score in PostgreSQL
8. Mirror to Redis leaderboard
9. Broadcast Top 10 changes if needed

**Success Response**
```json
{
  "action_accepted": true,
  "points_awarded": 500,
  "reason": "DAILY_LOGIN",
  "new_score": 15820,
  "new_rank": 4,
  "top10_changed": true
}
```
**Rejection Response Examples**
```json
{ "action_accepted": false, "reason": "already_claimed_today" }
{ "action_accepted": false, "reason": "cooldown_active", "retry_after_seconds": 3420 }
{ "action_accepted": false, "reason": "invalid_action" }
```
### 2.GET /api/v1/scoreboard/top10
Returns top 10 from Redis ZSET.

**Response**
```json
{
  "as_of": "2025-11-25T10:23:45Z",
  "entries": [
    {
      "rank": 1,
      "user_id": "u123",
      "username": "Alice",
      "score": 9850,
      "country": "KR"
    },
    ...
  ]
}
```
### 3.GET /api/v1/score/me
Returns the user’s current score + rank.

## Backend Data Flow
1. POST /actions/complete → any backend node
2. Auth + rate limit + idempotency
3. Lookup action_id → get points + validation function
4. Run validation (may query PostgreSQL/Redis for user state)
5. If invalid → reject immediately
5. If valid →
UPDATE users SET score = score + :points WHERE id = :user_id
ZINCRBY leaderboard:global:points:user_id
7. Check if Top 10 changed → PUBLISH if needed

```mermaid
flowchart TB
    LB[Load Balancer] --> Node[API Node]

    subgraph "API Node – Server Decides Everything"
        Node --> Auth[JWT Auth]
        Auth --> Validate[Rate Limit + Idempotency]
        Validate --> Lookup[Lookup action_id in Registry]
        Lookup --> Rules[Run Server-Side Validation Rules]
        Rules -->|Invalid| Reject[400 + reason]
        Rules -->|Valid| PG[(PostgreSQL\nUPDATE users SET score += X)]
        PG --> Redis[ZINCRBY leaderboard:global X user_id]
        Redis --> Check[Top 10 changed?]
        Check -->|Yes| Pub[PUBLISH leaderboard_updates]
        Check -->|No| Respond
        Pub --> RedisPubSub[(Redis Pub/Sub)]
    end

    RedisPubSub --> Node & OtherNodes[All Other API Nodes]

    style PG fill:#2e8b57,color:white
    style RedisPubSub fill:#c41e3a,color:white
```

## Additional Engineering Notes
- Start with an in-code ActionRegistry (TypeScript map/object) — easy and fast.
- Reserve the right to award 0 points or negative points for suspicious behaviour.
- PostgreSQL is the source of truth – never let Redis diverge. On a cold start, rebuild the sorted set from PostgreSQL if empty.
- Use a single Redis transaction (pipeline) for ZINCRBY + cache check where possible.
- Cache the last known Top 10 JSON for 5–10 s to avoid broadcasting identical data.
- Log full request context (user_id, ip, amount, action_id, idempotency_key) on every rejection.
- All validation logic must be deterministic and testable in isolation.
