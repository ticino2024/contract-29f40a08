# TaskPulse Service Contract

Comprehensive service contract for the TaskPulse collaborative kanban platform that enables teams to manage work via kanban boards, collaborate in real time, receive instant notifications, and gain insights through a project analytics dashboard.

## 1. Service Overview

- **Service Name:** TaskPulse Collaborative Kanban Platform
- **Purpose:** Provide a unified workspace where teams can plan, execute, and monitor work across projects using kanban boards, shared workspaces, and analytics.
- **Business Objectives:**
  - Reduce cycle time for task delivery by 25% via streamlined workflows.
  - Improve team alignment with real-time collaboration and notification center.
  - Offer actionable insights with analytics KPIs (throughput, WIP limits, SLA compliance).
- **Target Users:**
  - Product and engineering teams managing agile sprints.
  - Business operations teams handling recurring workflows.
  - Agencies managing cross-client projects.
- **Core Capabilities:**
  - Multi-board kanban management with custom columns and swimlanes.
  - Team collaboration (mentions, comments, shared documents).
  - Real-time notifications (web, email, push) for assignments and SLA breaches.
  - Analytics dashboard highlighting throughput, lead time, resource load, and forecast metrics.

## 2. Architecture Design

### 2.1 System Architecture Overview

```mermaid
graph TD
    subgraph Client
        WA[React 18 Web App]
        PWA[Service Worker + Push]
    end
    subgraph Edge
        CDN[CloudFront CDN]
        WAF[AWS WAF]
    end
    subgraph Backend
        API[FastAPI 0.111 Service]
        Auth[Auth Service + OPA]
        Workers[Celery 5 Workers]
    end
    subgraph Data
        DB[PostgreSQL 15 Cluster]
        Cache[Redis 7 Cluster]
        Queue[RabbitMQ 3.13]
        Search[OpenSearch 2.11]
    end
    subgraph Analytics
        Stream[Kafka Topic]
        Warehouse[Snowflake]
    end
    subgraph Agent Layer
        Agent[LangChain 0.2 Agent]
        LLM[OpenAI GPT-4.1]
    end

    WA -->|HTTPS| CDN --> WAF --> API
    PWA --> CDN
    API --> Auth
    API --> DB
    API --> Cache
    API --> Queue --> Workers --> DB
    API --> Search
    Workers --> Stream --> Warehouse
    Agent --> API
    Agent --> Search
```

### 2.2 Component Breakdown

| Layer | Responsibilities | Key Services |
| --- | --- | --- |
| Frontend | SPA + PWA; kanban interactions; offline caching; notification UI | React 18, Vite 5, Redux Toolkit, Apollo Client |
| Backend | REST + GraphQL APIs; business rules; background jobs; notifications | FastAPI, PostgreSQL, Redis, RabbitMQ, Celery |
| Agent | Natural-language assistant for creating boards/tasks, insights, summaries | LangChain Agent, OpenAI GPT-4.1, Retrieval Augmentation |

### 2.3 Technology Stack
- **Frontend:** React 18.3, Vite 5, TypeScript 5.5, Tailwind CSS 3.4, Redux Toolkit 2.2, React Query 5.
- **Backend:** Python 3.12, FastAPI 0.111, SQLAlchemy 2.0, Pydantic 2.8, Celery 5.4.
- **Data:** PostgreSQL 15, Redis 7 (cache + session store), OpenSearch 2.11 (search), Snowflake (analytics warehouse).
- **Infrastructure:** AWS EKS (Kubernetes 1.30), AWS RDS for PostgreSQL, Amazon MQ (RabbitMQ), CloudFront, AWS WAF, AWS SES, Firebase Cloud Messaging.
- **Observability:** Prometheus, Grafana, OpenTelemetry collectors, ELK stack for logs.

### 2.4 Data Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant Web as Web/PWA
    participant API as FastAPI
    participant Cache as Redis
    participant DB as PostgreSQL
    participant Worker as Celery Worker
    participant Agent

    User->>Web: Interacts with kanban board
    Web->>API: POST /tasks (JWT)
    API->>Cache: Check board permissions
    API->>DB: Persist task, emit domain events
    API-->>Web: 201 Created + payload
    API->>Worker: Publish notification job
    Worker->>User: Push/Web/email notification
    Web->>Agent: `/agent/compose` for insight
    Agent->>API: Fetch board/task context
    Agent-->>Web: Insight text + action suggestions
```

## 3. Frontend Specifications

- **UI/UX Requirements:**
  - Responsive layouts for desktop (≥1280px) and tablet/mobile (≥768px) using Tailwind.
  - Drag-and-drop kanban with keyboard accessibility (ARIA compliance).
  - Dark/light theme toggle persisted in localStorage.
  - Real-time badge indicators for notifications and SLA breaches.
- **Page Structure & Navigation:**
  - `/login`, `/onboarding`, `/workspace/:workspaceId`, `/board/:boardId`, `/analytics`, `/settings`, `/notifications`.
  - Global left navigation (workspaces, boards, analytics) + top action bar (search, create, notifications, profile).
- **Component Hierarchy:**
  - `AppShell` → `WorkspaceSidebar`, `BoardHeader`, `BoardCanvas`, `AnalyticsPanel`, `NotificationDrawer`.
  - `BoardCanvas` → `Swimlane` → `Column` → `TaskCard` (with subcomponents for checklist, assignee avatars, SLA chips).
- **State Management:**
  - Redux Toolkit slices for `auth`, `workspace`, `board`, `notifications`.
  - React Query for server state caching and optimistic updates of tasks.
  - WebSocket channel for board updates; fallback to Server-Sent Events.
- **API Integration:**
  - REST for CRUD (tasks, boards, teams) via Axios client with interceptors.
  - GraphQL (Apollo) for analytics queries (aggregated metrics and charts).
  - Push notifications integrated with Firebase messaging service worker.
  - Error boundary components display actionable error messages (retry/back to board).

## 4. Backend Specifications

- **API Framework:** FastAPI with modular routers: `auth`, `workspace`, `board`, `task`, `comment`, `notification`, `analytics`, `agent`.
- **Endpoints & Methods:** See Section 7 for tables. FastAPI auto-generates OpenAPI 3.1 spec.
- **Data Models & Relationships:** Section 6 for canonical schema; uses SQLAlchemy ORM with Alembic migrations.
- **Database Schema:** Normalized Postgres schema with partitioned `task_events` table (monthly). UUID primary keys, snake_case columns.
- **Authentication & Authorization:**
  - OAuth 2.1 Authorization Code + PKCE, integrated with corporate IdPs via OpenID Connect.
  - JWT access tokens (15 min) with refresh tokens (30 days). Revocation stored in Redis.
  - RBAC via policy service (OPA) evaluating workspace/board roles (Owner, Admin, Member, Viewer).
- **Caching Strategy:**
  - Redis for session storage, board summaries (`board:{id}:summary`, TTL 60s), and notification feed caching.
  - HTTP response caching via CDN for public assets and analytics snapshot endpoints.
- **Background Jobs:**
  - Celery tasks for notification fan-out, SLA breach detection, recurring analytics recomputation, scheduled exports.
  - Tasks stored in RabbitMQ with dead-letter queue for retries.
- **Business Logic Requirements:**
  - Enforce WIP limits per column; API rejects updates exceeding limit with 422 error.
  - Automatic SLA status transitions (On Track, At Risk, Breached) based on due dates and current status.
  - Event sourcing for task lifecycle in `task_events` to drive analytics.

## 5. Agent Specifications

- **Purpose:** Conversational assistant that creates tasks/boards, summarizes activity, and surfaces risk insights via natural language.
- **Framework:** LangChain 0.2 agent with ReAct prompting, running on a serverless worker (AWS Lambda) calling GPT-4.1.
- **Tools & Integrations:**
  - `TaskAPI` (REST) for CRUD operations.
  - `AnalyticsGraphQL` for performance metrics.
  - `SearchTool` hitting OpenSearch for comments/files.
  - `CalendarTool` (optional integration) for scheduling due dates.
- **Capabilities:**
  - Convert natural language to board structures (columns, WIP limits) and tasks.
  - Summarize last 24h changes, highlight blocked tasks, predict upcoming SLA risks.
  - Provide prescriptive guidance ("shift resources to QA column").
- **Conversation Design:**
  - System prompt enforces RBAC context and asks clarifying questions before taking action.
  - Responses structured with headings (`Summary`, `Actions Taken`, `Next Steps`).
  - Escalation path: if agent cannot act (missing permission) it generates a fallback suggestion.

## 6. Data Models

### 6.1 Entity Overview

| Entity | Description | Key Fields | Relationships | Indexes | Validation |
| --- | --- | --- | --- | --- | --- |
| `Workspace` | Logical container for boards and teams | `id`, `name`, `slug`, `plan_tier` | 1:M boards, users via `workspace_members` | `slug` unique, `plan_tier` check constraint | `name` 3-80 chars, slug lowercase kebab |
| `Board` | Kanban board definition | `id`, `workspace_id`, `title`, `wip_strategy`, `is_archived` | M:1 workspace, 1:M columns/tasks | `(workspace_id, title)` unique | `title` 3-120 chars |
| `Column` | Ordered workflow step | `id`, `board_id`, `title`, `wip_limit`, `order` | M:1 board, 1:M tasks | `(board_id, order)` unique index | `wip_limit` >=0, `title` 2-80 chars |
| `Task` | Work item card | `id`, `board_id`, `column_id`, `title`, `status`, `priority`, `due_at`, `points` | M:1 column, 1:M comments/attachments | GIN index on `tsv_title_description`, partial index for `status='active'` | Title required, `priority` enum, `points` integer >=0 |
| `Comment` | Discussion entry | `id`, `task_id`, `author_id`, `body`, `mentions` | M:1 task, M:1 user | GIN index on `mentions` array | `body` markdown length 1-5000 |
| `Notification` | Delivered alert | `id`, `user_id`, `channel`, `payload`, `status`, `sent_at` | M:1 user | Composite index `(user_id, status)` | `channel` enum (web,email,push) |
| `TaskEvent` | Immutable event log | `id`, `task_id`, `event_type`, `payload`, `occurred_at` | M:1 task | BRIN index on `occurred_at` | `event_type` enum; payload JSON schema |

### 6.2 Schema Definition (excerpt)

```sql
CREATE TABLE task (
  id UUID PRIMARY KEY,
  board_id UUID NOT NULL REFERENCES board(id) ON DELETE CASCADE,
  column_id UUID NOT NULL REFERENCES column(id),
  title VARCHAR(180) NOT NULL,
  description TEXT,
  status task_status NOT NULL DEFAULT 'todo',
  priority task_priority NOT NULL DEFAULT 'medium',
  due_at TIMESTAMPTZ,
  points SMALLINT CHECK (points >= 0),
  assignees UUID[] NOT NULL DEFAULT '{}',
  custom_fields JSONB DEFAULT '{}'::jsonb,
  search_vector tsvector GENERATED ALWAYS AS (
    setweight(to_tsvector('simple', coalesce(title,'')), 'A') ||
    setweight(to_tsvector('simple', coalesce(description,'')), 'B')
  ) STORED
);
CREATE INDEX idx_task_board_column ON task(board_id, column_id);
CREATE INDEX idx_task_search ON task USING GIN(search_vector);
```

- **Validation Rules:** Enforced via Pydantic models on incoming payloads and DB constraints. Examples:
  - `wip_limit <= 100` to avoid unrealistic values.
  - `due_at` must be greater than `created_at`.
  - `plan_tier` in (`free`, `team`, `enterprise`).
- **Indexes:** Partition `task_event` by month + BRIN on timestamp; GIN on `notifications.payload` for filtering; covering indexes for analytics queries (e.g., `(board_id, status, due_at)`).

## 7. API Specifications

### 7.1 REST Endpoint Summary

| Method | Path | Description | Auth | Rate Limit |
| --- | --- | --- | --- | --- |
| `POST` | `/v1/auth/login` | Exchange auth code for tokens | OAuth2 | 20/min per IP |
| `GET` | `/v1/workspaces` | List user workspaces | JWT | 200/min per token |
| `POST` | `/v1/workspaces/{id}/boards` | Create board with columns | JWT + RBAC Owner/Admin | 60/min |
| `GET` | `/v1/boards/{id}` | Fetch board, columns, tasks (paginated) | JWT + workspace membership | 300/min |
| `PATCH` | `/v1/tasks/{id}` | Update task fields, move columns | JWT + board permission | 600/min |
| `POST` | `/v1/tasks/{id}/comments` | Add comment with mentions | JWT | 400/min |
| `GET` | `/v1/notifications` | Fetch notification feed | JWT | 120/min |
| `POST` | `/v1/agent/compose` | Ask agent to act or summarize | JWT + enterprise plan | 40/min |
| `GET` | `/v1/analytics/boards/{id}` | Aggregated metrics | JWT + analytics scope | 100/min |
| `POST` | `/v1/webhooks` | Register external webhook target | JWT + Owner role | 30/min |

### 7.2 Request/Response Schemas

```json
POST /v1/tasks
{
  "board_id": "b8c1...",
  "column_id": "c12f...",
  "title": "Implement OAuth flow",
  "description": "",
  "priority": "high",
  "due_at": "2025-02-15T17:00:00Z",
  "assignees": ["u1", "u2"],
  "custom_fields": {"jira": "ABC-123"}
}
```

```json
201 Created
{
  "id": "t9d3...",
  "status": "todo",
  "sla_state": "on_track",
  "created_at": "2025-01-04T09:13:00Z",
  "links": {
    "self": "/v1/tasks/t9d3...",
    "events": "/v1/tasks/t9d3.../events"
  }
}
```

- **Error Handling:** JSON error envelope `{ "error": { "code": "WIP_LIMIT_EXCEEDED", "message": "Column QA reached WIP limit 6" } }`. All errors include trace ID header `x-request-id` for observability.
- **Status Codes:** 200 OK, 201 Created, 202 Accepted (async jobs), 204 No Content, 400 Validation, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable, 429 Too Many Requests, 500 Server Error.
- **Rate Limiting:** Token bucket per endpoint (see table) plus adaptive per IP at CDN/WAF. Retry-After header exposed when throttled.
- **Pagination:** Cursor-based via `?cursor=` (base64) and `?limit=` (max 200).
- **Webhooks:** Signed via HMAC-SHA256 header `x-taskpulse-signature`; retries with exponential backoff (max 5 attempts).

## 8. Non-Functional Requirements

- **Performance:**
  - P95 board load < 1.2s (cached) and < 2.5s (cold) for 500 tasks.
  - WebSocket updates propagate within 400ms end-to-end.
  - Background analytics recompute within 5 minutes for boards ≤50k tasks.
- **Security:**
  - Zero-trust networking; all services mutually TLS via AWS ACM.
  - Secrets managed with AWS Secrets Manager rotated every 30 days.
  - Data encrypted at rest (KMS) and in transit (TLS 1.3).
  - Audit trails for every admin action stored in immutable S3 bucket (Object Lock).
- **Scalability:**
  - Horizontal pod autoscaling (CPU>65% or custom latency metrics).
  - Read replicas for PostgreSQL; partitioned event tables for >500M rows.
  - Multi-region active-active option using Aurora Global Database for enterprise tier.
- **Availability & Reliability:**
  - Target 99.9% monthly availability with automatic failover.
  - Blue/green deployments via Argo Rollouts with canary + automated rollback on SLO breach.
- **Monitoring & Logging:**
  - OpenTelemetry tracing (frontend + backend) streamed to Jaeger + Grafana Tempo.
  - Structured JSON logs with trace IDs; log retention 30 days (prod), 7 days (staging).
  - Alerting playbooks for P1 (SLO breach), P2 (error budget burn), P3 (non-blocking anomalies).
- **Testing Requirements:**
  - Unit test coverage ≥85% for core services.
  - Contract tests for API (Pact) and WebSocket interactions.
  - E2E smoke tests (Playwright) per deployment plus load tests (k6) before major releases.
  - Agent prompt regression tests verifying tool calls and guardrails.
- **Deployment & Operations:**
  - CI/CD via GitHub Actions → Argo CD promoting to environments (dev → staging → prod).
  - Infrastructure defined with Terraform + Helm charts; drift detection weekly.
  - Runbooks for incident response, data recovery (point-in-time restore), and compliance (SOC 2, ISO 27001).

---
- **Assumptions:** Enterprise customers may require private networking (AWS PrivateLink); analytics warehouse SLA is 1-hour latency. All timelines assume team of 6 engineers + 1 designer + 1 PM.
- **Success Criteria:** Adoption by ≥10 enterprise teams within 6 months, P95 latency targets met, and agent usage drives ≥15% of task creation.
