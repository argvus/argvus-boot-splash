---
title: CI e Lançamentos
description: Validação, integração contínua, checksums e fluxo de lançamento e publicação.
---

# CI e lançamentos

O gate de validação, os jobs de integração contínua, o pipeline de lançamento e
as regras de versionamento.

Para o pacote em si, veja [empacotamento](/pt/docs/argvus-boot-splash/developer-guide/packaging/); para o tema, veja
[arquitetura do tema](/pt/docs/argvus-boot-splash/developer-guide/theme/).

## Validação

`tools/sh/validate.sh` é o gate obrigatório:

- exige `bash`, `makepkg` e `shellcheck`;
- `shellcheck` + `bash -n` em `tools/sh/*.sh` e `packaging/arch/common/*.sh`;
- faz source dos dois PKGBUILDs e compara os metadados extraídos — remoto e local
  precisam ser iguais;
- `makepkg -p PKGBUILD --printsrcinfo` dentro de `ci/` e `local/` (interpreta o
  arquivo como o makepkg faria);
- `git diff --check` (espaços em branco e marcadores de conflito).

## Integração contínua

`.github/workflows/ci.yml` (push/PR para `main`, container `archlinux:latest`):

1. instala `base-devel git namcap pacman-contrib shellcheck sudo`;
2. `make validate`;
3. compila como um usuário **sem privilégio** `builder`
   (`sudo -u builder env HOME=/home/builder make build`) — o makepkg se recusa a
   rodar como root, e o workspace recebe `chown` antes;
4. um job separado de `spellcheck` roda `cspell-action@v6` com `cspell.json`.

O `namcap` roda dentro de `pkgbuild_local.sh` quando instalado, então builds
locais mostram o mesmo lint da CI. A configuração do spellcheck é `cspell.json`,
com o dicionário do workspace em `.cspell/custom-dictionary-workspace.txt` —
novos termos técnicos (flags de shell, nomes de ferramentas) pertencem a esse
dicionário, senão a CI falha.

## Pipeline de lançamento

`.github/workflows/release.yml` — gatilhos: push de uma tag `v*`, ou
`workflow_dispatch` com uma tag existente (rebuild controlado; iniciar na branch
`main`). Grupo de concorrência `release-<ref>`, sem cancelamento. Pull requests não
disparam o workflow.

Job `package`:

1. **Checkout** da tag (no dispatch usa `inputs.tag`).
2. **Etapa de versão**: valida a tag contra
   `^v[0-9]+(\.[0-9]+)*([._+-][A-Za-z0-9]+)*$`, falha se `url` estiver vazio em
   `packaging/arch/remote/PKGBUILD`, recusa a versão `0.0.0` (versão de
   desenvolvimento) e então reescreve o `pkgver` a partir da tag.
3. **Instalar dependências de build**: as `makedepends`/`checkdepends` que não são do
   ARGVUS são instaladas com pacman (pacotes `argvus*` são ignorados, pois o build
   usa `--nodeps`).
4. **Validação**: `make validate`.
5. **Build** como `builder` sem privilégio: `updpkgsums` (resolve e valida o
   `sha256sums` real) e depois
   `makepkg --nodeps --noconfirm --needed --cleanbuild --clean --check`.
   Localiza o `.pkg.tar.zst` e falha se nenhum existir.
6. **namcap** no pacote.
7. **Checksums**: grava `SHA256SUMS` ao lado do pacote.
8. **Upload do artefato** (`upload-artifact@v7`, `retention-days: 1`, pacote +
   `SHA256SUMS`, `if-no-files-found: error`).
9. **Criar release no GitHub** (`softprops/action-gh-release@v3`, `generate_release_notes: true`): cria a release no GitHub para a tag, com notas de release geradas; o GitHub anexa apenas os arquivos de código-fonte. Nem o pacote nem o `SHA256SUMS` são anexados.

Job `publish` (depois de `package`):

10. **Solicitação de publicação**: envia um `repository_dispatch` `publish-package`
    para `orbitbits/packaging` (`package_type=arch`, o repositório de origem, o ID
    da execução e o nome do artefato), autenticado com o segredo
    `ORBITBITS_PACKAGING_TOKEN`. O pacote não é assinado nem enviado aqui:
    `orbitbits/packaging` o valida, assina com a chave da OrbitBits e publica no
    repositório pacman `orbitbits`.

## Checksums e segredos

- Não existe `SKIP`: `sha256sums` é sempre um digest real, calculado no momento
  do build (local) ou via `updpkgsums` (CI de release).
- Mantenha `sha256sums=()` **vazio** no repositório.
- Os lançamentos deste repositório não são assinados. Nada é anexado a um release no GitHub; o `SHA256SUMS` viaja com o pacote apenas no artefato do workflow, mantido por um dia e baixado por `orbitbits/packaging`. Os pacotes do repositório pacman da OrbitBits são assinados por `orbitbits/packaging`. Esse repositório ainda não está no ar; até lá, o pacote não está disponível em nenhum outro lugar.

Em **Settings → Secrets and variables → Actions** do repositório (ou como segredo
de organização compartilhado com os repositórios que publicam):

| Segredo | Valor |
| --- | --- |
| `ORBITBITS_PACKAGING_TOKEN` | token de granularidade fina limitado a `orbitbits/packaging`, com Contents: read and write |

Nenhuma chave GPG é necessária. O job `publish` falha se o segredo não estiver definido.

## Publicando um lançamento

Antes de criar a tag:

1. Preencha `url` em `packaging/arch/remote/PKGBUILD` com o repositório real:
   - GitHub: `url="https://github.com/argvus/argvus-boot-splash"` (o source usa
     `${url}/archive/refs/tags/v${pkgver}.tar.gz`);
   - GitLab: ajuste o `source=` para
     `https://gitlab.com/argvus/argvus-boot-splash/-/archive/v${pkgver}/argvus-boot-splash-v${pkgver}.tar.gz`;
   - sem `url`, o lançamento **falha de propósito** com uma mensagem clara.
2. Sincronize versões/metadados em `packaging/arch/local/PKGBUILD` e
   `packaging/arch/remote/PKGBUILD`. O primeiro lançamento real é `0.1.0`.
3. Crie e envie a tag:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

   O workflow também pode ser iniciado manualmente na branch `main` com uma tag `v*`
   existente no campo `tag`, o que é útil para um rebuild controlado. Os arquivos
   publicados são imutáveis, então um rebuild com conteúdo diferente precisa de um
   `pkgrel` maior. Para repetir uma publicação que falhou, execute novamente apenas
   o job `publish` com falha.

## Versionamento

- SemVer em `pkgver`, contagem de lançamentos em `pkgrel`.

## CI do GitLab

O `.gitlab-ci.yml` inclui `ci/gitlab/arch-package.yml` do projeto GitLab `orbitbits/packaging` e define `pkgbuild_dir`. Um merge request executa `validate` (`make validate`) e `spellcheck`. Um push para a branch padrão oferece esses mesmos dois jobs como jobs manuais. Uma tag `v*` executa `package` (validação, build, `SHA256SUMS`; o artefato fica disponível por um dia), `release` (release do GitLab) e `publish` (pede ao `orbitbits/packaging` que publique o pacote). Este repositório não precisa de segredos: o `publish` usa `CI_JOB_TOKEN`.

GitLab e GitHub são independentes: para lançar em uma plataforma, envie a tag para ela.

## Solução de problemas do desenvolvedor

**O lançamento falha em "Retrieving sources".** `url` vazia, tag `v*` ausente, ou
um formato de URL de arquivo que não corresponde ao host (layout de tarball do
GitHub vs GitLab). O workflow valida o padrão da tag e falha cedo com `url` vazia.

**O `updpkgsums` não encontra o código-fonte.** A tag precisa existir e ter sido
enviada antes do job de release; disparar com uma tag que só existe localmente
falha aqui.

**`make validate` reclama que "remote and local PKGBUILD metadata is out of sync".**
Copie os campos de metadados (não o `source=`) de um PKGBUILD para o outro.

**O spellcheck falha em um termo novo.** Adicione-o ao
`.cspell/custom-dictionary-workspace.txt` (o dicionário `argvus`, com
`addWords: true`), e não ao `ignorePaths`.

**O `sudo` é pedido dentro do `make install`, ou aparecem erros de
`libfakeroot.so … LD_PRELOAD`.** Um `package()` que chama `make install` em vez
de usar `install -Dm*`. Os dois PKGBUILDs chamam `arch_package_splash_payload`,
que não faz isso; confira se ninguém reintroduziu uma chamada a `make`.

**O makepkg se recusa a rodar.** Ele não pode rodar como root. Rode o build como
usuário normal, ou `sudo -u <usuário> make build`.

**O pacote instala mas a tela de boot não muda.** O initramfs não foi
reconstruído. Para testes locais, chame `sudo plymouth --show-splash` em vez de
reiniciar, ou reconstrua com `sudo mkinitcpio -P` /
`sudo dracut --regenerate-all`.
