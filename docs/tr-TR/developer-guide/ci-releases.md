---
title: CI ve Sürümler
description: Doğrulama, sürekli entegrasyon, sağlama toplamları ve sürüm ile yayımlama iş akışı.
---

# CI ve sürümler

Doğrulama kapısı, sürekli entegrasyon işleri, sürüm hattı ve
sürüm oluşturma kuralları.

Paket için bkz. [paketleme](/docs/argvus-boot-splash/developer-guide/packaging/); tema için bkz.
[tema mimarisi](/docs/argvus-boot-splash/developer-guide/theme/).

## Doğrulama

`tools/sh/validate.sh` gerekli kapıdır:

- `bash`, `makepkg`, `shellcheck` gerektirir;
- `tools/sh/*.sh` ve `packaging/arch/common/*.sh` üzerinde `shellcheck` + `bash -n`;
- iki PKGBUILD dosyasını okur ve çıkarılan meta verileri karşılaştırır: uzak ve yerel eşleşmelidir;
- `ci/` ve `local/` içinde `makepkg -p PKGBUILD --printsrcinfo` (dosyayı makepkg'in yaptığı gibi ayrıştırır);
- `git diff --check` (boşluk ve çakışma işaretleri).

## Sürekli entegrasyon

`.github/workflows/ci.yml` (`main` dalına push/PR, `archlinux:latest` konteyneri):

1. `base-devel git namcap pacman-contrib shellcheck sudo` paketlerini kurar;
2. `make validate`;
3. ayrıcalıksız `builder` kullanıcısı olarak derler
   (`sudo -u builder env HOME=/home/builder make build`). makepkg root olarak çalışmayı reddeder, bu yüzden çalışma alanı önce `chown` edilir;
4. ayrı bir `spellcheck` işi `cspell.json` ile `cspell-action@v6` çalıştırır.

`namcap` kuruluysa `pkgbuild_local.sh` içinde çalışır, bu yüzden yerel derlemeler CI ile aynı lint sonuçlarını gösterir. Yazım denetimi yapılandırması `cspell.json` dosyasındadır ve çalışma alanı sözlüğü `.cspell/custom-dictionary-workspace.txt` içindedir. Yeni teknik terimler (kabuk bayrakları, araç adları) bu sözlüğe eklenmelidir, aksi halde CI başarısız olur.

## Sürüm hattı

`.github/workflows/release.yml` — tetikleyiciler: bir `v*` etiketinin itilmesi veya mevcut bir etiketle `workflow_dispatch` (kontrollü yeniden derleme; `main` dalından başlatın). Eşzamanlılık grubu `release-<ref>`, iptal yok. Pull request'ler bunu çalıştırmaz.

`package` işi:

1. Etiketi **checkout** eder (dispatch `inputs.tag` kullanır).
2. **Sürüm adımı**: etiketi `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$` ile doğrular, `packaging/arch/remote/PKGBUILD` içinde `url` boşsa başarısız olur, geliştirme sürümü `0.0.0`'ı reddeder ve ardından `pkgver` değerini etiketten yeniden yazar.
3. **Derleme bağımlılıklarını kurar**: ARGVUS dışındaki `makedepends`/`checkdepends` pacman ile kurulur (derleme `--nodeps` ile yapıldığı için `argvus*` paketleri atlanır).
4. **Doğrula**: `make validate`.
5. Ayrıcalıksız `builder` olarak **derler**: `updpkgsums` (gerçek `sha256sums` değerini çözer ve doğrular), ardından `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`. `.pkg.tar.zst` dosyasını arar ve yoksa başarısız olur.
6. Pakette **namcap** çalıştırır.
7. **Sağlama toplamları**: paketin yanına `SHA256SUMS` yazar.
8. **Artefakt yükler** (`upload-artifact@v7`, `retention-days: 1`, paket + `SHA256SUMS`, `if-no-files-found: error`).
9. **GitHub Release oluştur** (`softprops/action-gh-release@v3`, `generate_release_notes: true`): etiket için otomatik oluşturulmuş sürüm notlarıyla GitHub Release oluşturur; GitHub yalnızca kaynak arşivlerini ekler. Pakete ve `SHA256SUMS` dosyasına ek yapılmaz.

`publish` işi (`package` işinden sonra):

10. **Yayımlama isteği**: `orbitbits/packaging` deposuna bir `publish-package` repository dispatch gönderir (`package_type=arch`, kaynak depo, çalıştırma kimliği ve artefakt adı) ve `ORBITBITS_PACKAGING_TOKEN` gizli anahtarı ile kimlik doğrular. Paket burada imzalanmaz veya yüklenmez: `orbitbits/packaging` doğrular, OrbitBits anahtarıyla imzalar ve `orbitbits` pacman deposuna yayımlar.

## Sağlama toplamları ve gizli anahtarlar

- `SKIP` yoktur: `sha256sums` her zaman gerçek bir özettir ve derleme sırasında (yerel) veya `updpkgsums` ile (sürüm CI) hesaplanır.
- Depoda `sha256sums=()` **boş** kalmalıdır.
- Bu depodaki sürümler imzalanmaz. Bir GitHub sürümüne hiçbir şey eklenmez; `SHA256SUMS` yalnızca bir gün saklanan ve `orbitbits/packaging` tarafından indirilen iş akışı artefaktında paketle birlikte taşınır. OrbitBits pacman deposundaki paketler `orbitbits/packaging` tarafından imzalanır. Bu depo henüz yayında değil; o zamana kadar paket başka hiçbir yerde kullanılabilir değildir.

Depodaki **Settings → Secrets and variables → Actions** bölümünde (veya yayımlayan depolarla paylaşılan bir kuruluş gizli anahtarı olarak):

| Gizli anahtar | Değer |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | yalnızca `orbitbits/packaging` ile sınırlı, ayrıntılı token (Contents: read and write) |

GPG anahtarı gerekmez. Bu gizli anahtar ayarlanmamışsa `publish` işi başarısız olur.

## Sürüm yayımlama

Etiketlemeden önce:

1. `packaging/arch/remote/PKGBUILD` içindeki `url` alanını gerçek depoyla doldurun:
   - GitHub: `url="https://github.com/argvus/argvus-boot-splash"` (kaynak `${url}/archive/refs/tags/v${pkgver}.tar.gz` kullanır);
   - GitLab: `source=` değerini `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz` olarak ayarlayın;
   - `url` yoksa sürüm, açık bir mesajla **bilerek başarısız olur**.
2. `packaging/arch/local/PKGBUILD` ve `packaging/arch/remote/PKGBUILD` içindeki sürüm ve meta verileri eşitleyin. İlk gerçek sürüm `0.1.0`'dır.
3. Etiketleyin ve gönderin:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   İş akışı, `main` dalında mevcut bir `v*` etiketini `tag` girdisi olarak vererek elle de başlatılabilir; bu, kontrollü yeniden derleme için kullanışlıdır. Yayımlanan dosyalar değiştirilemez, bu yüzden farklı içerikli bir yeniden derleme daha yüksek bir `pkgrel` gerektirir. Başarısız bir yayımlamayı yeniden denemek için yalnızca başarısız olan `publish` işini yeniden çalıştırın.

## Sürüm oluşturma

- `pkgver` içinde SemVer, `pkgrel` içinde sürüm sayısı.

## GitLab CI

`.gitlab-ci.yml`, GitLab projesi `orbitbits/packaging` içindeki `ci/gitlab/arch-package.yml` dosyasını dahil eder ve `pkgbuild_dir` değerini ayarlar. Birleştirme isteği `validate` (`make validate`) ve `spellcheck` işlerini çalıştırır. Varsayılan dala gönderme aynı iki işi elle çalıştırılan işler olarak sunar. `v*` etiketi `package` (doğrulama, derleme, `SHA256SUMS`; yapıt bir gün saklanır), `release` (GitLab sürümü) ve `publish` (`orbitbits/packaging` deposundan paketi yayımlamasını ister) işlerini çalıştırır. Bu depoda gizli anahtar gerekmez: `publish`, `CI_JOB_TOKEN` kullanır.

GitLab ve GitHub birbirinden bağımsızdır: bir platformda sürüm yayımlamak için etiketi o platforma gönderin.

## Geliştirici sorun giderme

**Kaynaklar alınırken sürüm başarısız oluyor.** `url` boş, `v*` etiketi eksik veya arşiv URL biçimi barındırıcıyla eşleşmiyor (GitHub ve GitLab tarball düzeni). İş akışı etiket desenini doğrular ve `url` boşsa erken başarısız olur.

**`updpkgsums` kaynağı bulamıyor.** Etiket, sürüm işi çalışmadan önce mevcut olmalı ve gönderilmiş olmalıdır; yalnızca yerelde bulunan bir etiketle dispatch burada başarısız olur.

**`make validate` "uzak ve yerel PKGBUILD meta verileri senkronize değil" hatası veriyor.** Meta veri alanlarını (`source=` hariç) bir PKGBUILD'den diğerine kopyalayın.

**Yeni bir terimde yazım denetimi başarısız oluyor.** Terimi `.cspell/custom-dictionary-workspace.txt` (`argvus` sözlüğü, `addWords: true`) dosyasına ekleyin, `ignorePaths` değerine değil.

**`make install` içinde `sudo` isteniyor veya `libfakeroot.so … LD_PRELOAD` hataları çıkıyor.** `package()`, `install -Dm*` kullanmak yerine `make install` çağırıyor. Her iki PKGBUILD de `arch_package_splash_payload` fonksiyonunu çağırır; bu fonksiyon `make` çağırmaz. Birinin `make` çağrısını yeniden eklemediğinden emin olun.

**`makepkg` çalışmayı reddediyor.** Root olarak çalıştırılmamalıdır. Derlemeyi normal bir kullanıcı olarak veya `sudo -u <user> make build` ile çalıştırın.

**Paket kuruldu ama açılış ekranı değişmedi.** initramfs yeniden oluşturulmadı. Yerel test için yeniden başlatmak yerine `sudo plymouth --show-splash` çağırın ya da `sudo mkinitcpio -P` / `sudo dracut --regenerate-all` ile yeniden oluşturun.
