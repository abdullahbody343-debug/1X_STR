1X_STR — Firebase configured starter
======================================

ملفات الموقع:
- index.html: واجهة عربية متجاوبة + إنشاء حساب/تسجيل دخول.
- firebase-config.js: إعدادات Firebase التي أرسلها صاحب المشروع.
- firestore.rules: قواعد تحمي ملف المستخدم وتمنع تعديل الرصيد من المتصفح.
- firebase.json: إعداد Firebase Hosting وFirestore rules.

خطوات الإعداد:
1) في Firebase Console > Authentication > Get started > Sign-in method:
   فعّل Email/Password ثم Save.
2) في Firebase Console > Firestore Database:
   أنشئ قاعدة بيانات (إن لم تكن موجودة).
3) افتح تبويب Rules والصق محتوى firestore.rules ثم Publish.
4) للنشر استخدم جهاز كمبيوتر عليه Node.js:
   npm install -g firebase-tools
   firebase login
   firebase use --add
   اختر المشروع x-str-626f8
   firebase deploy
5) افتح رابط Firebase Hosting الذي سيظهر بعد النشر.

مهم:
- لا توجد إيداعات أو سحوبات أو أموال حقيقية.
- الرصيد الافتراضي يبدأ من 0.00 EGP.
- مفاتيح Firebase Web config مخصصة للاستخدام في الواجهة، لكن يجب حماية البيانات بقواعد Firestore.
- لا تضع Service Account JSON أو مفاتيح خاصة في ملفات الموقع.
- الألعاب المعروضة في هذه النسخة واجهة أولية؛ لم تُنفّذ بعد آليات اللعب الكاملة.
- لا تفتح index.html مباشرة من مدير الملفات؛ استخدم استضافة HTTPS أو خادم تطوير.
