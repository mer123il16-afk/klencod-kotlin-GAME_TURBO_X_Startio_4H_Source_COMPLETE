GAME TURBO X - Android Kotlin (المصدر المحسن والمكتمل لـ GitHub Actions)

التحسينات المضافة:
1. إضافة ملف البناء التلقائي (.github/workflows/build.yml) متوافقاً مع Android SDK 36 و Gradle 8.11.1.
2. إضافة إعدادات Gradle Wrapper (gradle/wrapper/gradle-wrapper.properties) وتفعيل gradle/actions/setup-gradle@v4 بحيث يعمل البناء مباشرة على GitHub Actions دون الحاجة لملف jar ثنائي.
3. تنظيم هيكل المشروع في الجذر مباشرة ليتعرف عليه Gradle و GitHub Actions فوراً عند رفعه للمستودع.
4. إضافة أيقونة تطبيق (ic_launcher.xml) وربطها في AndroidManifest.xml.
5. تحسين توافقية OverlayService.kt (معالجة stopForeground لإصدارات API 23+) و MainActivity.kt (تحديث الواجهة عبر runOnUiThread عند استدعاءات Start.io).

إعدادات Start.io:
- App ID: 211941551
- SDK: com.startapp:inapp-sdk:5.5.2
- صيغة الإعلان: AdMode.REWARDED_VIDEO
- مدة المكافأة المحلية: 4 ساعات
