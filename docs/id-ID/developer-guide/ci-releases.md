---
title: CI dan Rilis
description: Validasi, integrasi berkelanjutan, checksum, dan alur kerja rilis serta publikasi.
---

# CI dan rilis

Gerbang validasi, pekerjaan integrasi berkelanjutan, pipeline rilis dan
aturan pembuatan versi.

Untuk paket itu sendiri lihat [packaging](/docs/argvus-boot-splash/developer-guide/packaging/); untuk tema lihat
[arsitektur tema](/docs/argvus-boot-splash/developer-guide/theme/).

## Validasi

`tools/sh/validate.sh` adalah gerbang yang diperlukan:

- memerlukan `bash`, `makepkg`, `shellcheck`;
- `shellcheck` + `bash -n` pada `tools/sh/*.sh` dan `packaging/arch/common/*.sh`;
- membaca kedua PKGBUILD dan membandingkan metadata yang diekstrak — remote dan lokal harus cocok;
- `makepkg -p PKGBUILD --printsrcinfo` di dalam `ci/` dan `local/` (mengurai file seperti yang dilakukan makepkg);
- `git diff --check` (spasi dan penanda konflik).

## Integrasi berkelanjutan

`.github/workflows/ci.yml` (push/PR ke `main`, container `archlinux:latest`):

1. pasang `base-devel git namcap pacman-contrib shellcheck sudo`;
2. `make validate`;
3. build sebagai pengguna `builder` **tanpa hak istimewa**
   (`sudo -u builder env HOME=/home/builder make build`). makepkg menolak dijalankan sebagai root, jadi workspace di-`chown` terlebih dahulu;
4. pekerjaan `spellcheck` terpisah menjalankan `cspell-action@v6` dengan `cspell.json`.

`namcap` berjalan di dalam `pkgbuild_local.sh` jika terpasang, sehingga build lokal menampilkan lint yang sama dengan CI. Konfigurasi ejaan adalah `cspell.json` dengan kamus workspace di `.cspell/custom-dictionary-workspace.txt`. Istilah teknis baru (flag shell, nama alat) harus dimasukkan ke kamus tersebut, jika tidak CI gagal.

## Pipeline rilis

`.github/workflows/release.yml` — pemicu: push tag `v*`, atau `workflow_dispatch` dengan tag yang sudah ada (rebuild terkontrol; mulai dari branch `main`). Grup konkurensi `release-<ref>`, tanpa pembatalan. Pull request tidak menjalankannya.

Pekerjaan `package`:

1. **Checkout** tag (dispatch menggunakan `inputs.tag`).
2. **Langkah versi**: memvalidasi tag dengan `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$`, gagal jika `url` kosong di `packaging/arch/remote/PKGBUILD`, menolak versi `0.0.0` (versi pengembangan), lalu menulis ulang `pkgver` dari tag.
3. **Pasang dependensi build**: `makedepends`/`checkdepends` yang bukan dari ARGVUS dipasang dengan pacman (paket `argvus*` dilewati, karena build memakai `--nodeps`).
4. **Validasi**: `make validate`.
5. **Build** sebagai `builder` tanpa hak istimewa: `updpkgsums` (menyelesaikan dan memvalidasi `sha256sums` yang sebenarnya), lalu `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`. Mencari `.pkg.tar.zst` dan gagal jika tidak ada.
6. **namcap** pada paket.
7. **Checksum**: menulis `SHA256SUMS` di sebelah paket.
8. **Unggah artefak** (`upload-artifact@v7`, `retention-days: 1`, paket + `SHA256SUMS`, `if-no-files-found: error`).
9. **Buat GitHub Release** (`softprops/action-gh-release@v3`, `generate_release_notes: true`): membuat GitHub Release untuk tag dengan catatan rilis yang dibuat otomatis; GitHub hanya melampirkan arsip sumber. Paket dan `SHA256SUMS` tidak dilampirkan.

Pekerjaan `publish` (setelah `package`):

10. **Minta publikasi**: mengirim repository dispatch `publish-package` ke `orbitbits/packaging` (`package_type=arch`, repositori sumber, ID run, dan nama artefak), diautentikasi dengan secret `ORBITBITS_PACKAGING_TOKEN`. Paket tidak ditandatangani atau diunggah di sini: `orbitbits/packaging` memvalidasinya, menandatanganinya dengan kunci OrbitBits, dan mempublikasikannya ke repositori pacman `orbitbits`.

## Checksum dan secret

- Tidak ada `SKIP`: `sha256sums` selalu berupa ringkasan yang sebenarnya, dihitung saat build (lokal) atau melalui `updpkgsums` (CI rilis).
- Biarkan `sha256sums=()` **kosong** di repositori.
- Rilis di repositori ini tidak ditandatangani. Tidak ada yang dilampirkan ke rilis GitHub; `SHA256SUMS` hanya ikut bersama paket di artefak workflow yang disimpan selama satu hari dan diunduh oleh `orbitbits/packaging`. Paket di repositori pacman OrbitBits ditandatangani oleh `orbitbits/packaging`. Repositori itu belum aktif, jadi sampai aktif, paket tidak tersedia di tempat lain.

Di **Settings → Secrets and variables → Actions** repositori (atau sebagai secret organisasi yang dibagikan dengan repositori yang mempublikasikan):

| Secret | Nilai |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | token fine-grained yang dibatasi pada `orbitbits/packaging`, dengan Contents: read and write |

Kunci GPG tidak diperlukan. Pekerjaan `publish` gagal jika secret ini belum diatur.

## Mempublikasikan rilis

Sebelum memberi tag:

1. Isi `url` di `packaging/arch/remote/PKGBUILD` dengan repositori yang sebenarnya:
   - GitHub: `url="https://github.com/argvus/argvus-boot-splash"` (sumber menggunakan `${url}/archive/refs/tags/v${pkgver}.tar.gz`);
   - GitLab: sesuaikan `source=` menjadi `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz`;
   - tanpa `url`, rilis **sengaja gagal** dengan pesan yang jelas.
2. Sinkronkan versi dan metadata di `packaging/arch/local/PKGBUILD` dan `packaging/arch/remote/PKGBUILD`. Rilis nyata pertama adalah `0.1.0`.
3. Beri tag dan dorong:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   Alur kerja juga dapat dimulai secara manual di branch `main` dengan tag `v*` yang sudah ada sebagai input `tag`, yang berguna untuk rebuild terkontrol. File yang sudah dipublikasikan tidak dapat diubah, sehingga rebuild dengan isi berbeda memerlukan `pkgrel` yang lebih tinggi. Untuk mencoba ulang publikasi yang gagal, jalankan ulang hanya pekerjaan `publish` yang gagal.

## Pembuatan versi

- SemVer di `pkgver`, jumlah rilis di `pkgrel`.

## CI GitLab

`.gitlab-ci.yml` menyertakan `ci/gitlab/arch-package.yml` dari proyek GitLab `orbitbits/packaging` dan mengatur `pkgbuild_dir`. Merge request menjalankan `validate` (`make validate`) dan `spellcheck`. Push ke cabang default menawarkan kedua job itu sebagai job manual. Tag `v*` menjalankan `package` (validasi, build, `SHA256SUMS`; artifact disimpan selama satu hari), `release` (rilis GitLab), dan `publish` (meminta `orbitbits/packaging` mempublikasikan paket). Repositori ini tidak memerlukan secret: `publish` memakai `CI_JOB_TOKEN`.

GitLab dan GitHub berdiri sendiri: untuk merilis di suatu platform, dorong tag ke platform tersebut.

## Pemecahan masalah pengembang

**Rilis gagal pada tahap "Retrieving sources".** `url` kosong, tag `v*` tidak ada, atau format URL arsip tidak sesuai dengan host (tata letak tarball GitHub vs GitLab). Alur kerja memvalidasi pola tag dan gagal lebih awal jika `url` kosong.

**`updpkgsums` tidak dapat menemukan sumber.** Tag harus ada dan sudah didorong sebelum pekerjaan rilis berjalan; dispatch dengan tag yang hanya ada secara lokal gagal di sini.

**`make validate` melaporkan "metadata PKGBUILD remote dan lokal tidak sinkron".** Salin kolom metadata (bukan `source=`) dari satu PKGBUILD ke yang lain.

**Pemeriksaan ejaan gagal pada istilah baru.** Tambahkan ke `.cspell/custom-dictionary-workspace.txt` (kamus `argvus`, `addWords: true`), bukan ke `ignorePaths`.

**`sudo` diminta di dalam `make install`, atau muncul error `libfakeroot.so … LD_PRELOAD`.** `package()` memanggil `make install` alih-alih menggunakan `install -Dm*`. Kedua PKGBUILD memanggil `arch_package_splash_payload`, yang tidak memanggil `make`; pastikan tidak ada yang memasukkan kembali pemanggilan `make`.

**`makepkg` menolak dijalankan.** Tidak boleh dijalankan sebagai root. Jalankan build sebagai pengguna biasa, atau `sudo -u <user> make build`.

**Paket terpasang tetapi splash tidak berubah.** Initramfs belum dibangun ulang. Untuk pengujian lokal, jalankan `sudo plymouth --show-splash` alih-alih reboot, atau bangun ulang dengan `sudo mkinitcpio -P` / `sudo dracut --regenerate-all`.
