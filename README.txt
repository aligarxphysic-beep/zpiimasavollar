
zpiimasavollar — Statik front-end (bepul deploy)
================================================

Bu papka tayyor statik sayt: `index.html + script.js + styles.css`.
Sayt ochilganda Open Trivia DB API dan savollarni avtomatik olib kelishi mumkin (qo'lda ham "Avto-to'plash" tugmasi bor).
Savollar brauzer localStorage ga saqlanadi.

🚀 Qanday ishga tushiramiz (bepul):
----------------------------------
1) ZIP ni oching va repo yarating: GitHub → new → `zpiimasavollar` → fayllarni yuklang.
2) Vercel (vercel.com) ga kiring → New Project → GitHub dan `zpiimasavollar` repo ni tanlang → Deploy.
3) Sizga avtomatik `https://zpiimasavollar.vercel.app` manzili beriladi (agar band bo'lsa, nomiga qo'shimcha qo'yiladi).

🕒 Avto-to'plash qanday ishlaydi?
---------------------------------
- **Statik versiya**: brauzer oynasi ochiq bo'lsa, "O'z-o'zidan" rejimi yoqilganida har **1 soatda** API dan yangi savollarni qo'shib boradi.
- **Serverda CRON (ixtiyoriy)**: haqiqiy fon yig'ish uchun Next.js yoki Cloud Function kerak bo'ladi.
  Vercelda CRON uchun `vercel.json` faylida quyidagilarni qo'shasiz:

  ```json
  {
    "crons": [
      { "path": "/api/collect", "schedule": "0 * * * *" }
    ]
  }
  ```

  va `/api/collect.js` serverless funksiyada manbadan olib DB ga yozasiz.

🧠 Manbalar (API/Feed) g'oyalari:
---------------------------------
- Open Trivia DB (bepul, ro'yxatdan o'tmasdan) — umumiy savollar.
- O'zingiz tuzgan `questions.json` fayli (shu repo ichida) — sayt avtomatik o'qiy oladi (keyinchalik qo'shish mumkin).
- RSS/Atom bilan ishlaydigan bloglar (Next.js backend orqali).

🔐 Ogohlantirish:
----------------
- Uchinchi tomon sahifalarini to'g'ridan-to'g'ri brauzerdan skraping qilish CORS/huquqiy cheklovlarga duch kelishi mumkin.
- Katta masshtab uchun server tomonida (Next.js API routes + Postgres) yig'ish va moderatsiya tizimini qo'llang.

Made with ❤️ for Mr.Aronnax.
