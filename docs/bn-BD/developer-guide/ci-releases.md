---
title: CI এবং রিলিজ
description: যাচাইকরণ, ক্রমাগত ইন্টিগ্রেশন, চেকসাম এবং রিলিজ ও প্রকাশ ওয়ার্কফ্লো।
---

# CI এবং রিলিজ

ভ্যালিডেশন গেট, কন্টিনিউয়াস ইন্টিগ্রেশন জব, রিলিজ পাইপলাইন এবং
সংস্করণ করার নিয়ম।

প্যাকেজটির জন্য দেখুন [প্যাকেজিং](/docs/argvus-boot-splash/developer-guide/packaging/); থিমের জন্য দেখুন
[থিম আর্কিটেকচার](/docs/argvus-boot-splash/developer-guide/theme/)।

## বৈধতা

`tools/sh/validate.sh` প্রয়োজনীয় গেট:

- প্রয়োজন `bash`, `makepkg`, `shellcheck`;
- `tools/sh/*.sh` এবং `packaging/arch/common/*.sh` এর উপর `shellcheck` + `bash -n`;
- উভয় PKGBUILD পড়ে এবং বের করা মেটাডেটা তুলনা করে — রিমোট এবং লোকাল অবশ্যই মেলে;
- `ci/` এবং `local/` এর ভিতরে `makepkg -p PKGBUILD --printsrcinfo` (makepkg যেভাবে ফাইল পার্স করে);
- `git diff --check` (হোয়াইটস্পেস এবং কনফ্লিক্ট মার্কার)।

## ক্রমাগত সংহতকরণ

`.github/workflows/ci.yml` (`main`-এ push/PR, `archlinux:latest` কন্টেইনার):

1. `base-devel git namcap pacman-contrib shellcheck sudo` ইনস্টল করুন;
2. `make validate`;
3. একজন **অপ্রিভিলেজড** `builder` ব্যবহারকারী হিসেবে বিল্ড করুন
   (`sudo -u builder env HOME=/home/builder make build`)। makepkg root হিসেবে চলতে অস্বীকার করে, তাই ওয়ার্কস্পেস আগে `chown` করা হয়;
4. আলাদা `spellcheck` জব `cspell.json` সহ `cspell-action@v6` চালায়।

`namcap` ইনস্টল থাকলে `pkgbuild_local.sh`-এর ভিতরে চলে, তাই লোকাল বিল্ডও CI-এর মতো একই lint দেখায়। বানান পরীক্ষার কনফিগারেশন `cspell.json`, ওয়ার্কস্পেস ডিকশনারি `.cspell/custom-dictionary-workspace.txt`। নতুন প্রযুক্তিগত শব্দ (শেল ফ্ল্যাগ, টুলের নাম) সেই ডিকশনারিতে যোগ করতে হবে, না হলে CI ব্যর্থ হবে।

## রিলিজ পাইপলাইন

`.github/workflows/release.yml` — ট্রিগার: একটি `v*` ট্যাগ পুশ, অথবা বিদ্যমান ট্যাগ সহ `workflow_dispatch` (নিয়ন্ত্রিত পুনর্নির্মাণ; শাখা `main` থেকে শুরু করুন)। কনকারেন্সি গ্রুপ `release-<ref>`, বাতিল নেই। পুল রিকোয়েস্টে এটি চলে না।

জব `package`:

1. ট্যাগ **চেকআউট** (dispatch `inputs.tag` ব্যবহার করে)।
2. **ভার্সন ধাপ**: ট্যাগ `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$` দিয়ে যাচাই করে, `packaging/arch/remote/PKGBUILD`-এ `url` খালি থাকলে ব্যর্থ হয়, ডেভেলপমেন্ট ভার্সন `0.0.0` প্রত্যাখ্যান করে, তারপর ট্যাগ থেকে `pkgver` পুনরায় লেখে।
3. **বিল্ড নির্ভরতা ইনস্টল**: ARGVUS-এর বাইরের `makedepends`/`checkdepends` pacman দিয়ে ইনস্টল হয় (`argvus*` প্যাকেজ বাদ যায়, কারণ বিল্ড `--nodeps` দিয়ে হয়)।
4. **বৈধতা**: `make validate`।
5. অপ্রিভিলেজড `builder` হিসেবে **বিল্ড**: `updpkgsums` (প্রকৃত `sha256sums` নির্ধারণ ও যাচাই), তারপর `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`। `.pkg.tar.zst` খোঁজে এবং না থাকলে ব্যর্থ হয়।
6. প্যাকেজে **namcap**।
7. **চেকসাম**: প্যাকেজের পাশে `SHA256SUMS` লেখে।
8. **আর্টিফ্যাক্ট আপলোড** (`upload-artifact@v7`, `retention-days: 1`, প্যাকেজ + `SHA256SUMS`, `if-no-files-found: error`)।
9. **GitHub Release তৈরি** (`softprops/action-gh-release@v3`, `generate_release_notes: true`): ট্যাগের জন্য স্বয়ংক্রিয়ভাবে তৈরি রিলিজ নোট সহ GitHub Release তৈরি করে; GitHub শুধু সোর্স আর্কাইভ যুক্ত করে। প্যাকেজ ফাইল বা `SHA256SUMS` যুক্ত হয় না।

জব `publish` (`package`-এর পরে):

10. **প্রকাশের অনুরোধ**: `orbitbits/packaging`-এ `publish-package` repository dispatch পাঠায় (`package_type=arch`, উৎস রিপোজিটরি, run ID এবং আর্টিফ্যাক্টের নাম), `ORBITBITS_PACKAGING_TOKEN` সিক্রেট দিয়ে প্রমাণীকৃত। এখানে প্যাকেজ সাইন বা আপলোড হয় না: `orbitbits/packaging` যাচাই করে, OrbitBits কী দিয়ে সাইন করে এবং pacman রিপোজিটরি `orbitbits`-এ প্রকাশ করে।

## চেকসাম এবং সিক্রেট

- `SKIP` নেই: `sha256sums` সবসময় প্রকৃত ডাইজেস্ট, যা বিল্ডের সময় (লোকাল) অথবা `updpkgsums` (রিলিজ CI) দিয়ে গণনা করা হয়।
- রিপোজিটরিতে `sha256sums=()` **খালি** রাখুন।
- এই রিপোজিটরির রিলিজগুলো সাইন করা হয় না। কোনো GitHub রিলিজে কিছু সংযুক্ত করা হয় না; `SHA256SUMS` শুধু একদিন সংরক্ষিত ওয়ার্কফ্লো আর্টিফ্যাক্টে প্যাকেজের সাথে যায়, যা `orbitbits/packaging` ডাউনলোড করে। OrbitBits pacman রিপোজিটরির প্যাকেজ `orbitbits/packaging` সাইন করে। এই রিপোজিটরি এখনও চালু হয়নি, তাই এটি চালু না হওয়া পর্যন্ত প্যাকেজটি আর কোথাও পাওয়া যায় না।

রিপোজিটরির **Settings → Secrets and variables → Actions**-এ (অথবা প্রকাশকারী রিপোজিটরির সাথে শেয়ার করা সংস্থার সিক্রেট হিসেবে):

| সিক্রেট | মান |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | শুধুমাত্র `orbitbits/packaging`-এ সীমাবদ্ধ ফাইন-গ্রেইনড টোকেন (Contents: read and write) |

GPG কী প্রয়োজন নেই। সিক্রেট সেট না থাকলে `publish` জব ব্যর্থ হয়।

## একটি রিলিজ প্রকাশ

ট্যাগ করার আগে:

1. `packaging/arch/remote/PKGBUILD`-এ প্রকৃত রিপোজিটরি দিয়ে `url` পূরণ করুন:
   - GitHub: `url="https://github.com/argvus/argvus-boot-splash"` (সোর্স `${url}/archive/refs/tags/v${pkgver}.tar.gz` ব্যবহার করে);
   - GitLab: `source=` সমন্বয় করুন `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz`-এ;
   - `url` ছাড়া রিলিজ স্পষ্ট বার্তাসহ **ইচ্ছাকৃতভাবে ব্যর্থ হয়**।
2. `packaging/arch/local/PKGBUILD` এবং `packaging/arch/remote/PKGBUILD`-এ ভার্সন ও মেটাডেটা মেলান। প্রথম প্রকৃত রিলিজ `0.1.0`।
3. ট্যাগ করুন এবং পুশ করুন:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   শাখা `main`-এ বিদ্যমান `v*` ট্যাগকে `tag` ইনপুট হিসেবে দিয়ে ওয়ার্কফ্লো ম্যানুয়ালি শুরুও করা যায়, যা নিয়ন্ত্রিত পুনর্নির্মাণের জন্য কাজে আসে। প্রকাশিত ফাইল অপরিবর্তনীয়, তাই ভিন্ন বিষয়বস্তু সহ পুনর্নির্মাণে বড় `pkgrel` লাগে। ব্যর্থ প্রকাশ পুনরায় চেষ্টা করতে শুধু ব্যর্থ `publish` জবটি আবার চালান।

## ভার্সনিং

- `pkgver`-এ SemVer, `pkgrel`-এ রিলিজ সংখ্যা।

## GitLab CI

`.gitlab-ci.yml` ফাইল GitLab প্রজেক্ট `orbitbits/packaging` থেকে `ci/gitlab/arch-package.yml` অন্তর্ভুক্ত করে এবং `pkgbuild_dir` সেট করে। মার্জ রিকোয়েস্টে `validate` (`make validate`) ও `spellcheck` চলে। ডিফল্ট ব্রাঞ্চে পুশ করলে এই দুটি জব ম্যানুয়াল জব হিসেবে দেখায়। `v*` ট্যাগে `package` (যাচাই, বিল্ড, `SHA256SUMS`; আর্টিফ্যাক্ট এক দিন রাখা হয়), `release` (GitLab রিলিজ) এবং `publish` (`orbitbits/packaging`-কে প্যাকেজ প্রকাশের অনুরোধ) চলে। এই রিপোজিটরিতে কোনো সিক্রেট লাগে না: `publish` `CI_JOB_TOKEN` ব্যবহার করে।

GitLab ও GitHub আলাদাভাবে কাজ করে: কোনো প্ল্যাটফর্মে রিলিজ করতে সেখানে ট্যাগ পুশ করুন।

## ডেভেলপার ট্রাবলশুটিং

**'Retrieving sources'-এ রিলিজ ব্যর্থ।** `url` খালি, `v*` ট্যাগ নেই, অথবা আর্কাইভ URL-এর ফরম্যাট হোস্টের সাথে মেলে না (GitHub ও GitLab tarball-এর কাঠামো আলাদা)। ওয়ার্কফ্লো ট্যাগ প্যাটার্ন যাচাই করে এবং `url` খালি থাকলে আগেভাগেই ব্যর্থ হয়।

**`updpkgsums` সোর্স খুঁজে পায় না।** রিলিজ জব চলার আগে ট্যাগ থাকতে হবে এবং পুশ হতে হবে; শুধু লোকালে থাকা ট্যাগ দিয়ে dispatch করলে এখানে ব্যর্থ হয়।

**`make validate` জানায় "remote and local PKGBUILD metadata is out of sync"।** মেটাডেটা ফিল্ড (`source=` ছাড়া) এক PKGBUILD থেকে অন্যটিতে কপি করুন।

**নতুন শব্দে বানান পরীক্ষা ব্যর্থ।** `.cspell/custom-dictionary-workspace.txt` (`argvus` ডিকশনারি, `addWords: true`)-এ যোগ করুন, `ignorePaths`-এ নয়।

**`make install`-এর ভিতরে `sudo` চাওয়া হয়, বা `libfakeroot.so … LD_PRELOAD` ত্রুটি।** `package()` `install -Dm*` ব্যবহার না করে `make install` চালাচ্ছে। উভয় PKGBUILD `arch_package_splash_payload` কল করে, যা `make` কল করে না; নিশ্চিত করুন কেউ `make` কল পুনরায় যোগ করেনি।

**`makepkg` চলতে অস্বীকার করে।** এটি root হিসেবে চালানো যাবে না। সাধারণ ব্যবহারকারী হিসেবে বিল্ড চালান, বা `sudo -u <user> make build`।

**প্যাকেজ ইনস্টল হয় কিন্তু স্প্ল্যাশ বদলায় না।** initramfs পুনর্নির্মাণ হয়নি। লোকাল পরীক্ষার জন্য রিবুটের পরিবর্তে `sudo plymouth --show-splash` চালান, অথবা `sudo mkinitcpio -P` / `sudo dracut --regenerate-all` দিয়ে পুনর্নির্মাণ করুন।
