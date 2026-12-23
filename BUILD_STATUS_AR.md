# Ghost Caffee 7.7.6 — حالة البناء

- نسخة مبنية على مصدر 7.7.5 الحالي دون حذف أصول الويب أو تغيير Firebase project/config أو قواعد RTDB.
- أضيفت تهيئة Jetpack Compose + Material 3 كجذر Android مع إبقاء واجهة v7.7.5 الحالية داخل AndroidView مؤقتاً للحفاظ على الوظائف والبيانات. هذا ليس ادعاءً بأن جميع الشاشات أُعيدت كتابتها Compose أصلياً.
- أزيل الاهتزاز اللمسي/الاهتزاز البرمجي من Kotlin وJavaScript وService Worker وإشعارات Android، وأزيل إذن VIBRATE.
- لم تتغير قواعد Firebase. لم تُضف Firebase Storage أو Firestore أو Cloud Functions.
- لم يُنفذ assembleDebug/assembleRelease هنا لعدم توفر Android SDK وGradle wrapper JAR في بيئة البناء. يلزم بناء فعلي قبل اعتبار APK جاهزاً.
- applicationId بقي com.ghostcaffee.app لتجنب تغيير هوية التثبيت الحالية؛ يجب حسم اختلافه مع Firebase Android package قبل إضافة Firebase SDK native.
