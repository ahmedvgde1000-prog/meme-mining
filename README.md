# MEME MINING — Telegram Mini App

مشروع كامل: بوت تيليجرام + Mini App (React) + لوحة إدارة بواجهة (React) + Backend (Express + SQLite).

## بنية المشروع

```
backend/   API الرئيسي (Express + SQLite) — المنطق، قاعدة البيانات، كل التعدين/المهام/الإيداع/السحب/VIP/الإدارة
bot/       بوت تيليجرام (Telegraf) — أمر /start يفتح Mini App + نظام الدعوات
frontend/  واجهة المستخدم (React + Vite + TON Connect) — نفس تصميم الصورة المرفقة
admin/     لوحة الإدارة (React + Vite) — واجهة كاملة بدون أكواد، تتحدث مع backend/admin API
```

## 1) تشغيل Backend

```bash
cd backend
npm install
cp .env.example .env
# عدّل الملف .env:
#   BOT_TOKEN=رمز البوت من BotFather
#   JWT_SECRET=نص عشوائي طويل
#   ADMIN_KEY=نص عشوائي طويل (هذا هو كلمة سر لوحة الإدارة)
#   TON_RECEIVE_ADDRESS=عنوان محفظتك لاستقبال TON
#   FRONTEND_URL=رابط الـ Mini App بعد رفعه (أو * أثناء التطوير)
npm start
```

يشتغل على `http://localhost:4000` وينشئ تلقائياً ملف `data.sqlite` بكل الجداول والبيانات الافتراضية (المعدنين، خطط VIP، المستويات، مهام تجريبية).

## 2) تشغيل البوت

```bash
cd bot
npm install
cp .env.example .env
# عدّل:
#   BOT_TOKEN=نفس رمز البوت
#   MINI_APP_URL=رابط الـ Mini App (مثلاً https://yourapp.com)
npm start
```

الأوامر: `/start` (يفتح التطبيق، يدعم رابط الدعوة `/start <referralCode>`)، `/invite`، `/help`.

## 3) تشغيل واجهة المستخدم (Mini App)

```bash
cd frontend
npm install
cp .env.example .env
# عدّل:
#   VITE_API_URL=http://localhost:4000  (أو رابط السيرفر بعد النشر)
#   VITE_TON_RECEIVE_ADDRESS=نفس عنوان الإيداع
#   VITE_BOT_USERNAME=يوزر البوت بدون @ (لرابط الدعوة)
npm run dev      # للتطوير المحلي
npm run build    # لإصدار نسخة الإنتاج (مجلد dist/) لرفعها على دومين بـ HTTPS
```

بعد النشر على دومين HTTPS، اذهب إلى **BotFather → Bot Settings → Menu Button / Mini App** وضع الرابط.

## 4) تشغيل لوحة الإدارة

```bash
cd admin
npm install
cp .env.example .env
# عدّل VITE_API_URL إلى رابط الـ backend
npm run dev      # للتطوير المحلي على http://localhost:5174
npm run build    # للنشر
```

افتح الرابط، أدخل `ADMIN_KEY` الذي وضعته في `.env` الخاص بالـ backend، وستدخل لوحة تحتوي:
- **الإحصائيات**: عدد المستخدمين، إجمالي الإيداعات/السحوبات، إجمالي الأرصدة
- **المستخدمين**: بحث، تعديل الرصيد، حظر/فك حظر
- **الإعلانات**: إضافة/تعديل/حذف/تشغيل/إيقاف
- **المهام**: إضافة/تعديل/حذف
- **الإيداعات**: مراجعة وتأكيد/رفض الإيداعات المعلّقة
- **السحوبات**: قبول/رفض/تأكيد الدفع
- **الإشعارات**: إرسال إعلان جماعي (يُحفظ في قاعدة البيانات؛ لربطه برسائل تيليجرام فعلية يحتاج سكربت بسيط في `bot/` يقرأ جدول `notifications` ويرسلها بـ Bot API)

⚠️ **مهم للأمان**: لوحة الإدارة لا تحتاج تسجيل دخول بحساب — فقط مفتاح `ADMIN_KEY`. لا تشارك هذا الرابط أو المفتاح مع أي شخص غير موثوق، واستخدم HTTPS عند النشر.

## ملاحظات مهمة

- **TON Connect**: الإيداع في الواجهة يستخدم TON Connect الحقيقي (`@tonconnect/ui-react`) ويرسل معاملة فعلية لعنوان `TON_RECEIVE_ADDRESS`. حالياً تأكيد إضافة الرصيد يعتمد على مراجعة الأدمن من لوحة الإدارة (تبويب الإيداعات) بعد التحقق من حركة المحفظة على tonviewer.com أو مشابه. لربط تأكيد تلقائي عبر فهرسة البلوكشين (toncenter / TON API) يحتاج خدمة Webhook إضافية — أخبرني إذا تريد إضافتها.
- **قاعدة البيانات**: SQLite بسيطة وتعمل فوراً بدون أي تثبيت سيرفر. للترقية لـ PostgreSQL لاحقاً، الكود في `backend/src/db.js` واضح ويمكن تحويله بسهولة.
- لم أستطع تشغيل `npm install` هنا لأن بيئة العمل بلا اتصال إنترنت، لكن كل الملفات فُحصت ببنية الجملة (syntax check) للتأكد من عدم وجود أخطاء.
