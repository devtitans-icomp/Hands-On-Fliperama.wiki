![AOSP](https://img.shields.io/badge/AOSP-14%20(r67)-3DDC84?logo=android&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-4-C51A4A?logo=raspberrypi&logoColor=white)
![Raspberry Vanilla](https://img.shields.io/badge/Raspberry-Vanilla-7C3AED?logo=raspberrypi&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-E95420?logo=ubuntu&logoColor=white)
![Git](https://img.shields.io/badge/Git-repo-F05032?logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-projeto-181717?logo=github&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-scripts-4EAA25?logo=gnubash&logoColor=white)
![Build](https://img.shields.io/badge/Build-Soong%20%2F%20Make-2F6FED?logo=gnu&logoColor=white)
![ccache](https://img.shields.io/badge/ccache-build%20r%C3%A1pido-D97706)
![ADB](https://img.shields.io/badge/ADB-depura%C3%A7%C3%A3o-0F9D8F?logo=android&logoColor=white)
![Controle](https://img.shields.io/badge/Controle-USB%20%2F%20GPIO-1E9E5A)
![Status](https://img.shields.io/badge/Status-em%20desenvolvimento-2563EB)
![Fliperama](https://img.shields.io/badge/Fliperama-arcade-FF1E6E)

---

## 🎯 Objetivo

Deixar a máquina pronta com o código-fonte do **AOSP 14 na tag `android-14.0.0_r67`** e os **manifests do Raspberry Vanilla** (`android-14.0`), que trazem os repositórios de hardware, kernel, GPU e Wi-Fi da Raspberry Pi 4.

Ao final, a pasta `~/aosp-rpi14` deve conter a árvore completa, sincronizada com `repo sync`.

---

## 📦 Materiais e ferramentas

### Hardware e sistema

| Item | Recomendado (README do projeto) | Referência de quem executou |
|---|---|---|
| Sistema operacional | Ubuntu 22.04 LTS (64-bit) | Ubuntu 26.04 (funcionou até o `lunch`, com avisos) |
| RAM | 16 GB ou mais | 14 GB de RAM + 35 GB de swap |
| Disco livre | 250 GB ou mais (SSD de preferência) | 275 GB livres |
| Internet | Estável (o download passa de 100 GB) | — |

### Ferramentas

| Ferramenta | Para que serve |
|---|---|
| `git` | Controle de versão e clonagem |
| `repo` | Gerencia os 1.200+ repositórios do AOSP |
| `curl` | Baixa o `repo` e os manifests |
| Pacotes de build do AOSP | Compiladores e bibliotecas do host (lista abaixo) |
| `python3-venv` | Ambiente virtual para o `meson` (ver Wiki 3) |
| `ccache` | Acelera compilações repetidas |
| `tmux` (opcional) | Mantém o `repo sync` e o build rodando se o terminal fechar |

---

## 🧭 Passo a passo

### 1. Verificar os recursos da máquina

```bash
df -h .        # espaço livre em disco
free -h        # RAM e swap
nproc          # número de núcleos
```

### 2. (Se faltar memória) criar um arquivo de swap

```bash
sudo fallocate -l 16G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h        # confirme que o swap apareceu
```

### 3. Instalar as dependências do AOSP

```bash
sudo apt update
sudo apt install -y git-core gnupg flex bison build-essential zip curl zlib1g-dev \
  libc6-dev-i386 x11proto-core-dev libx11-dev lib32z1-dev libgl1-mesa-dev \
  libxml2-utils xsltproc unzip fontconfig python3 rsync bc libssl-dev ccache \
  python3-venv tmux
```

Dependências extras do Raspberry Vanilla (usadas na compilação e na geração da imagem):

```bash
sudo apt-get install -y bc coreutils dosfstools e2fsprogs fdisk kpartx mtools \
  ninja-build pkg-config python3-pip rsync
```

> O `meson` e as bibliotecas Python são instalados em um ambiente virtual. Isso está no [Wiki 3](3-Compilar-a-Imagem-e-Confirmar-o-Fluxo).

### 4. Instalar a ferramenta `repo`

```bash
mkdir -p ~/bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
repo --version
```

### 5. Configurar a identidade do Git

```bash
git config --global user.name  "Seu Nome"
git config --global user.email "seu@email.com"
```

### 6. Inicializar o AOSP na tag correta

```bash
mkdir -p ~/aosp-rpi14 && cd ~/aosp-rpi14
repo init -u https://android.googlesource.com/platform/manifest -b android-14.0.0_r67 --depth=1
```

> Quem já tem um AOSP 14 baixado pode rodar o `repo init` por cima, na mesma pasta, para reaproveitar o download.

### 7. Adicionar os manifests do Raspberry Vanilla

**Opção A — script do projeto (recomendada pelo README).** O script copia os XMLs de `manifests/` para `.repo/local_manifests/`. Para isso é preciso clonar o repositório do projeto antes (detalhes no Wiki 2):

```bash
cd ~/aosp-rpi14
git clone https://github.com/devtitans-icomp/Hands-On-Fliperama.git device/Hands-On-Fliperama
./device/Hands-On-Fliperama/scripts/setup_manifests.sh
```

**Opção B — direto da fonte (manual):**

```bash
cd ~/aosp-rpi14
mkdir -p .repo/local_manifests
curl -L -o .repo/local_manifests/manifest_brcm_rpi.xml \
  https://raw.githubusercontent.com/raspberry-vanilla/android_local_manifest/android-14.0/manifest_brcm_rpi.xml
curl -L -o .repo/local_manifests/remove_projects.xml \
  https://raw.githubusercontent.com/raspberry-vanilla/android_local_manifest/android-14.0/remove_projects.xml
```

### 8. Sincronizar o código-fonte

Rode dentro do `tmux`, porque o download é longo:

```bash
tmux new -s sync
cd ~/aosp-rpi14
repo sync -c --no-tags --no-clone-bundle --force-sync -j8
```

- Para sair sem interromper: `Ctrl+B` e depois `D`. Para voltar: `tmux attach -t sync`.
- Em rede instável, use `-j4` ou menos.
- Se o comando cair, **rode-o de novo**: ele continua de onde parou.

---

## ✅ Como confirmar que deu certo

```bash
cd ~/aosp-rpi14
ls -a | grep .repo                 # a pasta .repo existe
ls .repo/local_manifests           # manifest_brcm_rpi.xml  remove_projects.xml
repo info 2>/dev/null | head -n 4  # Manifest branch: refs/tags/android-14.0.0_r67
ls device/brcm/rpi4                # aosp_rpi4.mk, BoardConfig.mk, mkimg.sh, wrimg.sh ...
ls rpi4-mkimg.sh rpi4-wrimg.sh     # scripts na raiz da árvore
```

**Resultado esperado (ambiente de referência):**

```
Manifest branch: refs/tags/android-14.0.0_r67
Manifest merge branch: refs/heads/android-14.0.0_r67
```

**Critério de conclusão:** tag `android-14.0.0_r67`, os dois manifests em `local_manifests` e a pasta `device/brcm/rpi4` presente.

---

## ⚠️ Dificuldades comuns e soluções

| Problema | Causa provável | Solução |
|---|---|---|
| `repo: command not found` | `~/bin` fora do `PATH` | `export PATH="$HOME/bin:$PATH"` e confirme com `repo --version` |
| `repo init` pede nome e e-mail | Identidade do Git não configurada | Rodar o passo 5 |
| Pouco espaço em disco | O AOSP passa de 100 GB; o build precisa de mais | Liberar espaço ou usar disco maior; manter `--depth=1` |
| Processo morto por falta de memória | RAM menor que 16 GB | Criar swap (passo 2) e reduzir o `-j` |
| `repo sync` cai no meio | Rede instável | Repetir o comando (ele retoma); reduzir `-j`; usar `tmux` |
| Erros de rede ou 429 do servidor | Muitas conexões paralelas | Repetir com `-j2` ou `-j4` |
| Branch ou tag diferente de `android-14.0.0_r67` | `repo init` com outro `-b` | Rodar `repo init ... -b android-14.0.0_r67` de novo e depois `repo sync` |
| Falta `rpi4-mkimg.sh` na raiz | Manifests do Raspberry Vanilla não aplicados | Conferir `.repo/local_manifests/` e repetir `repo sync` |
| Conflito de manifest após trocar de tag | Estado antigo da árvore | `repo sync -c --force-sync`; em último caso, refazer a pasta |
| Sistema mais novo que Ubuntu 22.04 | O AOSP 14 foi feito para a 22.04 | Seguir normalmente; se surgir erro de ferramenta do host, registrar na issue |

---

## 📝 Registro para a issue

> Configurada a área de trabalho em `~/aosp-rpi14`: AOSP 14 (`android-14.0.0_r67`, `BUILD_ID=AP2A.240905.003`) + manifests do Raspberry Vanilla (`manifest_brcm_rpi.xml` e `remove_projects.xml`).