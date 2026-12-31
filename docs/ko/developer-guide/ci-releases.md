---
title: CI와 릴리스
description: 검증, 지속적인 통합, 체크섬 및 릴리스와 게시 워크플로우.
---

# CI 및 릴리스

검증 게이트, 지속적 통합 작업, 릴리스 파이프라인 및 버전 규칙.

패키지 자체에 대해서는 [packaging](/docs/argvus-boot-splash/developer-guide/packaging/), 테마에 대해서는 [theme architecture](/docs/argvus-boot-splash/developer-guide/theme/)를 참조하십시오.

## 검증

`tools/sh/validate.sh`는 필수 게이트입니다:

- `bash`, `makepkg`, `shellcheck` 필요;
- `tools/sh/*.sh` 및 `packaging/arch/common/*.sh`에 대한 `shellcheck` + `bash -n`;
- 두 PKGBUILD를 읽고 추출한 메타데이터를 비교 — 원격과 로컬이 일치해야 함;
- `ci/` 및 `local/` 안에서 `makepkg -p PKGBUILD --printsrcinfo` (makepkg 방식으로 파일 파싱);
- `git diff --check` (공백/충돌 마커).

## 지속적 통합

`.github/workflows/ci.yml` (`main`에 대한 push/PR, `archlinux:latest` 컨테이너):

1. `base-devel git namcap pacman-contrib shellcheck sudo`를 설치합니다;
2. `make validate`;
3. **권한 없는** `builder` 사용자로 빌드합니다
   (`sudo -u builder env HOME=/home/builder make build`). makepkg는 root로 실행할 수 없으므로 작업 공간은 먼저 `chown` 됩니다;
4. 별도의 `spellcheck` 작업이 `cspell.json`과 함께 `cspell-action@v6`를 실행합니다.

`namcap`은 설치되어 있으면 `pkgbuild_local.sh` 안에서 실행되므로 로컬 빌드도 CI와 같은 lint 결과를 보여 줍니다. 맞춤법 검사 설정은 `cspell.json`이며, 작업 공간 사전은 `.cspell/custom-dictionary-workspace.txt`에 있습니다. 새 기술 용어(셸 플래그, 도구 이름)는 이 사전에 추가해야 하며, 그렇지 않으면 CI가 실패합니다.

## 배포 파이프라인

`.github/workflows/release.yml` — 트리거: `v*` 태그 푸시, 또는 기존 태그를 지정한 `workflow_dispatch`(제어된 재빌드; 브랜치 `main`에서 시작). 동시성 그룹 `release-<ref>`, 취소 없음. 풀 리퀘스트에서는 실행되지 않습니다.

작업 `package`:

1. 태그를 **체크아웃**합니다 (dispatch는 `inputs.tag` 사용).
2. **버전 단계**: 태그를 `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$`와 대조하여 검증하고, `packaging/arch/remote/PKGBUILD`의 `url`이 비어 있으면 실패하며, 개발용 버전 `0.0.0`을 거부한 뒤, 태그에서 `pkgver`를 다시 씁니다.
3. **빌드 의존성 설치**: ARGVUS가 아닌 `makedepends`/`checkdepends`를 pacman으로 설치합니다 (빌드는 `--nodeps`로 수행되므로 `argvus*` 패키지는 건너뜁니다).
4. **검증**: `make validate`.
5. 권한 없는 `builder`로 **빌드**합니다: `updpkgsums` (실제 `sha256sums`를 해석하고 검증) 후 `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`. `.pkg.tar.zst`를 찾고, 없으면 실패합니다.
6. 패키지에 대해 **namcap**을 실행합니다.
7. **체크섬**: 패키지 옆에 `SHA256SUMS`를 작성합니다.
8. **아티팩트 업로드** (`upload-artifact@v7`, `retention-days: 1`, 패키지 + `SHA256SUMS`, `if-no-files-found: error`).
9. **GitHub 릴리스 생성** (`softprops/action-gh-release@v3`, `generate_release_notes: true`): 태그에 대해 자동 생성된 릴리스 노트와 함께 GitHub 릴리스를 만듭니다. GitHub가 첨부하는 것은 소스 아카이브뿐이며, 패키지 파일과 `SHA256SUMS`는 첨부되지 않습니다.

작업 `publish` (`package` 이후):

10. **게시 요청**: `publish-package` repository dispatch를 `orbitbits/packaging`에 보냅니다 (`package_type=arch`, 소스 저장소, 실행 ID, 아티팩트 이름). 인증에는 `ORBITBITS_PACKAGING_TOKEN` 시크릿을 사용합니다. 여기서는 패키지에 서명하거나 업로드하지 않습니다. `orbitbits/packaging`이 검증하고, OrbitBits 키로 서명한 뒤 pacman 저장소 `orbitbits`에 게시합니다.

## 체크섬과 시크릿

- `SKIP`은 없습니다: `sha256sums`는 항상 실제 다이제스트이며, 빌드 시(로컬) 또는 `updpkgsums`(릴리스 CI)로 계산됩니다.
- 저장소의 `sha256sums=()`는 **비워 둡니다**.
- 이 저장소의 릴리스는 서명되지 않습니다. GitHub 릴리스에는 아무것도 첨부되지 않으며, `SHA256SUMS`는 하루 동안만 보관되는 워크플로 아티팩트에서 패키지와 함께 `orbitbits/packaging`으로 전달됩니다. OrbitBits pacman 저장소의 패키지는 `orbitbits/packaging`이 서명합니다. 이 저장소는 아직 운영되지 않으므로, 그전까지 패키지는 다른 어디에서도 제공되지 않습니다.

저장소의 **설정 → Secrets and variables → Actions**에서 (또는 게시하는 저장소와 공유하는 조직 시크릿으로):

| 시크릿 | 값 |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | `orbitbits/packaging`으로 제한된 세분화 토큰 (Contents: read and write) |

GPG 키는 필요하지 않습니다. 시크릿이 설정되지 않으면 `publish` 작업이 실패합니다.

## 릴리스 게시

태그를 지정하기 전에:

1. `packaging/arch/remote/PKGBUILD`의 `url`에 실제 저장소를 입력하십시오:
   - GitHub: `url="https://github.com/argvus/argvus-boot-splash"` (소스는 `${url}/archive/refs/tags/v${pkgver}.tar.gz` 사용);
   - GitLab: `source=`를 `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz`로 조정;
   - `url`이 없으면 릴리스는 명확한 메시지와 함께 **의도적으로 실패**합니다.
2. `packaging/arch/local/PKGBUILD`와 `packaging/arch/remote/PKGBUILD`의 버전/메타데이터를 동기화하십시오. 첫 실제 릴리스는 `0.1.0`입니다.
3. 태그를 만들고 푸시하십시오:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   워크플로우는 브랜치 `main`에서 기존 `v*` 태그를 `tag` 입력으로 지정해 수동으로 시작할 수도 있습니다(제어된 재빌드에 유용). 게시된 파일은 변경할 수 없으므로, 내용이 다른 재빌드에는 더 높은 `pkgrel`이 필요합니다. 실패한 게시를 다시 시도하려면 실패한 `publish` 작업만 다시 실행하십시오.

## 버전 관리

- `pkgver`에는 SemVer, `pkgrel`에는 릴리스 횟수.

## GitLab CI

`.gitlab-ci.yml`은 GitLab 프로젝트 `orbitbits/packaging`의 `ci/gitlab/arch-package.yml`을 포함하며 `pkgbuild_dir`을 설정합니다. 병합 요청은 `validate`(`make validate`)와 `spellcheck`을 실행합니다. 기본 브랜치에 푸시하면 같은 두 작업이 수동 작업으로 제공됩니다. `v*` 태그는 `package`(검증, 빌드, `SHA256SUMS` 작성, 아티팩트 1일 보관), `release`(GitLab 릴리스 생성), `publish`(`orbitbits/packaging`에 패키지 게시 요청)를 실행합니다. 이 저장소에는 시크릿이 필요하지 않으며, `publish`는 `CI_JOB_TOKEN`을 사용합니다.

GitLab과 GitHub은 독립적입니다. 플랫폼에 릴리스하려면 해당 플랫폼에 태그를 푸시해야 합니다.

## 개발자 문제 해결

**"소스 가져오는 중"에서 릴리스가 실패합니다.** `url`이 비어 있거나, `v*` 태그가 없거나, 아카이브 URL 형식이 호스트(GitHub와 GitLab tarball 구조)와 맞지 않습니다. 워크플로우는 태그 패턴을 검증하고 `url`이 비어 있으면 일찍 실패합니다.

**`updpkgsums`가 소스를 찾지 못합니다.** 릴리스 작업이 실행되기 전에 태그가 존재하고 푸시되어 있어야 합니다. 로컬에만 있는 태그로 dispatch하면 여기서 실패합니다.

**`make validate`가 "원격과 로컬 PKGBUILD 메타데이터가 동기화되지 않았습니다"라고 보고합니다.** 메타데이터 필드(`source=` 제외)를 한쪽 PKGBUILD에서 다른 쪽으로 복사하십시오.

**새 용어에서 맞춤법 검사가 실패합니다.** `.cspell/custom-dictionary-workspace.txt`(`argvus` 사전, `addWords: true`)에 추가하고 `ignorePaths`에는 추가하지 마십시오.

**`make install` 안에서 `sudo`가 요청되거나 `libfakeroot.so … LD_PRELOAD` 오류가 발생합니다.** `install -Dm*` 대신 `make install`을 호출하는 `package()`입니다. 두 PKGBUILD는 `arch_package_splash_payload`를 호출하며 이는 `make`를 호출하지 않습니다. 누군가 `make` 호출을 다시 넣지 않았는지 확인하십시오.

**`makepkg`가 실행을 거부합니다.** root로 실행하면 안 됩니다. 일반 사용자로 빌드하거나 `sudo -u <user> make build`를 사용하십시오.

**패키지는 설치되었지만 스플래시가 바뀌지 않습니다.** initramfs가 다시 빌드되지 않았습니다. 로컬 테스트에서는 재부팅 대신 `sudo plymouth --show-splash`를 호출하거나 `sudo mkinitcpio -P` / `sudo dracut --regenerate-all`로 다시 빌드하십시오.
