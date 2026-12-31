---
title: CI and Releases
description: Validation, continuous integration, checksums, and the release and publishing workflow.
---

# CI and releases

The validation gate, the continuous integration jobs, the release pipeline and
the versioning rules.

For the package itself see [packaging](/docs/argvus-boot-splash/developer-guide/packaging/); for the theme see
[theme architecture](/docs/argvus-boot-splash/developer-guide/theme/).

## Validation

`tools/sh/validate.sh` is the required gate:

- requires `bash`, `makepkg`, `shellcheck`;
- `shellcheck` + `bash -n` on `tools/sh/*.sh` and `packaging/arch/common/*.sh`;
- sources both PKGBUILDs and compares extracted metadata — remote and local must
  match;
- `makepkg -p PKGBUILD --printsrcinfo` inside `ci/` and `local/` (parses the
  file the way makepkg does);
- `git diff --check` (whitespace/conflict markers).

## Continuous integration

`.github/workflows/ci.yml` (push/PR to `main`, `archlinux:latest` container):

1. install `base-devel git namcap pacman-contrib shellcheck sudo`;
2. `make validate`;
3. build as an **unprivileged** `builder` user
   (`sudo -u builder env HOME=/home/builder make build`) — makepkg refuses to run
   as root, and the workspace is `chown`ed first;
4. a separate `spellcheck` job runs `cspell-action@v6` with `cspell.json`.

`namcap` runs inside `pkgbuild_local.sh` when installed, so local builds surface
the same lint as CI. Spellcheck config is `cspell.json` with the workspace
dictionary in `.cspell/custom-dictionary-workspace.txt` — new technical terms
(shell flags, tool names) belong in that dictionary, otherwise CI fails.

## Release pipeline

`.github/workflows/release.yml` — triggers: push of a `v*` tag, or
`workflow_dispatch` with an existing tag (controlled rebuild; start it on branch
`main`). Concurrency group `release-<ref>`, no cancellation. Pull requests do not
run it.

Job `package`:

1. **Checkout** the tag (dispatch uses `inputs.tag`).
2. **Version step**: validates the tag against
   `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$`, fails if `url` is empty in
   `packaging/arch/remote/PKGBUILD`, refuses version `0.0.0` (development
   version), then rewrites `pkgver` from the tag.
3. **Install build dependencies**: `makepkg --printsrcinfo` lists the
   `makedepends`/`checkdepends`; the non-ARGVUS ones are installed with pacman
   (`argvus*` packages are skipped, because the build uses `--nodeps`).
4. **Validate**: `make validate`.
5. **Build** as unprivileged `builder`: `updpkgsums` (resolves and validates the
   real `sha256sums`) then
   `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`.
   Locates the `.pkg.tar.zst` and fails if none exists.
6. **namcap** on the package.
7. **Checksums**: writes `SHA256SUMS` next to the package.
8. **Upload artifact** (`upload-artifact@v7`, `retention-days: 1`, package +
   `SHA256SUMS`, `if-no-files-found: error`).
9. **Create GitHub Release** (`softprops/action-gh-release@v3`, `generate_release_notes: true`): creates the GitHub Release for the tag with generated release notes. GitHub attaches only the source archives; no package file and no `SHA256SUMS` is attached.

Job `publish` (after `package`):

10. **Request publication**: sends a `publish-package` repository dispatch to
    `orbitbits/packaging` (`package_type=arch`, the source repository, the run ID
    and the artifact name), authenticated with the `ORBITBITS_PACKAGING_TOKEN`
    secret. The package is not signed or pushed here: `orbitbits/packaging`
    validates it, signs it with the OrbitBits key and publishes it to the
    `orbitbits` pacman repository.

## Checksums and secrets

- There is no `SKIP`: `sha256sums` is always a real digest, computed at build
  time (local) or via `updpkgsums` (release CI).
- Keep `sha256sums=()` **empty** in the repository.
- Releases are not signed in this repository. Nothing is attached to a GitHub Release: `SHA256SUMS` travels with the package only in the workflow artifact, kept for one day, that `orbitbits/packaging` downloads. Packages in the OrbitBits pacman repository are signed by `orbitbits/packaging`. That repository is not live yet, so until it is, the package is not available anywhere else.

In **Settings → Secrets and variables → Actions** of the repository (or as an
organization secret shared with the publishing repositories):

| Secret | Value |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | fine-grained token limited to `orbitbits/packaging`, with Contents: read and write |

No GPG key is needed. The `publish` job fails if the secret is not set.

## Publishing a release

Before tagging:

1. Fill in `url` in `packaging/arch/remote/PKGBUILD` with the real repository:
   - GitHub: `url="https://github.com/argvus/argvus-boot-splash"` (the source
     uses `${url}/archive/refs/tags/v${pkgver}.tar.gz`);
   - GitLab: adjust `source=` to
     `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz`;
   - without `url`, the release **fails on purpose** with a clear message.
2. Sync versions/metadata in `packaging/arch/local/PKGBUILD` and
   `packaging/arch/remote/PKGBUILD`. The first real release is `0.1.0`.
3. Tag and push:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   The workflow can also be started manually on branch `main` with an existing
   `v*` tag as its `tag` input, which is useful for a controlled rebuild. Published
   files are immutable, so a rebuild with different content needs a higher
   `pkgrel`. To retry a failed publication, re-run only the failed `publish` job.

## Versioning

- SemVer in `pkgver`, release count in `pkgrel`.

## GitLab CI

`.gitlab-ci.yml` includes `ci/gitlab/arch-package.yml` from the GitLab project `orbitbits/packaging` and sets `pkgbuild_dir`. A merge request runs `validate` (`make validate`) and `spellcheck`. A push to the default branch offers the same two jobs as manual jobs. A `v*` tag runs `package` (validation, build, `SHA256SUMS`, artifact kept one day), `release` (GitLab release) and `publish` (asks `orbitbits/packaging` to publish the package). No secret is needed in this repository: `publish` uses `CI_JOB_TOKEN`.

GitLab and GitHub are independent: to release on a platform, push the tag to that platform.

## Developer troubleshooting

**Release fails at "Retrieving sources".** Empty `url`, missing `v*` tag, or an
archive URL format that does not match the host (GitHub vs GitLab tarball
layout). The workflow validates the tag pattern and fails early on an empty
`url`.

**`updpkgsums` cannot find the source.** The tag must exist and be pushed before
the release job runs; dispatching with a tag that only exists locally fails here.

**`make validate` reports "remote and local PKGBUILD metadata is out of sync".**
Copy the metadata fields (not `source=`) from one PKGBUILD to the other.

**Spellcheck fails on a new term.** Add it to
`.cspell/custom-dictionary-workspace.txt` (the `argvus` dictionary, `addWords:
true`), not to `ignorePaths`.

**`sudo` requested inside `make install`, or `libfakeroot.so … LD_PRELOAD`
errors.** A `package()` that shells out to `make install` instead of using
`install -Dm*`. Both PKGBUILDs call `arch_package_splash_payload`, which does
not; make sure nobody reintroduced a `make` call.

**`makepkg` refuses to run.** It must not run as root. Run the build as a normal
user, or `sudo -u <user> make build`.

**Package installs but the splash is unchanged.** The initramfs was not rebuilt.
For local testing, call `sudo plymouth --show-splash` instead of rebooting, or
rebuild with `sudo mkinitcpio -P` / `sudo dracut --regenerate-all`.
