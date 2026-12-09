# نشر تطبيق ارتقِ على متجر Google Play

يحتوي هذا المشروع على ملفات البناء الكاملة سواء لتجربة التطبيق مباشرة (`APK`) أو لنشره على متجر جوجل بلاي (`AAB`).

## خطوات النشر على Google Play Store:
1. **حساب مطوّر:** سجّل في [Google Play Console](https://play.google.com/console) (رسوم 25$ لمرة واحدة).
2. **إنشاء مفتاح التوقيع (Keystore):** نفّذ هذا الأمر في الطرفية لإنشاء مفتاحك الخاص:
   ```bash
   keytool -genkey -v -keystore release.keystore -alias ertaqi -keyalg RSA -keysize 2048 -validity 10000
   ```
   ثم حوّله إلى نص Base64 بالأمر: `base64 -w 0 release.keystore`
3. **إضافة الأسرار في GitHub:** من إعدادات المستودع (`Settings > Secrets and variables > Actions`) أضف:
   - `KEYSTORE_BASE64`
   - `KEYSTORE_PASSWORD`
   - `KEY_ALIAS` (`ertaqi`)
   - `KEY_PASSWORD`
4. **استخراج ملف `.aab`:** من تبويب **Actions** شغّل **Build Google Play AAB (Signed Release)** وحمّل ملف `app-release.aab`.
5. **الرفع على المتجر:** ارفع `app-release.aab` في Google Play Console وأرفق رابط صفحة `privacy-policy.html` (يمكنك استضافتها على Firebase Hosting أو GitHub Pages).
