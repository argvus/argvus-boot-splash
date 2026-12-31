---
title: 持续集成和发布
description: 验证、持续集成、校验和以及发布与公开工作流。
---
# 持续集成和发布

验证门、持续集成任务、发布管道和版本规则。

有关软件包本身，请参见 [packaging](/docs/argvus-boot-splash/developer-guide/packaging/)；有关主题，请参见 [theme architecture](/docs/argvus-boot-splash/developer-guide/theme/)。

## 验证

`tools/sh/validate.sh` 是必需的门禁：

- 需要 `bash`、`makepkg`、`shellcheck`；
- 对 `tools/sh/*.sh` 和 `packaging/arch/common/*.sh` 执行 `shellcheck` + `bash -n`；
- 读取两个 PKGBUILD 并比较提取的元数据，远程和本地必须一致；
- 在 `ci/` 和 `local/` 中执行 `makepkg -p PKGBUILD --printsrcinfo`（像 makepkg 一样解析文件）；
- `git diff --check`（空白和冲突标记）。

## 持续集成

`.github/workflows/ci.yml`（推送/PR 到 `main`，`archlinux:latest` 容器）：

1. 安装 `base-devel git namcap pacman-contrib shellcheck sudo`；
2. `make validate`；
3. 以**非特权**的 `builder` 用户构建（`sudo -u builder env HOME=/home/builder make build`）。makepkg 拒绝以 root 运行，因此工作区会先执行 `chown`；
4. 单独的 `spellcheck` 任务使用 `cspell.json` 运行 `cspell-action@v6`。

安装了 `namcap` 时，它会在 `pkgbuild_local.sh` 中运行，因此本地构建与 CI 显示相同的 lint 结果。拼写检查配置为 `cspell.json`，工作区词典为 `.cspell/custom-dictionary-workspace.txt`。新的技术术语（shell 选项、工具名称）必须加入该词典，否则 CI 会失败。

## 发布流水线

`.github/workflows/release.yml` ——触发条件：推送 `v*` 标签，或使用已有标签的 `workflow_dispatch`（受控重建；从分支 `main` 启动）。并发组 `release-<ref>`，不取消。拉取请求不会运行它。

任务 `package`：

1. **检出**标签（dispatch 使用 `inputs.tag`）。
2. **版本步骤**：按 `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$` 验证标签；如果 `packaging/arch/remote/PKGBUILD` 中的 `url` 为空则失败；拒绝开发版本 `0.0.0`；然后用标签重写 `pkgver`。
3. **安装构建依赖**：非 ARGVUS 的 `makedepends`/`checkdepends` 通过 pacman 安装（`argvus*` 包会被跳过，因为构建使用 `--nodeps`）。
4. **验证**：`make validate`。
5. 以非特权的 `builder` **构建**：先执行 `updpkgsums`（解析并验证真实的 `sha256sums`），再执行 `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`。查找 `.pkg.tar.zst`，若不存在则失败。
6. 对软件包执行 **namcap**。
7. **校验和**：在软件包旁边写入 `SHA256SUMS`。
8. **上传制品**（`upload-artifact@v7`，`retention-days: 1`，软件包 + `SHA256SUMS`，`if-no-files-found: error`）。
9. **创建 GitHub Release**（`softprops/action-gh-release@v3`，`generate_release_notes: true`）：为该标签创建 GitHub Release，附带自动生成的发布说明；GitHub 只附加源码归档。不附加软件包，也不附加 `SHA256SUMS`。

任务 `publish`（在 `package` 之后）：

10. **请求发布**：向 `orbitbits/packaging` 发送 `publish-package` 的 repository dispatch（`package_type=arch`、源仓库、运行 ID 和制品名称），使用 `ORBITBITS_PACKAGING_TOKEN` 密钥进行认证。此处不对软件包签名，也不上传它：`orbitbits/packaging` 会验证它，使用 OrbitBits 密钥签名，并发布到 pacman 仓库 `orbitbits`。

## 校验和与密钥

- 不使用 `SKIP`：`sha256sums` 始终是真实摘要，在构建时（本地）或通过 `updpkgsums`（发布 CI）计算。
- 仓库中的 `sha256sums=()` 保持**为空**。
- 本仓库的发布不做签名。不会向 GitHub 发布附加任何内容；`SHA256SUMS` 仅在保留一天的工作流制品中随软件包一起传递，由 `orbitbits/packaging` 下载。OrbitBits pacman 仓库中的软件包由 `orbitbits/packaging` 签名。该仓库尚未上线，在此之前软件包不在其他任何地方提供。

在仓库的 **Settings → Secrets and variables → Actions** 中（或作为与发布仓库共享的组织密钥）：

| 密钥 | 值 |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | 仅限 `orbitbits/packaging` 的细粒度令牌（Contents: read and write） |

不需要 GPG 密钥。如果未设置该密钥，`publish` 任务会失败。

## 发布版本

在打标签之前：

1. 在 `packaging/arch/remote/PKGBUILD` 中把 `url` 填写为真实仓库：
   - GitHub：`url="https://github.com/argvus/argvus-boot-splash"`（源使用 `${url}/archive/refs/tags/v${pkgver}.tar.gz`）；
   - GitLab：将 `source=` 调整为 `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz`；
   - 没有 `url` 时，发布会**故意失败**并给出明确提示。
2. 同步 `packaging/arch/local/PKGBUILD` 和 `packaging/arch/remote/PKGBUILD` 中的版本和元数据。第一个正式版本为 `0.1.0`。
3. 打标签并推送：

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   也可以在分支 `main` 上手动启动工作流，并把已有的 `v*` 标签作为 `tag` 输入，这对受控重建很有用。已发布的文件不可变，因此内容不同的重建需要更大的 `pkgrel`。要重试失败的发布，只需重新运行失败的 `publish` 任务。

## 版本管理

- `pkgver` 使用 SemVer，`pkgrel` 记录发布次数。

## GitLab CI

`.gitlab-ci.yml` 引入 GitLab 项目 `orbitbits/packaging` 中的 `ci/gitlab/arch-package.yml`，并设置 `pkgbuild_dir`。合并请求会运行 `validate`（`make validate`）和 `spellcheck`。推送到默认分支时，这两个作业以手动作业的形式提供。`v*` 标签会运行 `package`（校验、构建、生成 `SHA256SUMS`，产物保留一天）、`release`（创建 GitLab 发布）和 `publish`（请求 `orbitbits/packaging` 发布软件包）。此仓库不需要密钥：`publish` 使用 `CI_JOB_TOKEN`。

GitLab 与 GitHub 相互独立：要在某个平台发布，需向该平台推送标签。

## 开发者故障排除

**发布在“检索源”时失败。** `url` 为空、缺少 `v*` 标签，或归档 URL 格式与主机不匹配（GitHub 与 GitLab 的 tarball 结构不同）。工作流会验证标签格式，并在 `url` 为空时尽早失败。

**`updpkgsums` 找不到源。** 标签必须已存在并已推送，然后发布任务才会运行；使用仅存在于本地的标签进行 dispatch 会在此处失败。

**`make validate` 报告“远程和本地 PKGBUILD 元数据不同步”。** 将元数据字段（不包括 `source=`）从一个 PKGBUILD 复制到另一个。

**新术语导致拼写检查失败。** 将其添加到 `.cspell/custom-dictionary-workspace.txt`（`argvus` 词典，`addWords: true`），不要加到 `ignorePaths`。

**`make install` 中要求 `sudo`，或出现 `libfakeroot.so … LD_PRELOAD` 错误。** `package()` 调用了 `make install`，而不是使用 `install -Dm*`。两个 PKGBUILD 都调用 `arch_package_splash_payload`，它不会调用 `make`；请确认没有人重新引入 `make` 调用。

**`makepkg` 拒绝运行。** 不能以 root 身份运行。请以普通用户身份构建，或使用 `sudo -u <user> make build`。

**软件包已安装，但启动画面没有变化。** initramfs 没有重建。本地测试时，请调用 `sudo plymouth --show-splash` 而不是重启，或者使用 `sudo mkinitcpio -P` / `sudo dracut --regenerate-all` 重建。
