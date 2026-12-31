---
title: CIとリリース
description: 検証、継続的インテグレーション、チェックサム、リリースおよび公開ワークフロー。
---
# CI とリリース

バリデーションゲート、継続的インテグレーションジョブ、リリースパイプライン、およびバージョニングルール。

パッケージ自体については [packaging](/docs/argvus-boot-splash/developer-guide/packaging/) を参照してください。テーマについては [theme architecture](/docs/argvus-boot-splash/developer-guide/theme/) を参照してください。

## バリデーション

`tools/sh/validate.sh` が必須ゲートです:

- `bash`、`makepkg`、`shellcheck` が必要;
- `tools/sh/*.sh` および `packaging/arch/common/*.sh` に対する `shellcheck` + `bash -n`;
- 両方の PKGBUILD を読み込み、抽出したメタデータを比較します。リモートとローカルが一致している必要があります;
- `ci/` および `local/` 内で `makepkg -p PKGBUILD --printsrcinfo` を実行します（makepkg と同じ方法でファイルを解析）;
- `git diff --check`（空白とコンフリクトマーカー）。

## 継続的インテグレーション

`.github/workflows/ci.yml`（`main` への push/PR、`archlinux:latest` コンテナ）:

1. `base-devel git namcap pacman-contrib shellcheck sudo` をインストールします;
2. `make validate`;
3. **非特権の** `builder` ユーザーとしてビルドします
   (`sudo -u builder env HOME=/home/builder make build`)。makepkg は root での実行を拒否するため、ワークスペースは先に `chown` されます;
4. 別の `spellcheck` ジョブが `cspell.json` を使って `cspell-action@v6` を実行します。

`namcap` はインストールされている場合 `pkgbuild_local.sh` 内で実行されるため、ローカルビルドでも CI と同じ lint 結果が得られます。スペルチェックの設定は `cspell.json` で、ワークスペース辞書は `.cspell/custom-dictionary-workspace.txt` にあります。新しい技術用語（シェルのフラグ、ツール名）はこの辞書に追加してください。追加しないと CI が失敗します。

## リリースパイプライン

`.github/workflows/release.yml` — トリガー: `v*` タグの push、または既存のタグを指定した `workflow_dispatch`（管理された再ビルド。ブランチ `main` から開始します）。同時実行グループ `release-<ref>`、キャンセルなし。プルリクエストでは実行されません。

ジョブ `package`:

1. タグを **チェックアウト**します（dispatch では `inputs.tag` を使用）。
2. **バージョンステップ**: タグを `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$` に照らして検証し、`packaging/arch/remote/PKGBUILD` の `url` が空であれば失敗させ、バージョン `0.0.0`（開発用バージョン）を拒否し、その後タグから `pkgver` を書き換えます。
3. **ビルド依存関係のインストール**: ARGVUS 以外の `makedepends`/`checkdepends` を pacman でインストールします（`argvus*` パッケージは、ビルドが `--nodeps` で行われるためスキップされます）。
4. **検証**: `make validate`。
5. 非特権の `builder` として**ビルド**します: `updpkgsums`（実際の `sha256sums` を解決して検証）、続いて `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`。`.pkg.tar.zst` を探し、存在しなければ失敗します。
6. パッケージに対して **namcap** を実行します。
7. **チェックサム**: パッケージの隣に `SHA256SUMS` を書き出します。
8. **アーティファクトのアップロード**（`upload-artifact@v7`、`retention-days: 1`、パッケージ + `SHA256SUMS`、`if-no-files-found: error`）。
9. **GitHub Release の作成**（`softprops/action-gh-release@v3`、`generate_release_notes: true`）: タグに対して、自動生成されたリリースノート付きの GitHub Release を作成します。GitHub が添付するのはソースアーカイブだけで、パッケージファイルも `SHA256SUMS` も添付されません。

ジョブ `publish`（`package` の後）:

10. **公開の要求**: `publish-package` の repository dispatch を `orbitbits/packaging` に送信します（`package_type=arch`、ソースリポジトリ、実行 ID、アーティファクト名）。認証には `ORBITBITS_PACKAGING_TOKEN` シークレットを使います。ここではパッケージの署名もアップロードも行いません。`orbitbits/packaging` が検証し、OrbitBits の鍵で署名して、pacman リポジトリ `orbitbits` に公開します。

## チェックサムとシークレット

- `SKIP` はありません: `sha256sums` は常に実際のダイジェストであり、ビルド時（ローカル）または `updpkgsums`（リリース CI）で計算されます。
- リポジトリ内の `sha256sums=()` は**空**のままにしてください。
- このリポジトリのリリースは署名されません。GitHub リリースには何も添付されず、`SHA256SUMS` は 1 日だけ保持されるワークフローアーティファクトの中でパッケージと一緒に `orbitbits/packaging` へ渡されます。OrbitBits の pacman リポジトリのパッケージは `orbitbits/packaging` が署名します。このリポジトリはまだ稼働していないため、それまでパッケージはほかのどこにも存在しません。

リポジトリの **Settings → Secrets and variables → Actions** で（または公開を行うリポジトリと共有する組織シークレットとして）:

| シークレット | 値 |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | `orbitbits/packaging` に限定した、きめ細かいトークン（Contents: read and write） |

GPG 鍵は不要です。シークレットが設定されていない場合、`publish` ジョブは失敗します。

## リリースの公開

タグを付ける前に:

1. `packaging/arch/remote/PKGBUILD` の `url` に実際のリポジトリを設定します:
   - GitHub: `url="https://github.com/argvus/argvus-boot-splash"`（ソースは `${url}/archive/refs/tags/v${pkgver}.tar.gz` を使用します）;
   - GitLab: `source=` を `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz` に調整します;
   - `url` がない場合、リリースは明確なメッセージとともに**意図的に失敗**します。
2. `packaging/arch/local/PKGBUILD` と `packaging/arch/remote/PKGBUILD` のバージョンとメタデータを同期します。最初の正式なリリースは `0.1.0` です。
3. タグを作成してプッシュします:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   既存の `v*` タグを `tag` 入力に指定し、ブランチ `main` から手動でワークフローを開始することもできます。これは管理された再ビルドに便利です。公開済みのファイルは変更できないため、内容の異なる再ビルドには、より大きな `pkgrel` が必要です。公開に失敗した場合は、失敗した `publish` ジョブだけを再実行してください。

## バージョン管理

- `pkgver` には SemVer、`pkgrel` にはリリース回数を使います。

## GitLab CI

`.gitlab-ci.yml` は GitLab プロジェクト `orbitbits/packaging` の `ci/gitlab/arch-package.yml` を読み込み、`pkgbuild_dir` を設定します。マージリクエストでは `validate`（`make validate`）と `spellcheck` が実行されます。既定のブランチへのプッシュでは、同じ 2 つのジョブが手動ジョブとして表示されます。`v*` タグでは `package`（検証、ビルド、`SHA256SUMS` の作成。アーティファクトは 1 日保持）、`release`（GitLab リリースの作成）、`publish`（`orbitbits/packaging` にパッケージの公開を依頼）が実行されます。このリポジトリにシークレットは不要です。`publish` は `CI_JOB_TOKEN` を使用します。

GitLab と GitHub は独立しています。プラットフォームでリリースするには、そのプラットフォームにタグをプッシュします。

## 開発者向けトラブルシューティング

**「Retrieving sources」でリリースが失敗する。** `url` が空、`v*` タグがない、またはアーカイブ URL の形式がホスト（GitHub と GitLab の tarball レイアウト）と一致しません。ワークフローはタグのパターンを検証し、`url` が空の場合は早期に失敗します。

**`updpkgsums` がソースを見つけられない。** リリースジョブの実行前に、タグが存在しプッシュされている必要があります。ローカルにしか存在しないタグで dispatch すると、ここで失敗します。

**`make validate` が「リモートとローカルの PKGBUILD メタデータが同期していません」と報告する。** メタデータのフィールド（`source=` 以外）を一方の PKGBUILD からもう一方へコピーしてください。

**新しい用語でスペルチェックが失敗する。** `.cspell/custom-dictionary-workspace.txt`（`argvus` 辞書、`addWords: true`）に追加してください。`ignorePaths` には追加しないでください。

**`make install` 内で `sudo` が要求される、または `libfakeroot.so … LD_PRELOAD` のエラーが出る。** `package()` が `install -Dm*` を使う代わりに `make install` を呼び出しています。両方の PKGBUILD は `arch_package_splash_payload` を呼び出し、これは `make` を呼び出しません。`make` の呼び出しが再導入されていないか確認してください。

**`makepkg` が実行を拒否する。** root として実行してはいけません。通常のユーザーとしてビルドするか、`sudo -u <user> make build` を使ってください。

**パッケージはインストールされるが、スプラッシュが変わらない。** initramfs が再構築されていません。ローカルテストでは、再起動の代わりに `sudo plymouth --show-splash` を実行するか、`sudo mkinitcpio -P` / `sudo dracut --regenerate-all` で再構築してください。
