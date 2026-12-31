---
title: CI und Releases
description: Validierung, kontinuierliche Integration, Prüfsummen sowie der Release- und Veröffentlichungs-Workflow.
---
# CI und Releases

Das Validierungstor, die Continuous-Integration-Jobs, die Release-Pipeline und
die Versionierungsregeln.

Für das Paket selbst siehe [packaging](/docs/argvus-boot-splash/developer-guide/packaging/); für das Theme siehe
[theme architecture](/docs/argvus-boot-splash/developer-guide/theme/).

## Validierung

`tools/sh/validate.sh` ist das erforderliche Tor:

- benötigt `bash`, `makepkg`, `shellcheck`;
- `shellcheck` + `bash -n` auf `tools/sh/*.sh` und `packaging/arch/common/*.sh`;
- liest beide PKGBUILDs und vergleicht die extrahierten Metadaten – remote und lokal müssen
  übereinstimmen;
- `makepkg -p PKGBUILD --printsrcinfo` innerhalb von `ci/` und `local/` (analysiert die
  Datei wie makepkg);
- `git diff --check` (Leerzeichen/Konfliktmarker).

## Continuous Integration

`.github/workflows/ci.yml` (Push/PR zu `main`, `archlinux:latest` Container):

1. installiere `base-devel git namcap pacman-contrib shellcheck sudo`;
2. `make validate`;
3. baue als **nicht privilegierter** `builder` Benutzer
   (`sudo -u builder env HOME=/home/builder make build`) — makepkg weigert sich als root zu laufen,
   und der Arbeitsbereich wird zuerst `chown`;
4. ein separater `spellcheck` Job führt `cspell-action@v6` mit `cspell.json` aus.

`namcap` läuft innerhalb von `pkgbuild_local.sh`, wenn installiert, also zeigen lokale Builds dieselben Lint-Hinweise wie CI. Die Rechtschreibprüfung ist `cspell.json` mit dem Arbeitsbereichs-Wörterbuch in `.cspell/custom-dictionary-workspace.txt` — neue technische Begriffe (Shell-Flags, Werkzeugnamen) gehören in dieses Wörterbuch, sonst schlägt CI fehl.

## Release-Pipeline

`.github/workflows/release.yml` — Auslöser: Push eines `v*` Tags oder `workflow_dispatch` mit einem bestehenden Tag (kontrollierter Neuaufbau; auf Branch `main` starten). Gleichzeitige Gruppe `release-<ref>`, keine Abbrechung. Pull Requests lösen ihn nicht aus.

Job `package`:

1. **Checkout** des Tags (Dispatch verwendet `inputs.tag`).
2. **Versionsschritt**: prüft das Tag gegen `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$`, schlägt fehl, wenn `url` in `packaging/arch/remote/PKGBUILD` leer ist, lehnt Version `0.0.0` (Entwicklungsversion) ab und schreibt dann `pkgver` aus dem Tag neu.
3. **Build-Abhängigkeiten installieren**: die nicht-ARGVUS-`makedepends`/`checkdepends` werden per pacman installiert (`argvus*`-Pakete werden übersprungen, da mit `--nodeps` gebaut wird).
4. **Validieren**: `make validate`.
5. **Erstellen** als unprivilegierter `builder`: `updpkgsums` (löst das echte `sha256sums` auf und validiert es), dann `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`. Findet die `.pkg.tar.zst` und schlägt fehl, wenn keine existiert.
6. **namcap** auf dem Paket.
7. **Prüfsummen**: schreibt `SHA256SUMS` neben das Paket.
8. **Artefakt hochladen** (`upload-artifact@v7`, `retention-days: 1`, Paket + `SHA256SUMS`, `if-no-files-found: error`).
9. **GitHub-Release erstellen** (`softprops/action-gh-release@v3`, `generate_release_notes: true`): erstellt das GitHub-Release für den Tag mit generierten Release-Notizen; GitHub hängt nur die Quellarchive an. Weder die Paketdatei noch `SHA256SUMS` wird angehängt.

Job `publish` (nach `package`):

10. **Veröffentlichung anfordern**: sendet einen `publish-package`-Repository-Dispatch an `orbitbits/packaging` (`package_type=arch`, das Quell-Repository, die Run-ID und den Artefaktnamen), authentifiziert mit dem Secret `ORBITBITS_PACKAGING_TOKEN`. Das Paket wird hier weder signiert noch hochgeladen: `orbitbits/packaging` prüft es, signiert es mit dem OrbitBits-Schlüssel und veröffentlicht es im pacman-Repository `orbitbits`.

## Prüfsummen und Geheimnisse

- Es gibt keinen `SKIP`: `sha256sums` ist immer ein echter Digest, berechnet zur Build-Zeit (lokal) oder über `updpkgsums` (Release-CI).
- Halte `sha256sums=()` **leer** im Repository.
- Veröffentlichungen in diesem Repository werden nicht signiert. Es wird nichts an ein GitHub-Release angehängt; `SHA256SUMS` wird nur zusammen mit dem Paket im eintägig aufbewahrten Workflow-Artefakt übertragen, das `orbitbits/packaging` herunterlädt. Pakete im OrbitBits-pacman-Repository werden von `orbitbits/packaging` signiert. Dieses Repository ist noch nicht live; bis dahin ist das Paket nirgendwo sonst verfügbar.

In **Einstellungen → Secrets und Variablen → Actions** des Repositories (oder als Organisations-Secret, das mit den veröffentlichenden Repositories geteilt wird):

| Secret | Wert |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | Fine-grained Token, begrenzt auf `orbitbits/packaging`, mit Contents: read and write |

Ein GPG-Schlüssel wird nicht benötigt. Der Job `publish` schlägt fehl, wenn das Secret nicht gesetzt ist.

## Veröffentlichung eines Releases

Vor dem Taggen:

1. Trage `url` in `packaging/arch/remote/PKGBUILD` mit dem echten Repository ein:
   - GitHub: `url="https://github.com/argvus/argvus-boot-splash"` (die Quelle verwendet `${url}/archive/refs/tags/v${pkgver}.tar.gz`);
   - GitLab: passe `source=` an `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz` an;
   - ohne `url` **schlägt das Release absichtlich fehl** mit einer klaren Meldung.
2. Synchronisiere Versionen/Metadaten in `packaging/arch/local/PKGBUILD` und `packaging/arch/remote/PKGBUILD`. Das erste echte Release ist `0.1.0`.
3. Taggen und pushen:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   Der Workflow kann auch manuell auf Branch `main` mit einem bestehenden `v*`-Tag als `tag`-Eingabe gestartet werden, nützlich für einen kontrollierten Neuaufbau. Veröffentlichte Dateien sind unveränderlich; ein Neuaufbau mit anderem Inhalt braucht ein höheres `pkgrel`. Um eine fehlgeschlagene Veröffentlichung zu wiederholen, führe nur den fehlgeschlagenen Job `publish` erneut aus.

## Versionierung

- SemVer in `pkgver`, Release-Zähler in `pkgrel`.

## GitLab CI

Die Pipeline steht in `.gitlab-ci.yml`. Sie bindet `ci/gitlab/arch-package.yml` aus dem GitLab-Projekt `orbitbits/packaging` ein und setzt `pkgbuild_dir`. Ein Merge Request startet `validate` (`make validate`) und `spellcheck`. Ein Push auf den Standardbranch bietet dieselben zwei Jobs als manuelle Jobs an. Ein Tag `v*` startet `package` (Prüfung, Build, `SHA256SUMS`; das Artefakt bleibt einen Tag erhalten), `release` (GitLab-Release) und `publish` (bittet `orbitbits/packaging`, das Paket zu veröffentlichen). Dieses Repository braucht kein Geheimnis: `publish` verwendet `CI_JOB_TOKEN`.

GitLab und GitHub sind unabhängig: Um auf einer Plattform zu veröffentlichen, muss der Tag dort gepusht werden.

## Fehlerbehebung für Entwickler

**Die Veröffentlichung schlägt bei „Quellen werden abgerufen“ fehl.** Leeres `url`, fehlendes `v*`-Tag oder ein Archiv-URL-Format, das nicht mit dem Host übereinstimmt (GitHub vs. GitLab-Tarball-Layout). Der Workflow prüft das Tag-Muster und bricht bei leerem `url` früh ab.

**`updpkgsums` kann die Quelle nicht finden.** Das Tag muss vorhanden und gepusht sein, bevor der Release-Job läuft; ein Dispatch mit einem nur lokal existierenden Tag schlägt hier fehl.

**`make validate` meldet „Remote- und lokale PKGBUILD-Metadaten sind nicht synchron“.** Kopiere die Metadatenfelder (nicht `source=`) von einem PKGBUILD in das andere.

**Die Rechtschreibprüfung schlägt bei einem neuen Begriff fehl.** Füge ihn in `.cspell/custom-dictionary-workspace.txt` hinzu (das `argvus`-Wörterbuch, `addWords: true`), nicht in `ignorePaths`.

**`sudo` in `make install` angefordert, oder `libfakeroot.so … LD_PRELOAD`-Fehler.** Ein `package()`, das `make install` aufruft statt `install -Dm*` zu verwenden. Beide PKGBUILDs rufen `arch_package_splash_payload` auf, das dies nicht tut; stelle sicher, dass niemand einen `make`-Aufruf wieder eingeführt hat.

**`makepkg` weigert sich zu laufen.** Es darf nicht als root laufen. Führe den Build als normaler Benutzer aus oder nutze `sudo -u <user> make build`.

**Paket installiert, aber der Splash bleibt unverändert.** Das initramfs wurde nicht neu erstellt. Für lokale Tests `sudo plymouth --show-splash` statt eines Neustarts aufrufen, oder mit `sudo mkinitcpio -P` / `sudo dracut --regenerate-all` neu erstellen.
