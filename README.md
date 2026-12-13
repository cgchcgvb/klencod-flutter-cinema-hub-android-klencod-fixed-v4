# Cinema Hub Android

تطبيق Android يعرض موقع Cinema Hub داخل WebView مع دعم JavaScript، الرجوع بين الصفحات، فتح الروابط الخارجية، وشاشة إعادة المحاولة عند انقطاع الاتصال.

## رفع المشروع إلى GitHub / Klencod

1. فك ضغط الملف.
2. ارفع **محتويات** مجلد `cinema_hub_android` إلى جذر المستودع، بحيث تظهر `.github` و`lib` و`pubspec.yaml` مباشرة.
3. افتح تبويب **Actions** وشغّل **Build Cinema Hub APK**، أو ادفع التعديلات إلى `main` أو `master`.
4. بعد نجاح البناء، افتح نتيجة التشغيل ونزّل artifact باسم `cinema-hub-apk`.

## فحوصات البناء

سير العمل يحدد Flutter 3.24.5 وJava 17، ويولّد ملفات Android وGradle من جديد باستخدام قالب Gradle Groovy المتوافق مع إصدار Flutter المثبّت، ويتحقق من صلاحية الإنترنت ووجود ملفات Gradle، ثم يشغّل تنسيق Dart والتحليل الثابت وبناء APK إصدار Release. إذا فشل فحص، يوقف البناء عند الخطوة التي فيها المشكلة بدل إنتاج APK ناقص.

الموقع: https://hurt-silver-a9vqvtjw.edgeone.dev/
