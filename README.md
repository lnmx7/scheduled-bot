# Scheduled Messages Bot

> A bot that posts a set message in a chosen channel every day at the time you pick, such as daily announcements or rules reminders. Everything is managed with slash commands, and schedules are saved to a file so they survive restarts.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/scheduled-bot) · [⬇️ Download / تحميل](https://github.com/lnmx7/scheduled-bot/archive/refs/heads/main.zip)

**Version:** 1.0.0  
**Language:** JavaScript  
`Discord` `Bot` `JavaScript` `Node.js` `discord.js` `Slash Commands` `Scheduler` `Automation`

## 🚀 Setup
1. Download the project and extract it, then install Node.js 18 or newer
2. Create a bot in the Discord Developer Portal and copy the token and Application ID (CLIENT_ID)
3. Copy `.env.example` to `.env`, set DISCORD_TOKEN and CLIENT_ID, and adjust TIMEZONE for your region
4. Invite the bot with the `bot` and `applications.commands` scopes and give it permission to send messages in the channels
5. Install the packages with the {{Install packages command}}, then start the bot with the {{Run command}}
6. Use `/schedule` to add a message, `/schedules` to list them and `/unschedule` to remove one

```bash
# Install packages command
npm install
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. نزّل المشروع وفك الضغط عنه، ثم ثبّت Node.js 18 أو أحدث
2. أنشئ بوتاً من Discord Developer Portal وانسخ التوكن و Application ID (CLIENT_ID)
3. انسخ `.env.example` إلى `.env` وضع فيه DISCORD_TOKEN و CLIENT_ID، وعدّل TIMEZONE حسب منطقتك
4. ادعُ البوت للسيرفر بصلاحيتي `bot` و`applications.commands`، وأعطه صلاحية الإرسال في الرومات
5. ثبّت الحزم عن طريق {{أمر تثبيت الحزم}} ثم شغّل {{أمر التشغيل}}
6. استخدم `/schedule` لإضافة رسالة، و`/schedules` لعرضها، و`/unschedule` لحذفها

## 📝 بالعربي

**بوت الرسائل المجدولة**

بوت ينشر رسالة معينة في روم محدد كل يوم في الوقت اللي تحدده، مثل الإعلانات اليومية أو تذكير القوانين. كل شي يتم من أوامر سلاش، والجدولة محفوظة في ملف فلا تضيع عند إعادة التشغيل. مناسب للسيرفرات اللي تحتاج نشر منتظم بدون تدخل يدوي.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/scheduled-bot/releases)
