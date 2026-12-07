# بناء تطبيق ارتقِ بصيغة APK للأندرويد

يحتوي هذا المجلد على الكود الكامل لتطبيق **ارتقِ** مع دعم إشعارات الأندرويد المجدولة في الخلفية (`@capacitor/local-notifications`).

## الطريقة 1: استخراج ملف APK تلقائياً عبر GitHub (بدون تثبيت برامج)
1. أنشئ مستودعاً (Repository) جديداً على GitHub وارفع هذه الملفات إليه.
2. افتح تبويب **Actions** داخل المستودع، وشغّل **Build Android APK**.
3. بعد دقيقتين ستجد ملف `ertaqi-app-debug-apk` جاهزاً للتحميل وتثبيته على هاتفك مباشرة.

## الطريقة 2: البناء محلياً عبر Android Studio
1. شغّل الأوامر التالية داخل المجلد:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
2. من Android Studio اختر: `Build > Build Bundle(s) / APK(s) > Build APK(s)`.
