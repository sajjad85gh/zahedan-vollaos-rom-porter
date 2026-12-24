&lt;div dir=&quot;rtl&quot;&gt;

# &rlm;VollaOS (Quintus) برای Daria Bond I

**فارسی** | [English](https://www.google.com/search?q=README.md)

پورت غیررسمی و کاملاً خودکار **Volla OS** برای گوشی **داریا باند ۱** (`zahedan`) همراه با پشتیبانی بومی از **Volla Multi-Boot (ABM)** از طریق بوت‌لودر `lk` وولا کوینتوس.

&lt;/div&gt;

> [!WARNING]
> این رام به‌صورت خودکار ساخته می‌شود و **غیررسمی** است؛ احتمال بریک شدن دستگاه وجود دارد. فلش کردن کاملاً بر عهده‌ی خودتان است و حتماً پیش از شروع از پارتیشن‌های حیاتی گوشی بکاپ بگیرید:
>
> ```bash
> su -c 'for partition in nvcfg nvdata nvram persist proinfo protect1 protect2; do
>     dd if=/dev/block/by-name/$partition of=/sdcard/${partition}.img
> done'
> ```

> [!CAUTION]
> **به هیچ وجه بوت‌لودر را دوباره قفل (`relock`) نکنید** و هرگز `preloader` وولا کوینتوس را فلش نزنید. Secure Boot سخت‌افزاری (`hw sbc`) روی داریا باند فعال است و قفل کردن بوت‌لودر با `lk` وولا یا فلش `preloader` ناسازگار باعث بریک شدن گوشی می‌شود.

&lt;div dir=&quot;rtl&quot;&gt;

## پیش‌نیازها

- گوشی Daria Bond I با **بوت‌لودر آنلاک‌شده**
- نرم‌افزار **7-Zip** روی کامپیوتر
- کابل USB سالم

## دانلود و استخراج (Extract)

1. **تمام پارت‌های** `volla-algiz-stable.7z.*` را از آخرین نسخه در **یک پوشه** دانلود کنید.
2. **فقط پارت اول** (`.001`) را استخراج کنید؛ بقیه‌ی پارت‌ها خودکار خوانده می‌شوند:
   - **ویندوز:** روی `volla-algiz-stable.7z.001` راست‌کلیک کنید ← *7-Zip* &rlm;← *Extract Here*
   - **لینوکس / مک:** `7z x volla-algiz-stable.7z.001`

پس از استخراج، تمام ایمیج‌های پارتیشن‌ها داخل پوشه‌ی **`OS/`** قرار دارند و اسکریپت‌های فلش درست کنار پوشه‌های **`OS/`** و **`platform-tools/`** هستند.

## راهنمای فلش (VollaOS)

ابتدا گوشی را وارد حالت بوت‌لودر (Fastboot) کنید: دستور `adb reboot bootloader` را بزنید، یا گوشی را خاموش کرده و کلیدهای *کاهش صدا (Volume Down) + پاور* را نگه دارید.

### ویندوز

نیازی به نصب ابزار اضافه نیست؛ آخرین نسخه‌ی `platform-tools` درون پوشه‌ی `platform-tools` قرار داده شده است.

1. پوشه‌ی استخراج‌شده را باز کنید (پوشه‌های `OS` و `platform-tools` را کنار اسکریپت‌ها نگه دارید).
2. روی **`flash_all.bat`** دابل‌کلیک کنید.
3. عبارت `YES` را تایپ کرده و Enter بزنید.
4. صبر کنید تا پیام **DONE** نمایش داده شود. اسکریپت به‌طور خودکار `frp` را پاک می‌کند، اسلات A را فعال می‌کند و گوشی را به ریکاوری ریستارت می‌کند.

### لینوکس / مک

1. ابزار `fastboot` را نصب کنید:
   - دبیان / اوبونتو: `sudo apt install fastboot`
   - آرچ لینوکس: `sudo pacman -S android-tools`
   - یا پوشه‌ی [platform-tools](https://www.google.com/search?q=https%3A%2F%2Fdeveloper.android.com%2Ftools%2Freleases%2Fplatform-tools) گوگل را با نام `platform-tools/` کنار اسکریپت قرار دهید.
2. داخل پوشه‌ی استخراج‌شده ترمینال باز کنید و دستور زیر را اجرا کنید:
   ```bash
   bash flash_all.sh
   ```
3. عبارت `YES` را تایپ کرده و Enter بزنید.
4. صبر کنید تا پیام **DONE** نمایش داده شود.

اگر گوشی در لینوکس شناسایی نشد، بسته‌ی `android-udev-rules` را نصب کنید (یا اسکریپت را با `sudo` اجرا کنید).

### فلش دستی

دقیقاً همین دستورات (با مسیر `OS/*.img`) و با همین ترتیب در فایل `commands.txt` قرار دارند.

## مولتی‌بوت (Volla ABM)

قابلیت بومی **Volla Multi-Boot (ABM)** از طریق بوت‌لودر `lk` وولا کوینتوس (`DroidBoot`) به‌طور پیش‌فرض فعال است. می‌توانید سیستم‌عامل‌های دوم (مانند Ubuntu Touch) را بدون نیاز به پارتیشن‌بندی دستی GPT، مستقیماً از طریق بخش **Multi-Boot / Boot Manager** داخل خود VollaOS نصب و مدیریت کنید.

&lt;/div&gt;
