---
title: CI اور ریلیز
description: توثیق، مسلسل انضمام، چیکسم، اور ریلیز و اشاعت کا ورک فلو۔
---

# CI اور ریلیز

توثیق کا گیٹ، مسلسل انضمام کے جاب، ریلیز پائپ لائن اور ورژن بنانے کے قوانین۔

پیکج کے لیے دیکھیں [پیکیجنگ](/docs/argvus-boot-splash/developer-guide/packaging/)؛ تھیم کے لیے دیکھیں
[تھیم آرکیٹیکچر](/docs/argvus-boot-splash/developer-guide/theme/)۔

## توثیق

`tools/sh/validate.sh` لازمی گیٹ ہے:

- `bash`، `makepkg`، `shellcheck` درکار ہیں؛
- `tools/sh/*.sh` اور `packaging/arch/common/*.sh` پر `shellcheck` + `bash -n`؛
- دونوں PKGBUILD پڑھتا ہے اور نکالے گئے میٹا ڈیٹا کا موازنہ کرتا ہے — ریموٹ اور لوکل میچ ہونے چاہئیں؛
- `ci/` اور `local/` کے اندر `makepkg -p PKGBUILD --printsrcinfo` (فائل کو makepkg کی طرح پارس کرتا ہے)؛
- `git diff --check` (خالی جگہ اور تنازع کے نشانات)۔

## مسلسل انضمام

`.github/workflows/ci.yml` (`main` پر push/PR، `archlinux:latest` کنٹینر):

1. `base-devel git namcap pacman-contrib shellcheck sudo` انسٹال کریں؛
2. `make validate`؛
3. **غیر مراعات یافتہ** صارف `builder` کے طور پر بلڈ کریں
   (`sudo -u builder env HOME=/home/builder make build`)۔ makepkg root کے طور پر نہیں چلتا، اس لیے ورک اسپیس پہلے `chown` ہوتا ہے؛
4. ایک الگ `spellcheck` جاب `cspell.json` کے ساتھ `cspell-action@v6` چلاتا ہے۔

جب `namcap` انسٹال ہو تو یہ `pkgbuild_local.sh` کے اندر چلتا ہے، اس لیے لوکل بلڈز بھی CI جیسی lint دکھاتے ہیں۔ اسپیل چیک کی ترتیب `cspell.json` میں ہے اور ورک اسپیس ڈکشنری `.cspell/custom-dictionary-workspace.txt` میں ہے۔ نئی تکنیکی اصطلاحات (shell flags، ٹول کے نام) اس ڈکشنری میں شامل ہونی چاہئیں، ورنہ CI ناکام ہو جائے گا۔

## ریلیز پائپ لائن

`.github/workflows/release.yml` — ٹریگر: `v*` ٹیگ کا push، یا موجودہ ٹیگ کے ساتھ `workflow_dispatch` (کنٹرولڈ ری بلڈ؛ برانچ `main` سے شروع کریں)۔ کنکرنسی گروپ `release-<ref>`، منسوخی نہیں۔ Pull requests اسے نہیں چلاتیں۔

جاب `package`:

1. ٹیگ کو **checkout** کریں (dispatch `inputs.tag` استعمال کرتا ہے)۔
2. **ورژن مرحلہ**: ٹیگ کو `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$` کے مقابل توثیق کرتا ہے، اگر `packaging/arch/remote/PKGBUILD` میں `url` خالی ہو تو ناکام ہوتا ہے، ڈویلپمنٹ ورژن `0.0.0` کو مسترد کرتا ہے، اور پھر ٹیگ سے `pkgver` دوبارہ لکھتا ہے۔
3. **بلڈ ڈیپینڈنسیز انسٹال کریں**: ARGVUS کے علاوہ `makedepends`/`checkdepends` pacman سے انسٹال ہوتے ہیں (`argvus*` پیکجز چھوڑ دیے جاتے ہیں، کیونکہ بلڈ `--nodeps` کے ساتھ ہوتا ہے)۔
4. **توثیق**: `make validate`۔
5. غیر مراعات یافتہ `builder` کے طور پر **بلڈ**: `updpkgsums` (اصل `sha256sums` حل اور توثیق کرتا ہے)، پھر `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`۔ `.pkg.tar.zst` تلاش کرتا ہے اور اگر موجود نہ ہو تو ناکام ہوتا ہے۔
6. پیکج پر **namcap**۔
7. **چیکسم**: پیکج کے ساتھ `SHA256SUMS` لکھتا ہے۔
8. **آرٹیفیکٹ اپلوڈ** (`upload-artifact@v7`، `retention-days: 1`، پیکج + `SHA256SUMS`، `if-no-files-found: error`)۔
9. **GitHub ریلیز بنائیں** (`softprops/action-gh-release@v3`، `generate_release_notes: true`): ٹیگ کے لیے خودکار طور پر بنائے گئے ریلیز نوٹس کے ساتھ GitHub ریلیز بناتا ہے؛ GitHub صرف سورس آرکائیوز منسلک کرتا ہے۔ نہ پیکج فائل منسلک ہوتی ہے نہ `SHA256SUMS`۔

جاب `publish` (`package` کے بعد):

10. **اشاعت کی درخواست**: `orbitbits/packaging` کو `publish-package` repository dispatch بھیجتا ہے (`package_type=arch`، سورس ریپوزٹری، run ID اور آرٹیفیکٹ کا نام)، جو `ORBITBITS_PACKAGING_TOKEN` سیکرٹ سے توثیق کیا جاتا ہے۔ پیکج یہاں نہ دستخط ہوتا ہے نہ اپلوڈ: `orbitbits/packaging` اسے توثیق کرتا ہے، OrbitBits کی کلید سے دستخط کرتا ہے اور pacman ریپوزٹری `orbitbits` میں شائع کرتا ہے۔

## چیکسم اور سیکرٹس

- `SKIP` استعمال نہیں ہوتا: `sha256sums` ہمیشہ اصل ڈائجسٹ ہوتا ہے، جو بلڈ کے وقت (لوکل) یا `updpkgsums` (ریلیز CI) کے ذریعے حساب ہوتا ہے۔
- ریپوزٹری میں `sha256sums=()` کو **خالی** رکھیں۔
- اس ریپوزٹری کی ریلیزز پر دستخط نہیں ہوتے۔ کسی GitHub ریلیز کے ساتھ کچھ منسلک نہیں ہوتا؛ `SHA256SUMS` صرف ایک دن تک محفوظ رہنے والے ورک فلو آرٹیفیکٹ میں پیکج کے ساتھ جاتا ہے، جسے `orbitbits/packaging` ڈاؤن لوڈ کرتا ہے۔ OrbitBits pacman ریپوزٹری کے پیکج `orbitbits/packaging` دستخط کرتا ہے۔ یہ ریپوزٹری ابھی لائیو نہیں ہے، اس لیے تب تک پیکج کہیں اور دستیاب نہیں ہے۔

ریپوزٹری کے **Settings → Secrets and variables → Actions** میں (یا شائع کرنے والی ریپوزٹریز کے ساتھ شیئر کیے گئے تنظیمی سیکرٹ کے طور پر):

| سیکرٹ | قدر |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | `orbitbits/packaging` تک محدود فائن گرینڈ ٹوکن، Contents: read and write کے ساتھ |

GPG کلید درکار نہیں۔ اگر یہ سیکرٹ سیٹ نہ ہو تو `publish` جاب ناکام ہو جاتا ہے۔

## ریلیز شائع کرنا

ٹیگ کرنے سے پہلے:

1. `packaging/arch/remote/PKGBUILD` میں `url` کو حقیقی ریپوزٹری سے بھریں:
   - GitHub: `url="https://github.com/argvus/argvus-boot-splash"` (سورس `${url}/archive/refs/tags/v${pkgver}.tar.gz` استعمال کرتا ہے)؛
   - GitLab: `source=` کو `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz` کے مطابق کریں؛
   - `url` کے بغیر ریلیز **جان بوجھ کر ناکام ہوتی ہے** اور واضح پیغام دیتی ہے۔
2. `packaging/arch/local/PKGBUILD` اور `packaging/arch/remote/PKGBUILD` میں ورژن اور میٹا ڈیٹا ہم آہنگ کریں۔ پہلی حقیقی ریلیز `0.1.0` ہے۔
3. ٹیگ بنائیں اور push کریں:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   ورک فلو برانچ `main` پر موجودہ `v*` ٹیگ کو `tag` ان پٹ کے طور پر دے کر دستی طور پر بھی شروع کیا جا سکتا ہے، جو کنٹرولڈ ری بلڈ کے لیے مفید ہے۔ شائع شدہ فائلیں تبدیل نہیں ہو سکتیں، اس لیے مختلف مواد کے ساتھ ری بلڈ کے لیے بڑا `pkgrel` درکار ہوتا ہے۔ ناکام اشاعت دوبارہ کرنے کے لیے صرف ناکام `publish` جاب دوبارہ چلائیں۔

## ورژن بندی

- `pkgver` میں SemVer، `pkgrel` میں ریلیز کی گنتی۔

## GitLab CI

`.gitlab-ci.yml` میں GitLab پروجیکٹ `orbitbits/packaging` کی فائل `ci/gitlab/arch-package.yml` شامل ہے اور `pkgbuild_dir` مقرر کیا گیا ہے۔ merge request پر `validate` (`make validate`) اور `spellcheck` چلتے ہیں۔ default branch پر push کرنے سے یہی دونوں jobs دستی jobs کے طور پر دستیاب ہوتے ہیں۔ `v*` tag پر `package` (تصدیق، build، `SHA256SUMS`؛ artifact ایک دن تک محفوظ رہتا ہے)، `release` (GitLab release) اور `publish` (`orbitbits/packaging` سے پیکج شائع کرنے کی درخواست) چلتے ہیں۔ اس repository کو کوئی secret درکار نہیں؛ `publish`، `CI_JOB_TOKEN` استعمال کرتا ہے۔

GitLab اور GitHub آزاد ہیں: کسی بھی پلیٹ فارم پر release کے لیے اُس پر tag push کریں۔

## ڈویلپر ٹربل شوٹنگ

**"Retrieving sources" کے مرحلے پر ریلیز ناکام۔** `url` خالی ہے، `v*` ٹیگ موجود نہیں، یا آرکائیو URL کا فارمیٹ ہوسٹ سے میل نہیں کھاتا (GitHub اور GitLab tarball کی ساخت)۔ ورک فلو ٹیگ پیٹرن کی توثیق کرتا ہے اور خالی `url` پر جلد ناکام ہوتا ہے۔

**`updpkgsums` سورس نہیں ڈھونڈ سکتا۔** ریلیز جاب چلنے سے پہلے ٹیگ موجود اور push شدہ ہونا چاہیے؛ صرف لوکل ٹیگ کے ساتھ dispatch یہاں ناکام ہوتا ہے۔

**`make validate` رپورٹ کرتا ہے "remote and local PKGBUILD metadata is out of sync"۔** میٹا ڈیٹا فیلڈز (`source=` کے علاوہ) ایک PKGBUILD سے دوسرے میں کاپی کریں۔

**نئی اصطلاح پر اسپیل چیک ناکام۔** اسے `.cspell/custom-dictionary-workspace.txt` (`argvus` ڈکشنری، `addWords: true`) میں شامل کریں، `ignorePaths` میں نہیں۔

**`make install` کے اندر `sudo` کا مطالبہ، یا `libfakeroot.so … LD_PRELOAD` کی خرابی۔** `package()` میں `install -Dm*` کے بجائے `make install` چل رہا ہے۔ دونوں PKGBUILD `arch_package_splash_payload` کو کال کرتے ہیں، جو `make` کال نہیں کرتا؛ یقینی بنائیں کہ کسی نے `make` کال دوبارہ شامل نہیں کی۔

**`makepkg` چلنے سے انکار کرتا ہے۔** یہ root کے طور پر نہیں چل سکتا۔ بلڈ عام صارف کے طور پر چلائیں، یا `sudo -u <user> make build` استعمال کریں۔

**پیکج انسٹال ہو جاتا ہے مگر اسپلیش نہیں بدلتا۔** initramfs دوبارہ نہیں بنایا گیا۔ لوکل ٹیسٹ کے لیے ری بوٹ کے بجائے `sudo plymouth --show-splash` چلائیں، یا `sudo mkinitcpio -P` / `sudo dracut --regenerate-all` سے دوبارہ بنائیں۔
