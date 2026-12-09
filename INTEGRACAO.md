# integration/all-features

Branch do fork `VitzS7/claude-desktop-extra` que junta o `master` do upstream com todas as features portadas do tweakcc que ainda estão em revisão. Serve para usar a versão completa enquanto os PRs não entram.

## Features incluídas

| Feature | Branch | PR |
|---|---|---|
| Code session instructions | `feat/code-system-prompt` | [#371](https://github.com/patrickjaja/claude-desktop-extra/pull/371) |

## Compilar

Dependências (Arch): `nim`, `nph` (via `nimble install nph`), `asar` (`npm i -g @electron/asar`), `base-devel`, `python`.

```bash
git clone -b integration/all-features https://github.com/VitzS7/claude-desktop-extra.git
cd claude-desktop-extra
./scripts/build-local.sh
```

O pacote sai em `build/claude-desktop-extra-<versão>-1-x86_64.pkg.tar.zst`.

## Instalar

Substitui o `claude-desktop-extra` instalado (mesmo nome de pacote, mesmos caminhos):

```bash
sudo pacman -U build/claude-desktop-extra-*-x86_64.pkg.tar.zst
```

Ubuntu/Debian: `./scripts/build-ubuntu-local.sh`. Fedora/RHEL: `./scripts/build-fedora-local.sh`.

## Atualizar

```bash
git fetch origin
git reset --hard origin/integration/all-features
./scripts/build-local.sh
sudo pacman -U build/claude-desktop-extra-*-x86_64.pkg.tar.zst
```

A branch é refeita a partir do `master` do upstream a cada nova versão do Claude Desktop, por isso o `reset --hard` em vez de `pull`.

## Desinstalar (voltar ao oficial do Extra)

O `claude-desktop-extra` oficial vem do AUR, não dos repositórios do pacman, então `pacman -S` não acha. Reinstale pelo helper do AUR:

```bash
yay -S claude-desktop-extra
```

ou, sem rebuild, o pacote que o helper deixou em cache:

```bash
sudo pacman -U ~/.cache/yay/claude-desktop-extra/claude-desktop-extra-<versão>-x86_64.pkg.tar.zst
```

As configurações ficam em `~/.config/Claude*/claude-desktop-extra.json`. A chave `codeSessionInstructions` é ignorada pelo pacote oficial enquanto o PR não entra.
