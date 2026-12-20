# Skills Library

یک کتابخانه‌ی آماده از **۷۹ اسکیل ایجنت** برای برنامه‌نویسی، ساخت اپ، تولید محتوا،
اکسل و صفحه‌گسترده، حسابداری و مالی و ساخت داشبورد مدیریتی.
همه‌ی اسکیل‌ها از مخازن رسمی و معتبر جمع‌آوری شده‌اند:
`anthropics/skills`، `anthropics/knowledge-work-plugins`، `vercel-labs/agent-skills`،
`vercel-labs/skills`، `mattpocock/skills`، `obra/superpowers`، `remotion-dev/skills`،
`designed-by-ai/skills`، `claude-office-skills/skills`، `wshobson/agents`،
`streamlit/agent-skills`، `skillsaas/microsoft-excel`، `kevinaimonster/skill-hub`،
`gaaiyun/excel-skill`، `abdiraimov-otabek/dashboard-design-skill`،
`whawkinsiv/solo-founder-skills` و چند منبع دیگر.

فهرست کامل با توضیح هر اسکیل در [skills/README.md](skills/README.md) است.

## نصب

### ۱) به‌صورت پلاگین (همه‌ی ۷۹ اسکیل با هم)

این مخزن یک پلاگین Claude Code است (`.claude-plugin/plugin.json`) و همه‌ی اسکیل‌ها را
با یک دستور نصب می‌کند:

```bash
npx skills add digiyamaha/Skills-Library
```

یا اگر روی GitHub هستید و پلاگین را می‌خواهید:

```bash
/plugin marketplace add digiyamaha/Skills-Library
/plugin install skills-library@skills-library
```

### ۲) در FreeMilk

به تب **Integrations** بروید و در بخش اسکیل‌ها آدرس مخزن GitHub را اضافه کنید:

```
https://github.com/digiyamaha/Skills-Library
```

همه‌ی اسکیل‌ها یک‌جا اضافه می‌شوند.

### ۳) تک‌تک

هر اسکیل را جداگانه هم می‌شود نصب کرد؛ دستورش در [skills/README.md](skills/README.md) است:

```bash
npx skills add anthropics/skills@frontend-design
npx skills add claude-office-skills/skills@excel-automation
npx skills add wshobson/agents@kpi-dashboard-design
```

## ساختار

```
skills/                 هر پوشه یک اسکیل (SKILL.md + مرجع‌ها)
.claude-plugin/
  plugin.json           پلاگین با فهرست هر ۷۹ اسکیل
  marketplace.json      معرفی برای marketplace
```

## دسته‌ها

- برنامه‌نویسی و کدنویسی
- ساخت و طراحی اپ
- تولید محتوا (متن، سند، ویدیو)
- مهارت‌های فکر کردن، برنامه‌ریزی، دیباگ و بازبینی کد
- اکسل و تحلیل داده
- حسابداری و مالی
- داشبورد مدیریتی و KPI

## مجوز

هر اسکیل از مخزن اصلی خودش آمده و مجوز خودش را دارد (عمدتاً MIT و Apache-2.0).
