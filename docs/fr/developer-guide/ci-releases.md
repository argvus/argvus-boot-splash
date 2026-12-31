---
title: CI et Versions
description: Validation, intégration continue, sommes de contrôle et flux de travail de publication.
---
# CI et releases

La passerelle de validation, les jobs d'intégration continue, le pipeline de release et
les règles de versioning.

Pour le package lui-même, voir [packaging](/docs/argvus-boot-splash/developer-guide/packaging/) ; pour le thème, voir
[architecture du thème](/docs/argvus-boot-splash/developer-guide/theme/).

## Validation

`tools/sh/validate.sh` est la passerelle requise :

- nécessite `bash`, `makepkg`, `shellcheck` ;
- `shellcheck` + `bash -n` sur `tools/sh/*.sh` et `packaging/arch/common/*.sh` ;
- lit les deux PKGBUILD et compare les métadonnées extraites : remote et local doivent correspondre ;
- `makepkg -p PKGBUILD --printsrcinfo` dans `ci/` et `local/` (analyse le fichier comme le fait makepkg) ;
- `git diff --check` (espaces et marqueurs de conflit).

## Intégration continue

`.github/workflows/ci.yml` (push/PR vers `main`, conteneur `archlinux:latest`) :

1. installer `base-devel git namcap pacman-contrib shellcheck sudo` ;
2. `make validate` ;
3. construire en tant qu'utilisateur `builder` **non privilégié**
   (`sudo -u builder env HOME=/home/builder make build`) : makepkg refuse de s'exécuter
   en root, et l'espace de travail est d'abord `chown` ;
4. un job `spellcheck` séparé exécute `cspell-action@v6` avec `cspell.json`.

`namcap` s'exécute dans `pkgbuild_local.sh` lorsqu'il est installé, donc les builds locaux affichent
les mêmes avertissements que le CI. La configuration du correcteur orthographique est `cspell.json`, avec le dictionnaire de l'espace de travail
dans `.cspell/custom-dictionary-workspace.txt` : les nouveaux termes techniques
(options de shell, noms d'outils) doivent figurer dans ce dictionnaire, sinon le CI échoue.

## Pipeline de release

`.github/workflows/release.yml` : déclencheurs : push d'un tag `v*`, ou
`workflow_dispatch` avec un tag existant (reconstruction contrôlée ; à lancer sur la branche `main`). Groupe de concurrence
`release-<ref>`, sans annulation. Les pull requests ne le déclenchent pas.

Job `package` :

1. **Checkout** du tag (le dispatch utilise `inputs.tag`).
2. **Étape de version** : valide le tag avec `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$`, échoue si `url` est vide dans `packaging/arch/remote/PKGBUILD`, refuse la version `0.0.0` (version de développement), puis réécrit `pkgver` à partir du tag.
3. **Installer les dépendances de build** : les `makedepends`/`checkdepends` hors ARGVUS sont installés avec pacman (les paquets `argvus*` sont ignorés, car le build utilise `--nodeps`).
4. **Valider** : `make validate`.
5. **Construire** en tant que `builder` non privilégié : `updpkgsums` (résout et valide le vrai `sha256sums`) puis `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`. Localise le `.pkg.tar.zst` et échoue si aucun n'existe.
6. **namcap** sur le paquet.
7. **Sommes de contrôle** : écrit `SHA256SUMS` à côté du paquet.
8. **Téléverser l'artefact** (`upload-artifact@v7`, `retention-days: 1`, paquet + `SHA256SUMS`, `if-no-files-found: error`).
9. **Créer la release GitHub** (`softprops/action-gh-release@v3`, `generate_release_notes: true`) : crée la release GitHub pour le tag avec des notes de release générées ; GitHub n'y joint que les archives des sources. Ni le paquet ni `SHA256SUMS` ne sont joints.

Job `publish` (après `package`) :

10. **Demander la publication** : envoie un `repository_dispatch` `publish-package` à `orbitbits/packaging` (`package_type=arch`, le dépôt source, l'ID d'exécution et le nom de l'artefact), authentifié avec le secret `ORBITBITS_PACKAGING_TOKEN`. Le paquet n'est ni signé ni envoyé ici : `orbitbits/packaging` le valide, le signe avec la clé OrbitBits et le publie dans le dépôt pacman `orbitbits`.

## Sommes de contrôle et secrets

- Il n'existe pas de `SKIP` : `sha256sums` est toujours un vrai condensé, calculé au moment du build (local) ou via `updpkgsums` (CI de release).
- Gardez `sha256sums=()` **vide** dans le dépôt.
- Les releases de ce dépôt ne sont pas signées. Rien n'est joint à une release GitHub ; `SHA256SUMS` ne voyage avec le paquet que dans l'artefact de workflow conservé un jour, que `orbitbits/packaging` télécharge. Les paquets du dépôt pacman OrbitBits sont signés par `orbitbits/packaging`. Ce dépôt n'est pas encore en service ; d'ici là, le paquet n'est disponible nulle part ailleurs.

Dans **Paramètres → Secrets et variables → Actions** du dépôt (ou comme secret d'organisation partagé avec les dépôts qui publient) :

| Secret | Valeur |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | jeton à granularité fine limité à `orbitbits/packaging`, avec Contents: read and write |

Aucune clé GPG n'est nécessaire. Le job `publish` échoue si le secret n'est pas défini.

## Publier une release

Avant de créer le tag :

1. Renseignez `url` dans `packaging/arch/remote/PKGBUILD` avec le vrai dépôt :
   - GitHub : `url="https://github.com/argvus/argvus-boot-splash"` (la source utilise `${url}/archive/refs/tags/v${pkgver}.tar.gz`) ;
   - GitLab : adaptez `source=` à `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz` ;
   - sans `url`, la release **échoue volontairement** avec un message clair.
2. Synchronisez les versions et métadonnées dans `packaging/arch/local/PKGBUILD` et `packaging/arch/remote/PKGBUILD`. La première vraie release est `0.1.0`.
3. Créez le tag et poussez-le :

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   Le workflow peut aussi être lancé manuellement sur la branche `main` avec un tag `v*` existant comme entrée `tag`, ce qui est utile pour une reconstruction contrôlée. Les fichiers publiés sont immuables : une reconstruction au contenu différent nécessite un `pkgrel` plus élevé. Pour relancer une publication échouée, relancez uniquement le job `publish` en échec.

## Gestion des versions

- SemVer dans `pkgver`, compteur de releases dans `pkgrel`.

## CI GitLab

`.gitlab-ci.yml` inclut `ci/gitlab/arch-package.yml` du projet GitLab `orbitbits/packaging` et définit `pkgbuild_dir`. Une demande de fusion lance `validate` (`make validate`) et `spellcheck`. Un push sur la branche par défaut propose ces deux jobs comme jobs manuels. Une étiquette `v*` lance `package` (validation, construction, `SHA256SUMS`; l'artefact est conservé un jour), `release` (publication GitLab) et `publish` (demande à `orbitbits/packaging` de publier le paquet). Ce dépôt n'a besoin d'aucun secret : `publish` utilise `CI_JOB_TOKEN`.

GitLab et GitHub sont indépendants : pour publier sur une plateforme, poussez l'étiquette sur cette plateforme.

## Dépannage pour les développeurs

**La release échoue à « Retrieving sources ».** `url` vide, tag `v*` manquant ou format d'URL d'archive qui ne correspond pas à l'hôte (GitHub vs GitLab : structure de l'archive tar). Le workflow valide le motif du tag et échoue tôt si `url` est vide.

**`updpkgsums` ne trouve pas la source.** Le tag doit exister et être poussé avant l'exécution du job de release ; un dispatch avec un tag qui n'existe qu'en local échoue ici.

**`make validate` signale « les métadonnées PKGBUILD distantes et locales ne sont pas synchronisées ».** Copiez les champs de métadonnées (pas `source=`) d'un PKGBUILD vers l'autre.

**La vérification orthographique échoue sur un nouveau terme.** Ajoutez-le à `.cspell/custom-dictionary-workspace.txt` (le dictionnaire `argvus`, `addWords: true`), pas à `ignorePaths`.

**`sudo` demandé dans `make install`, ou erreurs `libfakeroot.so … LD_PRELOAD`.** Un `package()` qui appelle `make install` au lieu d'utiliser `install -Dm*`. Les deux PKGBUILD appellent `arch_package_splash_payload`, qui ne le fait pas ; assurez-vous que personne n'a réintroduit un appel à `make`.

**`makepkg` refuse de s'exécuter.** Il ne doit pas tourner en root. Lancez le build en utilisateur normal, ou `sudo -u <user> make build`.

**Le paquet s'installe mais le splash ne change pas.** L'initramfs n'a pas été régénéré. Pour un test local, appelez `sudo plymouth --show-splash` au lieu de redémarrer, ou régénérez avec `sudo mkinitcpio -P` / `sudo dracut --regenerate-all`.
