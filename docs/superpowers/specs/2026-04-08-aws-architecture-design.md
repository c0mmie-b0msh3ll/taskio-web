# Taskio — AWS 3-Tier Architecture Design

**Date:** 2026-04-08
**App:** Taskio (Trello-like project management SaaS)
**Stack:** React + Vite (frontend) · Node.js + Express + Socket.io (backend) · MongoDB + Redis (current DB)
**Target:** Production-grade, Multi-AZ, ~thousands of concurrent users

---

## 1. Decisions Summary

| Decision | Choice | Key Reason |
|---|---|---|
| Tier 1 compute | S3 + CloudFront | Static SPA — no server needed |
| Auth | Amazon Cognito | Managed security, native ALB integration |
| Tier 2 compute | ECS Fargate | Persistent WebSocket (Socket.io) support |
| API entry point | ALB + WAF | Native WS sticky sessions, lower latency than API GW |
| Tier 3 primary DB | DynamoDB | AWS-native, replaces MongoDB (non-relational) |
| Tier 3 cache | ElastiCache Redis | Replaces existing Redis + Socket.io pub/sub adapter |
| Availability | Multi-AZ (2 AZs) | Production HA requirement |
| CI/CD | CodePipeline + CodeBuild | AWS-native, native ECS deploy |

---

## 2. Architecture Overview

```
[Web Client]
     │
     ▼
[Route 53] ──────────────────────────────────┐
     │                                        │ api.taskio.com
     │ taskio.com                             ▼
     ▼                               [ALB + WAF] (public subnets)
[CloudFront + WAF]                            │
     │                          ┌─────────────┴──────────────┐
     ▼                          ▼                             ▼
   [S3]                  [ECS Fargate AZ1]           [ECS Fargate AZ2]
(React build)            (private app subnet)        (private app subnet)
                                │                             │
[Cognito User Pool]      ┌──────┴──────┐             ┌───────┴──────┐
(auth tokens)            ▼             ▼             ▼              ▼
                    [DynamoDB]  [ElastiCache]  [DynamoDB]  [ElastiCache]
                    (VPC EP)    Redis primary  (VPC EP)    Redis replica
```

### VPC Subnet Layout

| Subnet Type | Contents | AZs |
|---|---|---|
| Public | ALB, NAT Gateway | AZ1, AZ2 |
| Private App | ECS Fargate tasks | AZ1, AZ2 |
| Private DB | ElastiCache | AZ1, AZ2 |

DynamoDB is a managed service accessed via **Gateway VPC Endpoint** (no NAT needed).

---

## 3. Tier 1 — Presentation & Edge

### Services
- **Route 53** — DNS, health-check-based failover
- **CloudFront** — CDN, HTTPS termination (ACM), edge caching of React bundle
- **WAF (on CloudFront)** — OWASP Top 10 rules, IP rate limiting at edge
- **S3** — private bucket, CloudFront OAC only, stores `vite build` output
- **Amazon Cognito User Pool** — registration, email verification, password reset, JWT issuance
- **ACM** — SSL/TLS certificate for `taskio.com` and `api.taskio.com`

### Frontend Deploy Flow
```
npm run build → upload dist/ to S3 → CloudFront invalidation (/*) → users get new version
```

### Auth Flow
1. User submits credentials on React login page
2. React calls Cognito SDK `initiateAuth` directly (no backend call)
3. Cognito returns `AccessToken` + `IdToken` + `RefreshToken`
4. Tokens stored in `httpOnly` cookies
5. All subsequent API calls carry `AccessToken` cookie
6. ALB validates the JWT signature via Cognito JWKS endpoint — no auth code in Express

---

## 4. Tier 2 — Application Layer (VPC)

### Services
- **ALB** (public subnets) — L7 load balancer, Cognito OIDC authenticator on listener, WAF attached, sticky sessions for WebSockets
- **ECS Fargate** (private app subnets) — runs Dockerized Node.js/Express/Socket.io, 2+ tasks per AZ, Auto Scaling on CPU > 70%
- **NAT Gateway** (x2, one per AZ) — outbound internet for Fargate tasks (Cloudinary, S3, SES, ECR pull)
- **ECR** — private Docker image registry, images tagged by Git commit SHA

### WebSocket Scaling
Socket.io requires a Redis adapter when running multiple Fargate tasks:
```js
// server.js addition
import { createAdapter } from '@socket.io/redis-adapter'
const pubClient = redisClientInstance
const subClient = pubClient.duplicate()
io.adapter(createAdapter(pubClient, subClient))
```
ALB sticky sessions (duration-based) ensure a client's WebSocket upgrade remains on one task for its lifetime. Redis pub/sub broadcasts events across all tasks to all connected clients.

### ECS Task Definition (summary)
- CPU: 512 vCPU | Memory: 1024 MB (scale up as needed)
- Secrets: injected from Secrets Manager at startup
- Log driver: `awslogs` → CloudWatch Logs
- Health check: `GET /v1/status` → 200

---

## 5. Tier 3 — Data Layer

### DynamoDB (replaces MongoDB)

**Design:** Multi-table (one table per MongoDB collection — 22 tables). Matches existing domain model, avoids single-table complexity.

**Key migrations:**
| MongoDB | DynamoDB Equivalent |
|---|---|
| `_id` (ObjectId) | `id` (String, Partition Key) |
| `$lookup` (join) | GSI query + application-side join |
| Collection indexes | GSIs |
| `find({ boardId })` | GSI on `boardId` |

**Critical GSIs needed:**
- `boards` table: GSI on `workspaceId`
- `columns` table: GSI on `boardId`
- `cards` table: GSI on `boardId`, GSI on `columnId`
- `boardMembers` table: GSI on `boardId`, GSI on `workspaceMemberId`
- `invitations` table: GSI on `inviteeId`
- `activityLogs` table: GSI on `boardId`
- `subscriptions` table: GSI on `workspaceId`

**Capacity:** On-demand (pay-per-request) — auto-scales with zero provisioning.

**Access:** Via Gateway VPC Endpoint — traffic never leaves AWS network, no NAT cost.

### ElastiCache Redis (replaces self-managed Redis)

**Cluster:** 1 primary (AZ1) + 1 replica (AZ2). Automatic failover in ~30s.

**Uses:**
1. API response caching — user sessions, board data, permissions (TTL-based)
2. Socket.io Redis Adapter pub/sub — event broadcast across Fargate tasks

---

## 6. CI/CD Pipeline

```
GitHub (push to main)
    │
    ▼
CodePipeline — Source Stage
    │
    ▼
CodeBuild — Build Stage
  - npm install
  - npm run build (Babel transpile)
  - docker build -t taskio-api .
  - docker push → ECR (tagged: :latest + :$GIT_SHA)
  - write imagedefinitions.json
    │
    ▼
CodePipeline — Deploy Stage
  - ECS rolling update (min 50% healthy, max 200%)
  - New tasks start → health check passes → old tasks drain + terminate
  - Zero downtime deployment ✅
```

---

## 7. Supporting Services

| Service | Role |
|---|---|
| CloudWatch Logs | ECS task stdout/stderr streams |
| CloudWatch Alarms | CPU > 80%, DynamoDB throttle, ALB 5xx rate, ElastiCache evictions |
| Secrets Manager | CLOUDINARY_KEY, REDIS_PASSWORD, MONGODB_URI (transition), SES creds |
| IAM | ECS task execution role (ECR pull, Secrets Manager read, CloudWatch write) |
| S3 (uploads) | Existing S3 file upload via presigned URLs — unchanged |
| Cloudinary | Existing media CDN — unchanged |
| SES | Email delivery via Cognito triggers (verification, password reset) |

---

## 8. Diagrams

All diagrams are in `.superpowers/brainstorm/` (visual companion session):
- `aws-architecture.html` — Full 3-tier AWS architecture
- `er-diagram.html` — Entity Relationship Diagram (22 entities)
- `usecase-diagram.html` — Use Case Diagram (34 use cases, 3 actors)
- `sequence-diagrams.html` — 4 sequence flows (auth, card CRUD, Socket.io, S3 upload)
- `defense-prep.html` — Defense Q&A, component guide, caveats

---

## 9. Known Caveats & Mitigations

### 1. DynamoDB Migration Complexity
**Risk:** MongoDB uses flexible `$lookup` aggregations not available in DynamoDB.
**Mitigation:** Access pattern analysis before schema design. Multi-table design mirrors existing structure. GSIs cover all main query patterns. AWS DMS for initial data migration.

### 2. Cognito Auth Refactor
**Risk:** Auth is tightly coupled in backend and frontend.
**Mitigation:** Bounded scope — auth routes removed, `auth.middleware.js` updated to JWKS verification, frontend switches to Cognito SDK. 12 other API route groups untouched.

### 3. Socket.io Multi-Task Coordination
**Risk:** Without Redis adapter, real-time events silently fail under multi-task load.
**Mitigation:** Add `@socket.io/redis-adapter` (~10 lines in `server.js`). ElastiCache already in architecture for this purpose.

### 4. NAT Gateway Cost
**Risk:** 2x NAT Gateway = ~$64/mo fixed + data transfer fees.
**Mitigation:** VPC Endpoints for DynamoDB, S3, ECR eliminate most NAT data transfer. Cost is predictable and justified for Multi-AZ HA.

### 5. No Built-in API Throttling (no API Gateway)
**Risk:** ALB does not have per-route throttling natively.
**Mitigation:** WAF rate rules for IP-level limiting. Redis-based middleware for per-user throttling in Express.

---

## 10. AWS Well-Architected Framework Compliance

| Pillar | Score | Key Evidence |
|---|---|---|
| Operational Excellence | 9/10 | CodePipeline CI/CD, CloudWatch alarms, Fargate managed runtime, Secrets Manager |
| Security | 9.5/10 | Cognito managed auth, WAF OWASP rules, VPC private subnets, IAM least privilege, DynamoDB VPC Endpoint |
| Reliability | 9/10 | Multi-AZ all tiers, ALB health checks, DynamoDB 99.999% SLA, ECS Auto Scaling, NAT GW × 2 |
| Performance Efficiency | 8.5/10 | CloudFront edge CDN, ElastiCache sub-ms cache, DynamoDB on-demand, Socket.io Redis adapter |
| Cost Optimization | 8.5/10 | Fargate pay-per-task, DynamoDB pay-per-request, S3 static hosting, VPC endpoint eliminates NAT DB costs |
| Sustainability | 8/10 | Fargate shared fleet, auto-scaling eliminates idle waste, managed services at AWS scale |

### Pillar Details

**1. Operational Excellence** — Every `git push` triggers CodePipeline: build → ECR push → ECS rolling deploy with zero manual steps. CloudWatch streams all container logs and fires alarms before users notice issues. Fargate eliminates OS patching and SSH access entirely.

**2. Security** — Defense-in-depth: WAF blocks OWASP Top 10 at the ALB; Cognito removes custom auth attack surface; ECS and data tiers are in private subnets with no direct internet access; DynamoDB traffic stays on AWS's private backbone via VPC Gateway Endpoint; all secrets live in Secrets Manager, never in code.

**3. Reliability** — Multi-AZ deployment across all three tiers. If an AZ fails: ALB reroutes within seconds, ElastiCache promotes the replica, DynamoDB continues serving from its other replicas. ECS Auto Scaling ensures capacity keeps pace with load. Minimum 2 tasks (one per AZ) as a floor.

**4. Performance Efficiency** — CloudFront delivers the React app from 400+ edge PoPs. ElastiCache absorbs repetitive DynamoDB reads with sub-millisecond latency. DynamoDB on-demand handles any request volume without pre-warming. Socket.io Redis adapter provides O(1) real-time broadcast across all Fargate tasks.

**5. Cost Optimization** — No persistent compute cost: Fargate tasks billed per second, DynamoDB billed per request, S3 frontend costs pennies per month. DynamoDB VPC Endpoint eliminates NAT data transfer fees on DB traffic. ElastiCache hit rate directly reduces DynamoDB read costs. Known trade-off: 2× NAT Gateway for HA is a fixed ~$64/mo cost, justified by Multi-AZ requirement.

**6. Sustainability** — Fargate bins tasks onto AWS's highly-utilized shared fleet (higher hardware density = less energy per workload vs dedicated EC2). Auto Scaling ensures zero idle resources at off-peak hours. All managed services (DynamoDB, ElastiCache) run at AWS's data center efficiency scale. CloudFront edge caching reduces origin compute per request. Further improvement: migrate ECS tasks to Graviton (ARM) processors for 20% better performance-per-watt.

---

## 11. What Does NOT Change

- Express route handlers and business logic — unchanged
- S3 file upload flow (presigned URLs) — unchanged
- Cloudinary media CDN — unchanged
- Socket.io event names and payloads — unchanged
- Frontend React components and Redux state — unchanged
- Joi validation schemas — unchanged
