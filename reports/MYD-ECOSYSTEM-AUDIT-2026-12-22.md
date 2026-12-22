# گزارش ممیزی فاز صفر اکوسیستم MYD
تاریخ: 2026-12-22  
دامنه: مخازن قابل مشاهده مالک `mydsoftware` در GitHub  
وضعیت: ممیزی اولیه مستندات و نمونه‌برداری کد؛ بدون تغییر در کد محصولات

## 1. خلاصه مدیریتی

- تعداد مخازن قابل مشاهده در حساب: **51**
- عمومی: **40**
- خصوصی: **11**
- شاخه پیش‌فرض `opencode`: `dev`
- شاخه پیش‌فرض سایر مخازن فهرست‌شده در این ممیزی عمدتاً `main` است؛ `satellite-corporate-website` و `freebuff-skills` روی `master` هستند.
- 42 ایده در Idea Hub ثبت شده بود؛ برای معماری مادر اکوسیستم، پرونده جدید **IDEA-0043** ایجاد شد.
- در این فاز هیچ مخزن، شاخه، فایل محصول یا دیتابیسی ادغام، حذف، بازنویسی یا منتقل نشد.
- هیچ تست نرم‌افزاری در محیط اجرا نشد؛ نتایج تستی که READMEها اعلام می‌کنند در این ممیزی مستقلاً بازاجرا نشده‌اند.

## 2. روش ممیزی و محدودیت‌ها

1. فهرست مخازن حساب با GitHub API و فیلتر مالک `mydsoftware` دریافت شد.
2. README مخازن محوری و فایل‌های پیکربندی منتخب خوانده شد.
3. در مخازن منتخب، چند فایل منبع و تست برای راستی‌آزمایی نمونه‌ای بررسی شد.
4. SHA آخرین کامیت‌های قابل دریافت برای هشت مخزن محوری ثبت شد.
5. این بررسی، ممیزی کامل فایل‌به‌فایل 51 مخزن نیست. مخازن خصوصی و مخازن فاقد مستندات کافی نیازمند بررسی جداگانه‌اند.
6. وضعیت «قابلیت اعلام‌شده در README» با «قابلیت اجراشده و تست‌شده» یکسان تلقی نشده است.

## 3. فهرست کامل مخازن قابل مشاهده

### 3.1 هسته، عامل‌ها، ابزار توسعه و زیرساخت AI
- `mydsoftware/myd-shell` — موتور Node.js برای اجرای فرمان، CWD و مدیریت پردازش.
- `mydsoftware/AI-Agent-Manager` — مدیر و هماهنگ‌کننده عامل‌ها؛ عمدتاً Python و دارای API/Tool Registry/AI Gateway.
- `mydsoftware/GitHub-Autonomous-Agent` — عامل مهندسی نرم‌افزار روی GitHub Actions.
- `mydsoftware/ai-agent-manager-platform` — پلتفرم Open-Core عامل‌ها؛ README فعلی برای ارزیابی عمیق کافی نیست.
- `mydsoftware/ai-agent-manager-platform-orkas` — نسخه مستقل Orkas-inspired با TypeScript، Hono، Prisma و Vitest.
- `mydsoftware/opencode` — فورک/توسعه مستقل OpenCode؛ monorepo مبتنی بر Bun و TypeScript، شاخه پیش‌فرض dev.
- `mydsoftware/opencode-mobile-github` — اتصال OpenCode Mobile به OpenCode Server در GitHub Codespaces.
- `mydsoftware/LocalAI-Studio` — دسکتاپ مدیریت مدل محلی؛ Tauri 2، Rust، React و TypeScript.
- `mydsoftware/prompt-decorators` — استاندارد/ابزار ساخت پرامپت.
- `mydsoftware/freebuff-skills` — مجموعه مهارت‌ها و پروژه‌ها؛ نقش دقیق در اکوسیستم نیازمند بررسی.
- `mydsoftware/free-claude-code` — ابزار/مخزن عمومی مرتبط با چند harness کدنویسی؛ باید به‌عنوان وابستگی/منبع بررسی شود، نه هسته MYD.
- `mydsoftware/openui` — مخزن مرتبط با استاندارد Generative UI؛ نیازمند تعیین نقش دقیق.
- `mydsoftware/docker-ubuntu-free` — ابزار راه‌اندازی محیط Ubuntu/SSH؛ زیرساخت جانبی.
- `mydsoftware/myd-open-source-vault` — خزانه متن‌باز و دارای بسته‌های داخلی AI/Agent.
- `mydsoftware/open-source-opportunity-radar` — رادار فرصت‌های متن‌باز؛ README وضعیت را initialized و پیاده‌سازی را تدریجی معرفی می‌کند.

### 3.2 محصولات هوش مصنوعی، وب، اسناد و صوت
- `mydsoftware/AI-Website-Builder` (خصوصی) — عامل ساخت دموهای وب فارسی و RTL.
- `mydsoftware/AI-Document-Converter` — هسته Python ماژولار پردازش سند/رسانه و تبدیل PDF/Word.
- `mydsoftware/AI-SiteCheck` — SaaS تحلیل SEO، امنیت، دسترسی‌پذیری و عملکرد؛ Next.js 15 و TypeScript.
- `mydsoftware/persian-voice-assistant` — دستیار صوتی Android با ساختار Compose و ابزارهای دستگاه.
- `mydsoftware/PersianTTS-Audiobook-Studio` — موتور فارسی TTS با مسیر ONNX آفلاین و CPU.
- `mydsoftware/OpenStory-Children` — استودیوی داستان/کمیک کودک.
- `mydsoftware/wp-ai-os` — افزونه AI وردپرس؛ README موجود نیست/برای ارزیابی کافی نیست.
- `mydsoftware/aether-wordpress-theme` — قالب WordPress/WooCommerce فارسی و RTL.
- `mydsoftware/karsabt` — وب‌سایت و خدمات کارثبت.
- `mydsoftware/satellite-corporate-website` (خصوصی) — وب‌سایت شرکتی تجهیزات ماهواره.
- `mydsoftware/arayeshi-website` (خصوصی) — فروشگاه اینترنتی لونارا بیوتی.

### 3.3 محصولات تخصصی و کسب‌وکار
- `mydsoftware/AI-Crypto-Trader` — تحلیل/پایش رمزارز؛ README و وضعیت عملیاتی نیازمند بررسی.
- `mydsoftware/PhonixCutAI` (خصوصی) — بهینه‌سازی برش ورق و MDF.
- `mydsoftware/estelamat` — ابزار استعلام اطلاعات ملک.
- `mydsoftware/MobileCameraAI` — نمایش دوربین‌های ONVIF/RTSP روی موبایل.
- `mydsoftware/SheepMonitor` — مدیریت دامداری.
- `mydsoftware/gold-market-ai` — داشبورد طلا و ارز.
- `mydsoftware/PersianCalendarWatch` — تقویم شمسی برای ساعت هوشمند.
- `mydsoftware/kids-number-dice` (خصوصی) — بازی آموزشی کودک.
- `mydsoftware/python-mastery` — آموزش تعاملی Python.
- `mydsoftware/real-estate-academy` — آموزش مشاور املاک.
- `mydsoftware/kids-alphabet-numbers-audio` — آموزش الفبا و اعداد همراه صوت.
- `mydsoftware/cabinet` — محاسبه‌گر کابینت.
- `mydsoftware/ElectroLab-AI` — آزمایشگاه الکترونیک.
- `mydsoftware/amlak-divar` — استخراج آگهی‌های املاک دیوار.
- `mydsoftware/agent-divar` — مدیریت کمپین‌ها و سرنخ‌های دیوار.
- `mydsoftware/divar-browser` — مرورگر/ابزار دیوار.
- `mydsoftware/karsabt-browser` — مرورگر کارثبت.

### 3.4 CRM، محصولات خصوصی فاقد نام توصیفی و مخازن پشتیبان
- `mydsoftware/crm-real-state` — CRM املاک.
- `mydsoftware/pptx` (خصوصی) — ماهیت و محتوای مخزن در این ممیزی مشخص نشد.
- `mydsoftware/35541478172-948531` (خصوصی) — مخزن با نام شناسه‌ای؛ README/ماهیت نیازمند بررسی.
- `mydsoftware/35542300730-949850` (خصوصی) — طبق توضیح مخزن، پروژه فروشگاه فارسی RTL؛ هویت محصول نیازمند تعیین.
- `mydsoftware/36273217648-281457` (خصوصی) — طبق توضیح مخزن، پروژه فروشگاه فارسی RTL؛ هویت محصول نیازمند تعیین.
- `mydsoftware/38726832862-334895` (خصوصی) — طبق توضیح مخزن، پروژه فروشگاه فارسی RTL؛ هویت محصول نیازمند تعیین.
- `mydsoftware/47554609653-726050` (خصوصی) — طبق توضیح مخزن، پروژه فروشگاه فارسی RTL؛ هویت محصول نیازمند تعیین.
- `mydsoftware/idea-hub` — مرجع رسمی ایده‌ها، پروژه‌ها، تصمیم‌ها و چرخه توسعه.

## 4. یافته‌های فنی مهم

### 4.1 MYD Shell
- فناوری: Node.js، JavaScript، CommonJS؛ نسخه package برابر 1.0.0 و مجوز MIT.
- قابلیت‌های مستندشده: اجرای sync/async، stdout/stderr، ProcessHandle، timeout، CWD مجازی و CLI.
- فایل‌های نمونه بررسی‌شده: `src/process-manager.js`، `src/cli.js` و `tests/process-manager.test.js`.
- شکاف‌های اعلام‌شده در README: stdin و اجرای تعاملی کامل، مدیریت Process Tree، نشست پایدار، تاریخچه دائمی، مجوز اجرای فرمان، Sandbox و محدودیت منابع.
- مشاهده کد: اجرای فرمان در مسیر shell-based انجام می‌شود؛ در حالت `shell:false` آرگومان‌ها با split ساده جدا می‌شوند. این رفتار برای قرارداد اجرایی امن و قابل حمل کافی نیست.
- تصمیم: حفظ به‌عنوان Process/Command Runtime پایه؛ پیش از اتصال عامل‌ها باید API ساخت‌یافته argv، stdin، cancellation، process tree، allowlist/policy و جداسازی محیط اضافه و تست شود. MYD Shell به‌تنهایی Sandbox نیست.

### 4.2 AI-Agent-Manager
- فناوری غالب: Python؛ requirements شامل Flask، pytest، Playwright و requests است.
- README معماری Manager، Planner، Agent Router، Tool Registry، AI Gateway، Supervisor، SharedMemory، Safety و HITL را توصیف می‌کند.
- نمونه `http_api.py` نشان می‌دهد API فعلی از `http.server` استفاده می‌کند و ThreadPoolExecutor دارد.
- ریسک امنیتی مهم: در کد بررسی‌شده، اگر احراز هویت با تنظیمات محیطی فعال نشده باشد، مسیر توسعه بدون API Key عبور می‌کند. این رفتار باید در استقرار production fail-closed شود.
- تصمیم: حفظ به‌عنوان دارایی مهم Orchestration/Agent؛ ابتدا جداسازی API، Policy، Tool Registry، Execution Store و Provider Gateway به قراردادهای مستقل بررسی شود. بازنویسی یا انتقال فعلاً ممنوع.

### 4.3 GitHub Autonomous Agent
- عامل مبتنی بر GitHub Actions با حلقه تحلیل، تغییر فایل، تست/Build، اصلاح و Commit.
- ورودی از Workflow و Issue و همچنین مسیر تلگرام در README توصیف شده است.
- نقش آن با Agent Runtime دائمی یکی نیست؛ یک adapter/execution backend ابری و job-oriented محسوب شود.
- تصمیم: حفظ مخزن مستقل و اتصال بعدی از طریق Job/Agent Adapter API؛ نه ادغام سورس در Agent Manager.

### 4.4 AI Agent Manager Platform و Orkas
- مخزن `ai-agent-manager-platform` README بسیار کوتاهی دارد؛ وضعیت کد و معماری آن با این سند قابل نتیجه‌گیری نیست.
- مخزن Orkas صریحاً نسخه مستقل است و README می‌گوید مخزن پایه را دست‌نخورده نگه می‌دارد.
- Orkas از TypeScript، Hono، Prisma و Vitest استفاده می‌کند و هدف آن Commander، delegation، multi-agent runtime، memory و verification loop است.
- تصمیم: دو مخزن مستقل باقی بمانند تا مقایسه کد/تست/داده انجام شود؛ Orkas می‌تواند نامزد معماری مرجع Workforce باشد، اما هنوز انتخاب نهایی/ادغام تأیید نشده است.

### 4.5 MYD Open Source Vault و Opportunity Radar
- Vault در README بسته‌های `@myd/ai-core`، `@myd/agent-sdk`، `@myd/i18n` و `@myd/jalali` را معرفی می‌کند.
- packageهای AI Core و Agent SDK دارای package.json مستقل و نسخه 0.1.0 هستند؛ AI Core provider-agnostic معرفی شده است.
- اختلاف مجوز نیازمند رفع است: package.json ریشه Vault مجوز ISC دارد، درحالی‌که packageهای داخلی AI Core و Agent SDK مجوز MIT اعلام می‌کنند. پیش از مصرف یا انتشار بسته‌ها باید مرز مالکیت، فایل‌های LICENSE و سازگاری مجوزها روشن شود.
- README Vault تعداد 154 تست موفق را اعلام می‌کند؛ این تست‌ها در ممیزی حاضر اجرا نشده‌اند.
- Opportunity Radar فقط GitHub/open-source را هدف می‌گیرد و README آن وضعیت repository initialized و پیاده‌سازی تدریجی را اعلام می‌کند.
- تصمیم: پیش از ایجاد SDK یا AI Gateway جدید، بسته‌های Vault باید بررسی و در صورت کیفیت/تست/مجوز مناسب به‌عنوان دارایی قابل استفاده ارزیابی شوند. دامنه Radar توسعه‌یافته می‌تواند کشف فرصت‌های عمومی بازار باشد و Vault موتور/منبع تحلیل Open Source باقی بماند. این تفکیک نیازمند بررسی کد است.

### 4.6 OpenCode و LocalAI Studio
- OpenCode یک monorepo بزرگ Bun/TypeScript با packages و services متعدد است؛ شاخه پیش‌فرض مخزن MYD برابر `dev` است. این پروژه نباید به‌عنوان یک کتابخانه کوچک در هسته جذب شود.
- LocalAI Studio با Tauri 2، Rust، React و TypeScript، مدیریت سخت‌افزار/مدل/دانلود/Runtime محلی را هدف گرفته است.
- تصمیم: هر دو به‌عنوان محصول/Runtime تخصصی مستقل حفظ شوند و در آینده از طریق Model/Agent/Node adapters متصل شوند.

### 4.7 محصولات سند و صوت
- AI Document Converter یک هسته Python ماژولار با CLI، OCR و pipelineهای پردازش سند است؛ README محدودیت‌های بازسازی وفادار DOCX را صریحاً بیان می‌کند.
- PersianTTS مسیر ONNX آفلاین و CPU را مستند می‌کند.
- Persian Voice Assistant اپ Android با ابزارهای بومی دستگاه و LLM است.
- تصمیم: قابلیت‌های تخصصی این محصولات به سرویس عمومی تبدیل نشوند مگر پس از استخراج interface و نیاز مشترک اثبات شود. TTS و Voice Assistant از طریق Audio/Tool adapter متصل شوند.

## 5. ماتریس هم‌پوشانی و تصمیم اولیه

| حوزه | مخازن | تصمیم فاز صفر |
|---|---|---|
| اجرای فرمان/پردازش | myd-shell، AI-Agent-Manager | myd-shell نامزد Process Runtime؛ Agent Manager مصرف‌کننده از طریق adapter |
| هماهنگی عامل‌ها | AI-Agent-Manager، ai-agent-manager-platform، Orkas | نگهداری مستقل؛ مقایسه عمیق و انتخاب مرجع پس از تست |
| مهندسی GitHub | GitHub-Autonomous-Agent، Agent Manager، OpenCode | حفظ موتورهای مستقل؛ قرارداد Job/Agent Adapter مشترک |
| مدل محلی | LocalAI-Studio، OpenCode، AI-Agent-Manager، Vault AI Core | Model Gateway مشترک به‌عنوان قرارداد؛ provider/runtimeها مستقل |
| SDK و حافظه | myd-open-source-vault، AI-Agent-Manager، Orkas | Vault نامزد دارایی موجود؛ بررسی کیفیت و هم‌پوشانی لازم |
| کشف/تجاری‌سازی | Opportunity Radar، MYD Open Source Vault | تفکیک دامنه و اتصال داده؛ عدم ادغام فیزیکی فعلاً |
| وب‌سایت/وردپرس | AI-Website-Builder، AI-SiteCheck، aether-wordpress-theme، wp-ai-os، karsabt | محصولات مستقل با سرویس‌های مشترک احتمالی |
| سند/صوت | AI-Document-Converter، PersianTTS، Persian Voice Assistant | حفظ استقلال؛ آداپتورهای مشترک در صورت نیاز |
| املاک/دیوار | amlak-divar، agent-divar، divar-browser، crm-real-state، estelamat، real-estate-academy | دامنه تخصصی مستقل؛ امکان اتصال داده/API در آینده |
| سایر محصولات | ElectroLab، SheepMonitor، MobileCameraAI، Cabinet، و غیره | مستقل؛ فقط استفاده از خدمات مشترک اکوسیستم |

## 6. ریسک‌ها و اولویت اصلاح

### بحرانی پیش از هر استفاده production
1. سیاست اجرای فرمان: MYD Shell به‌تنهایی Sandbox نیست؛ باید allowlist، محدودیت مسیر، کنترل argv، process tree، timeout/cancel و جداسازی اجرا تعریف شود.
2. احراز هویت API: مسیر توسعه AI-Agent-Manager که بدون فعال‌سازی auth اجازه عبور می‌دهد نباید در production قابل فعال ماندن باشد.
3. مدیریت Secret: توکن‌ها و کلیدها نباید در فایل‌های قابل commit، گزارش‌ها یا لاگ‌ها قرار گیرند.

### بالا
4. تعریف یک قرارداد واحد برای Agent، Tool، Job، Event و Model Provider.
5. تعیین مرجع اصلی بین Agent Manager و Orkas بر اساس تست و قابلیت‌های واقعی.
6. ممیزی بسته‌های Vault قبل از ساخت مجدد SDK و AI Core.
7. بررسی همگام‌سازی و حالت offline-first برای Android/Windows.

### متوسط
8. تکمیل README و metadata مخازن فاقد مستندات.
9. شناسایی مخازن عددی خصوصی و اتصال به ایده/محصول درست.
10. تعریف نسخه‌بندی و سازگاری backward برای SDK و APIها.

## 7. آخرین کامیت‌های ثبت‌شده برای مخازن محوری

SHAها از نتیجه جست‌وجوی آخرین کامیت در مخزن دریافت شده‌اند؛ زمان دقیق کامیت در این خروجی ممیزی استخراج نشده است.

| مخزن | SHA | عنوان/محتوای کامیت |
|---|---|---|
| myd-shell | `36ed794846fe29a65beca9d4c47bccd142f9ea45` | docs: add Persian README for MYD Shell |
| AI-Agent-Manager | `0520c0c717272e4823688f864d1b9c210ab609db` | افزودن کنترل تلگرامی ایجنت برنامه‌نویس |
| GitHub-Autonomous-Agent | `496e8e1d65e869451594c506e3652af6502cc4f8` | افزودن عامل خودمختار تلگرامی |
| ai-agent-manager-platform | `d78f896c1e4f86869d90180d83fa51023d5edfd7` | refactor: update self-hosted server start path |
| ai-agent-manager-platform-orkas | `f52e423ba016275032c36d1d7ffcec0a9d87cdf0` | test: cover workforce dispatch and verification retry loop |
| opencode | `7cb0c33dbe7f0f5210f5afa555b22e7c6a6a0f06` | تغییرات automation در core و تست‌ها |
| myd-open-source-vault | `35180402f0d1b20c9e22f7746ef89dfbc4b28bd5` | بازسازی گزارش‌ها با داده زنده GitHub و اصلاح scanner |
| idea-hub | `4db17e252fe3046a73a24ddeeea972cda7f1b6c0` | ثبت نتیجه CI و شکاف پوشش تست PDF |

لینک کامیت‌ها:
- https://github.com/mydsoftware/myd-shell/commit/36ed794846fe29a65beca9d4c47bccd142f9ea45
- https://github.com/mydsoftware/AI-Agent-Manager/commit/0520c0c717272e4823688f864d1b9c210ab609db
- https://github.com/mydsoftware/GitHub-Autonomous-Agent/commit/496e8e1d65e869451594c506e3652af6502cc4f8
- https://github.com/mydsoftware/ai-agent-manager-platform/commit/d78f896c1e4f86869d90180d83fa51023d5edfd7
- https://github.com/mydsoftware/ai-agent-manager-platform-orkas/commit/f52e423ba016275032c36d1d7ffcec0a9d87cdf0
- https://github.com/mydsoftware/opencode/commit/7cb0c33dbe7f0f5210f5afa555b22e7c6a6a0f06
- https://github.com/mydsoftware/myd-open-source-vault/commit/35180402f0d1b20c9e22f7746ef89dfbc4b28bd5
- https://github.com/mydsoftware/idea-hub/commit/4db17e252fe3046a73a24ddeeea972cda7f1b6c0

## 8. خروجی و تصمیم فاز صفر

- [x] شمارش 51 مخزن قابل مشاهده (40 عمومی، 11 خصوصی)
- [x] شناسایی مخازن کلیدی و گروه‌بندی اولیه
- [x] خواندن README و فایل‌های منتخب
- [x] ثبت SHA آخرین کامیت‌های هشت مخزن محوری
- [x] ثبت IDEA-0043 در Idea Hub
- [x] مستندسازی یافته‌ها و ریسک‌ها
- [ ] اجرای تست‌های خودکار؛ انجام نشده
- [ ] ممیزی کامل کد 51 مخزن؛ انجام نشده
- [ ] تصویب نهایی معماری و قراردادها؛ موکول به فاز یک

### تصمیم عبور
فاز صفر از نظر کشف مخازن و مستندسازی اولیه تکمیل است؛ اما پیش از شروع پیاده‌سازی هسته، فاز یک باید قراردادها را نهایی کند و ممیزی عمیق‌تری روی مخازن عامل‌ها، Vault و Shell انجام دهد.

**قانون حفظ دارایی‌ها:** تا زمان تصمیم جداگانه و تأیید تست، هیچ مخزن موجود حذف، archive، rename، انتقال یا merge نمی‌شود.

---
## 9. تکمیل ممیزی سطح مخزن برای همه 51 مخزن — 2026-12-22

### روش و محدودیت
فهرست GitHub دوباره دریافت شد: 51 مخزن (40 عمومی، 11 خصوصی). README تمام 51 مخزن درخواست و بررسی شد؛ خطاهای 404 و مخزن خالی ثبت شدند. برای پنج مخزن محوری آخرین SHA و endpoint وضعیت commit دوباره بررسی شد. این ممیزی در سطح metadata، مستندات و نمونه‌برداری کد است؛ در این نشست امکان clone/tree traversal و اجرای کد در runner فراهم نبود. بنابراین ادعای ممیزی خط‌به‌خط سورس یا اجرای تست واقعی نداریم. آرایه status خالی برای پنج commit، نتیجه موفق یا ناموفق CI را اثبات نمی‌کند.

### ماتریس 51 مخزن

| # | مخزن | نقش/دسته | وضعیت و تصمیم اولیه |
|---:|---|---|---|
| 1 | prompt-decorators | ابزار مهندسی پرامپت | README موجود؛ ابزار جانبی، نه Runtime |
| 2 | AI-Crypto-Trader | تحلیل بازار رمزارز | README موجود؛ محصول مالی مستقل؛ معامله خودکار طبق README خاموش |
| 3 | PhonixCutAI | بهینه‌سازی برش ورق | README موجود، خصوصی؛ benchmark هندسی لازم |
| 4 | estelamat | خدمات/استعلام ملکی | README دریافت نشد؛ سورس و مستندات جایگزین بررسی شود |
| 5 | MobileCameraAI | کلاینت دوربین ONVIF/RTSP | README موجود؛ محصول Android مستقل |
| 6 | satellite-corporate-website | WordPress شرکتی | README موجود، خصوصی؛ محصول مستقل |
| 7 | wp-ai-os | AI وردپرس | README دریافت نشد؛ نقش و وضعیت نامشخص |
| 8 | arayeshi-website | فروشگاه Lunara Beauty | README موجود، خصوصی؛ محصول مستقل، داده دمو از واقعی جدا |
| 9 | pptx | نامشخص | مخزن خالی؛ فعلاً دارایی قابل ممیزی ندارد |
| 10 | AI-Agent-Manager | مدیریت و هماهنگی عامل‌ها | README موجود؛ نامزد Orchestrator؛ ریسک auth و اجرای ابزار |
| 11 | GitHub-Autonomous-Agent | عامل ابری GitHub Actions | README موجود؛ Job Runner مستقل |
| 12 | AI-Website-Builder | سازنده وب‌سایت AI | خصوصی؛ مستندات اولیه موجود؛ ممیزی سورس لازم |
| 13 | AI-Document-Converter | پردازش سند و رسانه | README موجود؛ سرویس تخصصی؛ وفاداری DOCX نیازمند تست |
| 14 | SheepMonitor | مدیریت دامداری | README موجود؛ محصول مستقل |
| 15 | AI-SiteCheck | تحلیل وب‌سایت SaaS | README موجود؛ auth و persistence در نقشه راه |
| 16 | ai-agent-manager-platform | پلتفرم Agent | README بسیار کوتاه؛ شفافیت ناکافی |
| 17 | ai-agent-manager-platform-orkas | Agent Workforce | README موجود؛ نامزد معماری، مستقل از مخزن پایه |
| 18 | opencode-mobile-github | OpenCode روی Codespaces | README موجود؛ وابسته به محیط ابری |
| 19 | aether-wordpress-theme | قالب WordPress/WooCommerce | README موجود؛ امنیت importer و REST بررسی شود |
| 20 | gold-market-ai | داشبورد طلا و ارز | README موجود؛ scraping از TGJU ریسک پایداری |
| 21 | PersianCalendarWatch | تقویم شمسی Tizen | README موجود؛ ابزار مستقل و آفلاین |
| 22 | open-source-opportunity-radar | کشف فرصت متن‌باز | README موجود؛ هم‌پوشانی دامنه با Vault |
| 23 | myd-open-source-vault | SDK و تحلیل Open Source | README موجود؛ نامزد دارایی Core؛ اختلاف مجوز نیازمند رفع |
| 24 | myd-shell | Process/Command Runtime | README موجود؛ نامزد Process Runtime؛ Sandbox نیست |
| 25 | freebuff-skills | Skill/ابزار | README دریافت نشد؛ هدف، منبع و مجوز روشن شود |
| 26 | persian-voice-assistant | دستیار صوتی Android | README موجود؛ محصول مستقل؛ مجوز ابزار و حریم خصوصی |
| 27 | kids-number-dice | بازی کودک | README موجود، خصوصی؛ محصول مستقل؛ حریم خصوصی داده کودک |
| 28 | LocalAI-Studio | مدیریت مدل محلی | README موجود؛ نامزد Local Model Node |
| 29 | docker-ubuntu-free | Ubuntu روی Railway | README موجود؛ زیرساخت جانبی؛ دسترسی SSH عمومی ریسک دارد |
| 30 | OpenStory-Children | داستان/کمیک کودک | README موجود؛ QA کودک و E2E لازم |
| 31 | openui | Generative UI | README موجود؛ منشأ فورک و LICENSE upstream بررسی شود |
| 32 | 35541478172-948531 | فروشگاه فارسی RTL | README موجود، خصوصی؛ نام‌گذاری محصول و اتصال به ایده لازم |
| 33 | 35542300730-949850 | فروشگاه فارسی RTL | README موجود، خصوصی؛ احتمال هم‌پوشانی با فروشگاه‌های دیگر |
| 34 | python-mastery | آموزش تعاملی Python | README موجود؛ اعتبارسنجی دیتاست و تست‌ها |
| 35 | 36273217648-281457 | فروشگاه فارسی RTL | README موجود، خصوصی؛ نام‌گذاری محصول و اتصال به ایده لازم |
| 36 | 38726832862-334895 | فروشگاه فارسی RTL | README موجود، خصوصی؛ نام‌گذاری محصول و اتصال به ایده لازم |
| 37 | real-estate-academy | آموزش مشاور املاک | README موجود؛ محتوای حقوقی با منبع و تاریخ اعتبار |
| 38 | kids-alphabet-numbers-audio | آموزش کودک | README دریافت نشد؛ سورس بررسی شود |
| 39 | cabinet | ابزار/محصول کابینت | README دریافت نشد؛ سورس بررسی شود |
| 40 | karsabt | خدمات ثبتی | README موجود؛ انتشار عمومی تا تست عملی تأیید نشده |
| 41 | ElectroLab-AI | آزمایشگاه الکترونیک | README موجود؛ PASS نرم‌افزاری تأیید ایمنی فیزیکی نیست |
| 42 | amlak-divar | استخراج آگهی املاک | README موجود؛ API غیررسمی و محدودیت پلتفرم |
| 43 | agent-divar | کمپین و سرنخ دیوار | README موجود؛ رضایت و حریم خصوصی؛ بدون پیام خودکار |
| 44 | karsabt-browser | مرورگر کارثبت | مستندات قبلی؛ امنیت پروفایل و نشست بررسی شود |
| 45 | free-claude-code | ابزار/هارنس کدنویسی | مستندات قبلی؛ منشأ و مجوز بررسی شود |
| 46 | 47554609653-726050 | فروشگاه فارسی RTL | README موجود، خصوصی؛ نام‌گذاری محصول و اتصال به ایده لازم |
| 47 | opencode | Coding Agent Runtime | مستندات قبلی؛ حفظ مستقل؛ شاخه پیش‌فرض dev |
| 48 | crm-real-state | CRM املاک | مستندات قبلی؛ کنترل نقش و حفاظت مدارک |
| 49 | PersianTTS-Audiobook-Studio | TTS فارسی | README موجود؛ کیفیت و مجوز مدل‌ها نیازمند آزمون |
| 50 | divar-browser | مرورگر و گردش‌کار دیوار | README موجود؛ رضایت‌محور؛ عدم دور زدن CAPTCHA/429 |
| 51 | idea-hub | ثبت و مدیریت ایده‌ها | README موجود؛ مرجع governance و چرخه توسعه |

### یافته‌های کلان تکمیلی
1. خوشه Agent شامل AI-Agent-Manager، ai-agent-manager-platform، Orkas، GitHub-Autonomous-Agent، OpenCode و MYD Shell است؛ نقش‌ها یکسان نیستند و باید از قراردادهای Agent/Tool/Job/Event/Runtime استفاده کنند، نه ادغام فیزیکی شتاب‌زده.
2. خوشه AI محلی شامل LocalAI-Studio، OpenCode، AI-Agent-Manager و Vault AI Core است؛ Model Gateway و Node Adapter قرارداد مشترک مناسب‌تری از انتقال سورس‌اند.
3. خوشه املاک شامل amlak-divar، agent-divar، divar-browser، crm-real-state، estelamat و real-estate-academy است؛ نقش‌ها متفاوت‌اند (استخراج، کمپین، مرورگر، CRM، استعلام، آموزش) و باید مستقل بمانند.
4. مخازن عددی خصوصی متعدد، طبق READMEهای قابل دریافت، فروشگاه‌های فارسی RTL هستند؛ قبل از هر تصمیم باید نام محصول، پرونده Idea Hub و وضعیت تکراری/مستقل آن‌ها مشخص شود.
5. openui و docker-ubuntu-free READMEهایی با ارجاع به منبع/مالک دیگری دارند؛ منشأ کد، تفاوت فورک، LICENSE و attribution باید پیش از استفاده مجدد بررسی شود.
6. READMEهای قابل دریافت نبودند: estelamat، wp-ai-os، freebuff-skills، kids-alphabet-numbers-audio و cabinet. مخزن pptx خالی گزارش شد. ai-agent-manager-platform نیز README بسیار مختصر دارد.
7. موارد امنیتی اولویت‌دار همچنان اجرای فرمان بدون Sandbox در MYD Shell، fail-closed کردن احراز هویت AI-Agent-Manager، مدیریت Secretها، مجوزهای ابزار و حفاظت داده‌های شخصی/مشتری است.

### آخرین کامیت پنج مخزن محوری و وضعیت status
- myd-shell: 36ed794846fe29a65beca9d4c47bccd142f9ea45 — 2026-11-19
- AI-Agent-Manager: 0520c0c717272e4823688f864d1b9c210ab609db — 2026-12-05
- GitHub-Autonomous-Agent: 496e8e1d65e869451594c506e3652af6502cc4f8 — 2026-12-05
- ai-agent-manager-platform-orkas: f52e423ba016275032c36d1d7ffcec0a9d87cdf0 — 2026-08-26
- myd-open-source-vault: 35180402f0d1b20c9e22f7746ef89dfbc4b28bd5 — 2026-09-02

برای هر پنج SHA، endpoint وضعیت commit آرایه status خالی برگرداند. این پاسخ به‌تنهایی وضعیت GitHub Actions را مشخص نمی‌کند؛ باید workflow runها جداگانه بررسی شوند.

### وضعیت تکمیل فاز صفر پس از بازبینی
- [x] تأیید مجدد 51 مخزن و سطح دسترسی 40 عمومی / 11 خصوصی
- [x] درخواست و بررسی README همه 51 مخزن؛ ثبت موارد 404 و مخزن خالی
- [x] طبقه‌بندی نقش، هم‌پوشانی و ریسک اولیه همه مخازن
- [x] مستندسازی خوشه‌های Agent، Runtime، AI محلی، وب و املاک
- [x] بازتأیید آخرین SHA پنج مخزن محوری
- [ ] ممیزی خط‌به‌خط سورس هر 51 مخزن؛ نیازمند clone/tree traversal و محیط اجرا
- [ ] اجرای تست و Build واقعی تمام مخازن؛ انجام نشده
- [ ] بررسی کامل LICENSE، SBOM، آسیب‌پذیری وابستگی‌ها و Secret scanning؛ انجام نشده
- [ ] تست عملی UI، Android، Windows، سرویس آنلاین و سخت‌افزار؛ انجام نشده

**نتیجه دقیق:** ممیزی سطح مخزن و مستندات برای هر 51 مخزن تکمیل و در این گزارش ثبت شد. ممیزی اجرایی خط‌به‌خط و اجرای تست‌ها در این نشست قابل انجام نبود و انجام‌شده اعلام نمی‌شود. هیچ مخزن، branch، فایل محصول یا دیتابیسی ادغام، حذف، archive، rename یا بازنویسی نشده است.
