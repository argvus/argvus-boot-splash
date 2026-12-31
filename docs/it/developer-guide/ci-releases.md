---
title: CI e Rilasci
description: Validazione, integrazione continua, checksum e flusso di lavoro di rilascio e pubblicazione.
---

# CI e release

Il gate di validazione, i job di integrazione continua, la pipeline di rilascio e
le regole di versioning.

Per il pacchetto in sé, vedi [packaging](/docs/argvus-boot-splash/developer-guide/packaging/); per il tema, vedi
[theme architecture](/docs/argvus-boot-splash/developer-guide/theme/).

## Validazione

`tools/sh/validate.sh` è il gate richiesto:

- richiede `bash`, `makepkg`, `shellcheck`;
- `shellcheck` + `bash -n` su `tools/sh/*.sh` e `packaging/arch/common/*.sh`;
- legge entrambi i PKGBUILD e confronta i metadati estratti: remoto e locale devono
  corrispondere;
- `makepkg -p PKGBUILD --printsrcinfo` all'interno di `ci/` e `local/` (analizza il
  file come fa makepkg);
- `git diff --check` (spazi bianchi/marcatori di conflitto).

## Integrazione continua

`.github/workflows/ci.yml` (push/PR su `main`, contenitore `archlinux:latest`):

1. installa `base-devel git namcap pacman-contrib shellcheck sudo`;
2. `make validate`;
3. compila come utente `builder` **non privilegiato**
   (`sudo -u builder env HOME=/home/builder make build`): makepkg rifiuta di eseguire
   come root, e l'area di lavoro viene prima sottoposta a `chown`;
4. un job `spellcheck` separato esegue `cspell-action@v6` con `cspell.json`.

`namcap` viene eseguito dentro `pkgbuild_local.sh` quando installato, quindi le build locali mostrano
gli stessi avvisi di CI. La configurazione di spellcheck è `cspell.json` con il dizionario dell'area di lavoro in `.cspell/custom-dictionary-workspace.txt`: i nuovi termini tecnici
(flag della shell, nomi di strumenti) vanno in quel dizionario, altrimenti CI fallisce.

## Pipeline di rilascio

`.github/workflows/release.yml`: trigger: push di un tag `v*`, o
`workflow_dispatch` con un tag esistente (ricostruzione controllata; avviarlo sul branch `main`). Gruppo di concorrenza
`release-<ref>`, senza cancellazione. Le pull request non lo eseguono.

Job `package`:

1. **Checkout** del tag (dispatch usa `inputs.tag`).
2. **Fase di versione**: valida il tag con `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$`, fallisce se `url` è vuoto in `packaging/arch/remote/PKGBUILD`, rifiuta la versione `0.0.0` (versione di sviluppo), poi riscrive `pkgver` dal tag.
3. **Installa le dipendenze di build**: le `makedepends`/`checkdepends` non ARGVUS vengono installate con pacman (i pacchetti `argvus*` vengono saltati, perché la build usa `--nodeps`).
4. **Valida**: `make validate`.
5. **Compila** come `builder` senza privilegi: `updpkgsums` (risolve e valida il `sha256sums` reale), poi `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`. Individua il `.pkg.tar.zst` e fallisce se non esiste.
6. **namcap** sul pacchetto.
7. **Checksum**: scrive `SHA256SUMS` accanto al pacchetto.
8. **Caricamento dell'artefatto** (`upload-artifact@v7`, `retention-days: 1`, pacchetto + `SHA256SUMS`, `if-no-files-found: error`).
9. **Creazione della release GitHub** (`softprops/action-gh-release@v3`, `generate_release_notes: true`): crea la release GitHub per il tag con note di rilascio generate; GitHub allega solo gli archivi dei sorgenti. Non vengono allegati né il pacchetto né `SHA256SUMS`.

Job `publish` (dopo `package`):

10. **Richiesta di pubblicazione**: invia un `repository_dispatch` `publish-package` a `orbitbits/packaging` (`package_type=arch`, il repository di origine, l'ID di esecuzione e il nome dell'artefatto), autenticato con il segreto `ORBITBITS_PACKAGING_TOKEN`. Il pacchetto qui non viene né firmato né caricato: `orbitbits/packaging` lo valida, lo firma con la chiave OrbitBits e lo pubblica nel repository pacman `orbitbits`.

## Checksum e segreti

- Non esiste un `SKIP`: `sha256sums` è sempre un digest reale, calcolato al momento della build (locale) o tramite `updpkgsums` (CI di rilascio).
- Mantieni `sha256sums=()` **vuoto** nel repository.
- I rilasci di questo repository non sono firmati. Nulla viene allegato a una release GitHub; `SHA256SUMS` viaggia con il pacchetto solo nell'artefatto del workflow conservato per un giorno, scaricato da `orbitbits/packaging`. I pacchetti del repository pacman OrbitBits sono firmati da `orbitbits/packaging`. Il repository non è ancora attivo, quindi finché non lo sarà il pacchetto non è disponibile in nessun altro posto.

In **Impostazioni → Secrets e variabili → Actions** del repository (o come segreto dell'organizzazione condiviso con i repository che pubblicano):

| Segreto | Valore |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | token a grana fine limitato a `orbitbits/packaging`, con Contents: read and write |

Non serve alcuna chiave GPG. Il job `publish` fallisce se il segreto non è impostato.

## Pubblicazione di una release

Prima di creare il tag:

1. Compila `url` in `packaging/arch/remote/PKGBUILD` con il repository reale:
   - GitHub: `url="https://github.com/argvus/argvus-boot-splash"` (la sorgente usa `${url}/archive/refs/tags/v${pkgver}.tar.gz`);
   - GitLab: modifica `source=` in `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz`;
   - senza `url`, il rilascio **fallisce di proposito** con un messaggio chiaro.
2. Sincronizza versioni e metadati in `packaging/arch/local/PKGBUILD` e `packaging/arch/remote/PKGBUILD`. La prima release reale è `0.1.0`.
3. Crea il tag e invialo:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   Il flusso di lavoro può anche essere avviato manualmente sul branch `main` con un tag `v*` esistente come input `tag`, utile per una ricostruzione controllata. I file pubblicati sono immutabili, quindi una ricostruzione con contenuto diverso richiede un `pkgrel` più alto. Per ritentare una pubblicazione fallita, riesegui solo il job `publish` fallito.

## Versionamento

- SemVer in `pkgver`, conteggio delle release in `pkgrel`.

## CI GitLab

`.gitlab-ci.yml` include `ci/gitlab/arch-package.yml` dal progetto GitLab `orbitbits/packaging` e imposta `pkgbuild_dir`. Una merge request esegue `validate` (`make validate`) e `spellcheck`. Un push sul branch predefinito offre gli stessi due job come job manuali. Un tag `v*` esegue `package` (validazione, build, `SHA256SUMS`; l'artefatto resta disponibile per un giorno), `release` (release GitLab) e `publish` (chiede a `orbitbits/packaging` di pubblicare il pacchetto). Questo repository non richiede segreti: `publish` usa `CI_JOB_TOKEN`.

GitLab e GitHub sono indipendenti: per rilasciare su una piattaforma, invia il tag a quella piattaforma.

## Risoluzione dei problemi per sviluppatori

**La release fallisce in "Retrieving sources".** `url` vuoto, tag `v*` mancante o un formato di URL d'archivio che non corrisponde all'host (layout del tarball GitHub vs GitLab). Il flusso di lavoro valida il pattern del tag e fallisce subito con `url` vuoto.

**`updpkgsums` non trova la sorgente.** Il tag deve esistere ed essere stato inviato prima che venga eseguito il job di rilascio; un dispatch con un tag che esiste solo in locale fallisce qui.

**`make validate` segnala "i metadati PKGBUILD remoto e locale non sono sincronizzati".** Copia i campi dei metadati (non `source=`) da un PKGBUILD all'altro.

**Lo spellcheck fallisce per un nuovo termine.** Aggiungilo a `.cspell/custom-dictionary-workspace.txt` (il dizionario `argvus`, `addWords: true`), non a `ignorePaths`.

**`sudo` richiesto dentro `make install`, o errori `libfakeroot.so … LD_PRELOAD`.** Un `package()` che invoca `make install` invece di usare `install -Dm*`. Entrambi i PKGBUILD chiamano `arch_package_splash_payload`, che non lo fa; assicurati che nessuno abbia reintrodotto una chiamata a `make`.

**`makepkg` rifiuta di eseguire.** Non deve essere eseguito come root. Esegui la build come utente normale, o `sudo -u <user> make build`.

**Il pacchetto si installa ma la splash non cambia.** L'initramfs non è stato ricostruito. Per test locali, usa `sudo plymouth --show-splash` invece di riavviare, oppure ricostruisci con `sudo mkinitcpio -P` / `sudo dracut --regenerate-all`.
