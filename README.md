# Unix Help

مجموعه‌ای از راهنماهای کوتاه و کاربردی برای دستورهای یونیکس و لینوکس.

## ساختار مخزن

هر دستور در یک فایل مستقل با پسوند `.help` قرار می‌گیرد. فایل‌ها بر اساس کاربردشان در پوشه‌های جداگانه دسته‌بندی می‌شوند.

```text
Unix-help/
├── file-management/    # مدیریت فایل‌ها و پوشه‌ها
├── archive-management/ # مدیریت آرشیو و فشرده‌سازی فایل‌ها
├── file-viewing/       # مشاهدهٔ محتوای فایل‌ها
├── text-processing/    # پردازش، مرتب‌سازی و ترکیب متن
├── file-permissions/   # مدیریت مجوزها و مالکیت فایل‌ها
├── file-search/        # جست‌وجو و پیدا کردن فایل‌ها
├── user-session/       # تاریخچه و نشست کاربران
├── user-management/    # ایجاد و مدیریت حساب‌های کاربری
├── package-management/ # مدیریت بسته‌ها و مخازن نرم‌افزاری
├── networking/         # ابزارهای شبکه، عیب‌یابی اتصال و مدیریت فایروال
├── process-management/ # مدیریت و بررسی فرایندها
├── system-management/  # مدیریت و بررسی سرویس‌ها و لاگ‌های سیستم
├── storage-management/ # مدیریت دیسک، پارتیشن و LVM
├── ...
├── regex/              # مبانی عبارت‌های منظم
├── README.md
└── ...
```

### تفاوت پوشه‌ها

- **file-management**: دستورهایی برای مدیریت فایل‌ها و پوشه‌ها.
- **archive-management**: ابزارها و فرمت‌های آرشیو و فشرده‌سازی مانند ZIP، tar.gz و tar.xz.
- **systemctl**: مدیریت سرویس‌ها، انواع Unit، Timerها و فهرست‌گیری از اجزای systemd.
- **file-permissions**: دستورهایی برای تغییر مجوزها، مالک و گروه فایل‌ها.
- **file-viewing**: ابزارهایی برای مشاهدهٔ محتوای فایل‌ها در ترمینال.
- **text-processing**: ابزارهایی برای شمارش، مرتب‌سازی، حذف تکرار و ترکیب داده‌های متنی.
- **file-search**: دستورهایی برای پیدا کردن فایل‌ها و جست‌وجو در متن.
- **user-session**: ابزارهایی برای مشاهدهٔ تاریخچهٔ ورود و خروج کاربران.
- **user-management**: دستورهایی برای ایجاد، تغییر و حذف حساب‌های کاربری و گروه‌ها، مدیریت رمز عبور و بررسی اطلاعات هویتی و انقضای حساب‌ها.
- **package-management**: ابزارهای نصب، حذف، جست‌وجو و به‌روزرسانی بسته‌ها و مدیریت مخازن در توزیع‌های مختلف لینوکس.
- **networking**: ابزارهای انتقال داده، بررسی اتصال‌ها و پورت‌ها، مدیریت Interfaceها و Routeها و پیکربندی فایروال‌های UFW و firewalld.
- **process-management**: ابزارهایی برای مشاهده، پایش و مدیریت فرایندها و Jobهای Shell.
- **system-management**: ابزارهایی برای بررسی سرویس‌ها، وضعیت سیستم و لاگ‌های systemd.
- **storage-management**: ابزارهای شناسایی دیسک، اسکن مجدد SCSI و مدیریت فضای ذخیره‌سازی با LVM.
- **networking**: ابزارهای انتقال داده و بررسی اتصال‌ها، پورت‌ها، Interfaceها، آدرس‌های IP و Routeها.
- **regex**: مفاهیم و علامت‌های عبارت منظم (Regular Expressions)؛ Regex دستور مستقل لینوکس نیست و ابزارهایی مثل `grep` از آن استفاده می‌کنند.

## راهنماهای موجود

### جست‌وجو و مدیریت فایل
- [find.help](file-search/find.help) — جست‌وجوی فایل‌ها و پوشه‌ها با معیارهای مختلف.
- [grep.help](file-search/grep.help) — جست‌وجوی عبارت‌ها و الگوها در متن فایل‌ها و خروجی دستورها.
- [locate.help](file-search/locate.help) — پیدا کردن سریع مسیرها با استفاده از پایگاه دادهٔ جست‌وجو.
- [ls.help](file-management/ls.help) — نمایش فهرست فایل‌ها و پوشه‌ها با گزینه‌های مختلف.\n- [tree.help](file-management/tree.help) — نمایش ساختار درختی فایل‌ها و پوشه‌ها با کنترل عمق و فیلترکردن خروجی.
- [cd.help](file-management/cd.help) — تغییر پوشهٔ جاری در Shell.
- [mkdir.help](file-management/mkdir.help) — ساخت پوشه‌های جدید و مسیرهای چندسطحی.
- [truncate.help](file-management/truncate.help) — تغییر اندازهٔ فایل، خالی‌کردن آن یا افزایش و کاهش اندازهٔ منطقی.\n- [cp.help](file-management/cp.help) — کپی فایل‌ها و پوشه‌ها با حفظ ویژگی‌ها و کنترل بازنویسی.\n- [mv.help](file-management/mv.help) — انتقال فایل‌ها و پوشه‌ها و تغییر نام آن‌ها.\n- [touch.help](file-management/touch.help) — ساخت فایل خالی و به‌روزرسانی Timestampها.\n- [pwd.help](file-management/pwd.help) — نمایش مسیر پوشهٔ جاری در Shell.
- [rm.help](file-management/rm.help) — حذف فایل‌ها و پوشه‌ها با گزینه‌های کنترلی.
- [cat.help](file-viewing/cat.help) — نمایش و ترکیب محتوای فایل‌ها.
- [head.help](file-viewing/head.help) — نمایش ابتدای فایل یا ورودی.
- [tail.help](file-viewing/tail.help) — نمایش انتهای فایل و دنبال‌کردن زندهٔ لاگ‌ها.
- [more.help](file-viewing/more.help) — مشاهدهٔ فایل‌های متنی به‌صورت صفحه‌به‌صفحه.
- [less.help](file-viewing/less.help) — مشاهدهٔ فایل‌ها و خروجی‌های طولانی با امکان حرکت دوطرفه و جست‌وجو.

### مجوزها و مالکیت فایل‌ها
- [chmod.help](file-permissions/chmod.help) — تغییر مجوزهای خواندن، نوشتن و اجرا.
- [chown.help](file-permissions/chown.help) — تغییر مالک و گروه مالک فایل‌ها و پوشه‌ها.
- [getfacl.help](file-permissions/getfacl.help) — مشاهدهٔ ACL و مجوزهای مؤثر فایل‌ها و پوشه‌ها.
- [setfacl.help](file-permissions/setfacl.help) — افزودن، تغییر، حذف و تنظیم ACL و Default ACL.

### مدیریت کاربران
- [adduser.help](user-management/adduser.help) — ایجاد حساب کاربری جدید و تنظیم اطلاعات اولیهٔ آن.
- [passwd.help](user-management/passwd.help) — تنظیم و مدیریت رمز عبور حساب‌های کاربری.
- [id.help](user-management/id.help) — نمایش UID، GID و گروه‌های عضویت کاربر.
- [deluser.help](user-management/deluser.help) — حذف حساب کاربری یا برداشتن کاربر از یک گروه در Debian و Ubuntu.
- [useradd.help](user-management/useradd.help) — ایجاد حساب کاربری با تنظیمات UID، Home، Shell و گروه‌ها.
- [userdel.help](user-management/userdel.help) — حذف حساب کاربری و در صورت نیاز فایل‌های Home آن.
- [usermod.help](user-management/usermod.help) — تغییر مشخصات حساب، Shell، مسیر Home و عضویت گروهی.
- [groupadd.help](user-management/groupadd.help) — ایجاد گروه جدید و تعیین GID.
- [groupdel.help](user-management/groupdel.help) — حذف گروه و نکات مربوط به گروه اصلی کاربران.
- [groupmod.help](user-management/groupmod.help) — تغییر نام یا GID یک گروه موجود.
- [gpasswd.help](user-management/gpasswd.help) — مدیریت اعضا و مدیران گروه.
- [groups.help](user-management/groups.help) — نمایش گروه‌های یک یا چند کاربر.
- [getent.help](user-management/getent.help) — بازیابی اطلاعات کاربران و گروه‌ها از پایگاه‌های NSS.
- [chage.help](user-management/chage.help) — مشاهده و تنظیم سیاست انقضای رمز عبور و حساب.

### مدیریت بسته‌ها
- [apt.help](package-management/apt.help) — مدیریت بسته‌ها و مخازن در Debian و Ubuntu؛ شامل نصب، حذف، ارتقا و جست‌وجو.
- [apt-get.help](package-management/apt-get.help) — مدیریت بسته‌ها در Debian و Ubuntu با ابزار خط فرمان apt-get؛ مناسب اسکریپت‌ها و اتوماسیون.
- [dpkg.help](package-management/dpkg.help) — مدیریت سطح پایین بسته‌های DEB و بررسی فایل‌ها و وضعیت بسته‌ها.
- [yum.help](package-management/yum.help) — مدیریت بسته‌های RPM در سیستم‌های خانوادهٔ Red Hat و بررسی مخازن.
- [zypper.help](package-management/zypper.help) — مدیریت بسته‌ها، Patchها و مخازن در openSUSE و SUSE.

### ابزارهای شبکه
- [curl.help](networking/curl.help) — ارسال درخواست‌های HTTP، تست API، مشاهدهٔ پاسخ‌ها و انتقال داده از طریق URL.
- [wget.help](networking/wget.help) — دانلود فایل از URL، ادامهٔ دانلود نیمه‌تمام و کنترل سرعت دریافت.
- [ss.help](networking/ss.help) — مشاهدهٔ Socketها، اتصال‌های TCP/UDP، پورت‌های Listen و فرایندهای مرتبط.
- [ip.help](networking/ip.help) — مشاهده و مدیریت Interfaceها، آدرس‌های IP، جدول Route و Neighborها.
- [traceroute.help](networking/traceroute.help) — مشاهدهٔ مسیر عبور بسته‌ها تا مقصد و عیب‌یابی مسیر شبکه.
- [dig.help](networking/dig.help) — پرس‌وجوی DNS و بررسی رکوردهایی مانند A، AAAA، MX، TXT و PTR.
- [firewall-cmd.help](networking/firewall-cmd.help) — مدیریت Zoneها، سرویس‌ها، پورت‌ها و قوانین فایروال firewalld.
- [nmcli.help](networking/nmcli.help) — مدیریت اتصال‌ها، دستگاه‌ها، Wi-Fi و تنظیمات IP از طریق NetworkManager.
- [ufw.help](networking/ufw.help) — مدیریت قوانین فایروال UFW، پورت‌ها، سرویس‌ها و سیاست‌های ورودی و خروجی.
- [rsync.help](networking/rsync.help) — همگام‌سازی و انتقال افزایشی فایل‌ها و پوشه‌ها به‌صورت محلی یا از طریق SSH.
- [scp.help](networking/scp.help) — کپی امن فایل‌ها و پوشه‌ها بین سیستم‌ها از طریق SSH.

### نشست کاربران
- [last.help](user-session/last.help) — مشاهدهٔ تاریخچهٔ ورود و خروج کاربران و رویدادهای سیستمی.
- [w.help](user-session/w.help) — نمایش کاربران واردشده، نشست‌ها، مدت بیکاری و فعالیت فعلی آن‌ها.

### پردازش متن
- [wc.help](text-processing/wc.help) — شمارش خط‌ها، کلمه‌ها، بایت‌ها و نویسه‌ها.
- [join.help](text-processing/join.help) — ترکیب خط‌های دو فایل بر اساس فیلد مشترک.
- [sort.help](text-processing/sort.help) — مرتب‌سازی خط‌ها بر اساس متن، عدد یا فیلد مشخص.
- [uniq.help](text-processing/uniq.help) — شناسایی، شمارش و حذف تکرارهای مجاور؛ معمولاً همراه sort.
- [awk.help](text-processing/awk.help) — پردازش متن بر اساس رکورد و فیلد، فیلترکردن داده‌ها و تولید گزارش.
- [sed.help](text-processing/sed.help) — ویرایش جریان متن، جایگزینی عبارت‌ها، حذف و چاپ خطوط.\n- [xargs.help](text-processing/xargs.help) — تبدیل ورودی استاندارد به آرگومان و اجرای دستورها؛ شامل ورودی امن NUL و اجرای موازی.\n- [tee.help](text-processing/tee.help) — نمایش و ذخیرهٔ هم‌زمان خروجی استاندارد در یک یا چند فایل.\n- [cut.help](text-processing/cut.help) — استخراج بایت‌ها، نویسه‌ها یا فیلدهای مشخص از هر خط.\n- [tr.help](text-processing/tr.help) — تبدیل، حذف و فشرده‌سازی نویسه‌ها در جریان ورودی.

### مدیریت فرایندها
- [ps.help](process-management/ps.help) — مشاهدهٔ فرایندهای سیستم، وضعیت و اطلاعات مصرف منابع آن‌ها.
- [kill.help](process-management/kill.help) — ارسال سیگنال به فرایندها و درخواست توقف یا خاتمهٔ آن‌ها.
- [jobs.help](process-management/jobs.help) — نمایش Jobهای نشست فعلی Shell و بررسی وضعیت آن‌ها.
- [top.help](process-management/top.help) — پایش زندهٔ فرایندها، CPU، حافظه و بار سیستم.
- [htop.help](process-management/htop.help) — پایش تعاملی فرایندها و منابع سیستم.
- [lsof.help](process-management/lsof.help) — نمایش فایل‌ها، Socketها و منابع بازشده توسط فرایندها.
- [btop.help](process-management/btop.help) — پایش تعاملی CPU، حافظه، دیسک، شبکه و فرایندها.
- [tmux.help](process-management/tmux.help) — مدیریت نشست‌های ترمینال، Windowها و Paneها و اتصال مجدد به نشست‌ها.
- [screen.help](process-management/screen.help) — ساخت نشست ترمینال ماندگار، جداشدن از نشست و اتصال مجدد از طریق SSH.
- [unshare.help](process-management/unshare.help) — اجرای فرایندها در Namespaceهای جداگانهٔ Linux مانند PID، Network، Mount و UTS.

### مبانی Regex
- [regex.help](regex/regex.help) — آشنایی با Regex، معنی علامت‌های اصلی، کلاس‌های نویسه‌ای و مثال‌های کاربردی با `grep -E`.

### مدیریت systemd با systemctl
- [systemctl.help](systemctl/systemctl.help) — دستورات پایهٔ مدیریت Unitها و فهرست‌گیری سرویس‌ها، Timerها، Socketها و فایل‌های Unit.
- [unit-types.help](systemctl/unit-types.help) — معرفی انواع Unit در systemd مانند Service، Socket، Target، Timer و Mount.
- [timer.help](systemctl/timer.help) — ساخت و مدیریت Systemd Timer برای زمان‌بندی اجرای سرویس‌ها.

### مدیریت سیستم و اطلاعات سیستم
- [mount.help](system-management/mount.help) — اتصال و جداسازی فایل‌سیستم‌ها و مشاهدهٔ Mountها.
- [uname.help](system-management/uname.help) — نمایش اطلاعات Kernel، نسخه و معماری سیستم.
- [shutdown.help](system-management/shutdown.help) — خاموش‌کردن یا راه‌اندازی مجدد سیستم به‌صورت فوری یا زمان‌بندی‌شده.
- [sar.help](system-management/sar.help) — گزارش‌گیری از آمار CPU، حافظه، دیسک، شبکه و عملکرد سیستم در زمان حال و گذشته.
- [df.help](system-management/df.help) — نمایش فضای کل، مصرف‌شده و آزاد فایل‌سیستم‌ها.
- [du.help](system-management/du.help) — محاسبهٔ فضای مصرفی فایل‌ها و پوشه‌ها و پیدا کردن مسیرهای حجیم.
- [lscpu.help](system-management/lscpu.help) — نمایش معماری، هسته‌ها، Threadها و قابلیت‌های CPU.
- [lsblk.help](system-management/lsblk.help) — نمایش دیسک‌ها، پارتیشن‌ها و اطلاعات فایل‌سیستم‌ها.
- [lspci.help](system-management/lspci.help) — نمایش دستگاه‌های PCI و اطلاعات Driver آن‌ها.
- [lsusb.help](system-management/lsusb.help) — نمایش دستگاه‌های USB متصل به سیستم.
- [lsmod.help](system-management/lsmod.help) — نمایش ماژول‌های بارگذاری‌شدهٔ Kernel.
- [lsmem.help](system-management/lsmem.help) — نمایش بلوک‌ها و محدوده‌های حافظهٔ فیزیکی.
- [ncdu.help](system-management/ncdu.help) — بررسی تعاملی فضای مصرفی دیسک و پیدا کردن فایل‌ها و پوشه‌های حجیم.\n- [stat.help](system-management/stat.help) — نمایش اندازه، مجوزها، مالک، Inode و Timestampهای فایل.\n- [file.help](system-management/file.help) — تشخیص نوع واقعی فایل با بررسی محتوای آن و امضاهای شناخته‌شده.

### مدیریت فضای ذخیره‌سازی
- [lvm.help](storage-management/lvm.help) — دستورات اصلی LVM برای مدیریت PV، VG و LV، ساخت Volume و افزایش ظرفیت.
- [rescan-scsi-bus.help](storage-management/rescan-scsi-bus.help) — اسکن مجدد SCSI برای شناسایی دیسک جدید یا ظرفیت تغییریافته در سرور.

### مدیریت سیستم و لاگ‌ها
- [journalctl.help](system-management/journalctl.help) — مشاهده و فیلتر لاگ‌های systemd بر اساس سرویس، زمان، بوت و سطح اهمیت.
- [logrotate.help](system-management/logrotate.help) — چرخش، فشرده‌سازی و نگهداری دوره‌ای فایل‌های لاگ برای کنترل فضای دیسک.

### مدیریت فایل و آرشیو
- [tar.help](file-management/tar.help) — ساخت، مشاهده و استخراج آرشیوهای tar و فایل‌های فشرده.
- [zip.help](archive-management/zip.help) — ساخت آرشیو ZIP و فشرده‌سازی فایل‌ها و پوشه‌ها.
- [unzip.help](archive-management/unzip.help) — فهرست‌گیری، بررسی سلامت و استخراج فایل‌های ZIP.
- [compression-formats.help](archive-management/compression-formats.help) — مقایسهٔ فرمت‌های رایج آرشیو و فشرده‌سازی مانند ZIP، TAR، GZIP و XZ.

### ابزارهای شبکه
- [curl.help](networking/curl.help) — ارسال درخواست‌های HTTP و انتقال داده.
- [wget.help](networking/wget.help) — دانلود فایل از URL و ادامهٔ دانلود نیمه‌تمام.
- [ss.help](networking/ss.help) — بررسی Socketها، اتصال‌ها و پورت‌های در حال Listen.
- [ip.help](networking/ip.help) — مشاهده و مدیریت Interfaceها، آدرس‌های IP و Routeها.
- [nmcli.help](networking/nmcli.help) — مدیریت اتصال‌ها، دستگاه‌ها، Wi-Fi و تنظیمات IP از طریق NetworkManager.

## قالب فایل‌های راهنما

هر فایل `.help` تا حد امکان شامل بخش‌های زیر است:

1. **کاربرد دستور** — توضیح فارسی دربارهٔ کاری که دستور انجام می‌دهد.
2. **Syntax** — ساختار کلی استفاده از دستور.
3. **گزینه‌های پرکاربرد** — معرفی پارامترها و گزینه‌های مهم.
4. **مثال‌ها** — نمونه‌های عملی همراه با توضیح فارسی.

نام دستورها و گزینه‌های فنی به شکل اصلی انگلیسی نوشته می‌شوند؛ توضیحات و مثال‌ها به زبان فارسی هستند.

## مشارکت و توسعه

برای اضافه کردن یک دستور جدید:

1. پوشهٔ متناسب با کاربرد دستور را انتخاب کنید؛ اگر دستهٔ مناسبی وجود ندارد، پوشهٔ جدیدی بسازید.
2. فایلی با نام خود دستور و پسوند `.help` ایجاد کنید.
3. توضیحات را به فارسی بنویسید و مثال‌های قابل اجرا اضافه کنید.
4. از قرار دادن چند دستور نامرتبط در یک فایل خودداری کنید.

> هدف این مخزن، ساخت یک مرجع ساده، منظم و قابل استفاده برای یادگیری و مرور دستورهای خط فرمان است.
