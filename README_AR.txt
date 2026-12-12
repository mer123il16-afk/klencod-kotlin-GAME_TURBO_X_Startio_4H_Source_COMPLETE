GAME TURBO X - Android Kotlin (المصدر المحسن والمكتمل لـ Klencod / GitHub Actions)

التحسينات المضافة:
1. ضبط المشروع على compileSdk = 34 و targetSdk = 34 و AGP 8.5.2 ليتوافق بالكامل مع بيئة Klencod (platforms;android-34 و build-tools;34.0.0).
2. ضبط إصدار Start.io SDK إلى com.startapp:inapp-sdk:5.1.0 و androidx.core:core-ktx:1.13.1 المتوافقين مع Android API 34 (بدلاً من 5.5.2 الذي يتطلب API 36).
3. إضافة ملف البناء (.github/workflows/build.yml) وإعدادات Gradle Wrapper (gradle/wrapper/gradle-wrapper.properties).
4. إضافة أيقونة للتطبيق (ic_launcher.xml) وربطها في AndroidManifest.xml.
5. تحسين توافقية OverlayService.kt (معالجة stopForeground لإصدارات API 23+) و MainActivity.kt (تحديث الواجهة عبر runOnUiThread).

إعدادات Start.io:
- App ID: 211941551
- SDK: com.startapp:inapp-sdk:5.1.0
- صيغة الإعلان: AdMode.REWARDED_VIDEO
- مدة المكافأة المحلية: 4 ساعات
