# معماری هدف اکوسیستم MYD — نسخه 1

تاریخ: 2026-12-22  
وضعیت: baseline معماری فاز یک  
سبک: Hybrid, modular control plane, independent product runtimes

## 1. اصول قطعی

1. محصولات و Runtimeهای فعلی هویت، مخزن، انتشار و چرخه عمر مستقل دارند.
2. یک Control Plane برای هویت، پروژه، Registry، policy، هماهنگی و مشاهده‌پذیری ایجاد می‌شود.
3. اجرای کار در Node محلی یا Runtime ابری انجام می‌شود؛ Control Plane الزاماً محل اجرای کد نیست.
4. ابتدا Modular Monolith برای Core؛ سرویس جدا فقط با نیاز عملیاتی ثابت‌شده.
5. قراردادها مستقل از زبان و پلتفرم و مبتنی بر OpenAPI/JSON Schema هستند.
6. آفلاین باید یک حالت عملیاتی واقعی باشد، نه صرفاً cache UI.
7. امنیت deny-by-default است؛ هر Tool/Process به permission و scope مشخص نیاز دارد.
8. MCP یک adapter مرزی برای اتصال ابزارهای بیرونی است، نه مدل دامنه اصلی MYD.
9. sync با outbox، idempotency و conflict policy انجام می‌شود.
10. هیچ محصولی برای یکپارچگی مجبور به انتقال سورس یا دیتابیس خود نمی‌شود.

## 2. نمای کلان

```mermaid
flowchart TB
  subgraph Clients["Clients"]
    WEB["Web Dashboard"]
    WIN["Windows Node"]
    AND["Android Node"]
    CLI["CLI / Developer Tools"]
  end

  subgraph Control["MYD Control Plane"]
    API["API Gateway"]
    IAM["Identity & Access"]
    REG["Project / Node / Agent / Tool Registry"]
    ORCH["Execution Orchestrator"]
    POLICY["Policy & Approval"]
    MODEL["Model Gateway"]
    EVENT["Event Bus + Outbox"]
    OBS["Audit / Metrics / Traces"]
  end

  subgraph Runtime["Independent Runtime Adapters"]
    AAM["AI-Agent-Manager Adapter"]
    ORK["Orkas Adapter"]
    OC["OpenCode Adapter"]
    SHELL["MYD Shell Process Adapter"]
    GH["GitHub Actions Job Adapter"]
    LOCAL["Local Model Adapter"]
  end

  subgraph Products["Independent MYD Products"]
    CRM["Real Estate CRM"]
    DIVAR["Divar Tools"]
    KARSABT["KarSabt"]
    TTS["Persian TTS"]
    OTHER["Other Products"]
  end

  WEB --> API
  WIN --> API
  AND --> API
  CLI --> API
  API --> IAM
  API --> REG
  API --> ORCH
  ORCH --> POLICY
  ORCH --> AAM
  ORCH --> ORK
  ORCH --> OC
  ORCH --> SHELL
  ORCH --> GH
  ORCH --> LOCAL
  AAM --> MODEL
  ORK --> MODEL
  OC --> MODEL
  EVENT <--> ORCH
  OBS <-- EVENT
  API <--> Products
```

## 3. مرزهای معماری

### Control Plane
- Identity & Access: principal، role، credential references و session.
- Project Registry: شناسه و metadata پروژه؛ مالکیت داده همچنان نزد محصول.
- Node Registry: ثبت دستگاه، capabilities، heartbeat، version و online/offline.
- Agent Registry: تعریف Agent، version، capabilities، runtime adapter.
- Tool Registry: قرارداد ورودی/خروجی، scope، risk class، permission requirement و idempotency.
- Execution Orchestrator: ساخت Execution، dispatch، retry، cancellation و deadline.
- Policy & Approval: ارزیابی permission و ثبت تصمیم انسانی.
- Model Gateway: provider/model routing، health، budget، fallback و redaction.
- Event Bus: انتشار event نسخه‌بندی‌شده و outbox پایدار.
- Observability: audit log، traces، metrics و correlation.

### Execution Plane
- Windows Node: اجرای process و ابزارهای دسکتاپ با policy و sandbox OS.
- Android Node: اجرای محدود و lifecycle-aware؛ بدون فرض دسترسی shell کامل یا daemon دائمی.
- Server Node: workerهای containerized و queue-based.
- Product Runtime: برنامه‌های مستقل که از API/SDK ارتباط می‌گیرند.
- Coding Runtime: OpenCode؛ دارای چرخه توسعه و permission خودش، متصل از طریق adapter.

## 4. فناوری پایه پیشنهادی

| لایه | انتخاب baseline | دلیل |
|---|---|---|
| API | REST + OpenAPI 3.1 | سازگاری میان زبان‌ها و SDK generation |
| Realtime | WebSocket با event envelope مشترک | stream وضعیت و کنترل execution |
| Internal event | Outbox + queue adapter | تحویل قابل بازیابی و idempotent |
| Server DB | PostgreSQL | تراکنش، چندکاربره و registry |
| Local DB | SQLite | offline-first و سبک |
| Contracts | JSON Schema 2020-12 + OpenAPI | validation و تولید SDK |
| Auth | OIDC/OAuth2 برای کاربر، device credentials برای Node | تفکیک user و device identity |
| Secret storage | OS keychain / server secret manager | عدم نگهداری secret در repo یا event |
| Deployment | Docker برای workerهای server | isolation و تکرارپذیری |
| Observability | OpenTelemetry-compatible | trace مشترک میان adapterها |

این‌ها baseline هستند؛ انتخاب نهایی queue و OIDC provider در طراحی اجرایی فاز بعد بر اساس زیرساخت واقعی انجام می‌شود.

## 5. مدل داده دامنه

- **Principal:** کاربر، سرویس یا Node دارای هویت.
- **Project:** واحد سازمان‌دهی و policy؛ لزوماً مالک فایل‌ها نیست.
- **Node:** محیط اجرا با platform، capabilities و اتصال.
- **RuntimeAdapter:** نگاشت قرارداد canonical به Runtime تخصصی.
- **AgentDefinition:** نام، نسخه، capabilities، مدل پیشنهادی و adapter.
- **ToolDefinition:** schema، permission scope، risk class و executor.
- **Execution:** اجرای قابل پیگیری با وضعیت، deadline، idempotency key و parent/child.
- **Approval:** درخواست تصمیم انسانی با actor، action، resource، expiry و audit.
- **Event:** رخداد نسخه‌دار و دارای correlation/causation.
- **Artifact:** خروجی/فایل با content hash و storage reference.
- **ModelProvider:** اتصال Provider با secret reference؛ نه secret خام.

## 6. الگوی Offline-first و Sync

1. Node در حالت آفلاین می‌تواند Execution محلی مجاز، رویدادها و artifactها را در SQLite ثبت کند.
2. هر تغییر محلی یک event با شناسه یکتا و sequence محلی تولید می‌کند.
3. Outbox هنگام اتصال دوباره رویدادها را با idempotency key ارسال می‌کند.
4. سرور deduplicate می‌کند و acknowledgement برمی‌گرداند.
5. conflict بر اساس نوع داده حل می‌شود: تنظیمات با version/ETag، رویدادها append-only، وضعیت Execution با state transition معتبر.
6. داده محصولی بدون قرارداد sync اختصاصی، خودکار به سرور مرکزی کپی نمی‌شود.

## 7. مدل امنیت

- Deny-by-default؛ عدم وجود policy معادل ask/deny، نه allow.
- Permission بر مبنای principal + action + resource + scope + expiry.
- Toolها با حداقل capability اجرا می‌شوند.
- اجرای shell و نوشتن فایل خارج workspace نیازمند approval.
- Secret خام هرگز در prompt log، event، trace یا خروجی Tool ثبت نمی‌شود.
- Sandbox واقعی باید OS/container isolation داشته باشد؛ subprocess و denylist تنها دفاع امنیتی نیست.
- Node دارای credential مستقل و قابل revoke است.
- ارتباط شبکه‌ای TLS؛ credential rotation و audit.
- Tenant/project boundary در query و storage اعمال می‌شود.
- عملیات destructive، publish، deploy، push و migration نیازمند HITL.

## 8. ADRهای فاز یک

### ADR-001 — استقلال مخازن
**تصمیم:** حفظ repoهای محصولی و Runtimeهای موجود.  
**دلیل:** تفاوت زبان، چرخه انتشار، مالکیت و ریسک migration.  
**پیامد:** integration از adapter/API/SDK؛ ادغام فیزیکی فقط با business case و migration plan.

### ADR-002 — Core به‌صورت Modular Monolith
**تصمیم:** Core ابتدا یک برنامه ماژولار با مرزهای داخلی روشن باشد.  
**دلیل:** کاهش هزینه توزیع‌شدگی زودهنگام.  
**پیامد:** ماژول‌ها مستقل تست شوند و dependency direction یک‌طرفه باشد.

### ADR-003 — Runtimeها جایگزین هم نیستند
**تصمیم:** AI-Agent-Manager orchestrator، OpenCode coding runtime، MYD Shell process adapter، Orkas workforce prototype و GitHub Autonomous Agent cloud job adapter باشد.  
**پیامد:** هیچ انتخابی نیازمند حذف Runtime دیگر نیست.

### ADR-004 — Permission Plane واحد
**تصمیم:** permission و approval canonical در Core تعریف شود؛ Runtimeها آن را با adapter enforce کنند.  
**دلیل:** جلوگیری از bypass و ناسازگاری allow/ask/deny.

### ADR-005 — Local-first Hybrid
**تصمیم:** SQLite/outbox در Node و PostgreSQL در Control Plane.  
**پیامد:** قابلیت کار آفلاین و sync قابل بازیابی.

### ADR-006 — MCP در مرز اتصال
**تصمیم:** MCP برای interoperability و اتصال ابزارهای بیرونی استفاده شود؛ مدل داخلی ToolDefinition مستقل از MCP باقی بماند.

## 9. خارج از دامنه
- انتقال کد به مخزن مرکزی.
- ادغام دیتابیس‌های محصولات.
- بازنویسی OpenCode یا Agent Manager.
- انتخاب قطعی Cloud provider یا vendor احراز هویت.
- اجرای command از Control Plane بدون Node policy.
