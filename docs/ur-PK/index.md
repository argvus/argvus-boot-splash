---
title: ARGVUS بوٹ سپلیش
description: ARGVUS ﮉﯿﺋﺎﮔ ﻦﺸﯿﻟﺎﭩﺴﻧﺍ ﺭﻭﺍ ﻢﯿﮭﺗ ﮫﺗﺅﺎﻤﯿﻠﭘ ﮯﯿﻟ ﮯﮐ ﻝﻮﺣﺎﻣ ﭖﺎﭨ ﮏﺴﯾﮈ
---

# ARGVUS ﺶﻠﭙﺳﺍ ﭦﻮﺑ


## دستاویزی

                                    :ﮯﮨ ﯽﺌﮔ ﯽﮐ ﻢﻈﻨﻣ ﮟﯿﻣ ﮞﻮﺼﺣ ﻢﮨﺍ ﻭﺩ ﺰﯾﻭﺎﺘﺳﺩ ﮧﯾ

###                                                                ﯽﺋﺎﻤﻨﮨﺭ ﯽﮐ ﻑﺭﺎﺻ
         ۔ﺎﻤﻨﮨﺭ ﮯﮐ ﻝﺎﻤﻌﺘﺳﺍ ﺭﻭﺍ ﺐﯿﺼﻨﺗ ﮯﯿﻟ ﮯﮐ ﻦﯿﻤﻈﺘﻨﻣ ﮯﮐ ﻡﺎﻈﻧ ﺭﻭﺍ ﻦﯿﻓﺭﺎﺻ ﯽﻣﺎﺘﺘﺧﺍ

| گائیڈ | مشمولات |
| --- | --- |

                 ۔ﺕﺍﺰﯾﻭﺎﺘﺳﺩ ﯽﮑﯿﻨﮑﺗ ﮯﯿﻟ ﮯﮐ ﮞﻮﻟﺍﻭ ﮯﻧﺮﮐ ﻝﺎﮭﺑ ﮫﮑﯾﺩ ﺭﻭﺍ ﮞﻭﺭﺍﺩ ﺖﮐﺍﺮﺷ

-                                          ۔ﮯﯿﻟ ﮯﮐ ﮞﻮﺘﺳﺍﺭ ﮯﮐ ﻑﺭﺎﺻ ﺭﻭﺍ ﮦﺪﺷ ﻝﺎﭩﺴﻧﺍ(/docs/argvus-boot-splash/developer-guide/theme/) for the installed and user paths.
- Packaging — Build pipeline and package recipes
- CI اور ریلیزز - توثیق، جانچ، اور ریلیز ورک فلو

## ﭦﺭﺎﭩﺳﺍ ﮏﯿﺋﻮﮐ

:ﮯﯿﻟ ﮯﮐ ﺰﻤﭩﺴﺳ ﮉﺴﯿﺑ ﮎﺭﺁ

```sh
sudo pacman -S argvus-boot-splash   # or: sudo pacman -U ./argvus-boot-splash-<version>-1-any.pkg.tar.zst
```

نئی انسٹالیشن پر انسٹالر تھیم کو ڈیفالٹ کے طور پر سیٹ کرتا ہے اور آپ کا initramfs خودکار طور پر دوبارہ جنریٹ کرتا ہے۔ اپ گریڈ آپ کی منتخب کردہ تھیم کو برقرار رکھتا ہے۔

---

- **لائسنس:** GPL-3.0 صرف

                                                            ﮯﮨ ﺶﻠﭙﺳﺍ ﭦﻮﺑ ﺱﻮﮔﺭﺁ[                                                                       ﮫﺗﻮﻤﺋﻼ﻿ﭘ](https://www.freedesktop.org/wiki/Software/Plymouth/)۔ﮯﮨ ﯽﺗﺁ ﺮﻈﻧ ﻥﺎﯿﻣﺭﺩ ﮯﮐ ﮯﺤﻤﻟ ﮯﮐ ﮯﻧﻮﮨ ﻉﻭﺮﺷ ﻦﺸﯿﺳ ﻞﮑﯿﻓﺍﺮﮔ ﮯﮐ ﭖﺁ ﺭﻭﺍ ﮯﻧﺮﮐ ﻥﺁ ﻦﯿﺸﻣ ﻮﮐ
| [                                                                         ﺐﯿﺼﻨﺗ](/docs/argvus-boot-splash/installation/)                | ﮟﯿﮨ ﮯﺗﺮﮐ ﺎﯿﮐ ﺲﮑﮨ ﺞﯿﮑﯿﭘ ،ﺕﺍﺭﺎﯿﺘﺧﺍ ﮯﮐ ﻦﺸﯿﻟﺎﭩﺴﻧﺍ ﻦﯿﺗ ،ﺕﺎﯾﺭﻭﺮﺿ |
| [                                                                       ﻝﺎﻤﻌﺘﺳﺍ](/docs/argvus-boot-splash/usage/)| ﭧﯿﺷ ﭧﯿﭼ ﮉﻧﺎﻤﮐ ،ﮟﯾﺮﮐ ﺲﭘﺍﻭ ﺎﯾ ﮟﯿﻟﺪﺑ ﻮﮐ ﺰﻤﯿﮭﺗ ،ﮟﯿﮭﮑﯾﺩ ﻮﯾﻮﯾﺮﭘ ﮯﯿﮐ ﭦﻮﺒﯾﺭ ﺮﯿﻐﺑ ،ﮟﯾ
| [UKI ﺭﻭﺍ systemd-boot ﺶﻠﭙﺳﺍ](/docs/argvus-boot-splash/uki-splash/)                                                           ﮯﺋﻮﮨ ﮯﺗﺮﮐ ﻝﺎﻤﻌﺘﺳﺍ |`argvus-uki-splash.bmp`                                                       | ﮟﯿﻣ ﻮﻠﻓ ﭦﻮﺑ ﯽﺋﺁ ﮯﮐ ﻮﯾ
| [                                                               ﺎﻧﺎﭩﮨ ﻦﺸﯿﻟﺎﭩﺴﻧﺍ](/docs/argvus-boot-splash/uninstallation/)                                   | ﺎﻧﺮﮐ ﻝﺎﺤﺑ ﻮﮐ ﻢﯿﮭﺗ ﮯﻠﮭﭽﭘ ﺭﻭﺍ ﺎﻧﺎﭩﮨ ﺞﯿﮑﯿﭘ |
| [                                                                 ﺎﻧﺮﮐ ﻞﺣ ﻞﺋﺎﺴﻣ](/docs/argvus-boot-splash/troubleshooting/)                                                 | ﺏﺎﺒﺳﺍ ﮯﮐ ﻥﺍ ﺭﻭﺍ ﺕﺎﻣﻼ﻿ﻋ ﻡﺎﻋ |
| [                                                                         ﮧﻟﺍﻮﺣ](/docs/argvus-boot-splash/reference/)                             | ﮟﯾﺭﺪﻗ ﯽﮐ ﮓﻧﺭ ،ﺎﭩﯾﮈ ﺎﭩﯿﻣ ﺞﯿﮑﯿﭘ ،ﮟﯿﻠﺋﺎﻓ ﮦﺪﺷ ﺐﺼﻧ |
### [                                                                  ﮉﯿﺋﺎﮔ ﺮﭙﻠﯾﻭﮈ](/docs/argvus-boot-splash/developer-guide/)
- [                                                                ﺮﭽﮑﯿﭩﯿﮐﺭﺁ ﻢﯿﮭﺗ](/docs/argvus-boot-splash/developer-guide/theme/)                                     ﺺﯿﺼﺨﺗ ﺭﻭﺍ ،ﻝﮈﺎﻣ ﮓﻧﺭﮉﻨﯾﺭ ،ﺮﭩﭘﺮﮑﺳﮈ ﺕﻮﻤﯿﻠﭘ —
- [                                                                       ﮓﻨﺠﯿﮑﯿﭘ](/docs/argvus-boot-splash/developer-guide/packaging/)                                        ﮟﯿﺋﺎﻨﺑ ﮟﯿﺒﯿﮐﺮﺗ ﯽﮐ ﺞﯿﮑﯿﭘ ﺭﻭﺍ ﻦﺋﻻ﻿ ﭗﺋﺎﭘ —
- [                                                             ﺯﺰﯿﻠﯾﺭ ﺭﻭﺍ ﯽﺋﺁ ﯽﺳ](/docs/argvus-boot-splash/developer-guide/ci-releases/)                                            ﻮﻠﻓ ﮎﺭﻭ ﺎﮐ ﺍﺮﺟﺍ ﺭﻭﺍ ،ﭻﻧﺎﺟ ،ﻖﯿﺛﻮﺗ —
                                                               **:ﯼﺮﭨﺯﻮﭙﯾﺭ** -[github.com/argvus/argvus-boot-splash](https://github.com/argvus/argvus-boot-splash)
                                                              **:ﺲﭨﺭﻮﭘﺭ ﮓﺑ** -[                                                                   ﺯﻮﺸﯾﺍ ﺐﮨ ﭧﮔ](https://github.com/argvus/argvus-boot-splash/issues)
