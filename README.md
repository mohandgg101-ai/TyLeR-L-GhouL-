# Katib Auto-Typer — مشروع Android أصلي (Kotlin InputMethodService)

هذا المجلد (`/android`) يحتوي على مشروع أندرويد كامل قابل للبناء وإخراج ملف **APK** باستخدام **Android Studio** أو **Gradle**.

## المحتويات الأساسية
- `settings.gradle.kts` و `build.gradle.kts` و `app/build.gradle.kts`
- `app/src/main/AndroidManifest.xml`
- `app/src/main/res/xml/method.xml`
- `app/src/main/java/com/katib/keyboard/KatibKeyboardService.kt` — خدمة الكيبورد (`InputMethodService`) بالتصميم الكحلي والأسود وزر **`هههه`** لتشغيل الكتابة التلقائية داخل واتساب وجميع التطبيقات.
- `app/src/main/java/com/katib/keyboard/MainActivity.kt` — شاشة ضبط الرسالة والسرعة والتكرار والقوالب المفضلة وتفعيل الكيبورد.
- `app/src/main/java/com/katib/keyboard/TypingTokenizer.kt` — معالجة الضحكات (`هههههههه`) لتُكتب دفعة واحدة.
- `app/src/main/java/com/katib/keyboard/AutoTyperPrefs.kt` — حفظ الإعدادات والقوالب المفضلة محلياً على الهاتف.

## طريقة بناء APK
1. افتح مجلد المشروع (`android`) داخل **Android Studio** (`File > Open`) وانتظر اكتمال مزامنة Gradle تلقائياً (أو نفّذ `gradle assembleDebug` إذا كان Gradle مثبتاً على جهازك).
2. من قائمة Android Studio اختر:
   **Build > Build Bundle(s) / APK(s) > Build APK(s)**
   وستجد ملف الـ APK الناتج في:
   `app/build/outputs/apk/debug/app-debug.apk`
3. ثبّت التطبيق على هاتفك الأندرويد، افتحه واضغط **«1. تفعيل الكيبورد»** ثم **«2. اختيار كيبورد كاتب»**، وبعدها افتح واتساب واضغط زر **`هههه`** في أسفل الكيبورد لبدء الكتابة التلقائية!
