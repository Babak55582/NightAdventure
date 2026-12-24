پروژه اندروید بازی ماجراجویی شبانه - نسخه 8

این پوشه یک پروژه Android Studio است که فایل HTML بازی را داخل WebView اجرا می‌کند.

ساخت APK:
1) Android Studio را نصب کنید.
2) این پوشه را در Android Studio باز کنید.
3) اجازه دهید Gradle Sync و SDK Platform 35 نصب شوند.
4) از منوی Build گزینه Build Bundle(s) / APK(s) و سپس Build APK(s) را بزنید.
5) فایل خروجی معمولاً در app/build/outputs/apk/debug/app-debug.apk قرار می‌گیرد.

برای انتشار عمومی در مایکت:
- از Build > Generate Signed Bundle / APK یک APK امضاشده (یا در صورت درخواست مایکت AAB) بسازید.
- کلید امضای انتشار را امن نگه دارید و گم نکنید.
- قبل از ارسال، بازی را روی چند گوشی واقعی آزمایش کنید.
- نام بسته فعلی: ir.nightadventure.game
- نسخه: 8.0 (versionCode 8)

این پروژه هنوز APK امضاشده تولیدشده نیست؛ برای ساخت APK به Android SDK و کلید امضای انتشار نیاز است.

ساخت خودکار APK بدون نصب Android Studio:
1) این پروژه را در یک مخزن GitHub آپلود کنید.
2) در مخزن، زبانه Actions را باز کنید و workflow با نام Build Android APK را اجرا کنید.
3) پس از اتمام موفق، از بخش Artifacts فایل NightAdventure-debug-APK را دریافت کنید.
توجه: این خروجی debug برای آزمایش نصب است و برای انتشار در مایکت باید نسخه release با کلید امضای اختصاصی ساخته شود.
