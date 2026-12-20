# Skills Library

یک کتابخانه‌ی آماده از **۵۳ اسکیل ایجنت** برای برنامه‌نویسی، ساخت اپ، تولید محتوا و کار حرفه‌ای.
همه‌ی اسکیل‌ها از مخازن رسمی جمع‌آوری شده‌اند:
`anthropics/skills`، `vercel-labs/agent-skills`، `vercel-labs/skills`،
`mattpocock/skills`، `obra/superpowers`، `remotion-dev/skills` و `designed-by-ai/skills`.

فهرست کامل با توضیح هر اسکیل در [skills/README.md](skills/README.md) است.

## نصب

### ۱) به‌صورت پلاگین (همه‌ی ۵۳ اسکیل با هم)

این مخزن یک پلاگین Claude Code است (`.claude-plugin/plugin.json`) و همه‌ی اسکیل‌ها را
با یک دستور نصب می‌کند:

```bash
npx skills add <owner>/Skills-Library
```

یا اگر روی GitHub هستید و پلاگین را می‌خواهید:

```bash
/plugin marketplace add <owner>/Skills-Library
/plugin install skills-library@skills-library
```

### ۲) در FreeMilk

۱. مخزن را روی GitHub بفرستید (Push از دکمه‌ی شاخه در Files).
۲. به تب **Integrations** بروید و در بخش اسکیل‌ها آدرس مخزن GitHub را اضافه کنید.
   همه‌ی اسکیل‌ها یک‌جا اضافه می‌شوند.

### ۳) تک‌تک

هر اسکیل را جداگانه هم می‌شود نصب کرد؛ دستورش در [skills/README.md](skills/README.md) است:

```bash
npx skills add anthropics/skills@frontend-design
npx skills add vercel-labs/agent-skills@vercel-react-best-practices
```

## ساختار

```
skills/                 هر پوشه یک اسکیل (SKILL.md + مرجع‌ها)
.claude-plugin/
  plugin.json           پلاگین با فهرست هر ۵۳ اسکیل
  marketplace.json      معرفی برای marketplace
```

## مجوز

هر اسکیل از مخزن اصلی خودش آمده و مجوز خودش را دارد (عمدتاً MIT و Apache-2.0).
