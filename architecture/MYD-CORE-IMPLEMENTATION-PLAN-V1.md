# مشخصات اجرایی MYD Core و Registry — فاز دو، نسخه ۱

تاریخ: 2026-12-22  
وضعیت: پیاده‌سازی baseline تکمیل‌شده؛ پذیرش انتشار و hardening در جریان  
مرجع: IDEA-0043، معماری هدف v1 و قراردادهای canonical v1

## 1. هدف و مرز فاز

ساخت اولین نسخه قابل‌اجرای MYD Core به‌صورت Modular Monolith. این نسخه فقط Control Plane پایه را فراهم می‌کند و شامل پنج زیرسامانه است:

1. Identity Core
2. Project Registry
3. Configuration Manager
4. Module Registry
5. Shared Storage

موارد زیر خارج از دامنه فاز دو هستند: اجرای Process/Tool، Agent Orchestration، Model Gateway، Node Agent، Workflow Engine، داشبورد و مهاجرت داده محصولات. این قابلیت‌ها در فازهای بعدی متصل می‌شوند.

## 2. تصمیم‌های اجرایی

| موضوع | تصمیم فاز دو |
|---|---|
| مخزن | مخزن مستقل `myd-core`؛ نباید داخل idea-hub یا repo محصولی ساخته شود |
| معماری | Modular Monolith با مرزهای package و وابستگی یک‌طرفه |
| زبان/API | Python 3.12+، FastAPI، Pydantic v2 |
| Persistence | SQLAlchemy 2؛ SQLite برای local/dev، PostgreSQL برای server |
| Migration | Alembic |
| قرارداد | REST زیر `/api/v1`، OpenAPI 3.1، JSON Schema |
| تست | pytest، تست API و تست جداسازی tenant |
| پیکربندی | متغیر محیطی + فایل محلی خارج از Git؛ secret فقط از secret reference |
| شناسه | UUID؛ زمان UTC/RFC 3339 |
| استقرار | اجرای محلی ساده؛ containerization پایه برای سرور |

انتخاب Python صرفاً برای Core Control Plane است و Runtimeهای مستقل با زبان فعلی خود باقی می‌مانند.

## 3. ساختار پیشنهادی مخزن

```text
myd-core/
  pyproject.toml
  README.md
  LICENSE
  .env.example
  .gitignore
  alembic.ini
  migrations/
  src/myd_core/
    app.py
    api/
      v1/
        router.py
        health.py
        identity.py
        projects.py
        configurations.py
        modules.py
        storage.py
    core/
      settings.py
      errors.py
      ids.py
      time.py
      security.py
      dependencies.py
    identity/
      models.py
      schemas.py
      service.py
      repository.py
    projects/
      models.py
      schemas.py
      service.py
      repository.py
    configuration/
      models.py
      schemas.py
      service.py
      repository.py
    modules/
      models.py
      schemas.py
      service.py
      repository.py
    storage/
      models.py
      schemas.py
      service.py
      repository.py
      backends/
        local.py
    database/
      base.py
      session.py
      migrations/
  tests/
    unit/
    integration/
    security/
  docs/
    architecture.md
    api.md
    threat-model.md
  .github/workflows/ci.yml
```

## 4. مدل دامنه و قواعد داده

### 4.1 Identity Core

- `Tenant`: مرز جداسازی داده و مالکیت.
- `Principal`: کاربر یا سرویس؛ فیلدهای پایه id، tenant_id، type، display_name، status و timestamps.
- `Role` و `PrincipalRole`: نقش‌های قابل توسعه با scope محدود به tenant.
- `Credential`: فقط hash/metadata؛ token خام فقط یک‌بار هنگام صدور نمایش داده می‌شود.
- `Session`: انقضا، لغو، زمان آخرین استفاده و principal مرتبط.

قواعد امنیتی:
- تمام endpointهای غیرعمومی احراز هویت اجباری دارند؛ نبود کلید یا تنظیم امنیتی باید fail-closed باشد.
- هیچ کاربر یا رمز عبور پیش‌فرض در کد/seed production وجود ندارد.
- password hashing با الگوریتم استاندارد و پارامترهای قابل ارتقا؛ token با CSPRNG و hash امن ذخیره شود.
- role به‌تنهایی جایگزین کنترل tenant/resource نیست.
- حساب bootstrap فقط از فرمان محلی صریح و امن ایجاد می‌شود و credential در log چاپ نمی‌شود.

### 4.2 Project Registry

- هر Project دارای tenant_id، slug یکتا در tenant، name، description، status و metadata نسخه‌بندی‌شده است.
- مالکیت فایل‌ها و داده‌های محصولی به Core منتقل نمی‌شود.
- هر query و mutation باید tenant context را enforce کند.
- حذف پروژه در فاز دو soft-delete است؛ حذف فیزیکی خارج از دامنه.

### 4.3 Configuration Manager

- تنظیمات در scopeهای system، tenant و project تعریف می‌شوند.
- هر تغییر نسخه monotonic، updated_at و updated_by دارد.
- خواندن تنظیمات secret فقط metadata/secret_ref را برمی‌گرداند؛ مقدار secret از API عمومی بازگردانده نمی‌شود.
- update با If-Match/ETag یا expected_version انجام می‌شود تا lost update رخ ندهد.
- precedence: project > tenant > system؛ تنظیمات ممنوع/غیرقابل override باید در schema مشخص شوند.

### 4.4 Module Registry

هر Module manifest شامل:
- module_id پایدار، name، version و description
- publisher و license metadata
- api_compatibility و schema_version
- capabilities اعلام‌شده
- dependencies و constraints
- lifecycle status: draft، enabled، disabled، deprecated
- manifest_hash و timestamps

ثبت Module به‌معنای اجازه اجرای capability نیست. هیچ کدی در فاز دو از Registry اجرا نمی‌شود. فعال‌سازی capability در آینده نیازمند policy و approval مستقل است.

### 4.5 Shared Storage

- فایل‌ها به‌صورت content-addressed با SHA-256 ذخیره می‌شوند.
- metadata شامل object_id، tenant_id، project_id اختیاری، content_hash، size، media_type، storage_key، created_by و created_at است.
- namespace فیزیکی tenant جداست؛ path traversal و overwrite ناخواسته ممنوع.
- API فاز دو upload/download محدود، metadata، hash verification و delete نرم را فراهم می‌کند.
- فایل‌ها به‌صورت عمومی serve نمی‌شوند؛ هر درخواست نیازمند auth و tenant authorization است.
- secret و credential نباید در Shared Storage به‌عنوان config عادی ذخیره شوند.

## 5. API پایه

تمام مسیرها زیر `/api/v1` هستند.

| Method | Path | هدف |
|---|---|---|
| GET | `/health/live` | سلامت process |
| GET | `/health/ready` | آمادگی DB و storage |
| GET/POST | `/principals` | فهرست/ایجاد principal در tenant |
| GET/PATCH | `/principals/{id}` | مشاهده/به‌روزرسانی principal |
| POST | `/sessions` | ایجاد session پس از احراز هویت |
| POST | `/sessions/revoke` | لغو session/token |
| GET/POST | `/projects` | فهرست/ایجاد project |
| GET/PATCH | `/projects/{id}` | مشاهده/به‌روزرسانی project |
| GET/PUT | `/projects/{id}/config/{key}` | خواندن/نسخه‌گذاری config |
| GET/POST | `/modules` | فهرست/ثبت manifest |
| GET/PATCH | `/modules/{id}` | مشاهده/تغییر lifecycle |
| POST | `/storage/objects` | بارگذاری object |
| GET | `/storage/objects/{id}` | metadata/download مجاز |
| DELETE | `/storage/objects/{id}` | حذف نرم object |

تمام خطاها از Error Envelope قراردادهای MYD پیروی می‌کنند. mutationها باید در endpointهای قابل retry از `Idempotency-Key` پشتیبانی کنند. pagination مبتنی بر cursor است.

## 6. اصول tenant isolation

- tenant_id از token/session معتبر استخراج می‌شود؛ از body درخواست به‌عنوان مرجع اعتماد پذیرفته نمی‌شود.
- repository methodهای دامنه‌ای بدون tenant context قابل فراخوانی نیستند.
- شناسه حدس‌زده‌شده متعلق به tenant دیگر باید مانند NOT_FOUND پاسخ داده شود تا وجود resource افشا نشود.
- تست امنیتی برای GET، PATCH، DELETE، config و storage cross-tenant الزامی است.
- عملیات system-level فقط از principal نوع service با scope صریح قابل انجام است.

## 7. ترتیب پیاده‌سازی داخل فاز دو

1. Bootstrap مخزن، dependency pinning، CI و تنظیمات
2. Database base، مدل Tenant/Principal و Identity Core
3. Project Registry و tenant isolation
4. Configuration Manager و optimistic concurrency
5. Module Registry و manifest validation
6. Shared Storage local backend و hash verification
7. API/OpenAPI، error envelope، pagination و idempotency
8. تست‌های unit/integration/security و migrations
9. README، threat model، راهنمای اجرا و release 0.1.0

هر مرحله باید تست شود؛ شکست باید قبل از رفتن به مرحله بعد اصلاح شود.

## 8. معیار پذیرش فاز دو

- [ ] مخزن مستقل `myd-core` ایجاد و به IDEA-0043 متصل شده باشد.
- [ ] نصب clean و اجرای محلی از روی README ممکن باشد.
- [ ] SQLite با migration از صفر آماده شود؛ PostgreSQL با همان مدل‌ها قابل پیکربندی باشد.
- [ ] پنج ماژول دامنه‌ای فوق دارای API و تست باشند.
- [ ] تمام endpointهای خصوصی بدون credential معتبر 401 بدهند.
- [ ] cross-tenant read/write در تمام منابع رد شود.
- [ ] secret خام در DB عمومی، response، log و event ظاهر نشود.
- [ ] config optimistic concurrency را enforce کند.
- [ ] فایل ذخیره‌شده با SHA-256 verify شود و tenant دیگر به آن دسترسی نداشته باشد.
- [ ] CI شامل lint، type-check و pytest موفق باشد.
- [ ] OpenAPI، threat model، راهنمای نصب و گزارش تست ثبت شده باشد.
- [ ] هیچ repo محصولی تغییر نکرده باشد.

## 9. وضعیت اجرای فعلی

به‌روزرسانی در تاریخ 2026-12-22:

- مخزن مستقل `mydsoftware/myd-core` ایجاد شده است: https://github.com/mydsoftware/myd-core
- پنج ماژول پایه، REST API، tenant isolation، RBAC اولیه، system configuration precedence، idempotency پایه، audit trail، SQLite/PostgreSQL migrations و Docker baseline پیاده‌سازی شده‌اند.
- آخرین CI کامل: Ruff موفق، Mypy موفق در 29 فایل، SQLite migration موفق، PostgreSQL 16 migration موفق، Docker image build موفق، 19 تست API روی SQLite و 19 تست API روی PostgreSQL موفق؛ coverage برابر 86%.
- Workflow: https://github.com/mydsoftware/myd-core/actions/runs/51022240133
- وضعیت: **Implementation baseline complete; release acceptance in progress**.
- موارد باقی‌مانده: production hardening، اصلاح race در one-time bootstrap (Issue #2)، تکمیل audit coverage و idempotency مسیرهای حساس، اجرای CI سخت‌گیرانه read-only در PR #1 و انتشار GitHub Release/Tag نسخه 0.1.0.
- ممیزی کد نشان داد bootstrap check-then-act بدون serialization دیتابیسی دارد و commit ایجاد tenant/principal از صدور session جداست؛ همچنین تغییر وضعیت principal، صدور session جدید و bootstrap در حال حاضر audit event تولید نمی‌کنند. پیگیری: [Issue #3](https://github.com/mydsoftware/myd-core/issues/3).
- Visibility مخزن به تصمیم صریح مالک **Public باقی می‌ماند** و مجوز آن **Proprietary** است؛ Public بودن به معنی اعطای حق استفاده مجدد، کپی، تغییر یا توزیع نیست.
- هیچ سورس محصولی تغییر نکرده است.
