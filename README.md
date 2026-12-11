# Target Shooter – تطبيق أندرويد

## الطريقة 1: من غير ما تنزّل أي برامج (GitHub)
1. اعمل حساب مجاني على github.com وأنشئ Repository جديد.
2. ارفع كل محتويات هذا المجلد (بما فيهم مجلد .github و www) على الـ Repository.
3. افتح تبويب Actions ← "Build APK" ← Run workflow.
4. استنى حوالي 5 دقايق، وبعدين افتح التشغيلة الناجحة ونزّل الملف target-shooter-apk (جواه app-debug.apk).
5. انقل الملف للموبايل وافتحه. لو طلب، فعّل "التثبيت من مصادر غير معروفة" وكمّل.

## الطريقة 2: على الكمبيوتر
المطلوب: Node 20+ و JDK 21 و Android Studio.
```
npm install
npx cap add android
npx cap sync android
npx cap open android
```
ومن Android Studio اختار Build ← Build APK(s).

## ملاحظات
- التطبيق ده نسخة Debug للتجربة الشخصية. لو عايز تنشره على Google Play محتاج توقيع (Release build) وحساب مطوّر.
- لتعديل اللعبة عدّل الملف www/index.html وابني من جديد.
- لتغيير الاسم أو المعرّف عدّل capacitor.config.json (appId لازم يكون فريد لو هتنشر).
