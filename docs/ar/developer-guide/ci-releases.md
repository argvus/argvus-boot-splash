---
title: CI والإصدارات
description: التحقق من الصحة، والتكامل المستمر، والمجاميع الاختبارية، وسير عمل الإصدار والنشر.
---

# CI والإصدارات

بوابة التحقق من الصحة، ووظائف التكامل المستمر، وخط أنابيب الإصدار، وقواعد الإصدار.

للحزمة نفسها انظر [التغليف](/docs/argvus-boot-splash/developer-guide/packaging/)، وللسمة انظر
[بنية السمة](/docs/argvus-boot-splash/developer-guide/theme/).

## التحقق من الصحة

`tools/sh/validate.sh` هي البوابة المطلوبة:

- تتطلب `bash` و`makepkg` و`shellcheck`؛
- `shellcheck` + `bash -n` على `tools/sh/*.sh` و`packaging/arch/common/*.sh`؛
- تقرأ كلا الملفين PKGBUILD وتقارن البيانات الوصفية المستخرجة، ويجب أن تتطابق النسخة البعيدة والمحلية؛
- `makepkg -p PKGBUILD --printsrcinfo` داخل `ci/` و`local/` (يحلل الملف كما يفعل makepkg)؛
- `git diff --check` (المسافات وعلامات التعارض).

## التكامل المستمر

`.github/workflows/ci.yml` (دفع/طلب سحب إلى `main`، حاوية `archlinux:latest`):

1. تثبيت `base-devel git namcap pacman-contrib shellcheck sudo`؛
2. `make validate`؛
3. البناء كمستخدم **غير مميز** باسم `builder`
   (`sudo -u builder env HOME=/home/builder make build`)، لأن makepkg يرفض العمل كجذر، ولذلك يُنفّذ `chown` لمساحة العمل أولاً؛
4. وظيفة `spellcheck` منفصلة تشغل `cspell-action@v6` باستخدام `cspell.json`.

يعمل `namcap` داخل `pkgbuild_local.sh` عند تثبيته، لذلك تُظهر البنايات المحلية نفس تحذيرات lint التي يظهرها CI. إعدادات التدقيق الإملائي موجودة في `cspell.json`، والقاموس الخاص بمساحة العمل في `.cspell/custom-dictionary-workspace.txt`. يجب إضافة المصطلحات التقنية الجديدة (خيارات الصدفة وأسماء الأدوات) إلى هذا القاموس، وإلا سيفشل CI.

## خط أنابيب الإصدار

`.github/workflows/release.yml`: المحفزات: دفع وسم `v*`، أو `workflow_dispatch` مع وسم موجود (إعادة بناء مُتحكَّم بها؛ شغّلها من الفرع `main`). مجموعة التزامن `release-<ref>`، بدون إلغاء. لا تُشغّله طلبات السحب.

وظيفة `package`:

1. **سحب** الوسم (يستخدم dispatch القيمة `inputs.tag`).
2. **خطوة الإصدار**: تتحقق من الوسم مقابل `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$`، وتفشل إذا كان `url` فارغاً في `packaging/arch/remote/PKGBUILD`، وترفض الإصدار `0.0.0` (إصدار التطوير)، ثم تعيد كتابة `pkgver` من الوسم.
3. **تثبيت تبعيات البناء**: تُثبَّت `makedepends`/`checkdepends` غير التابعة لـ ARGVUS عبر pacman (تُتجاوز حزم `argvus*` لأن البناء يتم بـ `--nodeps`).
4. **التحقق**: `make validate`.
5. **البناء** كمستخدم `builder` غير مميز: `updpkgsums` (يحل `sha256sums` الفعلي ويتحقق منه)، ثم `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`. يبحث عن `.pkg.tar.zst` ويفشل إذا لم يوجد.
6. **namcap** على الحزمة.
7. **المجاميع الاختبارية**: يكتب `SHA256SUMS` بجوار الحزمة.
8. **رفع المُنتَج** (`upload-artifact@v7`، `retention-days: 1`، الحزمة + `SHA256SUMS`، `if-no-files-found: error`).
9. **إنشاء إصدار GitHub** (`softprops/action-gh-release@v3`، `generate_release_notes: true`): يُنشئ إصدار GitHub للوسم مع ملاحظات الإصدار المُولَّدة؛ ويُرفق GitHub أرشيفات المصدر فقط، ولا يُرفق ملف الحزمة ولا `SHA256SUMS`.

وظيفة `publish` (بعد `package`):

10. **طلب النشر**: يرسل `repository_dispatch` باسم `publish-package` إلى `orbitbits/packaging` (`package_type=arch`، والمستودع المصدر، ومعرّف التشغيل، واسم المُنتَج)، ويُصادَق عليه بالسر `ORBITBITS_PACKAGING_TOKEN`. لا تُوقَّع الحزمة ولا تُرفع هنا: يتحقق `orbitbits/packaging` منها، ويوقّعها بمفتاح OrbitBits، وينشرها في مستودع pacman باسم `orbitbits`.

## المجاميع الاختبارية والأسرار

- لا يوجد `SKIP`: قيمة `sha256sums` هي دائماً ملخص فعلي، يُحسب وقت البناء (محلياً) أو عبر `updpkgsums` (CI الإصدار).
- أبقِ `sha256sums=()` **فارغة** في المستودع.
- إصدارات هذا المستودع غير موقّعة. لا يُرفق شيء بإصدار GitHub؛ يُنقل `SHA256SUMS` مع الحزمة فقط داخل مُنتَج سير العمل الذي يُحفظ يوماً واحداً ويُنزّله `orbitbits/packaging`. تُوقّع الحزم الموجودة في مستودع pacman الخاص بـ OrbitBits بواسطة `orbitbits/packaging`. هذا المستودع غير مفعّل بعد، لذلك لا تتوفر الحزمة في أي مكان آخر حتى يُفعَّل.

في **Settings → Secrets and variables → Actions** للمستودع (أو كسر منظمة مشترك مع المستودعات الناشرة):

| السر | القيمة |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | رمز دقيق محصور في `orbitbits/packaging`، مع Contents: read and write |

لا حاجة إلى مفتاح GPG. تفشل وظيفة `publish` إذا لم يكن السر مضبوطاً.

## نشر إصدار

قبل وضع الوسم:

1. املأ `url` في `packaging/arch/remote/PKGBUILD` بالمستودع الحقيقي:
   - GitHub: `url="https://github.com/argvus/argvus-boot-splash"` (المصدر يستخدم `${url}/archive/refs/tags/v${pkgver}.tar.gz`)؛
   - GitLab: عدّل `source=` إلى `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz`؛
   - بدون `url` يفشل الإصدار **عمداً** مع رسالة واضحة.
2. وحّد الإصدارات والبيانات الوصفية في `packaging/arch/local/PKGBUILD` و`packaging/arch/remote/PKGBUILD`. أول إصدار فعلي هو `0.1.0`.
3. أنشئ الوسم وادفعه:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   يمكن أيضاً بدء سير العمل يدوياً من الفرع `main` مع وسم `v*` موجود في الإدخال `tag`، وهذا مفيد لإعادة بناء مُتحكَّم بها. الملفات المنشورة غير قابلة للتغيير، لذلك تحتاج إعادة البناء بمحتوى مختلف إلى `pkgrel` أعلى. لإعادة محاولة نشر فاشل، أعد تشغيل وظيفة `publish` الفاشلة فقط.

## الإصدار

- SemVer في `pkgver`، وعدد الإصدارات في `pkgrel`.

## GitLab CI

يضمّ ملف `.gitlab-ci.yml` الملف `ci/gitlab/arch-package.yml` من مشروع GitLab `orbitbits/packaging` ويحدد `pkgbuild_dir`. يشغّل طلب الدمج الوظيفتين `validate` (`make validate`) و`spellcheck`. ويعرض الدفع إلى الفرع الافتراضي الوظيفتين نفسيهما كوظيفتين يدويتين. ويشغّل الوسم `v*` الوظائف `package` (التحقق والبناء و`SHA256SUMS`، ويُحفظ الناتج يومًا واحدًا) و`release` (إصدار GitLab) و`publish` (يطلب من `orbitbits/packaging` نشر الحزمة). لا يحتاج هذا المستودع إلى أي سر: تستخدم `publish` الرمز `CI_JOB_TOKEN`.

GitLab وGitHub مستقلان: للإصدار على منصة، ادفع الوسم إلى تلك المنصة.

## استكشاف الأخطاء للمطورين

**يفشل الإصدار عند "Retrieving sources".** `url` فارغ، أو وسم `v*` مفقود، أو تنسيق رابط الأرشيف لا يطابق المستضيف (بنية tarball في GitHub مقابل GitLab). يتحقق سير العمل من نمط الوسم ويفشل مبكراً إذا كان `url` فارغاً.

**`updpkgsums` لا يجد المصدر.** يجب أن يكون الوسم موجوداً ومدفوعاً قبل تشغيل وظيفة الإصدار؛ الإرسال بوسم موجود محلياً فقط يفشل هنا.

**`make validate` يبلغ "remote and local PKGBUILD metadata is out of sync".** انسخ حقول البيانات الوصفية (وليس `source=`) من أحد ملفي PKGBUILD إلى الآخر.

**يفشل التدقيق الإملائي لمصطلح جديد.** أضفه إلى `.cspell/custom-dictionary-workspace.txt` (قاموس `argvus`، مع `addWords: true`)، وليس إلى `ignorePaths`.

**يُطلب `sudo` داخل `make install`، أو تظهر أخطاء `libfakeroot.so … LD_PRELOAD`.** دالة `package()` تستدعي `make install` بدلاً من `install -Dm*`. كلا الملفين PKGBUILD يستدعيان `arch_package_splash_payload`، وهي لا تستدعي `make`؛ تأكد من أن أحداً لم يعد إدخال استدعاء `make`.

**يرفض `makepkg` التشغيل.** لا يجوز تشغيله كجذر. نفّذ البناء كمستخدم عادي، أو باستخدام `sudo -u <user> make build`.

**تُثبَّت الحزمة لكن شاشة البداية لا تتغير.** لم تُعَد بناء initramfs. للاختبار المحلي استدعِ `sudo plymouth --show-splash` بدلاً من إعادة التشغيل، أو أعد البناء باستخدام `sudo mkinitcpio -P` / `sudo dracut --regenerate-all`.
