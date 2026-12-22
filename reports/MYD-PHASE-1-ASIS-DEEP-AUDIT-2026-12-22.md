# فاز یک — ممیزی عمیق وضعیت موجود (AS-IS)

تاریخ: 2026-12-22  
دامنه: پنج مخزن محوری MYD  
هدف: تعیین مرز مسئولیت، دارایی قابل استفاده، شکاف‌های معماری، ریسک امنیتی و آمادگی اتصال به اکوسیستم.

## 1. مبنای ممیزی

| مخزن | شاخه مبنا | آخرین Commit بررسی‌شده |
|---|---|---|
| myd-shell | main | 36ed794846fe29a65beca9d4c47bccd142f9ea45 |
| AI-Agent-Manager | main | 0520c0c717272e4823688f864d1b9c210ab609db |
| ai-agent-manager-platform-orkas | main | f52e423ba016275032c36d1d7ffcec0a9d87cdf0 |
| myd-open-source-vault | main | 35180402f0d1b20c9e22f7746ef89dfbc4b28bd5 |
| opencode | dev | 7cb0c33dbe7f0f5210f5afa555b22e7c6a6a0f06 |

فایل‌های کد، manifestها، تست‌ها، درخت فایل و وضعیت Workflowهای commit بررسی شدند. هیچ سورس محصولی در این مرحله تغییر نکرده است.

## 2. یافته‌های myd-shell

**پشته:** Node.js، CommonJS، MIT، نسخه 1.0.0. تست با `node --test tests/*.test.js`.

**دارایی‌های موجود:** CWD مجازی، اجرای async، stream خروجی، ProcessHandle، timeout، فهرست/توقف فرایند و تست‌های چرخه عمر.

**یافته‌های کد:**
- `ProcessManager.run()` به‌صورت پیش‌فرض command string را به shell سیستم می‌سپارد؛ ورودی ساخت‌یافته argv به‌عنوان API اصلی وجود ندارد.
- مسیر `shell:false` با split ساده whitespace آرگومان‌ها را می‌سازد؛ quoting و escaping معتبر نیست.
- محیط فرایند از `process.env` به‌صورت کامل به فرزند منتقل می‌شود؛ فیلتر محیط/Secret وجود ندارد.
- stdio با `['ignore','pipe','pipe']` ساخته می‌شود؛ بنابراین `ProcessHandle.write()` و `closeStdin()` عملاً stdin تعاملی دریافت نمی‌کنند.
- توقف فرایند در Windows از taskkill استفاده می‌کند؛ در Unix فقط فرایند اصلی signal می‌گیرد و مدیریت عمومی process group/tree کامل نیست.
- محدودیت منابع، allowlist فرمان، policy ارزیابی‌شونده، sandbox سیستم‌عامل و جداسازی فایل‌سیستم در این ماژول وجود ندارد.

**تصمیم:** حفظ به‌عنوان Process Adapter پایین‌دستی، نه Agent Runtime و نه Sandbox. پیش از اتصال ابزارهای عامل، API ساخت‌یافته argv، stdin، cancellation، process group، env allowlist، resource limits و sandbox واقعی الزامی است.

**پذیرش اتصال:** تست‌های Windows/Linux، تست مسیرهای دارای فاصله، argv بدون shell، stdin، timeout، cancellation، فرایندهای فرزند، نشت env و deny-by-default.

## 3. یافته‌های AI-Agent-Manager

**پشته:** Python، Flask و HTTP server داخلی، Playwright، pytest. معماری گسترده شامل ManagerRuntime، Agent Registry، Orchestrator، TaskExecutor، AI Gateway، Memory، HITL، MCP، Workflow و ابزارهای WordPress است.

**دارایی‌های قابل استفاده:** هماهنگی چندعاملی، حافظه، بودجه توکن/هزینه/زمان، approval، adapterهای Provider، APIهای پروژه و workflow، GitHub و ابزارهای تخصصی.

**یافته‌های مهم امنیتی و معماری:**
- `http_api.py` در حالت نبود `AI_AGENT_MANAGER_API_KEY` احراز هویت را bypass می‌کند. این حالت توسعه است، اما برای انتشار باید fail-closed شود.
- `core/safety/sandbox.py` در حالت پیش‌فرض subprocess اجرا می‌کند. فیلتر چند الگوی خطرناک جای sandbox نیست. اگر Docker در دسترس نباشد یا مجاز نباشد، اجرای subprocess بدون ایزولاسیون انجام می‌شود؛ fallback از Docker نیز به subprocess برمی‌گردد.
- Docker runner محدودیت‌هایی دارد اما فقط pids/memory/cpu و شبکه را کنترل می‌کند؛ کاربر غیر root، cap-drop، seccomp سفارشی، filesystem read-only و سیاست mount کامل در این پیاده‌سازی دیده نشد.
- APIهای Flask در `api/http.py` در سطح تابع `create_app` تعریف شده‌اند؛ در کد بررسی‌شده middleware عمومی احراز هویت مشاهده نشد. این سطح باید پیش از exposure شبکه‌ای بررسی و بسته شود.
- مدل Permission و Approval در چند بخش پراکنده است؛ قرارداد واحد principal/action/resource/effect هنوز تثبیت نشده.
- Tool adapters و MCP conversion موجودند، اما نسخه‌بندی قرارداد و شناسه پایدار ابزارها یکپارچه نیست.

**وضعیت CI آخرین commit:**
- Workflow «آزمون‌های خودکار Manager»: شکست.
- Workflow «آزمون پیوسته»: شکست.
- Workflow «اجرای پروژه واقعی فارسی»: موفق.
- Workflow «Deploy Global ChatGPT MCP»: موفق.
- Workflow «Session Contract»: موفق.
- Workflow `persian-real-project.yml`: شکست.
- دو تست مرتبط با route wiring و دو تست endpoint WordPress connection شکست خوردند؛ نتیجه آزمون‌ها: **414 passed, 4 failed, 3 skipped**. چهار شکست همگی به ثبت نشدن مسیر `/api/wordpress/connection/check` در Flask app مربوط بودند و پاسخ 404 به‌جای 200/400 دریافت شد.

**تصمیم:** AI-Agent-Manager نامزد Orchestrator و Control Plane اجرایی اولیه است، اما هنوز Core نهایی نیست. قبل از اتصال عمومی باید auth، sandbox، policy، route wiring و تست‌های شکست‌خورده اصلاح شوند. این ممیزی شکست CI را ثبت می‌کند؛ در فاز یک سورس این مخزن را تغییر نداده‌ایم.

## 4. یافته‌های ai-agent-manager-platform-orkas

**پشته:** TypeScript، Hono، Prisma، Vitest، Node >=20. ماژول‌های Commander، Dispatcher، Workforce، Verifier، ModelRouter و تست‌های اختصاصی دارد.

**دارایی‌ها:** تفکیک orchestration از API/DB/LLM، تصمیم ساختاری Commander، dispatch موازی/ترتیبی، چرخه verification و eventهای وضعیت.

**شکاف‌های مشاهده‌شده:**
- `VerificationEngine` با آرایه rule خالی، خروجی را بدون کنترل واقعی pass می‌کند؛ بنابراین verification باید policy/ruleهای اجباری و قابل audit داشته باشد.
- در `WorkforceRuntime` تصمیم Plan به dispatch taskها تبدیل می‌شود، اما dependencyهای TaskPlan در ترتیب اجرا لحاظ نمی‌شوند.
- در `Dispatcher.dispatchMany` وجود حتی یک request با mode ترتیبی باعث اجرای ترتیبی کل batch می‌شود؛ semantics باید per-request یا DAG-based شود.
- مدل‌های TaskPlan و AgentMessage حداقل هستند و قرارداد persistence، tenant isolation، idempotency، cancellation، approval و retry semantics کامل نیستند.

**تصمیم:** حفظ به‌عنوان الگوی آزمایشی Workforce/Orchestration و منبع ایده برای الگوریتم dispatch و verification؛ نه جایگزین مستقیم AI-Agent-Manager و نه هسته مستقل دوم. قراردادهای آن از طریق adapter به قرارداد canonical تبدیل می‌شوند.

## 5. یافته‌های myd-open-source-vault

**پشته:** Node.js/CommonJS، تست Node Test Runner. ریشه ISC؛ بسته‌های `@myd/ai-core` و `@myd/agent-sdk` با MIT اعلام شده‌اند. وابستگی Agent SDK به AI Core به‌صورت file dependency است.

**دارایی‌ها:** ProviderManager، ModelRouter، fallback، cost tracking، SafetyFilter، Agent SDK، ToolRegistry، Jalali/i18n و گزارش‌های تحلیل Open Source.

**ریسک‌های مهم:**
- `packages/agent-sdk/src/tools.js`: فیلد `requiresPermission` فقط در metadata ثبت می‌شود؛ متد `Tool.execute()` خودش مجوز را enforce نمی‌کند.
- ابزارهای داخلی read/write فایل مسیر ورودی را بدون root confinement می‌پذیرند؛ ابزار run_command از execSync استفاده می‌کند؛ searchCode الگوی ورودی را در command string قرار می‌دهد؛ fetchUrl مقصد URL را بدون محدودیت شبکه‌ای دریافت می‌کند. این‌ها برای اجرای ابزار توسط Agent خطرناک‌اند.
- `AgentLoop` مرحله‌های discover/analyze/plan/implement/test/security_scan/build/review/commit/deploy را با stubهای موفق‌نما پیاده می‌کند؛ تست صفر و پوشش صفر نیز می‌تواند «passed» برگردد. این چرخه نباید به‌عنوان Agent خودمختار production استفاده شود.
- ModelRouter در مسیر fallback نهایی OpenRouter را hardcode می‌کند و provider واقعی را به‌صورت عمومی resolve نمی‌کند.
- ProviderManager خطاهای generate را به object دارای error تبدیل می‌کند؛ caller باید شکست را صریح مدیریت کند.
- گزارش License موجود عمدتاً مربوط به پروژه‌های ثالث اسکن‌شده است، نه اثبات وضعیت مجوز تمام کدهای خود MYD.

**تصمیم:** Vault منبع candidate برای بسته‌های مشترک و تحلیل Open Source باقی می‌ماند. هیچ کدی از آن تا زمان رفع permission enforcement، path confinement، command injection، SSRF، stub-success و ممیزی مجوزها وارد Core نمی‌شود. ISC ریشه و MIT بسته‌ها باید با فایل LICENSE واقعی و سیاست انتشار تطبیق داده شوند.

## 6. یافته‌های OpenCode

**پشته:** monorepo بزرگ Bun/TypeScript با workspaceهای متعدد، شاخه مبنا `dev`، مجوز MIT در manifest ریشه، وابستگی‌های زیاد و CI گسترده. مسیرهای موجود شامل `packages/core`، `packages/ai`، `packages/app`، `packages/server`، CLI، desktop و protocol است.

**دارایی‌های قوی:**
- Permission Policy با effectهای allow/ask/deny و قواعد resource-aware.
- Permission requests با پاسخ once/always/reject و timeout.
- Tool schema و runtime با اعتبارسنجی ورودی/خروجی.
- Shell command scanner برای کشف مسیرها و منابعی که باید permission بگیرند.
- session/event persistence، machine/worker، process lifecycle و server/client protocol.
- تست‌های گسترده برای permission، shell، session و runtime.

**تصمیم:** OpenCode به‌عنوان Coding Agent Runtime مستقل حفظ می‌شود. الگوهای Permission، Tool Schema، Session/Event و Process lifecycle مرجع طراحی قراردادهای MYD هستند؛ کد آن به Core منتقل نمی‌شود و اتصال با Adapter/Protocol انجام خواهد شد. پیش از هر استفاده مشتق‌شده، وضعیت fork/upstream، attribution و مجوز هر جزء حفظ شود.

## 7. ماتریس مسئولیت نهایی

| قابلیت | مرجع پیشنهادی | نقش در اکوسیستم |
|---|---|---|
| Control Plane / Agent orchestration | AI-Agent-Manager (پس از hardening) | Orchestrator اولیه |
| Workforce pattern | Orkas | الگوی/Adapter آزمایشی |
| Process execution | myd-shell (پس از hardening) | Process Adapter |
| Coding agent | OpenCode | Runtime تخصصی مستقل |
| Model/provider abstractions | AI Gateway در AI-Agent-Manager + بررسی @myd/ai-core | قرارداد مشترک، انتخاب پیاده‌سازی پس از رفع ریسک |
| Tool catalog | قرارداد canonical MYD؛ adapters از همه Runtimeها | Registry مرکزی |
| Permission/Approval | قرارداد canonical MYD با الهام از OpenCode و HITL | Policy Plane واحد |
| Open Source intelligence | MYD Open Source Vault + Opportunity Radar | محصول مستقل/خدمت جانبی |

## 8. تست و محدودیت ممیزی
- وضعیت Workflow آخرین commit در AI-Agent-Manager مستقیماً بررسی و log شکست‌ها خوانده شد.
- برای myd-shell، Orkas، Vault و OpenCode در جست‌وجوی workflowهای متصل به SHA آخرین commit، run مرتبطی برنگشت؛ این موضوع به‌تنهایی اثبات نبود CI یا سالم بودن Build نیست.
- در این نشست امکان clone و اجرای محلی تمام پنج مخزن فراهم نشد؛ بنابراین تست‌های محلی ادعا نمی‌شوند.
- بررسی انجام‌شده روی فایل‌ها و درخت recursive در مخازن قابل دسترسی است؛ این سند ممیزی کامل تمام خطوط تمام مخازن نیست.

## 9. حکم فاز یک
AS-IS پنج مخزن محوری به‌اندازه کافی برای تثبیت مرزبندی مسئولیت و قراردادهای اولیه بررسی شد. سه مانع ورود به پیاده‌سازی ثبت شد: (1) شکست 4 تست در AI-Agent-Manager، (2) ناایمن بودن مسیرهای اجرای ابزار و sandbox در AI-Agent-Manager/Vault، (3) نبود قرارداد واحد permission/tool/event. هیچ تغییر کدی در پنج مخزن محصول انجام نشده است.
