---
title: CI và các bản phát hành
description: Xác thực, tích hợp liên tục, checksum và quy trình phát hành và xuất bản.
---

# CI và các bản phát hành

Cổng xác thực, các công việc tích hợp liên tục, pipeline phát hành và
các quy tắc phiên bản.

Đối với gói chính, xem [đóng gói](/docs/argvus-boot-splash/developer-guide/packaging/); đối với chủ đề, xem
[kiến trúc chủ đề](/docs/argvus-boot-splash/developer-guide/theme/).

## Xác thực

`tools/sh/validate.sh` là cổng bắt buộc:

- yêu cầu `bash`, `makepkg`, `shellcheck`;
- `shellcheck` + `bash -n` trên `tools/sh/*.sh` và `packaging/arch/common/*.sh`;
- đọc cả hai PKGBUILD và so sánh siêu dữ liệu đã trích xuất — bản từ xa và bản cục bộ phải khớp nhau;
- `makepkg -p PKGBUILD --printsrcinfo` bên trong `ci/` và `local/` (phân tích tệp theo cách makepkg làm);
- `git diff --check` (khoảng trắng và dấu xung đột).

## Tích hợp liên tục

`.github/workflows/ci.yml` (push/PR tới `main`, container `archlinux:latest`):

1. cài đặt `base-devel git namcap pacman-contrib shellcheck sudo`;
2. `make validate`;
3. xây dựng bằng người dùng **không có đặc quyền** `builder`
   (`sudo -u builder env HOME=/home/builder make build`). makepkg từ chối chạy dưới quyền root, nên workspace được `chown` trước;
4. một công việc `spellcheck` riêng chạy `cspell-action@v6` với `cspell.json`.

`namcap` chạy bên trong `pkgbuild_local.sh` khi đã cài đặt, nên các bản dựng cục bộ hiển thị cùng kết quả lint như CI. Cấu hình kiểm tra chính tả là `cspell.json`, với từ điển của workspace nằm ở `.cspell/custom-dictionary-workspace.txt`. Các thuật ngữ kỹ thuật mới (cờ shell, tên công cụ) phải được thêm vào từ điển đó, nếu không CI sẽ thất bại.

## Pipeline phát hành

`.github/workflows/release.yml` — kích hoạt: đẩy thẻ `v*`, hoặc `workflow_dispatch` với một thẻ đã có (xây dựng lại có kiểm soát; chạy từ nhánh `main`). Nhóm đồng thời `release-<ref>`, không hủy. Pull request không chạy quy trình này.

Công việc `package`:

1. **Checkout** thẻ (dispatch dùng `inputs.tag`).
2. **Bước phiên bản**: xác thực thẻ với `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$`, thất bại nếu `url` trống trong `packaging/arch/remote/PKGBUILD`, từ chối phiên bản `0.0.0` (phiên bản phát triển), sau đó ghi lại `pkgver` từ thẻ.
3. **Cài đặt phụ thuộc xây dựng**: các `makedepends`/`checkdepends` không thuộc ARGVUS được cài bằng pacman (các gói `argvus*` bị bỏ qua, vì bản dựng dùng `--nodeps`).
4. **Xác thực**: `make validate`.
5. **Xây dựng** bằng `builder` không có đặc quyền: `updpkgsums` (phân giải và xác thực `sha256sums` thực), sau đó `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`. Tìm `.pkg.tar.zst` và thất bại nếu không có.
6. **namcap** trên gói.
7. **Checksum**: ghi `SHA256SUMS` cạnh gói.
8. **Tải lên hiện vật** (`upload-artifact@v7`, `retention-days: 1`, gói + `SHA256SUMS`, `if-no-files-found: error`).
9. **Tạo GitHub Release** (`softprops/action-gh-release@v3`, `generate_release_notes: true`): tạo GitHub Release cho thẻ với ghi chú phát hành được sinh tự động; GitHub chỉ đính kèm kho lưu trữ mã nguồn. Không đính kèm gói hay `SHA256SUMS`.

Công việc `publish` (sau `package`):

10. **Yêu cầu xuất bản**: gửi một repository dispatch `publish-package` tới `orbitbits/packaging` (`package_type=arch`, kho nguồn, ID lần chạy và tên hiện vật), xác thực bằng secret `ORBITBITS_PACKAGING_TOKEN`. Gói không được ký hay tải lên ở đây: `orbitbits/packaging` xác thực, ký bằng khóa OrbitBits và xuất bản vào kho pacman `orbitbits`.

## Checksum và secrets

- Không có `SKIP`: `sha256sums` luôn là một bản tóm tắt thực, được tính khi xây dựng (cục bộ) hoặc qua `updpkgsums` (CI phát hành).
- Giữ `sha256sums=()` **trống** trong kho lưu trữ.
- Các bản phát hành của kho này không được ký. Không có gì được đính kèm vào bản phát hành GitHub; `SHA256SUMS` chỉ đi cùng gói trong hiện vật workflow được giữ một ngày, do `orbitbits/packaging` tải về. Các gói trong kho pacman OrbitBits được `orbitbits/packaging` ký. Kho này chưa hoạt động, nên cho đến khi hoạt động, gói không có sẵn ở nơi nào khác.

Trong **Settings → Secrets and variables → Actions** của kho lưu trữ (hoặc dưới dạng secret của tổ chức được chia sẻ với các kho xuất bản):

| Secret | Giá trị |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | token chi tiết giới hạn ở `orbitbits/packaging`, với Contents: read and write |

Không cần khóa GPG. Công việc `publish` sẽ thất bại nếu secret chưa được đặt.

## Xuất bản một bản phát hành

Trước khi gắn thẻ:

1. Điền `url` trong `packaging/arch/remote/PKGBUILD` bằng kho lưu trữ thực:
   - GitHub: `url="https://github.com/argvus/argvus-boot-splash"` (nguồn dùng `${url}/archive/refs/tags/v${pkgver}.tar.gz`);
   - GitLab: chỉnh `source=` thành `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz`;
   - không có `url`, bản phát hành **cố ý thất bại** với một thông báo rõ ràng.
2. Đồng bộ phiên bản và siêu dữ liệu trong `packaging/arch/local/PKGBUILD` và `packaging/arch/remote/PKGBUILD`. Bản phát hành thực đầu tiên là `0.1.0`.
3. Gắn thẻ và đẩy lên:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   Quy trình cũng có thể được bắt đầu thủ công trên nhánh `main` với một thẻ `v*` đã có làm đầu vào `tag`, hữu ích cho việc xây dựng lại có kiểm soát. Các tệp đã xuất bản là bất biến, nên bản dựng lại với nội dung khác cần `pkgrel` cao hơn. Để thử lại một lần xuất bản thất bại, chỉ chạy lại công việc `publish` bị lỗi.

## Phiên bản

- SemVer trong `pkgver`, số lần phát hành trong `pkgrel`.

## GitLab CI

`.gitlab-ci.yml` gồm tệp `ci/gitlab/arch-package.yml` từ dự án GitLab `orbitbits/packaging` và đặt `pkgbuild_dir`. Merge request chạy `validate` (`make validate`) và `spellcheck`. Đẩy lên nhánh mặc định sẽ hiển thị hai job này dưới dạng job thủ công. Thẻ `v*` chạy `package` (kiểm tra, build, `SHA256SUMS`; artifact được giữ một ngày), `release` (tạo release trên GitLab) và `publish` (yêu cầu `orbitbits/packaging` xuất bản gói). Kho này không cần secret: `publish` dùng `CI_JOB_TOKEN`.

GitLab và GitHub độc lập: để phát hành trên một nền tảng, hãy đẩy thẻ lên nền tảng đó.

## Gỡ lỗi cho nhà phát triển

**Phát hành thất bại ở bước “Retrieving sources”.** `url` trống, thiếu thẻ `v*`, hoặc định dạng URL lưu trữ không khớp với máy chủ (cấu trúc tarball của GitHub so với GitLab). Quy trình xác thực mẫu thẻ và thất bại sớm khi `url` trống.

**`updpkgsums` không tìm được nguồn.** Thẻ phải tồn tại và đã được đẩy lên trước khi công việc phát hành chạy; kích hoạt dispatch với một thẻ chỉ có ở máy cục bộ sẽ thất bại tại đây.

**`make validate` báo "siêu dữ liệu PKGBUILD từ xa và cục bộ không đồng bộ".** Sao chép các trường siêu dữ liệu (không phải `source=`) từ PKGBUILD này sang PKGBUILD kia.

**Kiểm tra chính tả thất bại với một thuật ngữ mới.** Thêm nó vào `.cspell/custom-dictionary-workspace.txt` (từ điển `argvus`, `addWords: true`), không thêm vào `ignorePaths`.

**`sudo` được yêu cầu bên trong `make install`, hoặc lỗi `libfakeroot.so … LD_PRELOAD`.** Một `package()` gọi `make install` thay vì dùng `install -Dm*`. Cả hai PKGBUILD đều gọi `arch_package_splash_payload`, hàm này không gọi `make`; hãy đảm bảo không ai đưa lại lệnh gọi `make`.

**`makepkg` từ chối chạy.** Không được chạy dưới quyền root. Hãy chạy bản dựng bằng người dùng thường, hoặc `sudo -u <user> make build`.

**Gói được cài nhưng màn hình khởi động không đổi.** initramfs chưa được xây dựng lại. Để kiểm tra cục bộ, gọi `sudo plymouth --show-splash` thay vì khởi động lại, hoặc xây dựng lại bằng `sudo mkinitcpio -P` / `sudo dracut --regenerate-all`.
