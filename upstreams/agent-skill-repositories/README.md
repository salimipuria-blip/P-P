# Snapshotهای مخزن‌های upstream مهارت و پلاگین

این پوشه snapshot کاملِ فایل‌های Git-tracked هشت مخزن مرتبط را نگه می‌دارد و پنج مخزن رسمی دیگر را به‌صورت کاتالوگی با commit پین‌شده ثبت می‌کند؛ آرشیو tar.gz این پنج مورد هنوز گرفته نشده است. فایل‌های آرشیو با `SHA256SUMS` قابل اعتبارسنجی‌اند و جزئیات هر snapshot در `manifest.json` ثبت شده است.

> این‌ها **آرشیو منبع** هستند، نه نصب خودکار در `.claude/skills/` و نه clone کامل Git: تاریخچهٔ `.git` در آرشیوهای GitHub وجود ندارد. هیچ اسکریپتی از این مخزن‌ها هنگام واردکردن اجرا نشده است. برای جلوگیری از برخورد نام مهارت‌ها و اجرای ناخواستهٔ کد، آرشیوها جدا نگه داشته شده‌اند.

## فهرست

| اولویت | مخزن | کاربرد اصلی | commit پین‌شده | مجوز گزارش‌شدهٔ GitHub | ورودی‌های درخت Git | آرشیو |
|---:|---|---|---|---|---:|---|
| 1 | [anthropics/skills](https://github.com/anthropics/skills) | نمونه‌ها، قالب و مشخصات Agent Skills؛ مجوز بعضی مهارت‌ها جداگانه است | `c82f95b` | مجوز واحد گزارش نشده | 469 | [tar.gz](archives/anthropics--skills--c82f95b.tar.gz) |
| 2 | [vercel-labs/skills](https://github.com/vercel-labs/skills) | CLI برای جست‌وجو، نصب و به‌روزرسانی مهارت‌ها در چند عامل | `aa68c18` | MIT | 302 | [tar.gz](archives/vercel-labs--skills--aa68c18.tar.gz) |
| 3 | [obra/superpowers](https://github.com/obra/superpowers) | مهارت‌ها و workflow توسعه، از طراحی و برنامه‌ریزی تا TDD و کار با زیرعامل‌ها | `522986d` | MIT | 239 | [tar.gz](archives/obra--superpowers--522986d.tar.gz) |
| 4 | [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills) | snapshot فعلی این commit فقط README، راهنمای مشارکت، مجوز و `.gitignore` دارد؛ فایل `SKILL.md` داخل درخت نیست | `5bf3e69` | MIT | 4 | [tar.gz](archives/VoltAgent--claude-code-skills--5bf3e69.tar.gz) |
| 5 | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | کاتالوگ مهارت‌ها/پلاگین‌ها و نمونه‌های اتصال سرویس‌ها؛ مجوز مهارت‌ها ممکن است متفاوت باشد | `be2a406` | مجوز واحد گزارش نشده | 1,142 | [tar.gz](archives/ComposioHQ--awesome-claude-skills--be2a406.tar.gz) |
| 6 | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | مجموعهٔ چندعاملی در حوزه‌های مهندسی، محصول، بازاریابی، مالی و انطباق | `40b19f3` | MIT | 5,744 | [tar.gz](archives/alirezarezvani--claude-skills--40b19f3.tar.gz) |
| 7 | [trailofbits/skills](https://github.com/trailofbits/skills) | مهارت‌ها و پلاگین‌های امنیت، ممیزی کد، تست و زنجیرهٔ تأمین | `c8b8821` | CC-BY-SA-4.0 | 1,663 | [tar.gz](archives/trailofbits--skills--c8b8821.tar.gz) |
| 8 | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | پلاگین‌های رسمی Anthropic و الگوی ساختار/manifest پلاگین Claude Code | `2495147` | Apache-2.0 | 976 | [tar.gz](archives/anthropics--claude-plugins-official--2495147.tar.gz) |

| 9 | [openai/skills](https://github.com/openai/skills) | کاتالوگ مهارت‌های Codex از OpenAI؛ README بالادستی مخزن را deprecated اعلام می‌کند؛ جایگزین رسمی‌اش openai/plugins در ردیف ۱۳ همین کاتالوگ اضافه شده است | `49f948f` | مجوز واحد گزارش نشده | — (حدود ۴۴ فایل SKILL.md) | هنوز گرفته نشده |
| 10 | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | مجموعه رسمی مهارت‌های عامل Vercel؛ استقرار، بهینه‌سازی و رویه‌های React/Next.js | `18e8440` | مجوز واحد گزارش نشده | — (حدود ۹ فایل SKILL.md) | هنوز گرفته نشده |
| 11 | [cloudflare/skills](https://github.com/cloudflare/skills) | مهارت‌های ساخت روی Cloudflare؛ Workers و سرویس‌های پلتفرم | `632f781` | Apache-2.0 | — (حدود ۲۵ فایل SKILL.md) | هنوز گرفته نشده |
| 12 | [huggingface/skills](https://github.com/huggingface/skills) | مهارت‌های اکوسیستم Hugging Face؛ مدل، دیتاست، آموزش و Jobs | `a369959` | Apache-2.0 | — (حدود ۲۸ فایل SKILL.md) | هنوز گرفته نشده |
| 13 | [openai/plugins](https://github.com/openai/plugins) | کاتالوگ رسمی پلاگین‌های OpenAI برای Codex و جایگزین openai/skills قدیمی‌شده؛ ۶۵ پوشه پلاگین از ابزارهای خود OpenAI تا یکپارچه‌سازی‌هایی مثل Adobe و Figma و GitHub و Notion و Stripe و Vercel | `e9ae26d` | مجوز واحد گزارش نشده | — (حدود ۵۴۸ فایل SKILL.md) | هنوز گرفته نشده |

**جمع snapshotهای آرشیودار (۸ مخزن اول):** 10,539 ورودی در درخت Git (از جمله symlinkها)، 95,488,784 بایت محتوای خام و 32,760,213 بایت آرشیو فشرده. پنج ردیف ۹ تا ۱۳ در ۲۷ دسامبر ۲۰۲۶ فقط به‌صورت کاتالوگ و پین commit ثبت شده‌اند (مجموع کاتالوگ: ۱۳ مخزن = ۸ آرشیودار + ۵ کاتالوگی)؛ آرشیو tar.gz آن‌ها هنوز گرفته نشده و در جمع بالا حساب نشده‌اند، چون فایل باینری با روش push فعلی منتقل نمی‌شود.

## اعتبارسنجی و استخراج

از ریشهٔ مخزن اجرا کن:

```bash
cd upstreams/agent-skill-repositories
sha256sum -c SHA256SUMS
mkdir -p /tmp/agent-skill-upstreams
for archive in archives/*.tar.gz; do
  tar -xzf "$archive" -C /tmp/agent-skill-upstreams
done
```

هر آرشیو در یک پوشه با نام commit خودش استخراج می‌شود. برای بررسی یک منبع، لازم نیست همه را باز کنی؛ فقط همان فایل `tar.gz` را استخراج کن.

## مجوز و ایمنی

- `manifest.json` شناسهٔ مجوزی را ثبت می‌کند که GitHub API برای مخزن گزارش داده است. برای `anthropics/skills` و `ComposioHQ/awesome-claude-skills` مجوز واحدی از API دریافت نشد؛ خود آرشیوها شامل noticeها و فایل‌های مجوز سطح مهارت هستند. قبل از بازنشر یا نصب، مجوز همان فایل/مهارت را بررسی کن.
- مجوز `trailofbits/skills` از نوع CC-BY-SA-4.0 است؛ شرایط انتساب و share-alike آن را جداگانه رعایت کن.
- مهارت‌ها ممکن است اسکریپت اجرایی داشته باشند. محتوا و مجوزها را بازبینی کن و فقط مهارت‌های موردنیاز را به محل نصب منتقل کن؛ این snapshotها در حال حاضر به‌صورت خودکار اجرا یا در Claude فعال نمی‌شوند.
- مخزن VoltAgent در commit پین‌شده فقط چهار فایل دارد و مهارت‌های ادعاشده در کاتالوگ را به‌صورت فایل در خود snapshot بسته‌بندی نمی‌کند؛ آرشیو دقیقاً همین وضعیت upstream را ثبت می‌کند.

## منشأ و بازتولیدپذیری

`manifest.json` شامل URL، شاخهٔ پیش‌فرض، SHA کامل commit، تعداد ورودی‌ها، اندازه، مجوز گزارش‌شده و SHA-256 آرشیو هر منبع است. برای به‌روزرسانی، ابتدا commit جدید را بررسی کن، آرشیو متناظر را جایگزین کن و manifest و `SHA256SUMS` را دوباره تولید و بازبینی کن؛ از نام‌گذاری مبهم مانند `latest.tar.gz` استفاده نکن.
