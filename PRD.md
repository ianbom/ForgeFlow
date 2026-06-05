# PRD — FlowForge

**Project:** FlowForge — Real-Time Multi-Tenant Workflow Orchestration Engine  
**Platform:** Web Dashboard + REST API  
**Backend:** Laravel API  
**Frontend:** React TypeScript  
**Database:** PostgreSQL  
**Queue & Broker:** Laravel Queue + Redis  
**Realtime:** Server-Sent Events (SSE)  
**AI Features:** AI Workflow Builder + AI Failure Analysis  
**Document Version:** 1.0  

---

## 1. Ringkasan Produk

FlowForge adalah platform web yang memungkinkan tim dalam satu tenant/workspace untuk membuat, menjalankan, memantau, dan menganalisis workflow otomatis secara real-time. Workflow didefinisikan sebagai **Directed Acyclic Graph (DAG)** yang terdiri dari beberapa step. Setiap step dapat berupa HTTP call, delay/wait, conditional branch, atau script execution berbasis registered function.

FlowForge dibuat sebagai MVP untuk technical test dengan target membuktikan kemampuan backend orchestration engine, multi-tenant API, real-time monitoring dashboard, database design, DevOps readiness, testing, dan AI-powered enhancement.

Secara konsep, FlowForge adalah versi sederhana dari gabungan:

```text
Zapier + GitHub Actions
```

Produk ini tidak hanya berupa CRUD workflow. Inti produk adalah **workflow engine** yang mampu:

- Menerima workflow definition sebagai DAG.
- Memvalidasi struktur workflow.
- Melakukan topological sort.
- Menjalankan step sesuai dependency.
- Menjalankan step paralel jika memungkinkan.
- Melakukan retry dengan exponential backoff.
- Menghentikan workflow jika melewati global timeout.
- Menampilkan status run dan step secara real-time menggunakan SSE.
- Menyimpan run history, step attempts, dan execution logs.
- Memberikan analisis error menggunakan LLM.
- Membuat draft workflow menggunakan LLM melalui chatbot sederhana satu kali iterasi.

---

## 2. Tujuan Produk

### 2.1 Tujuan Utama

Membangun MVP FlowForge yang dapat digunakan oleh beberapa tenant untuk membuat dan menjalankan workflow otomatis secara aman, terisolasi, dan dapat dimonitor secara real-time.

### 2.2 Tujuan Teknis

- Membuktikan kemampuan desain backend orchestration engine.
- Membuktikan pemahaman DAG validation dan topological sort.
- Membuktikan implementasi queue-based execution dengan Redis.
- Membuktikan multi-tenant isolation dan RBAC.
- Membuktikan monitoring real-time dengan SSE.
- Membuktikan pemodelan data relational untuk workflow versioning dan run records.
- Membuktikan penggunaan AI secara terkontrol untuk workflow generation dan error analysis.
- Membuktikan kesiapan DevOps melalui Docker, CI pipeline, testing, dan dokumentasi.

---

## 3. Scope MVP

### 3.1 In Scope

Fitur yang wajib dibuat dalam MVP:

1. Authentication dan role-based access control.
2. Multi-tenant isolation.
3. Workflow CRUD.
4. Workflow versioning dan rollback.
5. Workflow creation menggunakan Form Builder.
6. AI Workflow Builder satu kali iterasi untuk generate draft workflow.
7. Workflow DAG validation.
8. Topological sort.
9. Workflow execution engine.
10. Step handlers:
    - HTTP step
    - Delay step
    - Condition step
    - Script step berbasis registered function
11. Retry dengan exponential backoff.
12. Global workflow timeout.
13. Manual trigger.
14. Webhook trigger.
15. Scheduled trigger menggunakan cron expression.
16. Run history.
17. Step run detail.
18. Step attempt history.
19. Execution logs.
20. Live monitoring menggunakan SSE.
21. Visual DAG rendering menggunakan React Flow / XYFlow.
22. Health dashboard 24 jam terakhir.
23. AI Failure Analysis.
24. Dockerfile backend.
25. Dockerfile frontend.
26. docker-compose untuk menjalankan stack lokal.
27. CI pipeline.
28. Unit test, integration test, dan minimal satu E2E test.
29. README.md, REVIEW.md, INFRASTRUCTURE.md.
30. Query optimization dengan EXPLAIN plan.
31. Migration strategy.

### 3.2 Out of Scope untuk MVP

Fitur yang tidak wajib untuk MVP:

- GraphQL endpoint.
- Drag-and-drop workflow builder penuh.
- Multi-turn AI chatbot dengan conversation memory.
- Auto-fix workflow menggunakan AI.
- Script execution bebas dari user tanpa sandbox.
- Advanced distributed execution engine seperti Temporal.
- Production-grade observability penuh.
- Billing/subscription tenant.
- Super admin global platform.

---

## 4. User Roles dan Permission

FlowForge memiliki role dalam scope tenant. Role `admin` bukan super admin seluruh platform, melainkan **Tenant Admin**.

### 4.1 Admin

Admin dalam tenant dapat:

- Melihat dashboard tenant.
- Mengelola user dalam tenant.
- Mengubah role user dalam tenant.
- Membuat workflow.
- Mengedit workflow.
- Menghapus/archive workflow.
- Melakukan rollback workflow version.
- Menjalankan workflow.
- Mengatur webhook trigger.
- Mengatur scheduled trigger.
- Melihat run history.
- Melihat logs.
- Menggunakan AI Workflow Builder.
- Menggunakan AI Failure Analysis.

### 4.2 Editor

Editor dalam tenant dapat:

- Melihat dashboard tenant.
- Membuat workflow.
- Mengedit workflow milik tenant yang sama, termasuk workflow yang dibuat editor lain.
- Menjalankan workflow.
- Melakukan rollback workflow version.
- Mengatur webhook dan scheduled trigger jika diberi permission MVP default.
- Melihat run history.
- Melihat logs.
- Menggunakan AI Workflow Builder.
- Menggunakan AI Failure Analysis.

Catatan: Workflow adalah resource milik tenant, bukan milik personal creator. Karena itu Editor B dapat mengedit workflow yang dibuat Editor A selama masih berada dalam tenant yang sama.

### 4.3 Viewer

Viewer dalam tenant dapat:

- Melihat dashboard tenant.
- Melihat workflow.
- Melihat visual DAG.
- Melihat workflow versions.
- Melihat run history.
- Melihat logs.
- Melihat AI Failure Analysis yang sudah dibuat.

Viewer tidak dapat:

- Membuat workflow.
- Mengedit workflow.
- Menghapus workflow.
- Menjalankan workflow.
- Membuat trigger.
- Menggunakan AI Workflow Builder untuk menyimpan draft.
- Mengubah role user.

---

## 5. Multi-Tenant Rules

### 5.1 Definisi Tenant

Tenant adalah workspace/perusahaan/tim yang menggunakan FlowForge.

Contoh:

```text
Tenant A: Toko Online Alpha
Tenant B: Klinik Sehat
Tenant C: PT Gamma
```

Setiap tenant memiliki data sendiri:

- Users
- Workflows
- Workflow versions
- Workflow runs
- Step runs
- Execution logs
- AI generations
- AI analyses
- Webhook triggers
- Scheduled triggers

### 5.2 Aturan Isolasi Data

Semua query resource utama wajib difilter menggunakan `tenant_id`.

Contoh query benar:

```php
Workflow::where('tenant_id', auth()->user()->tenant_id)
    ->where('id', $workflowId)
    ->firstOrFail();
```

Query yang tidak boleh:

```php
Workflow::findOrFail($workflowId);
```

### 5.3 Cross-Tenant Access

User tenant A tidak boleh:

- Melihat workflow tenant B.
- Mengedit workflow tenant B.
- Melihat logs tenant B.
- Membuat run untuk workflow tenant B.
- Mengakses SSE run tenant B.
- Mengakses AI analysis tenant B.

Jika terjadi akses lintas tenant, API harus mengembalikan:

```http
403 Forbidden
```

atau:

```http
404 Not Found
```

Untuk keamanan, `404 Not Found` dapat digunakan agar resource tenant lain tidak terungkap.

---

## 6. Technology Stack

### 6.1 Backend

| Kebutuhan | Teknologi |
|---|---|
| API Framework | Laravel API |
| Auth | Laravel Sanctum / JWT-like token |
| Database | PostgreSQL |
| ORM | Eloquent |
| Queue | Laravel Queue |
| Message Broker | Redis |
| Realtime | SSE endpoint |
| HTTP Client | Laravel HTTP Client / Guzzle |
| AI Client | OpenAI-compatible client / HTTP client |
| Testing | PHPUnit / Pest |
| Migration | Laravel Migration |
| Rate Limiting | Laravel Rate Limiter + Redis |

### 6.2 Frontend

| Kebutuhan | Teknologi |
|---|---|
| Framework | React TypeScript + Vite |
| Routing | React Router DOM |
| API Client | Axios |
| Server State | TanStack Query |
| Form Builder | React Hook Form |
| Schema Validation | Zod |
| UI | Tailwind CSS + shadcn/ui |
| DAG Visualization | @xyflow/react / React Flow |
| Realtime | Native EventSource for SSE |
| Table | TanStack Table / shadcn table |
| Chart | Recharts |
| Toast | Sonner |
| Testing | Vitest + Testing Library |
| E2E | Playwright |

---

## 7. High-Level Architecture

```text
React TypeScript Dashboard
        |
        | REST API + SSE
        v
Laravel API
        |
        | Store tenant, workflow, run, step, logs
        v
PostgreSQL
        |
        | Dispatch workflow execution job
        v
Redis Queue
        |
        v
Laravel Queue Worker
        |
        | Execute DAG steps
        v
HTTP / Delay / Condition / Registered Script
```

### 7.1 Backend Responsibilities

Laravel API bertanggung jawab untuk:

- Authentication.
- Tenant isolation.
- RBAC.
- Workflow CRUD.
- Workflow versioning.
- DAG validation.
- Workflow execution orchestration.
- Queue job dispatch.
- Step execution.
- Retry and timeout handling.
- Run history.
- Logs.
- SSE stream.
- AI Workflow Builder.
- AI Failure Analysis.
- Webhook and scheduled trigger.
- Rate limiting.
- Audit logs.

### 7.2 Frontend Responsibilities

React TypeScript bertanggung jawab untuk:

- Login page.
- Dashboard overview.
- Workflow list.
- Workflow form builder.
- AI workflow builder UI.
- Workflow detail and DAG preview.
- Version history and rollback UI.
- Run history.
- Run detail with SSE live monitoring.
- Execution logs display.
- AI failure analysis panel.
- User management.
- Profile page.

---

## 8. Core User Flows

### 8.1 Login Flow

```text
User membuka login page
    -> User input email/password
    -> Frontend call POST /api/auth/login
    -> Backend validasi credentials
    -> Backend return token/user data
    -> Frontend simpan token
    -> User masuk Dashboard
```

### 8.2 Create Workflow dengan Form Builder

```text
Editor membuka Create Workflow
    -> Mengisi name, description, timeout
    -> Menambah step satu per satu
    -> Memilih step type: HTTP, Delay, Condition, Script
    -> Mengisi config sesuai step type
    -> Memilih depends_on
    -> Frontend generate workflow definition JSON
    -> User klik Validate DAG
    -> Backend validasi schema dan DAG
    -> Frontend menampilkan DAG preview
    -> User klik Save
    -> Backend simpan workflows dan workflow_versions
```

### 8.3 Create Workflow dengan AI Builder

```text
Editor membuka Create Workflow
    -> Masuk tab AI Builder
    -> User menulis prompt natural language
    -> Frontend call POST /api/ai/workflow-builder
    -> Backend kirim prompt ke LLM
    -> LLM menghasilkan workflow definition JSON
    -> Backend validasi hasil AI
    -> Backend simpan generation history di ai_workflow_generations
    -> Frontend menampilkan hasil sebagai draft
    -> User klik Apply to Form Builder
    -> User review dan edit
    -> User klik Save
```

AI Workflow Builder tidak langsung menyimpan workflow ke tabel `workflows`. AI hanya menghasilkan draft yang harus direview user dan divalidasi backend.

### 8.4 Run Workflow Manual

```text
Editor/Admin klik Run Workflow
    -> Frontend call POST /api/workflows/{id}/runs
    -> Backend membuat workflow_runs status pending
    -> Backend dispatch ExecuteWorkflowJob ke Redis Queue
    -> Frontend redirect ke Run Detail
    -> Frontend membuka SSE connection
```

### 8.5 Worker Execution Flow

```text
Queue worker mengambil ExecuteWorkflowJob
    -> Load workflow_run
    -> Load workflow_version.definition
    -> Validate DAG ulang
    -> Update workflow_run menjadi running
    -> Buat step_runs
    -> Jalankan step berdasarkan dependency
    -> Simpan step_run_attempts
    -> Simpan execution_logs
    -> Update step_runs status
    -> Jika semua success, workflow_run success
    -> Jika ada failure dan retry habis, workflow_run failed
    -> Jika melewati timeout, workflow_run timeout
```

### 8.6 Live Monitoring dengan SSE

```text
Frontend membuka GET /api/runs/{run_id}/events?token=sse_token
    -> Backend validasi SSE token dan tenant
    -> SSE endpoint membaca workflow_runs, step_runs, execution_logs
    -> Backend stream event workflow-update setiap 1 detik atau ketika ada perubahan
    -> Frontend update DAG node color dan logs
    -> SSE connection ditutup saat run terminal: success, failed, timeout, cancelled
```

### 8.7 AI Failure Analysis

```text
Workflow gagal
    -> User buka Run Detail
    -> User klik Analyze Failure
    -> Backend mengambil failed step, workflow definition, error message, recent logs
    -> Backend kirim context ke LLM
    -> Backend validasi JSON response dari LLM
    -> Backend simpan hasil ke ai_failure_analyses
    -> Frontend menampilkan diagnosis dan suggested fix
```

---

## 9. Frontend Requirements

### 9.1 Pages

#### 9.1.1 Login Page

Fitur:

- Email input.
- Password input.
- Submit button.
- Error message.
- Redirect ke dashboard setelah login.

#### 9.1.2 Dashboard Page

Menampilkan health panel 24 jam terakhir:

- Total workflows.
- Active workflows.
- Active runs.
- Workflow runs today.
- Success rate last 24h.
- Failure rate last 24h.
- Average execution time last 24h.
- Recent runs.

#### 9.1.3 Workflow List Page

Fitur:

- Tabel workflow.
- Search.
- Filter status active/inactive/archived.
- Pagination.
- Button Create Workflow.
- Button Run.
- Button Detail.
- Button Edit.
- Button Archive/Delete.

#### 9.1.4 Create Workflow Page — Form Builder

Fitur:

- Workflow name.
- Description.
- Timeout seconds.
- Step list.
- Add step.
- Edit step.
- Delete step.
- Duplicate step.
- Select depends_on.
- Step config dynamic form.
- Validate DAG.
- Preview DAG.
- Preview JSON.
- Save workflow.

Step type fields:

HTTP:

- Method.
- URL.
- Headers JSON.
- Body JSON.
- Timeout seconds.
- Optional success condition.

Delay:

- Seconds.

Condition:

- Left path.
- Operator.
- Right value.

Script:

- Registered function name.
- Args JSON.

Retry config:

- Max retries.
- Backoff seconds.

#### 9.1.5 AI Workflow Builder Tab

Fitur:

- Prompt textarea.
- Generate Workflow button.
- Loading state.
- Generated workflow preview.
- Validation result.
- Apply to Form Builder button.
- Error state jika LLM response invalid.

Batasan:

- One-shot prompt.
- Tidak menyimpan chat history.
- Tidak bisa follow-up conversation.
- AI output harus divalidasi backend.

#### 9.1.6 Workflow Detail Page

Fitur:

- Workflow name.
- Description.
- Status.
- Current version.
- Visual DAG.
- JSON definition preview.
- Run Workflow button.
- Edit button.
- Versions button.
- Trigger settings shortcut.

#### 9.1.7 Workflow Versions Page

Fitur:

- List versions.
- Active version badge.
- Version number.
- Created by.
- Created at.
- Change note.
- View definition.
- Rollback button.

#### 9.1.8 Run History Page

Fitur:

- Run table.
- Filter by workflow.
- Filter by status.
- Filter by trigger type.
- Date range filter.
- Pagination.
- Link to Run Detail.

#### 9.1.9 Run Detail Page with SSE

Fitur:

- Workflow run status.
- Trigger type.
- Started at.
- Finished at.
- Duration.
- Visual DAG with live status.
- Step detail panel.
- Attempt history.
- Execution logs.
- AI Failure Analysis button if failed.

Node colors:

| Status | UI Color |
|---|---|
| pending | gray |
| running | blue/yellow |
| success | green |
| failed | red |
| retrying | orange |
| skipped | dark gray |

#### 9.1.10 User Management Page

Role: admin only.

Fitur:

- List users in tenant.
- Create/invite user.
- Change role.
- Deactivate user.

#### 9.1.11 Profile Page

Fitur:

- User name.
- Email.
- Role.
- Tenant.
- Logout button.

---

## 10. Backend Requirements

### 10.1 Authentication

Backend harus menyediakan:

```http
POST /api/auth/login
POST /api/auth/logout
GET  /api/me
```

Jika menggunakan Sanctum, token disimpan di `personal_access_tokens`.

### 10.2 RBAC Middleware

Middleware harus memvalidasi role:

- admin
- editor
- viewer

Contoh:

```text
POST /api/workflows -> admin, editor
GET /api/workflows -> admin, editor, viewer
POST /api/workflows/{id}/runs -> admin, editor
GET /api/runs/{id}/logs -> admin, editor, viewer
```

### 10.3 Tenant Middleware

Semua endpoint resource harus memastikan resource memiliki `tenant_id` yang sama dengan user login.

### 10.4 Workflow Service

Bertanggung jawab untuk:

- Create workflow.
- Update workflow.
- Archive workflow.
- Get workflow detail.
- Get workflow list with pagination/filtering.
- Ensure workflow belongs to current tenant.

### 10.5 Workflow Version Service

Bertanggung jawab untuk:

- Create initial version.
- Create new version on edit.
- Get version history.
- Rollback current version.

Rollback hanya update `workflows.current_version_id`.

### 10.6 DAG Parser Service

Bertanggung jawab untuk:

- Validate workflow schema.
- Validate step id uniqueness.
- Validate allowed step types.
- Validate dependency references.
- Detect cycle.
- Produce topological sort result.

### 10.7 Workflow Executor

Bertanggung jawab untuk:

- Load workflow definition.
- Create step_runs.
- Execute ready steps.
- Respect dependencies.
- Execute parallel where possible.
- Execute sequential where required.
- Track context output per step.
- Handle retry.
- Handle timeout.
- Update status.
- Write logs.

MVP parallel strategy:

- Level-based execution.
- Steps in same dependency level are independent.
- For MVP, can execute same-level steps sequentially with clear trade-off, or dispatch batches for same-level execution.

### 10.8 Step Handlers

#### HTTP Step Handler

Success criteria:

- HTTP status 2xx.
- No timeout.
- Optional success_condition passes.

Failure criteria:

- HTTP status 4xx/5xx.
- Connection error.
- Timeout.
- Success condition failed.

Security validation:

- URL required.
- Method allowed: GET, POST, PUT, PATCH, DELETE.
- Timeout limited.
- Response size limited.
- Block dangerous internal IPs in production design.

#### Delay Step Handler

Success criteria:

- Sleep/wait completes.

Validation:

- seconds required.
- seconds must be positive.
- seconds max 60 for MVP.

#### Condition Step Handler

Success criteria:

- Expression evaluates true.

MVP rule:

- condition true = success.
- condition false = failed.

Allowed operators:

- `==`
- `!=`
- `>`
- `<`
- `>=`
- `<=`

#### Script Step Handler

MVP rule:

- No arbitrary user script execution.
- Only registered functions are allowed.

Example registered function:

- `format_message`
- `extract_order_id`
- `normalize_payload`

### 10.9 Retry Policy

Each step can define:

```json
{
  "max_retries": 3,
  "backoff_seconds": 2
}
```

Backoff formula:

```text
delay = backoff_seconds * (2 ^ attempt_index)
```

Each attempt is saved in `step_run_attempts`.

### 10.10 Global Timeout

Workflow definition includes:

```json
{
  "timeout_seconds": 300
}
```

If workflow exceeds timeout:

- `workflow_runs.status = timeout`
- unfinished `step_runs.status = skipped`
- execution log is created.

---

## 11. Workflow Definition Schema

All workflow creation methods must produce this schema:

```json
{
  "schema_version": "1.0",
  "name": "Order Notification Workflow",
  "timeout_seconds": 300,
  "steps": [
    {
      "id": "fetch_order",
      "name": "Fetch Order",
      "type": "http",
      "depends_on": [],
      "config": {
        "method": "GET",
        "url": "http://backend:8000/api/mock/orders/ORD-123"
      },
      "retry": {
        "max_retries": 3,
        "backoff_seconds": 2
      }
    }
  ]
}
```

### 11.1 Required Workflow Fields

- `schema_version`
- `name`
- `timeout_seconds`
- `steps`

### 11.2 Required Step Fields

- `id`
- `name`
- `type`
- `depends_on`
- `config`
- `retry`

### 11.3 Allowed Step Types

- `http`
- `delay`
- `condition`
- `script`

---

## 12. API Specification

### 12.1 Auth

```http
POST /api/auth/login
POST /api/auth/logout
GET  /api/me
```

### 12.2 Workflows

```http
GET    /api/workflows
POST   /api/workflows
GET    /api/workflows/{workflow_id}
PUT    /api/workflows/{workflow_id}
DELETE /api/workflows/{workflow_id}
POST   /api/workflows/validate
```

### 12.3 Workflow Versions

```http
GET  /api/workflows/{workflow_id}/versions
GET  /api/workflows/{workflow_id}/versions/{version_id}
POST /api/workflows/{workflow_id}/versions/{version_id}/rollback
```

### 12.4 Workflow Runs

```http
POST /api/workflows/{workflow_id}/runs
GET  /api/runs
GET  /api/runs/{run_id}
GET  /api/runs/{run_id}/steps
GET  /api/runs/{run_id}/attempts
GET  /api/runs/{run_id}/logs
```

### 12.5 SSE

```http
POST /api/runs/{run_id}/sse-token
GET  /api/runs/{run_id}/events?token={temporary_token}
```

### 12.6 Webhook Trigger

```http
POST /api/webhooks/{workflow_id}/{secret}
```

### 12.7 Scheduled Trigger

```http
GET    /api/scheduled-triggers
POST   /api/scheduled-triggers
GET    /api/scheduled-triggers/{id}
PUT    /api/scheduled-triggers/{id}
DELETE /api/scheduled-triggers/{id}
```

### 12.8 AI

```http
POST /api/ai/workflow-builder
POST /api/runs/{run_id}/ai-analysis
GET  /api/runs/{run_id}/ai-analysis
```

### 12.9 Health and Metrics

```http
GET /api/health
GET /api/metrics/summary
```

### 12.10 User Management

```http
GET    /api/users
POST   /api/users
GET    /api/users/{user_id}
PUT    /api/users/{user_id}
DELETE /api/users/{user_id}
```

---

## 13. SSE Specification

### 13.1 Event Name

```text
workflow-update
```

### 13.2 Event Payload

```json
{
  "run": {
    "id": "run-uuid",
    "status": "running",
    "started_at": "2026-06-05T10:00:00Z",
    "duration_ms": 5000
  },
  "steps": [
    {
      "step_id": "fetch_order",
      "status": "success",
      "attempt_count": 1,
      "duration_ms": 350
    },
    {
      "step_id": "check_payment",
      "status": "running",
      "attempt_count": 1,
      "duration_ms": null
    }
  ],
  "logs": [
    {
      "level": "info",
      "message": "Step fetch_order succeeded",
      "created_at": "2026-06-05T10:00:01Z"
    }
  ]
}
```

### 13.3 Connection Lifecycle

- Frontend requests temporary token.
- Frontend opens EventSource connection.
- Backend validates token hash, expiry, user, tenant, and run.
- Backend streams updates.
- Backend closes stream after terminal run status.

Terminal statuses:

- success
- failed
- timeout
- cancelled

---

## 14. Database Design

Database follows the revised DBML schema.

### 14.1 Tables

Core tables:

- `tenants`
- `users`
- `workflows`
- `workflow_versions`
- `workflow_runs`
- `step_runs`
- `step_run_attempts`
- `execution_logs`
- `webhook_triggers`
- `scheduled_triggers`
- `ai_workflow_generations`
- `ai_failure_analyses`
- `sse_access_tokens`
- `audit_logs`
- `personal_access_tokens`

### 14.2 Table Responsibilities

#### tenants

Stores tenant/workspace/company data.

#### users

Stores users scoped to tenant with role:

- admin
- editor
- viewer

#### workflows

Stores workflow master data:

- name
- description
- status
- current_version_id
- created_by
- updated_by
- last_run_at

#### workflow_versions

Stores immutable workflow definitions per version.

Field `definition` stores the workflow JSON generated by Form Builder or AI Builder.

#### workflow_runs

Stores each workflow execution record.

#### step_runs

Stores execution state of each step in a workflow run.

#### step_run_attempts

Stores retry attempts for each step.

#### execution_logs

Stores logs for workflow and step execution.

For MVP, logs are stored in PostgreSQL. For production, high-volume logs can be moved to OpenSearch, Loki, ClickHouse, CloudWatch, or append-only object storage.

#### webhook_triggers

Stores webhook trigger configuration and hashed secret.

#### scheduled_triggers

Stores cron-based trigger configuration.

#### ai_workflow_generations

Stores one-shot AI Workflow Builder requests, generated definitions, validation status, token usage, and raw response.

#### ai_failure_analyses

Stores LLM-based diagnosis for failed workflow runs.

#### sse_access_tokens

Stores temporary tokens for SSE connections when Authorization header is not available through native EventSource.

#### audit_logs

Stores important user actions for traceability.

#### personal_access_tokens

Stores Laravel Sanctum tokens if Sanctum is used.

---

## 15. Data Lifecycle

### 15.1 Workflow Creation

```text
User creates workflow
    -> insert workflows
    -> insert workflow_versions version 1
    -> update workflows.current_version_id
    -> insert audit_logs workflow.created
```

### 15.2 Workflow Update

```text
User edits workflow
    -> validate DAG
    -> insert new workflow_versions version N+1
    -> update workflows.current_version_id
    -> update workflows.updated_by
    -> insert audit_logs workflow.updated
```

### 15.3 Workflow Rollback

```text
User chooses older version
    -> update workflows.current_version_id
    -> insert audit_logs workflow.rollback
```

### 15.4 Workflow Run

```text
User triggers workflow
    -> insert workflow_runs pending
    -> dispatch Redis job
    -> worker updates workflow_runs running
    -> worker inserts step_runs
    -> worker inserts step_run_attempts
    -> worker inserts execution_logs
    -> worker updates step_runs
    -> worker updates workflow_runs final status
```

### 15.5 AI Workflow Builder

```text
User sends natural language prompt
    -> backend sends prompt to LLM
    -> backend validates generated definition
    -> insert ai_workflow_generations
    -> frontend applies result to Form Builder
    -> user saves workflow manually
```

### 15.6 AI Failure Analysis

```text
User clicks Analyze Failure
    -> backend collects workflow definition, failed step, error, recent logs
    -> backend sends context to LLM
    -> backend validates LLM JSON output
    -> insert ai_failure_analyses
    -> frontend displays analysis
```

---

## 16. AI Requirements

### 16.1 AI Workflow Builder

Type:

```text
One-shot chatbot
```

Rules:

- No conversation history.
- User submits one prompt.
- LLM returns one workflow definition JSON.
- Backend validates schema and DAG.
- Generated workflow is treated as draft.
- User must review in Form Builder before saving.

Prompt guardrails:

- Return JSON only.
- No markdown.
- Use schema_version 1.0.
- Allowed step types only.
- Unique step IDs.
- No cyclic dependencies.
- Use mock API URLs if user does not provide real API URLs.

Malformed output handling:

- Try JSON parse.
- Validate using backend schema validator.
- Validate DAG.
- If invalid, store status `invalid_output` in `ai_workflow_generations`.
- Return validation errors to frontend.

Token limit handling:

- Limit user prompt length.
- Use concise system prompt.
- Do not include conversation history.
- Store raw response and token usage.

### 16.2 AI Failure Analysis

Input context:

- Workflow definition.
- Failed step.
- Error message.
- Last 20 execution logs.
- Attempt data.

Output schema:

```json
{
  "summary": "short explanation of the failure",
  "root_cause": "most likely cause",
  "suggested_fix": "recommended fix",
  "category": "CONFIGURATION | NETWORK | AUTHENTICATION | CODE | TIMEOUT | UNKNOWN",
  "retry_recommended": true,
  "confidence": "LOW | MEDIUM | HIGH"
}
```

Rules:

- AI suggestions are informational only.
- AI must not automatically modify workflow.
- AI must not automatically retry failed step.
- Backend validates output before saving.

---

## 17. Mock External API for Demo

For demo purposes, FlowForge includes mock external API endpoints.

Example endpoints:

```http
GET  /api/mock/orders/ORD-123
GET  /api/mock/orders/ORD-UNPAID
GET  /api/mock/orders/ORD-ERROR
POST /api/mock/notifications
POST /api/mock/notifications-failed
POST /api/mock/orders/ORD-123/status
```

These endpoints only return static JSON and do not implement real e-commerce logic.

Purpose:

- Demonstrate HTTP step success.
- Demonstrate condition success/failure.
- Demonstrate HTTP error.
- Demonstrate retry.
- Demonstrate logs and AI Failure Analysis.

---

## 18. Non-Functional Requirements

### 18.1 Security

- All inputs validated and sanitized.
- All tenant resources filtered by tenant_id.
- Role-based access enforced on protected endpoints.
- Webhook secrets stored as hash.
- SSE tokens stored as hash.
- Rate limiting on list endpoints and webhook endpoints.
- Arbitrary script execution is not allowed.
- HTTP step must limit timeout and response size.

### 18.2 Performance

- Workflow list and run history must use pagination.
- Health dashboard should query last 24 hours only.
- Run history query must be optimized with composite indexes.
- SSE endpoint should send small payloads and close after terminal status.

### 18.3 Reliability

- Workflow execution must survive request lifecycle by using queue worker.
- Step failure must be recorded.
- Retry attempts must be persisted.
- Workflow timeout must be enforced.
- Logs must be persisted.

### 18.4 Observability

- Store execution logs.
- Store step duration.
- Store workflow duration.
- Store attempt history.
- Store AI analysis and token usage.

---

## 19. Query Optimization Requirement

Required optimization target:

```sql
SELECT *
FROM workflow_runs
WHERE tenant_id = :tenant_id
ORDER BY created_at DESC
LIMIT 20;
```

Index:

```sql
CREATE INDEX idx_workflow_runs_tenant_created
ON workflow_runs(tenant_id, created_at DESC);
```

Expected reasoning:

- Run history is frequently filtered by tenant.
- Run history is displayed newest first.
- Composite index improves query by avoiding full sequential scan.
- EXPLAIN ANALYZE should be included in documentation.

Additional useful indexes:

- `workflow_runs(tenant_id, status, created_at)`
- `execution_logs(workflow_run_id, created_at)`
- `step_runs(workflow_run_id, step_id)`
- `scheduled_triggers(tenant_id, is_active, next_run_at)`

---

## 20. Migration Strategy

Migration order must avoid circular foreign key issues.

Recommended order:

1. Create `tenants`.
2. Create/update `users`.
3. Create `workflows` without FK to `current_version_id` first.
4. Create `workflow_versions`.
5. Alter `workflows`, add FK `current_version_id`.
6. Create `workflow_runs`.
7. Create `step_runs`.
8. Create `step_run_attempts`.
9. Create `execution_logs`.
10. Create `webhook_triggers`.
11. Create `scheduled_triggers`.
12. Create `ai_workflow_generations`.
13. Create `ai_failure_analyses`.
14. Create `sse_access_tokens`.
15. Create `audit_logs`.
16. Create `personal_access_tokens` if using Sanctum.

Safe migration rule:

- Add nullable column first.
- Deploy application support.
- Backfill if needed.
- Add constraint later if safe.

---

## 21. Infrastructure Requirements

### 21.1 Local Development with Docker Compose

`docker-compose.yml` must run:

- Laravel API container.
- Laravel Queue Worker container.
- React frontend container.
- PostgreSQL container.
- Redis container.

### 21.2 Dockerfile

Backend Dockerfile should use multi-stage build where possible.

Frontend Dockerfile should build React TypeScript app.

### 21.3 CI Pipeline

CI pipeline must:

- Install backend dependencies.
- Run backend lint/checks.
- Run backend tests.
- Install frontend dependencies.
- Run frontend lint.
- Run frontend tests.
- Build frontend.
- Build Docker image/artifact.

### 21.4 Production Infrastructure Document

`INFRASTRUCTURE.md` should include AWS/GCP design.

Recommended AWS design:

```text
User
 -> CloudFront
 -> Application Load Balancer
 -> ECS Fargate / EKS
      -> Laravel API Service
      -> Laravel Worker Service
 -> RDS PostgreSQL
 -> ElastiCache Redis
 -> S3/OpenSearch/Loki for log strategy
 -> CloudWatch
 -> Secrets Manager
```

---

## 22. Testing Requirements

### 22.1 Backend Unit Tests

Required:

- DAG parser accepts valid DAG.
- DAG parser rejects duplicate step ID.
- DAG parser rejects missing dependency.
- DAG parser rejects cycle.
- Topological sort returns correct order.
- HTTP step success.
- HTTP step failure.
- Condition step true/false.
- Retry policy.
- Timeout handling.

### 22.2 Backend Integration Tests

Required:

- Login success.
- Workflow create success.
- Workflow validation error returns 422.
- Viewer cannot create workflow.
- Tenant A cannot access tenant B workflow.
- Workflow trigger creates workflow_run.
- Run logs can be retrieved.
- AI generation stores `ai_workflow_generations`.
- AI failure analysis stores `ai_failure_analyses`.

### 22.3 Frontend Tests

Required:

- Login form renders.
- Workflow form builder can add step.
- Form builder generates correct JSON.
- DAG preview renders nodes and edges.
- Run status badge renders correct state.
- AI generated workflow can apply to builder.

### 22.4 E2E Test

Minimum E2E scenario:

```text
Login as editor
    -> Create workflow using form builder
    -> Validate DAG
    -> Save workflow
    -> Trigger workflow
    -> Open run detail
    -> Observe status until success
    -> Verify run history and logs
```

---

## 23. Required Repository Deliverables

Repository must include:

- `README.md`
- `REVIEW.md`
- `INFRASTRUCTURE.md`
- `docker-compose.yml`
- `backend/Dockerfile`
- `frontend/Dockerfile`
- `.github/workflows/ci.yml`
- Laravel migrations
- Backend tests
- Frontend tests
- E2E test
- AI prompts documentation
- EXPLAIN plan documentation

Submission should include:

- GitHub link.
- Video demo.
- AI prompts.

---

## 24. README Requirements

README must include:

- Project overview.
- Tech stack.
- Architecture overview.
- Local setup.
- Docker setup.
- How to run backend.
- How to run frontend.
- How to run worker.
- How to run tests.
- API overview.
- Workflow definition example.
- AI Workflow Builder explanation.
- AI Failure Analysis explanation.
- SSE explanation.
- Database design explanation.
- Query optimization explanation.
- Trade-offs.
- Future improvements.

---

## 25. REVIEW.md Requirements

`REVIEW.md` must contain a self-authored code review for a deliberately flawed snippet.

Review should cover:

- Security issue.
- Input validation issue.
- Tenant isolation issue.
- Error handling issue.
- Test coverage issue.
- Suggested improvements.

---

## 26. Acceptance Criteria

MVP is accepted if:

1. User can login.
2. Tenant isolation works.
3. Admin/Editor/Viewer permissions work.
4. Editor can create workflow using Form Builder.
5. AI Workflow Builder can generate draft workflow.
6. Generated workflow can be applied to Form Builder.
7. Backend validates workflow schema and DAG.
8. Invalid DAG is rejected.
9. Workflow versioning works.
10. Rollback works.
11. Workflow can be triggered manually.
12. Workflow can be triggered via webhook.
13. Scheduled trigger design/implementation exists.
14. Queue worker executes workflow.
15. HTTP, delay, condition, script steps are supported.
16. Retry with exponential backoff works.
17. Global timeout works.
18. Run history is visible.
19. Step attempts are visible.
20. Logs are visible.
21. SSE live monitoring updates step status in frontend.
22. Visual DAG rendering exists.
23. Health panel shows active runs, success/failure rate, and average duration for last 24 hours.
24. Failed workflow can be analyzed using LLM.
25. AI output is validated and stored.
26. Docker compose can run stack locally.
27. CI pipeline exists.
28. Required tests exist.
29. README, REVIEW, INFRASTRUCTURE documents exist.
30. Query optimization is documented with EXPLAIN plan.

---

## 27. Trade-Offs

### 27.1 SSE instead of WebSocket

SSE is used because FlowForge only needs one-way server-to-client updates for workflow monitoring. This reduces complexity and avoids a dedicated WebSocket server.

### 27.2 PostgreSQL for Logs in MVP

Execution logs are stored in PostgreSQL for simplicity. In production, high-volume logs should move to OpenSearch, Loki, ClickHouse, CloudWatch, or append-only object storage.

### 27.3 Form Builder instead of Drag-and-Drop Builder

Form Builder is faster to implement and safer for MVP. Drag-and-drop builder can be added later while still generating the same workflow JSON schema.

### 27.4 AI Workflow Builder as Draft Generator

AI output is not trusted automatically. It is only used to generate a draft that must pass backend validation and user review.

### 27.5 Script Step is Registered Function Only

Arbitrary user script execution is not allowed in MVP due to security risk. Production implementation would require sandboxing.

---

## 28. Future Improvements

Potential future improvements:

- Full drag-and-drop workflow builder.
- GraphQL endpoint.
- Redis Pub/Sub-based SSE instead of DB polling.
- Distributed worker scaling.
- Advanced branch handling for condition steps.
- AI multi-turn workflow refinement.
- Smart scheduling based on historical load.
- OpenSearch/Loki integration for high-volume logs.
- Super admin global portal.
- Workflow templates marketplace.
- Fine-grained workflow ownership and collaborators.
- Secret manager for tenant credentials.

---

## 29. 4-Day Implementation Plan

### Day 1 — Backend Foundation

- Setup Laravel API.
- Setup PostgreSQL and Redis.
- Create migrations.
- Implement auth.
- Implement tenant isolation.
- Implement RBAC.
- Implement workflow CRUD.
- Implement workflow versioning.
- Implement DAG validation.
- Implement topological sort.

### Day 2 — Execution Engine

- Implement queue job.
- Implement workflow executor.
- Implement step handlers.
- Implement retry policy.
- Implement global timeout.
- Implement run records.
- Implement step runs.
- Implement attempts.
- Implement logs.
- Implement mock APIs.

### Day 3 — Frontend and SSE

- Setup React TypeScript.
- Implement layout and routing.
- Implement login.
- Implement dashboard.
- Implement workflow list.
- Implement Form Builder.
- Implement DAG preview.
- Implement run history.
- Implement run detail.
- Implement SSE live monitoring.

### Day 4 — AI, Tests, Docker, Docs

- Implement AI Workflow Builder.
- Implement AI Failure Analysis.
- Add backend tests.
- Add frontend tests.
- Add E2E test.
- Add Dockerfile backend/frontend.
- Add docker-compose.
- Add CI pipeline.
- Add README.md.
- Add REVIEW.md.
- Add INFRASTRUCTURE.md.
- Add query optimization documentation.
- Record video demo.

---

## 30. Appendix — Example Successful Workflow

```json
{
  "schema_version": "1.0",
  "name": "Order Notification Workflow",
  "timeout_seconds": 300,
  "steps": [
    {
      "id": "fetch_order",
      "name": "Fetch Order",
      "type": "http",
      "depends_on": [],
      "config": {
        "method": "GET",
        "url": "http://backend:8000/api/mock/orders/ORD-123"
      },
      "retry": {
        "max_retries": 3,
        "backoff_seconds": 2
      }
    },
    {
      "id": "check_payment",
      "name": "Check Payment",
      "type": "condition",
      "depends_on": ["fetch_order"],
      "config": {
        "left": "fetch_order.body.payment_status",
        "operator": "==",
        "right": "paid"
      },
      "retry": {
        "max_retries": 0,
        "backoff_seconds": 1
      }
    },
    {
      "id": "send_notification",
      "name": "Send Notification",
      "type": "http",
      "depends_on": ["check_payment"],
      "config": {
        "method": "POST",
        "url": "http://backend:8000/api/mock/notifications",
        "body": {
          "message": "Your order has been paid and is being processed."
        }
      },
      "retry": {
        "max_retries": 2,
        "backoff_seconds": 2
      }
    },
    {
      "id": "update_order_status",
      "name": "Update Order Status",
      "type": "http",
      "depends_on": ["send_notification"],
      "config": {
        "method": "POST",
        "url": "http://backend:8000/api/mock/orders/ORD-123/status",
        "body": {
          "status": "processed"
        }
      },
      "retry": {
        "max_retries": 2,
        "backoff_seconds": 2
      }
    }
  ]
}
```

---

## 31. Appendix — AI Prompts

### 31.1 AI Workflow Builder Prompt

```text
You are a workflow generation assistant for FlowForge.

Convert the user's instruction into a valid FlowForge workflow definition.

Rules:
1. Return valid JSON only.
2. Do not include markdown.
3. Do not include explanations.
4. The workflow must be a Directed Acyclic Graph.
5. Each step must have a unique id.
6. Each step must include id, name, type, depends_on, config, and retry.
7. Allowed step types are: http, delay, condition, script.
8. The depends_on field must only reference existing step ids.
9. Do not create cyclic dependencies.
10. Use schema_version "1.0".
11. Use timeout_seconds between 60 and 3600.
12. For HTTP steps, include method and url.
13. For condition steps, include left, operator, and right.
14. For delay steps, include seconds.
15. For script steps, use registered function only.
16. Use safe demo URLs under http://backend:8000/api/mock/* when the user does not provide real API URLs.

User instruction:
{{user_prompt}}

Return JSON using this schema:
{
  "schema_version": "1.0",
  "name": "Workflow name",
  "timeout_seconds": 300,
  "steps": [
    {
      "id": "step_id",
      "name": "Step Name",
      "type": "http | delay | condition | script",
      "depends_on": [],
      "config": {},
      "retry": {
        "max_retries": 3,
        "backoff_seconds": 2
      }
    }
  ]
}
```

### 31.2 AI Failure Analysis Prompt

```text
You are a senior workflow reliability engineer.

Analyze the failed FlowForge workflow execution below.

Your task:
1. Identify the most likely root cause.
2. Explain why the workflow step failed.
3. Suggest a practical fix.
4. Classify the issue as one of: CONFIGURATION, NETWORK, AUTHENTICATION, CODE, TIMEOUT, UNKNOWN.
5. Decide whether retrying the step is recommended.
6. Return valid JSON only.
7. Do not include markdown or explanations outside the JSON.

Workflow Definition:
{{workflow_definition}}

Failed Step:
{{failed_step}}

Error Message:
{{error_message}}

Recent Execution Logs:
{{execution_logs}}

Return JSON using this schema:
{
  "summary": "short explanation of the failure",
  "root_cause": "most likely cause",
  "suggested_fix": "recommended fix",
  "category": "CONFIGURATION | NETWORK | AUTHENTICATION | CODE | TIMEOUT | UNKNOWN",
  "retry_recommended": true,
  "confidence": "LOW | MEDIUM | HIGH"
}
```
