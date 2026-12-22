# قراردادهای یکپارچه MYD — نسخه 1

تاریخ: 2026-12-22  
وضعیت: قرارداد پایه فاز یک  
قالب: JSON over REST/WebSocket، schema versioned

## 1. قواعد عمومی

- تمام APIها زیر `/api/v1` هستند.
- شناسه‌ها UUID/ULID یا شناسه پایدار موجود محصول‌اند؛ نام نمایشی شناسه نیست.
- زمان‌ها UTC با RFC 3339 و پسوند Z.
- تمام mutationها در صورت امکان `Idempotency-Key` می‌پذیرند.
- تمام پاسخ‌های خطا از envelope مشترک استفاده می‌کنند.
- pagination با `cursor` انجام می‌شود.
- breaking change فقط در major version جدید.
- unknown fieldها در ورودی‌های توسعه‌پذیر نادیده گرفته نمی‌شوند مگر schema صریحاً اجازه دهد.
- secretها فقط با `secret_ref` معرفی می‌شوند؛ مقدار خام ممنوع است.

## 2. Error Envelope

```json
{
  "error": {
    "code": "PERMISSION_DENIED",
    "message": "Action is not allowed",
    "details": {},
    "correlation_id": "01J...",
    "retryable": false
  }
}
```

کدهای پایه: `VALIDATION_ERROR`, `UNAUTHENTICATED`, `PERMISSION_DENIED`, `NOT_FOUND`, `CONFLICT`, `RATE_LIMITED`, `RUNTIME_UNAVAILABLE`, `TIMEOUT`, `CANCELLED`, `INTERNAL_ERROR`.

## 3. Principal و Node

```json
{
  "id": "principal_01J...",
  "type": "user",
  "display_name": "Operator",
  "tenant_id": "tenant_01J...",
  "roles": ["owner"],
  "status": "active"
}
```

```json
{
  "node_id": "node_01J...",
  "platform": "windows",
  "architecture": "x64",
  "agent_version": "0.1.0",
  "capabilities": ["process.exec", "filesystem.read", "filesystem.write"],
  "runtime_adapters": ["myd-shell"],
  "connectivity": "online",
  "last_seen_at": "2026-12-22T08:00:00Z"
}
```

Node typeهای baseline: `windows`, `android`, `linux`, `server`, `web`.

## 4. AgentDefinition

```json
{
  "agent_id": "agent_01J...",
  "name": "developer",
  "version": "1.0.0",
  "description": "Software development agent",
  "runtime": {
    "adapter_id": "ai-agent-manager",
    "runtime_agent_id": "developer"
  },
  "capabilities": ["code.read", "code.edit", "test.run"],
  "model_policy": {
    "preferred_provider": "local",
    "preferred_model": "qwen-coder",
    "allow_cloud_fallback": false
  },
  "status": "enabled"
}
```

مدل و provider در policy قابل override هستند؛ adapter نباید capability اعلام‌نشده را اجرا کند.

## 5. ToolDefinition

```json
{
  "tool_id": "tool_01J...",
  "name": "filesystem.read",
  "version": "1.0.0",
  "description": "Read a file inside an allowed workspace",
  "input_schema": {
    "type": "object",
    "properties": {
      "workspace_id": {"type": "string"},
      "path": {"type": "string"}
    },
    "required": ["workspace_id", "path"],
    "additionalProperties": false
  },
  "output_schema": {
    "type": "object",
    "properties": {
      "content": {"type": "string"},
      "content_hash": {"type": "string"}
    },
    "required": ["content", "content_hash"],
    "additionalProperties": false
  },
  "permissions": [
    {"action": "filesystem.read", "resource": "workspace:{workspace_id}/**"}
  ],
  "risk": "low",
  "execution": {"mode": "node", "timeout_ms": 10000},
  "idempotent": true
}
```

نام Tool باید namespace داشته باشد؛ ورودی و خروجی schema-versioned است. اجرای Tool فقط از مسیر Policy Engine مجاز است؛ metadata مثل `requiresPermission` به‌تنهایی enforcement نیست.

## 6. Permission و Approval

```json
{
  "principal_id": "principal_01J...",
  "action": "process.exec",
  "resource": "node:node_01J.../workspace:ws_01J...",
  "effect": "ask",
  "constraints": {
    "max_duration_ms": 120000,
    "network": false,
    "allowed_executables": ["git", "python", "npm"]
  },
  "expires_at": "2026-12-22T09:00:00Z"
}
```

Effectهای مجاز: `allow`, `ask`, `deny`. اولویت مؤثر: deny > ask > allow؛ نبود rule به `ask` منتهی می‌شود. Approval باید یک درخواست مشخص و محدود به action/resource/payload hash باشد؛ مجوز دائمی عمومی ممنوع.

```json
{
  "approval_id": "approval_01J...",
  "execution_id": "exec_01J...",
  "action": "process.exec",
  "resource": "node:node_01J.../workspace:ws_01J...",
  "payload_hash": "sha256:...",
  "status": "pending",
  "expires_at": "2026-12-22T09:00:00Z",
  "decided_by": null
}
```

## 7. Execution

```json
{
  "execution_id": "exec_01J...",
  "project_id": "project_01J...",
  "agent_id": "agent_01J...",
  "node_id": "node_01J...",
  "runtime_adapter": "myd-shell",
  "input": {"task": "Run unit tests"},
  "status": "queued",
  "priority": "normal",
  "deadline_at": "2026-12-22T09:10:00Z",
  "idempotency_key": "client-generated-unique-key",
  "parent_execution_id": null,
  "created_at": "2026-12-22T08:00:00Z"
}
```

State machine:
`queued -> dispatched -> running -> (waiting_approval | completed | failed | cancelled | timed_out)`.
از terminal state خروجی مجاز نیست. retry یک execution جدید با `parent_execution_id` یا attempt ثبت‌شده است؛ تاریخچه overwrite نمی‌شود.

## 8. Event Envelope

```json
{
  "event_id": "evt_01J...",
  "event_type": "execution.status_changed",
  "schema_version": "1.0",
  "tenant_id": "tenant_01J...",
  "project_id": "project_01J...",
  "aggregate_type": "execution",
  "aggregate_id": "exec_01J...",
  "sequence": 12,
  "occurred_at": "2026-12-22T08:01:00Z",
  "correlation_id": "corr_01J...",
  "causation_id": "evt_01J_PREVIOUS",
  "producer": "node:node_01J...",
  "payload": {
    "from": "dispatched",
    "to": "running"
  }
}
```

Eventها append-only هستند. مصرف‌کننده باید duplicate-safe باشد و sequence gap را تشخیص دهد. Secret و محتوای حساس نباید در event قرار گیرد؛ به artifact reference یا redacted summary تبدیل شود.

## 9. ModelRequest

```json
{
  "request_id": "modelreq_01J...",
  "task_type": "coding",
  "messages": [{"role": "user", "content": "Explain this test failure"}],
  "routing": {
    "preferred_provider": "ollama",
    "preferred_model": "qwen2.5-coder",
    "allow_fallback": false
  },
  "limits": {
    "max_tokens": 4096,
    "max_cost_usd": 0,
    "timeout_ms": 60000
  },
  "privacy": {
    "data_classification": "local",
    "allow_cloud": false
  }
}
```

Gateway باید privacy policy را قبل از انتخاب provider enforce کند؛ fallback به cloud در حالت local-only ممنوع است.

## 10. REST API baseline

| Method | Path | مسئولیت |
|---|---|---|
| POST | /api/v1/nodes/register | ثبت Node |
| POST | /api/v1/nodes/{id}/heartbeat | heartbeat و capabilities |
| GET | /api/v1/projects | فهرست پروژه‌ها |
| POST | /api/v1/projects | ایجاد metadata پروژه |
| GET | /api/v1/agents | Registry عامل‌ها |
| POST | /api/v1/agents | ثبت تعریف Agent |
| GET | /api/v1/tools | فهرست ToolDefinition |
| POST | /api/v1/executions | ایجاد Execution |
| GET | /api/v1/executions/{id} | مشاهده وضعیت |
| POST | /api/v1/executions/{id}/cancel | لغو Execution |
| GET | /api/v1/approvals/pending | approvalهای منتظر |
| POST | /api/v1/approvals/{id}/decision | تصمیم انسانی |
| POST | /api/v1/models/complete | درخواست مدل |
| GET | /api/v1/events/stream | WebSocket event stream |

## 11. Adapter Contract

هر Runtime Adapter باید این عملیات را پیاده کند:
- `capabilities()`
- `health()`
- `submit(execution)`
- `getStatus(execution_id)`
- `cancel(execution_id)`
- `normalizeEvent(native_event)`
- `mapError(native_error)`

Adapter موظف است:
- permission را پیش از side effect enforce کند یا تصمیم signed policy را از Core دریافت کند؛
- correlation_id و execution_id را حفظ کند؛
- retry را idempotent کند؛
- خروجی/خطا را به schema canonical تبدیل کند؛
- قابلیت‌هایی را که واقعاً پشتیبانی نمی‌کند اعلام نکند؛
- secretها را از log و event حذف کند.

## 12. Compatibility و پذیرش
- schemaها در `contracts/v1` نسخه‌بندی می‌شوند.
- تست contract برای هر Adapter شامل valid/invalid payload، unknown field، permission denied، timeout، cancellation، duplicate event، retry و error mapping است.
- هر تغییر breaking در نسخه major؛ افزودن فیلد اختیاری در minor.
- API و event schema باید در CI validate شوند.
