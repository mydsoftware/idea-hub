# نقشه راه Idea Hub

## فاز ۱: راه‌اندازی بانک ایده‌ها
- [x] ایجاد مخزن عمومی
- [x] تعریف ساختار پوشه‌ها و مستندات پایه
- [x] ثبت پروژه‌ها و ایده‌های شناخته‌شده اولیه
- [ ] بازبینی فهرست اولیه با مالک و تکمیل ایده‌های جاافتاده

## فاز ۲: تکمیل و استانداردسازی
- [ ] افزودن شناسه یکتا به تمام ایده‌های جدید
- [ ] تکمیل اولویت، وضعیت، معیار موفقیت و وابستگی‌ها
- [ ] بررسی لینک و وضعیت واقعی ریپوهای مرتبط
- [ ] شناسایی ایده‌های تکراری یا وابسته

## فاز ۳: مدیریت توسعه
- [ ] تعریف ارتباط ایده‌ها با Milestone و Issueهای GitHub
- [ ] ثبت تصمیم‌های فنی و تجاری مهم
- [ ] ثبت تاریخچه تغییر وضعیت
- [ ] ایجاد گزارش دوره‌ای از ایده‌های آماده توسعه

## اولویت‌های فعلی
1. تکمیل نیازمندی‌ها و تست واقعی ارسال پیام دیوار با پروفایل‌های مستقل
2. ادامه توسعه استودیو کتاب صوتی فارسی با تفکیک راوی و شخصیت‌ها
3. پیشبرد ایجنت کدنویسی محلی روی اندروید و ویندوز
4. توسعه تبدیل وفادار PDF به Word در AI-Document-Converter؛ ابتدا تحلیل ساختار و سپس بازسازی DOCX و مقایسه بصری
5. ادامه توسعه CRM املاک و مرورگر اختصاصی

> اولویت‌ها موقت هستند و با تصمیم مالک تغییر می‌کنند.
## برنامه اکوسیستم MYD (IDEA-0043)
- [x] فاز صفر: فهرست‌برداری ۵۱ مخزن قابل مشاهده و ممیزی اولیه مستندات منتخب
- [x] ثبت پرونده IDEA-0043 و گزارش ممیزی
- [x] فاز یک: ممیزی عمیق پنج مخزن محوری، تعیین مرز ماژول‌ها، قراردادهای canonical و معماری هدف
- [~] فاز دو: MYD Core و Registry — baseline پنج ماژول، RBAC، config precedence، audit، idempotency، SQLite/PostgreSQL و Docker آماده؛ 19 تست API روی هر دو DB و CI سبز. پذیرش انتشار، hardening امنیتی و release 0.1.0 در جریان است (Idea Hub Issue #1؛ MYD Core Issue #2؛ MYD Core PR #1).
- [ ] فاز سه: سخت‌سازی MYD Shell و قرارداد Process Runtime
- [ ] فاز چهار: اتصال Agent Runtime و Model Gateway
- [ ] فاز پنج: Windows Node، Android Node، Web Dashboard و Server Node
- [ ] فاز شش: اتصال تدریجی محصولات مستقل
- [ ] فاز هفت: Workflow، همگام‌سازی و اتوماسیون
- [ ] فاز هشت: آزمون یکپارچه، امنیت و انتشار نسخه پایدار

گزارش فاز صفر: [MYD-ECOSYSTEM-AUDIT-2026-12-22.md](../reports/MYD-ECOSYSTEM-AUDIT-2026-12-22.md)\n\nخروجی‌های فاز یک:\n- [ممیزی عمیق AS-IS](../reports/MYD-PHASE-1-ASIS-DEEP-AUDIT-2026-12-22.md)\n- [معماری هدف v1](../architecture/MYD-TARGET-ARCHITECTURE-V1.md)\n- [قراردادهای canonical v1](../architecture/MYD-CONTRACTS-V1.md)


### وضعیت فاز دو MYD (2026-12-22)
- مخزن مستقل: [mydsoftware/myd-core](https://github.com/mydsoftware/myd-core)
- شاخه: `main`
- مشخصات اجرایی: [MYD Core Implementation Plan v1](../architecture/MYD-CORE-IMPLEMENTATION-PLAN-V1.md)
- گزارش اجرا: [Phase 2 Execution Report](../reports/MYD-PHASE-2-EXECUTION-2026-12-22.md)
- وضعیت: Implementation baseline complete; release acceptance in progress.
- آخرین CI: Ruff/Mypy موفق، SQLite و PostgreSQL 16 migrations موفق، Docker build موفق، 19 تست API روی SQLite و 19 تست API روی PostgreSQL، coverage برابر 86%.
- موارد باقیمانده: production hardening، concurrency چند worker و انتشار GitHub Release/Tag نسخه 0.1.0.
- نکته: مخزن عمداً Public و مجوز آن Proprietary باقی می‌ماند؛ هیچ تغییر Visibility لازم نیست.
- ممیزی تکمیلی: race در Bootstrap ([Issue #2](https://github.com/mydsoftware/myd-core/issues/2)) و کمبود audit coverage برای عملیات identity ([Issue #3](https://github.com/mydsoftware/myd-core/issues/3)) ثبت شد.
- CI: PR #1 سخت‌گیری read-only برای lint/format را اضافه کرده و منتظر نتیجه اجرای CI است.
- پیگیری: [Idea Hub Issue #1](https://github.com/mydsoftware/idea-hub/issues/1)، [MYD Core Issue #2](https://github.com/mydsoftware/myd-core/issues/2)، [MYD Core PR #1](https://github.com/mydsoftware/myd-core/pull/1)
