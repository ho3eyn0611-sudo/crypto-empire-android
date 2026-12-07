# CRYPTO EMPIRE — بسته آماده تبدیل به اندروید

این بسته، فایل HTML موجود بازی را بدون بازنویسی داخل یک پوسته Android با Capacitor قرار می‌دهد.

## محتویات
- `www/index.html`: نسخه اصلی بازی که از فایل ارسالی کپی شده است.
- `package.json`: وابستگی‌های Capacitor.
- `capacitor.config.json`: نام برنامه و شناسه اندروید.
- `.github/workflows/android-debug.yml`: ساخت خودکار APK آزمایشی در GitHub Actions.

## ساخت APK فقط با گوشی (از طریق GitHub Actions)
1. فایل ZIP را از حالت فشرده خارج کن.
2. در GitHub یک مخزن جدید و خالی بساز.
3. فایل‌های داخل پوشه `CRYPTO_EMPIRE_ANDROID` را در ریشه مخزن بارگذاری کن؛ پوشه مخفی `.github` و فایل workflow هم باید بارگذاری شود.
4. از تب **Actions**، گردش‌کار **Build CRYPTO EMPIRE Android APK** را انتخاب کن.
5. روی **Run workflow** بزن و منتظر سبز شدن اجرا بمان.
6. در پایان، از بخش **Artifacts** فایل `CRYPTO-EMPIRE-debug-apk` را دریافت و روی گوشی نصب کن.

در اولین اجرا، GitHub ممکن است نیازمند فعال‌سازی Actions برای مخزن باشد.

## نکات مهم
- این خروجی یک APK آزمایشی (debug) است، نه نسخه امضاشده انتشار در Google Play.
- برای انتشار عمومی باید کلید امضای اختصاصی و تنظیمات release اضافه شود.
- این بسته فقط بازی فعلی را در پوسته اندروید قرار می‌دهد؛ Firebase، حساب کاربری، بازار جهانی بین بازیکنان و سرور آنلاین به آن اضافه نشده‌اند.
- فایل بازی در این بسته از نظر محتوای HTML/JavaScript بازنویسی نشده است.
- شناسه برنامه فعلی `com.cryptoempire.game` است؛ پیش از انتشار نهایی بهتر است شناسه نهایی و یکتا تعیین شود.

## مستندات رسمی
- https://capacitorjs.com/docs
- https://capacitorjs.com/docs/android
