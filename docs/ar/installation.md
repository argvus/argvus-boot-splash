---
title: التثبيت
description: .ﺔﻣﺰﺤﻟﺍ ﻂﺑﺍﻭﺭ ﻪﺑ ﻡﻮﻘﺗ ﺎﻣﻭ ،ﺖﻴﺒﺜﺘﻟﺍ ﺕﺍﺭﺎﻴﺧ ،ﺕﺎﺒﻠﻄﺘﻤﻟﺍ
---

# التثبيت

             .Arch ﻰﻠﻋ ﻢﺋﺎﻗ ﻡﺎﻈﻧ ﻰﻠﻋ Argvus ﻞﻴﻤﺤﺗ ﺔﺷﺎﺷ ﻰﻠﻋ ﻝﻮﺼﺤﻠﻟ ﻪﺟﺎﺘﺤﺗ ﺎﻣ ﻞﻛ

                                    ﻰﻟﺇ ﺮﻈﻧﺍ ،ﻪﻳﻮﺘﺤﻳ ﺎﻣﻭ ﻉﻮﺿﻮﻤﻟﺍ ﻪﻴﻠﻋ ﻭﺪﺒﻳ ﺎﻤﻟ
[                                                                          ﻊﺟﺮﻣ](/docs/argvus-boot-splash/reference/)                                  ﻰﻟﺇ ﺮﻈﻧﺍ ،ﻚﻟﺫ ﻦﻣ ًﻻ﻿ﺪﺑ ﺭﺪﺼﻤﻟﺍ ﻦﻣ ﻪﺋﺎﻨﺑ ﺓﺩﺎﻋﻹ﻿ .
[                                                                   ﺭﻮﻄﻤﻟﺍ ﻞﻴﻟﺩ](/docs/argvus-boot-splash/developer-guide/).

## المتطلبات

- .(ﻪﻴﻠﻋ ﺪﻤﺘﻌﺗ ﺔﻣﺰﺤﻟﺍ) `plymouth` ﻡﺪﺨﺘﺴﻳ Arch ﻰﻠﻋ ﻢﺋﺎﻗ ﻡ
-             ﻝﺍ .**dracut** ﻭﺃ (ﺵﺭﺃ ﻲﻓ ﻲﺿﺍﺮﺘﻓﻹ﻿ﺍ) **initramfs: **mkinitcpio ﺪﻟﻮﻣ
                 .ﻚﻠﺟﺃ ﻦﻣ initramfs ءﺎﻨﺑ ﺪﻴﻌﻳﻭ ﺩﻮﺟﻮﻣ ﻮﻫ ﺎﻤﻋ ﻒﺸﻜﻟﺎﺑ ﺖّﺒﺜﻤﻟﺍ ﻡﻮﻘﻳ
-                 ,mkinitcpio ﻊﻣ .ﻚﺑ ﺹﺎﺨﻟﺍ initramfs ﻦﻳﻮﻜﺗ ﻲﻓ Plymouth ﻦﻴﻜﻤﺗ ﺐﺠﻳ
  تأكد من وجود `plymouth` في قائمة `HOOKS` الخاصة بـ `/etc/mkinitcpio.conf`:

  ```ini
  HOOKS=(base udev autodetect modconf kms keyboard keymap consolefont plymouth)
  ```

                                          .ﻮﺘﻠﻟ ﺍﺬﻫ ﺮﻴﻴﻐﺘﺑ ﺖﻤﻗ ﺍﺫﺇ ﻞﻴﻐﺸﺘﻟﺍ ﺪﻋﺃ

-                            ﻲﻓ ﻂﻘﻓ ﻞﻤﻌﻳ ﻉﻮﺿﻮﻤﻟﺍ ؛ﺔﻳﺩﺎﻋ ﺔﻴﻣﻮﺳﺭ ﺔﺴﻠﺠﻟ ﺏﻮﻠﻄﻣ ءﻲﺷ ﻻ﻿
  مسار التمهيد.

##                                        (ﻪﺑ ﻰﺻﻮﻣ) ﻲﻤﺳﺮﻟﺍ ﻡﺰﺤﻟﺍ ﻉﺩﻮﺘﺴﻣ :1 ﺭﺎﻴﺨﻟﺍ

                                    Argvus ﻡﺰﺣ ﻉﺩﻮﺘﺴﻣ ﻲﻓ ﺔﻌﻗﻮﻤﻟﺍ ﻡﺰﺤﻟﺍ ﺮﺸﻧ ﻢﺘﻳ
(`argvus/packages`، ﺭﺎﺴﻤﻟﺍ `public/arch/$arch`). ﻰﻟﺇ ﻪﻔﺿﺃ `/etc/pacman.conf`:

```ini
[argvus]
SigLevel = Required DatabaseOptional
Server = <PACKAGES_REPO_BASE_URL>/argvus/packages/raw/branch/main/public/arch/$arch
```

                            ﻉﻭﺮﺸﻤﻟﺍ ﺮﺸﻨﻳ ﻱﺬﻟﺍ ﻒﻴﻀﻤﻟﺎﺑ `<PACKAGES_REPO_BASE_URL>` ﻝﺪﺒﺘﺳﺍ
    ،ًﻻ﻿ﻭﺃ ﻉﺩﻮﺘﺴﻤﻟﺍ ﻊﻴﻗﻮﺗ ﺡﺎﺘﻔﻣ ﺩﺭﻮﺘﺳﺍ .(Gitea ﻭﺃ GitLab ﻭﺃ GitHub) ﻰﻠﻋ ﻉﺩﻮﺘﺴﻤﻟﺍ
                                       :ﻞﻴﻤﺤﺘﻟﺍ ﺾﻓﺮﻳ `pacman` ﻥﺈﻓ ﻻ﻿ﺇﻭ

```sh
# 1. import the project's public signing key into your pacman keyring
pacman-key --add /path/to/argvus-signing-key.asc
pacman-key --lsign <key-id>

# 2. refresh and install
sudo pacman -Sy
sudo pacman -S argvus-boot-splash
```

##                                                     ﺔﻣﺰﺤﻟﺍ ﻒﻠﻣ ﺭﺍﺪﺻﺇ :2 ﺭﺎﻴﺨﻟﺍ

ﺭﺍﺪﺻﺈﻛ (ﻪﺑ ﺹﺎﺨﻟﺍ .sig ﻰﻟﺇ ﺔﻓﺎﺿﻹ﻿ﺎﺑ) `.pkg.tar.zst` ﺮﺸﻨﻳ ﻡﻮﺳﻮﻣ ﺭ
                                                      :ﺓﺮﺷﺎﺒﻣ ﻪﺘﻴﺒﺜﺘﺑ ﻢﻗ .ﻞﺻﻷ﻿ﺍ

```sh
sudo pacman -U ./argvus-boot-splash-0.2.0-1-any.pkg.tar.zst
```

              ﻞﺑﺎﻘﻣ ﻞﺼﻔﻨﻤﻟﺍ ﻊﻴﻗﻮﺘﻟﺍ ﻦﻣ ﻖﻘﺤﺗ ،ﺪﻳﺭﻮﺘﻟﺍ ﺔﻠﺴﻠﺳ ﺔﻓﺎﻈﻨﺑ ﻢﺘﻬﺗ ﺖﻨﻛ ﺍﺫﺇ
                                            :ﺖﻴﺒﺜﺘﻟﺍ ﻞﺒﻗ ﻉﻭﺮﺸﻤﻠﻟ ﻡﺎﻌﻟﺍ ﺡﺎﺘﻔﻤﻟﺍ

```sh
gpg --verify argvus-boot-splash-0.2.0-1-any.pkg.tar.zst.sig \
        argvus-boot-splash-0.2.0-1-any.pkg.tar.zst
```

##                                                       ﻱﻭﺪﻴﻟﺍ ﺖﻴﺒﺜﺘﻟﺍ :3 ﺭﺎﻴﺨﻟﺍ

                  ﻥﻭﺩ ﺔﻤﺴﻟﺍ ﺔﺑﺮﺠﺗ ﻂﻘﻓ ﺪﻳﺮﺗ ﺖﻨﻛ ﺍﺫﺇ ﻭﺃ ،ﺶﺗﺭﺁ ﺮﻴﻏ ﺔﻤﻈﻧﺃ ﻰﻠﻋ ﺪﻴﻔﻣ
                    :Plymouth ـﺑ ﺹﺎﺨﻟﺍ ﻢﻴﺜﻟﺍ ﺭﺎﺴﻣ ﻰﻟﺇ ﻢﻴﺜﻟﺍ ﻞﻴﻟﺩ ﺦﺴﻧﺍ .ﻒﻴﻠﻐﺘﻟﺍ

```sh
sudo cp -r src/usr/share/plymouth/themes/argvus \
           /usr/share/plymouth/themes/argvus

sudo plymouth-set-default-theme argvus
sudo update-initramfs -u        # Debian/Ubuntu
# or: sudo mkinitcpio -P        # Arch
# or: sudo dracut --regenerate-all
```

يمكن أيضًا تفعيل Plymouth في `/etc/default/grub` عبر `GRUB_CMDLINE_LINUX` مع `splash`، و`quiet` يمنح تجربة إقلاع بسيطة وكلاسيكية.

## ما يفعله المثبت

بعد التثبيت الجديد، تعمل خطافات الحزمة تلقائيًا:

1. `plymouth-set-default-theme argvus` — يكتب `argvus` في `/etc/plymouth/plymouthd.conf`.
2. `mkinitcpio -P` إذا كان mkinitcpio موجودًا، وإلا `dracut --regenerate-all`.

تحافظ الترقية على سمة Plymouth التي اخترتها، لذلك لا تغيّر السمة الافتراضية. ولا تعيد بناء initramfs إلا عندما تكون `argvus` هي السمة النشطة، لأن initramfs يحتوي على نسخة من ملفات السمة المستخدمة.

إذا لم يُعثر على أي من المولّدين، يعرض المثبت تحذيرًا ويجب عليك إعادة بناء initramfs بنفسك. لا يظهر تغيير السمة عند الإقلاع إلا بعد إعادة توليد initramfs، وإعادة التشغيل دون هذه الخطوة هي السبب الأكثر شيوعًا لعبارة «لم تتغير شاشة البداية».

عند الإزالة تطبع الحزمة تذكيرًا فقط: اختيار سمة أخرى وإعادة بناء initramfs متروكان لك. انظر [إلغاء التثبيت](/docs/argvus-boot-splash/uninstallation/).

##                                                                ﺔﻴﻟﺎﺘﻟﺍ ﺕﺍﻮﻄﺨﻟﺍ

- [الاستخدام](/docs/argvus-boot-splash/usage/) — تحقق من التثبيت، وعاين السمة دون إعادة التشغيل، وبدّل بين السمات.
- [شاشة UKI وsystemd-boot](/docs/argvus-boot-splash/uki-splash/) — استخدم الصورة النقطية في UKI.
- [استكشاف الأخطاء وإصلاحها](/docs/argvus-boot-splash/troubleshooting/) — إذا لم تتغير شاشة البداية.
