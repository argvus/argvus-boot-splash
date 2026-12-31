---
title: CI и релизы
description: Валидация, непрерывная интеграция, контрольные суммы и процесс выпуска и публикации.
---
# CI и релизы

Валидационный шлюз, задачи непрерывной интеграции, конвейер выпуска и правила версионирования.

Для самого пакета см. [packaging](/docs/argvus-boot-splash/developer-guide/packaging/); для темы см. [theme architecture](/docs/argvus-boot-splash/developer-guide/theme/).

## Валидация

`tools/sh/validate.sh` — это обязательный шлюз:

- требует `bash`, `makepkg`, `shellcheck`;
- `shellcheck` + `bash -n` для `tools/sh/*.sh` и `packaging/arch/common/*.sh`;
- читает оба PKGBUILD и сравнивает извлечённые метаданные — удалённые и локальные должны совпадать;
- `makepkg -p PKGBUILD --printsrcinfo` внутри `ci/` и `local/` (разбирает файл так же, как makepkg);
- `git diff --check` (пробелы и маркеры конфликтов).

## Непрерывная интеграция

`.github/workflows/ci.yml` (push/PR в `main`, контейнер `archlinux:latest`):

1. установить `base-devel git namcap pacman-contrib shellcheck sudo`;
2. `make validate`;
3. сборка от **непривилегированного** пользователя `builder`
   (`sudo -u builder env HOME=/home/builder make build`) — makepkg отказывается работать
   от root, поэтому рабочая область сначала получает `chown`;
4. отдельная задача `spellcheck` запускает `cspell-action@v6` с `cspell.json`.

`namcap` запускается внутри `pkgbuild_local.sh`, если он установлен, поэтому локальные сборки показывают те же замечания lint, что и CI. Конфигурация проверки орфографии — `cspell.json`, словарь рабочей области — `.cspell/custom-dictionary-workspace.txt`: новые технические термины (флаги оболочки, названия инструментов) должны попадать в этот словарь, иначе CI завершится ошибкой.

## Конвейер выпуска

`.github/workflows/release.yml` — триггеры: push тега `v*` или
`workflow_dispatch` с существующим тегом (управляемая пересборка; запускать из ветки `main`). Группа параллельности
`release-<ref>`, без отмены. Pull request'ы его не запускают.

Задача `package`:

1. **Checkout** тега (dispatch использует `inputs.tag`).
2. **Шаг версии**: проверяет тег по шаблону `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$`, завершается ошибкой, если `url` пуст в `packaging/arch/remote/PKGBUILD`, отклоняет версию `0.0.0` (версия для разработки), затем переписывает `pkgver` из тега.
3. **Установка зависимостей сборки**: не относящиеся к ARGVUS `makedepends`/`checkdepends` устанавливаются через pacman (пакеты `argvus*` пропускаются, так как сборка выполняется с `--nodeps`).
4. **Проверка**: `make validate`.
5. **Сборка** от непривилегированного `builder`: `updpkgsums` (определяет и проверяет реальный `sha256sums`), затем `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`. Находит `.pkg.tar.zst` и завершается ошибкой, если его нет.
6. **namcap** для пакета.
7. **Контрольные суммы**: записывает `SHA256SUMS` рядом с пакетом.
8. **Загрузка артефакта** (`upload-artifact@v7`, `retention-days: 1`, пакет + `SHA256SUMS`, `if-no-files-found: error`).
9. **Создание релиза GitHub** (`softprops/action-gh-release@v3`, `generate_release_notes: true`): создаёт релиз GitHub для тега со сгенерированными примечаниями; GitHub прикрепляет только архивы исходного кода. Файл пакета и `SHA256SUMS` не прикрепляются.

Задача `publish` (после `package`):

10. **Запрос публикации**: отправляет `repository_dispatch` `publish-package` в `orbitbits/packaging` (`package_type=arch`, исходный репозиторий, ID запуска и имя артефакта), аутентифицируясь секретом `ORBITBITS_PACKAGING_TOKEN`. Пакет здесь не подписывается и не загружается: `orbitbits/packaging` проверяет его, подписывает ключом OrbitBits и публикует в репозиторий pacman `orbitbits`.

## Контрольные суммы и секреты

- `SKIP` не используется: `sha256sums` всегда является реальным дайджестом, вычисленным при сборке (локально) или через `updpkgsums` (CI релиза).
- Держите `sha256sums=()` **пустым** в репозитории.
- Релизы этого репозитория не подписываются. Ничего не прикрепляется к релизу GitHub; `SHA256SUMS` передаётся вместе с пакетом только в артефакте workflow, который хранится один день и загружается `orbitbits/packaging`. Пакеты в репозитории pacman OrbitBits подписываются `orbitbits/packaging`. Этот репозиторий ещё не запущен, поэтому до его запуска пакет нигде больше не доступен.

В **Settings → Secrets and variables → Actions** репозитория (или как секрет организации, общий для публикующих репозиториев):

| Секрет | Значение |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | токен с ограниченной областью для `orbitbits/packaging`, с правами Contents: read and write |

GPG-ключ не нужен. Задача `publish` завершается ошибкой, если секрет не задан.

## Публикация релиза

Перед созданием тега:

1. Заполните `url` в `packaging/arch/remote/PKGBUILD` реальным репозиторием:
   - GitHub: `url="https://github.com/argvus/argvus-boot-splash"` (источник использует `${url}/archive/refs/tags/v${pkgver}.tar.gz`);
   - GitLab: замените `source=` на `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz`;
   - без `url` релиз **намеренно завершается ошибкой** с понятным сообщением.
2. Синхронизируйте версии и метаданные в `packaging/arch/local/PKGBUILD` и `packaging/arch/remote/PKGBUILD`. Первый настоящий релиз — `0.1.0`.
3. Создайте тег и отправьте его:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   Рабочий процесс также можно запустить вручную из ветки `main`, указав существующий тег `v*` во входе `tag`; это полезно для управляемой пересборки. Опубликованные файлы неизменяемы, поэтому пересборка с другим содержимым требует большего `pkgrel`. Чтобы повторить неудачную публикацию, перезапустите только неудавшуюся задачу `publish`.

## Управление версиями

- SemVer в `pkgver`, количество выпусков в `pkgrel`.

## CI GitLab

`.gitlab-ci.yml` подключает `ci/gitlab/arch-package.yml` из проекта GitLab `orbitbits/packaging` и задаёт `pkgbuild_dir`. Merge request запускает `validate` (`make validate`) и `spellcheck`. Push в ветку по умолчанию предлагает те же два задания как ручные. Тег `v*` запускает `package` (проверка, сборка, `SHA256SUMS`; артефакт хранится один день), `release` (релиз GitLab) и `publish` (просит `orbitbits/packaging` опубликовать пакет). Этому репозиторию секреты не нужны: `publish` использует `CI_JOB_TOKEN`.

GitLab и GitHub независимы: чтобы выпустить релиз на платформе, отправьте на неё тег.

## Устранение неполадок для разработчиков

**Релиз падает на шаге «Retrieving sources».** Пустой `url`, отсутствует тег `v*` или формат URL архива не соответствует хосту (структура tarball GitHub и GitLab). Рабочий процесс проверяет шаблон тега и рано завершается ошибкой при пустом `url`.

**`updpkgsums` не может найти источник.** Тег должен существовать и быть отправлен до запуска задачи релиза; запуск с тегом, существующим только локально, здесь завершится ошибкой.

**`make validate` сообщает «remote and local PKGBUILD metadata is out of sync».** Скопируйте поля метаданных (но не `source=`) из одного PKGBUILD в другой.

**Проверка орфографии падает на новом термине.** Добавьте его в `.cspell/custom-dictionary-workspace.txt` (словарь `argvus`, `addWords: true`), а не в `ignorePaths`.

**`sudo` запрашивается внутри `make install`, или ошибки `libfakeroot.so … LD_PRELOAD`.** `package()` вызывает `make install` вместо `install -Dm*`. Оба PKGBUILD вызывают `arch_package_splash_payload`, который этого не делает; убедитесь, что никто не вернул вызов `make`.

**`makepkg` отказывается работать.** Его нельзя запускать от root. Запускайте сборку от обычного пользователя или `sudo -u <user> make build`.

**Пакет установлен, но заставка не меняется.** initramfs не был пересобран. Для локальной проверки вызовите `sudo plymouth --show-splash` вместо перезагрузки либо пересоберите через `sudo mkinitcpio -P` / `sudo dracut --regenerate-all`.
