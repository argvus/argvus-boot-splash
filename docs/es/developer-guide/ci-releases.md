---
title: CI y Lanzamientos
description: Validación, integración continua, sumas de verificación y flujo de trabajo de lanzamiento y publicación.
---

# CI y lanzamientos

La puerta de validación, los trabajos de integración continua, la canalización de lanzamiento y
las reglas de versionado.

Para el paquete en sí, ver [packaging](/docs/argvus-boot-splash/developer-guide/packaging/); para el tema, ver
[theme architecture](/docs/argvus-boot-splash/developer-guide/theme/).

## Validación

`tools/sh/validate.sh` es la puerta requerida:

- requiere `bash`, `makepkg`, `shellcheck`;
- `shellcheck` + `bash -n` en `tools/sh/*.sh` y `packaging/arch/common/*.sh`;
- lee ambos PKGBUILD y compara los metadatos extraídos: los remotos y locales deben coincidir;
- `makepkg -p PKGBUILD --printsrcinfo` dentro de `ci/` y `local/` (analiza el archivo como lo hace makepkg);
- `git diff --check` (espacios/marcadores de conflicto).

## Integración continua

`.github/workflows/ci.yml` (push/PR a `main`, contenedor `archlinux:latest`):

1. instalar `base-devel git namcap pacman-contrib shellcheck sudo`;
2. `make validate`;
3. compilar como un usuario `builder` **no privilegiado**
   (`sudo -u builder env HOME=/home/builder make build`): makepkg se niega a ejecutarse
   como root, y el espacio de trabajo se `chown` primero;
4. un trabajo `spellcheck` separado ejecuta `cspell-action@v6` con `cspell.json`.

`namcap` se ejecuta dentro de `pkgbuild_local.sh` cuando está instalado, así que las compilaciones locales muestran
las mismas advertencias que CI. La configuración del corrector ortográfico es `cspell.json` con el diccionario del espacio de trabajo en `.cspell/custom-dictionary-workspace.txt`: los nuevos términos técnicos
(opciones de shell, nombres de herramientas) pertenecen a ese diccionario, de lo contrario CI falla.

## Pipeline de lanzamiento

`.github/workflows/release.yml`: disparadores: push de una etiqueta `v*`, o
`workflow_dispatch` con una etiqueta existente (reconstrucción controlada; iniciarlo en la rama `main`). Grupo de concurrencia
`release-<ref>`, sin cancelación. Las pull requests no lo ejecutan.

Trabajo `package`:

1. **Clonar** la etiqueta (dispatch usa `inputs.tag`).
2. **Paso de versión**: valida la etiqueta contra `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$`, falla si `url` está vacío en `packaging/arch/remote/PKGBUILD`, rechaza la versión `0.0.0` (versión de desarrollo) y luego reescribe `pkgver` desde la etiqueta.
3. **Instalar dependencias de compilación**: las `makedepends`/`checkdepends` que no son de ARGVUS se instalan con pacman (se omiten los paquetes `argvus*`, porque se compila con `--nodeps`).
4. **Validar**: `make validate`.
5. **Construir** como `builder` sin privilegios: `updpkgsums` (resuelve y valida el `sha256sums` real) y luego `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`. Localiza el `.pkg.tar.zst` y falla si no existe ninguno.
6. **namcap** sobre el paquete.
7. **Sumas de verificación**: escribe `SHA256SUMS` junto al paquete.
8. **Subir artefacto** (`upload-artifact@v7`, `retention-days: 1`, paquete + `SHA256SUMS`, `if-no-files-found: error`).
9. **Crear lanzamiento de GitHub** (`softprops/action-gh-release@v3`, `generate_release_notes: true`): crea el lanzamiento de GitHub para la etiqueta con notas generadas; GitHub adjunta solo los archivos de código fuente. No se adjunta el paquete ni `SHA256SUMS`.

Trabajo `publish` (después de `package`):

10. **Solicitar publicación**: envía un `repository_dispatch` `publish-package` a `orbitbits/packaging` (`package_type=arch`, el repositorio de origen, el ID de ejecución y el nombre del artefacto), autenticado con el secreto `ORBITBITS_PACKAGING_TOKEN`. El paquete no se firma ni se sube aquí: `orbitbits/packaging` lo valida, lo firma con la clave de OrbitBits y lo publica en el repositorio pacman `orbitbits`.

## Sumas de verificación y secretos

- No hay `SKIP`: `sha256sums` es siempre un resumen real, calculado en el momento de la compilación (local) o mediante `updpkgsums` (CI de lanzamiento).
- Mantén `sha256sums=()` **vacío** en el repositorio.
- Los lanzamientos de este repositorio no se firman. No se adjunta nada a un lanzamiento de GitHub; `SHA256SUMS` viaja con el paquete solo en el artefacto del flujo de trabajo, que se conserva un día y descarga `orbitbits/packaging`. Los paquetes del repositorio pacman de OrbitBits los firma `orbitbits/packaging`. Ese repositorio aún no está activo, así que hasta entonces el paquete no está disponible en ningún otro lugar.

En **Configuración → Secretos y variables → Acciones** del repositorio (o como secreto de organización compartido con los repositorios que publican):

| Secreto | Valor |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | token de grano fino limitado a `orbitbits/packaging`, con Contents: read and write |

No se necesita ninguna clave GPG. El trabajo `publish` falla si el secreto no está definido.

## Publicación de un lanzamiento

Antes de etiquetar:

1. Rellena `url` en `packaging/arch/remote/PKGBUILD` con el repositorio real:
   - GitHub: `url="https://github.com/argvus/argvus-boot-splash"` (la fuente usa `${url}/archive/refs/tags/v${pkgver}.tar.gz`);
   - GitLab: ajusta `source=` a `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz`;
   - sin `url`, el lanzamiento **falla a propósito** con un mensaje claro.
2. Sincroniza versiones/metadatos en `packaging/arch/local/PKGBUILD` y `packaging/arch/remote/PKGBUILD`. El primer lanzamiento real es `0.1.0`.
3. Etiqueta y envía:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   El flujo de trabajo también puede iniciarse manualmente en la rama `main` con una etiqueta `v*` existente como entrada `tag`, lo que es útil para una reconstrucción controlada. Los archivos publicados son inmutables, por lo que una reconstrucción con contenido distinto necesita un `pkgrel` mayor. Para reintentar una publicación fallida, vuelve a ejecutar solo el trabajo `publish` fallido.

## Versionado

- SemVer en `pkgver`, recuento de lanzamientos en `pkgrel`.

## CI de GitLab

`.gitlab-ci.yml` incluye `ci/gitlab/arch-package.yml` del proyecto de GitLab `orbitbits/packaging` y define `pkgbuild_dir`. Una solicitud de fusión ejecuta `validate` (`make validate`) y `spellcheck`. Un push a la rama por defecto ofrece los mismos dos trabajos como trabajos manuales. Una etiqueta `v*` ejecuta `package` (validación, compilación, `SHA256SUMS`; el artefacto se conserva un día), `release` (versión de GitLab) y `publish` (pide a `orbitbits/packaging` que publique el paquete). Este repositorio no necesita secretos: `publish` usa `CI_JOB_TOKEN`.

GitLab y GitHub son independientes: para publicar en una plataforma, envía la etiqueta a esa plataforma.

## Solución de problemas del desarrollador

**El lanzamiento falla en "Recuperar fuentes".** `url` vacío, falta la etiqueta `v*` o un formato de URL de archivo que no coincide con el host (diseño del tarball de GitHub vs. GitLab). El flujo de trabajo valida el patrón de la etiqueta y falla pronto con un `url` vacío.

**`updpkgsums` no encuentra la fuente.** La etiqueta debe existir y estar enviada antes de que se ejecute el trabajo de lanzamiento; un dispatch con una etiqueta que solo existe localmente falla aquí.

**`make validate` informa "los metadatos del PKGBUILD remoto y local no están sincronizados".** Copia los campos de metadatos (no `source=`) de un PKGBUILD al otro.

**El corrector ortográfico falla por un término nuevo.** Añádelo a `.cspell/custom-dictionary-workspace.txt` (el diccionario `argvus`, `addWords: true`), no a `ignorePaths`.

**Se solicita `sudo` dentro de `make install`, o errores `libfakeroot.so … LD_PRELOAD`.** Un `package()` que invoca `make install` en lugar de usar `install -Dm*`. Ambos PKGBUILD llaman a `arch_package_splash_payload`, que no lo hace; asegúrate de que nadie haya reintroducido una llamada a `make`.

**`makepkg` se niega a ejecutarse.** No debe ejecutarse como root. Ejecuta la compilación como usuario normal, o `sudo -u <user> make build`.

**El paquete se instala pero el splash no cambia.** No se regeneró el initramfs. Para pruebas locales, ejecuta `sudo plymouth --show-splash` en lugar de reiniciar, o regenera con `sudo mkinitcpio -P` / `sudo dracut --regenerate-all`.
