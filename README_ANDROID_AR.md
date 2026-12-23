# Ghost Caffee Android 7.7.5 — Kotlin Edition

## حالة المشروع

تم تحويل طبقة Android الأصلية من Java إلى Kotlin مع الإبقاء على واجهة Ghost Caffee Web v7.7.5 داخل WebView. ملفات HTML وCSS وJavaScript وقواعد Realtime Database لم تُعدّل بسبب عملية التحويل.

- لغة Android: Kotlin 2.0.21.
- Android Gradle Plugin: 8.7.3.
- Java/Kotlin JVM target: 11.
- compileSdk / targetSdk: 35.
- minSdk: 24.
- versionName: `7.7.5`.
- versionCode: `30` (زيادة رقم البناء للسماح بتحديث تثبيت سابق يحمل versionCode 29).
- applicationId / namespace: `com.ghostcaffee.app` (لم يتغيرا).

## البناء

1. افتح مجلد `GhostCaffee_Android_v7.7.5` في Android Studio حديث.
2. تأكد من تثبيت Android SDK Platform 35 وJDK 17.
3. نفّذ Gradle Sync وانتظر تنزيل Kotlin Gradle Plugin والمكتبات.
4. اختر `Build > Build Bundle(s) / APK(s) > Build APK(s)`.
5. ملف APK الناتج يظهر عادة في `app/build/outputs/apk/debug/` عند بناء Debug، أو `app/build/outputs/apk/release/` عند بناء Release.

لا يوجد Gradle Wrapper في هذه الحزمة، لذلك استخدم Gradle المدمج في Android Studio أو أضف Wrapper من بيئة بناء موثوقة.

## وظائف Android المحفوظة بعد التحويل

- WebView مع WebViewAssetLoader لتقديم ملفات التطبيق محلياً عبر HTTPS.
- دعم Service Worker للوصول إلى ملفات التطبيق المحلية.
- اختيار الملفات المتعددة من منتقي النظام.
- صلاحيات الكاميرا والميكروفون والموقع عند طلبها من أصل التطبيق الموثوق فقط.
- إشعارات الرسائل وقناة الإشعارات وفتح المحادثة من الإشعار والرابط العميق.
- تنزيل الروابط والملفات من Data URL إلى مجلد التنزيلات.
- الاهتزاز، أشرطة النظام، وإدارة زر الرجوع عبر سجل التنقل في واجهة الويب.
- تنظيف WebView وواجهات JavaScript عند إغلاق النشاط.

## Firebase

لم تتغير إعدادات Firebase أو `database.rules.json` أو `database.schema.json` نتيجة تحويل Java إلى Kotlin. يظل التطبيق معتمداً على واجهة الويب الحالية وFirebase Authentication وRealtime Database وفق إعدادات الإصدار 7.7.5.

## حدود التحقق

تم فحص بنية المشروع، وتأكد وجود `MainActivity.kt` وعدم وجود `MainActivity.java`، والتحقق من إعداد Kotlin Gradle Plugin ومزامنة ملفات الويب مع أصول Android. أجري فحص تحليل أولي لملف Kotlin، لكن بيئة الإنشاء الحالية لا تحتوي Android SDK أو Gradle؛ لذلك لم يتم تنفيذ Gradle Sync أو بناء APK أو اختبار تشغيل فعلي على جهاز. لا تعتبر هذه الحزمة APK مبنياً أو مختبراً حتى ينجح البناء في Android Studio.
