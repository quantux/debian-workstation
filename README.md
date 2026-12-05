# kubuntu-postinstall

Restauração pós-instalação do **Kubuntu (KDE Plasma)** em **Ansible**.

> Originalmente scripts Bash (`recover.sh` + `steps/`) para Linux Mint, depois
> adaptados ao Kubuntu. A restauração foi convertida para playbooks/roles
> Ansible, preservando o comportamento de cada etapa. O backup continua
> disponível nos scripts (`backup.sh`) e também em `backup.yml`.

## Requisitos

- Kubuntu com `sudo` e Python 3.
- Ansible (`ansible-core`), versão 2.16 ou superior:
  ```bash
  sudo apt-get install -y ansible git
  ```
- Repositório restic montado/disponível **somente** se for restaurar o backup.

## Estrutura

```text
run.sh                   wrapper de operação (sudo, logs, subcomandos)
ansible.cfg              configuração (inventário local, become)
inventory/local.yml      alvo localhost
group_vars/all.yml       variáveis (restic, compose, RustDesk, LAN)
site.yml                 restauração pós-instalação (equivale ao recover.sh)
backup.yml               backup restic em Ansible (equivale ao backup.sh)
roles/                   uma role por área/etapa
pacotes_apt.txt          lista de pacotes apt
pacotes_flatpak.txt      lista de apps Flatpak
ignore-files             exclusões do restic
backup.sh                backup restic em Bash (mantido)
```

## Uso

O `run.sh` é o jeito recomendado: ele se reexecuta com sudo, preserva o
ambiente, instala o Ansible se faltar e grava logs em
`/var/log/kubuntu-postinstall/`.

```bash
cd ~/workspace/kubuntu-postinstall

# Restauração completa (pergunta sobre o restore restic)
./run.sh

# Rodar apenas um grupo de tarefas
./run.sh tags docker
./run.sh tags docker,rustdesk

# Backup restic
./run.sh backup

# Simular sem alterar o sistema
./run.sh check
./run.sh check-backup

# Ver as tags e tarefas disponíveis
./run.sh list-tags
./run.sh list-tasks

# Repassar flags extras ao playbook
./run.sh --tags docker
./run.sh site --tags docker -vvv
```

Os comandos `ansible-playbook` continuam disponíveis, mas exigem `-K` (ou
execução como root):

```bash
ansible-playbook site.yml -K
ansible-playbook backup.yml -K
ansible-playbook site.yml -K --tags docker
```

> **Por que sudo?** O playbook usa `become: true` para administrar o sistema.
> O `run.sh` cuida disso automaticamente; ao chamar `ansible-playbook` direto,
> use `-K` ou rode como root.

Para pular as perguntas em automação, já que `vars_prompt` não aceita resposta
por pipe:

```bash
KUBUNTU_RESTORE=n ./run.sh
# equivale a:
ansible-playbook site.yml \
  -e kubuntu_restore_prompt=n -e kubuntu_restic_password=
```

Variáveis aceitas pelo `run.sh`: `KUBUNTU_RESTORE=s|n`, `KUBUNTU_TAGS`,
`KUBUNTU_FORCE=1`, `KUBUNTU_LOG_DIR` e as variáveis de senha do restic
(`RESTIC_PASSWORD`, `RESTIC_PASSWORD_FILE`, `RESTIC_PASSWORD_COMMAND`).

## Restore restic

O `site.yml` pergunta, no início:

1. **Restaurar os dados do restic?** (`s/N`, padrão não);
2. **Senha do repositório restic** (vazio = usar `RESTIC_PASSWORD_FILE` ou
   `RESTIC_PASSWORD_COMMAND`).

Respondendo `s`, o playbook instala apenas o `restic` (apt update + pacote),
mostra os snapshots da tag `mths` e restaura o mais recente **antes** de
instalar qualquer outro pacote. Sem repositório ou sem senha, ele aborta com
instruções. Antes disso, ele exige que o repositório esteja em um **filesystem
montado** (`findmnt -T`; mountpoint diferente de `/`); se o disco não estiver
montado, aborta pedindo para montar. Para testes com uma cópia local, use
`-e kubuntu_restic_require_mount=false`.

O restore **preserva o checkout atual do repositório** por padrão: a role
`restore` exclui `playbook_dir` e `playbook_dir/*` do restic, então o
`kubuntu-postinstall` (inclusive `.git` e arquivos não commitados) não é
sobrescrito pelo snapshot. Isso é controlado por
`kubuntu_restore_keep_repo: true` em `group_vars/all.yml`; defina `false` se
quiser restaurar também a cópia do repositório que estiver no snapshot.

A senha também pode vir do ambiente, sem prompt:

```bash
RESTIC_PASSWORD_FILE=~/.restic-pass ./run.sh
# equivale a:
RESTIC_PASSWORD_FILE=~/.restic-pass ansible-playbook site.yml \
  -e kubuntu_restore_prompt=s
```

O caminho do repositório e a tag ficam em `group_vars/all.yml`
(`kubuntu_restic_repo`, `kubuntu_restic_tag`) e podem ser sobrescritos com
`-e`, por exemplo:

```bash
./run.sh -e kubuntu_restic_repo=/outro/repo
```

O guard não exige um mountpoint fixo: verifica o filesystem que contém
`kubuntu_restic_repo` com `findmnt -T`; se o mountpoint for `/`, aborta.

## Diferenças em relação ao `recover.sh`

| Antes (`recover.sh`) | Agora (`site.yml`) |
|---|---|
| Marcadores em `~/.postinstall/steps` | Idempotência dos módulos Ansible |
| Continuava após uma etapa falhar | **Interrompe no primeiro erro**; retome com `--tags`/`--start-at-task` |
| Logs em `~/.postinstall/logs/<run>/` | Saída do Ansible; use `ANSIBLE_LOG_PATH=/caminho/ansible.log` para gravar |
| Pergunta “recomeçar do zero?” | Reexecutar é seguro; use `--tags` para escolher o que rodar |
| Pergunta “reiniciar?” no final | Reinicie manualmente (`sudo reboot`) |

O `--check` do Ansible permite simular a maior parte das mudanças. Tarefas de
instalação/download e comandos interativos podem aparecer como `skipped`.

> Apps Flatpak que falharem são tentados de novo uma vez. Se continuarem
> falhando, o playbook apenas avisa e segue; use
> `-e kubuntu_flatpak_fail_on_error=true` para abortar nesse caso.

> O diretório `~/.postinstall` era o estado do antigo `recover.sh` (marcadores
> de etapas e logs). **O Ansible não o utiliza** — a idempotência vem dos
> módulos. As roles ainda o excluem do backup/restore apenas para snapshots
> antigos não reintroduzirem esse lixo legado. Se ele existir na máquina, pode
> ser removido:
>
> ```bash
> sudo rm -rf ~/.postinstall
> ```

## Mapa das etapas antigas → roles

| Etapa antiga | Role/tarefa Ansible |
|---|---|
| `01_restore` | `restore` |
| `00_snap` | `snap` |
| `02_apt_base` | `apt_base` |
| `03_apt_packages` | `apt_packages` |
| `04_nvidia` | `nvidia` |
| `05_codecs` | `codecs` |
| `06_fonts` | `fonts` |
| `09_flatpak` | `flatpak` |
| `10_vscode` | `vscode` |
| `11_nvim` | `nvim` |
| `12_android_studio` + `13_android_sdk` | `android` (`studio.yml` + `sdk.yml`) |
| `14_scrcpy` | `scrcpy` |
| `15_virtualbox` | `virtualbox` |
| `16_antigravity` | `antigravity` |
| `17_teamviewer_ohmyposh` | `cli_apps` |
| `18_desktop_env` | `desktop_env` |
| `19_tailscale` | `tailscale` |
| `20_ssh` | `ssh_config` |
| `21_docker` | `docker` |
| `22_shell` | `shell` |
| `23_cleanup` | `cleanup` |
| `24_udev` | `udev` |
| `25_network` | `network` |
| `26_wallpaper` | `wallpaper` |
| `27_certificado` | `certificates` |
| `28_audio_fuxi` | `audio_fuxi` |
| `29_gtk_theme` | `gtk_theme` |
| `30_plasma_panels` | `plasma_panels` |
| `31_ipv6_auto` | `ipv6` |
| `32_rustdesk` + `33_rustdesk_guard` | `rustdesk` (`main.yml` + `guard.yml`) |
| `34_audio_bt_soft_volume` | `audio_bt` |

## Backup

O backup pode ser feito pelo `run.sh`, pelo `backup.yml` ou pelo script Bash:

```bash
./run.sh backup
./run.sh check-backup

# alternativas
sudo ./backup.sh
RESTIC_PASSWORD_FILE=~/.restic-pass ansible-playbook backup.yml \
  -e kubuntu_restic_password=
```

O `backup.yml`:

- verifica o repositório e o binário `restic`;
- avisa se o `plasmashell` está aberto e sincroniza os buffers;
- registra o wallpaper do Plasma;
- para os containers com `docker compose down`;
- aplica as exclusões dos `.gitignore` de `~/workspace`;
- executa `restic backup` com as tags `mths` e `kubuntu`;
- **sempre** sobe de novo os containers (`stirling-pdf`, `ollama`), mesmo se o
  backup falhar.

Caminhos incluídos: a home do usuário e, se existirem, `/etc/xdg`,
`/etc/sddm.conf`, `/etc/sddm.conf.d`, `/etc/default/keyboard`,
`/etc/environment`, `/etc/machine-id` e `/var/lib/tailscale`.

> O `backup.sh` mantém a pergunta interativa quando o Plasma está aberto. O
> `backup.yml` apenas avisa (use `-e kubuntu_backup_yes=true` para silenciar).
> Ambos verificam se `/media/restic` é um mountpoint antes de rodar e abortam
> pedindo para montar o disco caso não esteja. Para uma cópia local de teste:
> `RESTIC_REQUIRE_MOUNT=0` no Bash ou
> `-e kubuntu_restic_require_mount=false` no Ansible.

## RustDesk, IPv6 e rede

- `rustdesk`: instala o `.deb` oficial pinado (versão/SHA em
  `group_vars/all.yml`), habilita o `rustdesk.service` e restaura o dono de
  `~/.config/rustdesk`.
- `rustdesk`/`guard.yml`: instala a regra nftables que permite o Direct IP
  (TCP 21118) só na LAN `192.168.1.0/24`, em `tailscale0` e no loopback.
- `ipv6`: garante `ipv6.method=auto` nas conexões Ethernet/Wi-Fi do
  NetworkManager (gateway Huawei em modo 3).
- `network`: desliga o power save do Wi-Fi, o ASPM do MT7921, o bgscan e o
  source Wi-Fi do geoclue; fixa `pcie_aspm.policy=performance` e o TLP.
- `shell`: define o `zsh` como shell padrão.
- `certificates`: instala o certificado do Caddy (Notesnook) na store do
  sistema; o caminho está em `group_vars/all.yml` (`kubuntu_caddy_cert`).

## Logs e diagnóstico

O `run.sh` grava em `/var/log/kubuntu-postinstall/`:

- `run-AAAAMMDD-HHMMSS.log` — saída do wrapper;
- `ansible-AAAAMMDD-HHMMSS.log` — log completo do Ansible.

```bash
# executar com detalhes e acompanhar o log
./run.sh tags docker -vvv
tail -f /var/log/kubuntu-postinstall/ansible-*.log

# definindo outro diretório de logs
KUBUNTU_LOG_DIR=/tmp/kubuntu-logs ./run.sh
```

Se uma tarefa falhar, corrija o problema e rode de novo. As roles são
idempotentes; para repetir downloads/instaladores já presentes, use
`-e kubuntu_force=true`.
