---
title: सीआई और रिलीज़
description: मान्यता, सतत एकीकरण, चेकसम, और रिलीज़ व प्रकाशन कार्यप्रवाह।
---

# सीआई और रिलीज़

मान्यता गेट, सतत एकीकरण जॉब्स, रिलीज़ पाइपलाइन और
संस्करणीकरण नियम।

पैकेज के लिए [पैकेजिंग](/docs/argvus-boot-splash/developer-guide/packaging/) देखें; थीम के लिए
[थीम आर्किटेक्चर](/docs/argvus-boot-splash/developer-guide/theme/) देखें।

## मान्यता

`tools/sh/validate.sh` आवश्यक गेट है:

- `bash`, `makepkg`, `shellcheck` आवश्यक हैं;
- `tools/sh/*.sh` और `packaging/arch/common/*.sh` पर `shellcheck` + `bash -n`;
- दोनों PKGBUILD पढ़ता है और निकाले गए मेटाडेटा की तुलना करता है — रिमोट और लोकल मेल खाने चाहिए;
- `ci/` और `local/` के भीतर `makepkg -p PKGBUILD --printsrcinfo` (फ़ाइल को makepkg की तरह पार्स करता है);
- `git diff --check` (व्हाइटस्पेस और संघर्ष चिह्न)।

## सतत एकीकरण

`.github/workflows/ci.yml` (`main` पर push/PR, `archlinux:latest` कंटेनर):

1. `base-devel git namcap pacman-contrib shellcheck sudo` इंस्टॉल करें;
2. `make validate`;
3. एक **अविशेषाधिकृत** `builder` उपयोगकर्ता के रूप में बिल्ड करें
   (`sudo -u builder env HOME=/home/builder make build`)। makepkg root के रूप में चलने से इंकार करता है, इसलिए वर्कस्पेस पहले `chown` किया जाता है;
4. एक अलग `spellcheck` जॉब `cspell.json` के साथ `cspell-action@v6` चलाता है।

`namcap` इंस्टॉल होने पर `pkgbuild_local.sh` के भीतर चलता है, इसलिए लोकल बिल्ड भी CI जैसी lint रिपोर्ट दिखाते हैं। स्पेलचेक की सेटिंग `cspell.json` में है और वर्कस्पेस शब्दकोश `.cspell/custom-dictionary-workspace.txt` में। नए तकनीकी शब्द (शेल फ़्लैग, टूल के नाम) उसी शब्दकोश में होने चाहिए, नहीं तो CI विफल होगा।

## रिलीज़ पाइपलाइन

`.github/workflows/release.yml` — ट्रिगर: `v*` टैग का push, या मौजूदा टैग के साथ `workflow_dispatch` (नियंत्रित पुनर्निर्माण; शाखा `main` से शुरू करें)। कॉन्करेंसी ग्रुप `release-<ref>`, रद्दीकरण नहीं। पull request इसे नहीं चलाते।

जॉब `package`:

1. टैग का **checkout** (dispatch `inputs.tag` का उपयोग करता है)।
2. **संस्करण चरण**: टैग को `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$` के विरुद्ध जाँचता है, `packaging/arch/remote/PKGBUILD` में `url` खाली हो तो विफल होता है, डेवलपमेंट संस्करण `0.0.0` को अस्वीकार करता है, और फिर टैग से `pkgver` दोबारा लिखता है।
3. **बिल्ड निर्भरताएँ इंस्टॉल करें**: ARGVUS से बाहर की `makedepends`/`checkdepends` pacman से इंस्टॉल होती हैं (`argvus*` पैकेज छोड़े जाते हैं, क्योंकि बिल्ड `--nodeps` के साथ होता है)।
4. **मान्यता**: `make validate`।
5. अविशेषाधिकृत `builder` के रूप में **बिल्ड**: `updpkgsums` (वास्तविक `sha256sums` हल और सत्यापित करता है), फिर `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`। `.pkg.tar.zst` खोजता है और न मिलने पर विफल होता है।
6. पैकेज पर **namcap**।
7. **चेकसम**: पैकेज के साथ `SHA256SUMS` लिखता है।
8. **आर्टिफ़ैक्ट अपलोड** (`upload-artifact@v7`, `retention-days: 1`, पैकेज + `SHA256SUMS`, `if-no-files-found: error`)।
9. **GitHub Release बनाएँ** (`softprops/action-gh-release@v3`, `generate_release_notes: true`): टैग के लिए स्वतः बने रिलीज़ नोट्स के साथ GitHub Release बनाता है; GitHub केवल स्रोत आर्काइव जोड़ता है। पैकेज फ़ाइल या `SHA256SUMS` नहीं जोड़ी जाती।

जॉब `publish` (`package` के बाद):

10. **प्रकाशन का अनुरोध**: `orbitbits/packaging` को `publish-package` repository dispatch भेजता है (`package_type=arch`, स्रोत रिपॉज़िटरी, run ID और आर्टिफ़ैक्ट का नाम), जो `ORBITBITS_PACKAGING_TOKEN` सीक्रेट से प्रमाणित होता है। यहाँ पैकेज पर न हस्ताक्षर होता है, न उसे अपलोड किया जाता है: `orbitbits/packaging` उसे सत्यापित करता है, OrbitBits की कुंजी से साइन करता है और pacman रिपॉज़िटरी `orbitbits` में प्रकाशित करता है।

## चेकसम और सीक्रेट्स

- कोई `SKIP` नहीं है: `sha256sums` हमेशा वास्तविक डाइजेस्ट होता है, जिसकी गणना बिल्ड के समय (लोकल) या `updpkgsums` (रिलीज़ CI) से होती है।
- रिपॉज़िटरी में `sha256sums=()` **खाली** रखें।
- इस रिपॉज़िटरी की रिलीज़ पर हस्ताक्षर नहीं होते। किसी GitHub रिलीज़ से कुछ भी जुड़ा नहीं होता; `SHA256SUMS` केवल एक दिन तक रहने वाले वर्कफ़्लो आर्टिफ़ैक्ट में पैकेज के साथ जाता है, जिसे `orbitbits/packaging` डाउनलोड करता है। OrbitBits pacman रिपॉज़िटरी के पैकेज `orbitbits/packaging` साइन करता है। यह रिपॉज़िटरी अभी लाइव नहीं है, इसलिए तब तक पैकेज और कहीं उपलब्ध नहीं है।

रिपॉज़िटरी में **Settings → Secrets and variables → Actions** के अंतर्गत (या प्रकाशित करने वाली रिपॉज़िटरी के साथ साझा संगठन सीक्रेट के रूप में):

| सीक्रेट | मान |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | केवल `orbitbits/packaging` तक सीमित फ़ाइन-ग्रेंड टोकन (Contents: read and write) |

GPG कुंजी की आवश्यकता नहीं है। यदि यह सीक्रेट सेट न हो तो `publish` जॉब विफल होता है।

## एक रिलीज़ प्रकाशित करना

टैग करने से पहले:

1. वास्तविक रिपॉज़िटरी के साथ `packaging/arch/remote/PKGBUILD` में `url` भरें:
   - GitHub: `url="https://github.com/argvus/argvus-boot-splash"` (स्रोत `${url}/archive/refs/tags/v${pkgver}.tar.gz` का उपयोग करता है);
   - GitLab: `source=` को `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz` में बदलें;
   - `url` के बिना रिलीज़ स्पष्ट संदेश के साथ **जानबूझकर विफल** होती है।
2. `packaging/arch/local/PKGBUILD` और `packaging/arch/remote/PKGBUILD` में संस्करण और मेटाडेटा मिलाएँ। पहली वास्तविक रिलीज़ `0.1.0` है।
3. टैग बनाएँ और पुश करें:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   कार्यप्रवाह को शाखा `main` पर मौजूदा `v*` टैग को `tag` इनपुट देकर मैन्युअल रूप से भी शुरू किया जा सकता है, जो नियंत्रित पुनर्निर्माण के लिए उपयोगी है। प्रकाशित फ़ाइलें बदली नहीं जा सकतीं, इसलिए अलग सामग्री वाले पुनर्निर्माण के लिए उच्च `pkgrel` चाहिए। विफल प्रकाशन को दोबारा चलाने के लिए केवल विफल `publish` जॉब फिर से चलाएँ।

## संस्करणीकरण

- `pkgver` में SemVer, `pkgrel` में रिलीज़ की संख्या।

## GitLab CI

`.gitlab-ci.yml` GitLab प्रोजेक्ट `orbitbits/packaging` से `ci/gitlab/arch-package.yml` शामिल करती है और `pkgbuild_dir` सेट करती है। मर्ज रिक्वेस्ट पर `validate` (`make validate`) और `spellcheck` चलते हैं। डिफ़ॉल्ट ब्रांच पर पुश करने पर ये दोनों जॉब मैनुअल जॉब के रूप में उपलब्ध होते हैं। `v*` टैग पर `package` (जाँच, बिल्ड, `SHA256SUMS`; आर्टिफ़ैक्ट एक दिन तक रखा जाता है), `release` (GitLab रिलीज़) और `publish` (`orbitbits/packaging` से पैकेज प्रकाशित करने का अनुरोध) चलते हैं। इस रिपॉज़िटरी में कोई सीक्रेट नहीं चाहिए: `publish` `CI_JOB_TOKEN` का उपयोग करता है।

GitLab और GitHub स्वतंत्र हैं: किसी प्लेटफ़ॉर्म पर रिलीज़ करने के लिए उसी पर टैग पुश करें।

## डेवलपर समस्या निवारण

**"Retrieving sources" पर रिलीज़ विफल।** `url` खाली है, `v*` टैग गायब है, या आर्काइव URL का फ़ॉर्मेट होस्ट से मेल नहीं खाता (GitHub और GitLab tarball की संरचना अलग है)। वर्कफ़्लो टैग पैटर्न जाँचता है और खाली `url` पर जल्दी विफल होता है।

**`updpkgsums` को स्रोत नहीं मिलता।** रिलीज़ जॉब चलने से पहले टैग मौजूद और पुश किया हुआ होना चाहिए; केवल लोकल टैग के साथ dispatch यहाँ विफल होता है।

**`make validate` रिपोर्ट करता है "remote and local PKGBUILD metadata is out of sync"।** मेटाडेटा फ़ील्ड (`source=` को छोड़कर) एक PKGBUILD से दूसरे में कॉपी करें।

**नए शब्द पर वर्तनी जाँच विफल।** उसे `.cspell/custom-dictionary-workspace.txt` (`argvus` शब्दकोश, `addWords: true`) में जोड़ें, `ignorePaths` में नहीं।

**`make install` के अंदर `sudo` माँगा जाता है, या `libfakeroot.so … LD_PRELOAD` त्रुटियाँ आती हैं।** `package()` `install -Dm*` के बजाय `make install` चला रहा है। दोनों PKGBUILD `arch_package_splash_payload` को कॉल करते हैं, जो `make` कॉल नहीं करता; सुनिश्चित करें कि किसी ने `make` कॉल दोबारा नहीं जोड़ा है।

**`makepkg` चलने से इंकार करता है।** इसे root के रूप में नहीं चलाना चाहिए। बिल्ड को सामान्य उपयोगकर्ता के रूप में चलाएँ, या `sudo -u <user> make build` का उपयोग करें।

**पैकेज इंस्टॉल हो गया है लेकिन स्प्लैश नहीं बदलता।** initramfs दोबारा नहीं बनाया गया। लोकल परीक्षण के लिए रीबूट के बजाय `sudo plymouth --show-splash` चलाएँ, या `sudo mkinitcpio -P` / `sudo dracut --regenerate-all` से दोबारा बनाएँ।
