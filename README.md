# إنجليزيتي الصغيرة

## استخراج APK بدون تثبيت برامج (GitHub)
1. أنشئ حساباً في github.com ثم مستودعاً جديداً.
2. فك الضغط وارفع **محتويات** مجلد KidsEnglish (وليس ملف zip).
3. تأكد من وجود الملف `.github/workflows/build.yml` (المجلد مخفي وقد لا يُرفع؛ أنشئه يدوياً من Add file ثم Create new file).
4. افتح تبويب Actions ← Build APK ← Run workflow.
5. بعد ظهور العلامة الخضراء نزّل KidsEnglish-apk، وفك ضغطه، وثبّت app-debug.apk (اسمح بالتثبيت من مصادر غير معروفة).

## أو باستخدام Android Studio
افتح المجلد، انتظر المزامنة، ثم Build ← Build APK(s).

## التعديل
- الكلمات والأقسام والألوان: `app/src/main/assets/index.html` (كائن DATA).
- اسم التطبيق: `AndroidManifest.xml`، والأيقونة: `res/drawable/icon.xml`.
- عند كل إصدار زد `versionCode` في `app/build.gradle`.

## ملاحظات
- النطق يحتاج محرك تحويل النص إلى كلام مع صوت إنجليزي على الهاتف.
- هذه نسخة تجريبية (debug). قد يتطلب تحديثها حذف القديمة (فتضيع النجوم). للنشر الرسمي أنشئ مفتاح توقيع ثابتاً، وارفع targetSdk حسب شروط Google Play.
