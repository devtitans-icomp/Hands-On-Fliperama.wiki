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

Compilar a imagem do produto `aosp_rpi4_fliperama` e confirmar que o fluxo de build funciona de ponta a ponta:

```
lunch aosp_rpi4_fliperama-ap2a-userdebug
make bootimage systemimage vendorimage
```

O objetivo final é gerar a imagem gravável (`.img`), gravá-la no cartão SD e fazer a Raspberry Pi 4 dar boot.

---

## 📦 Materiais e ferramentas

| Item | Detalhe |
|---|---|
| Pré-requisitos | Wiki 1 e Wiki 2 concluídos |
| Hardware de build | 16 GB de RAM ou mais (com swap), 250 GB livres ou mais |
| Software | `meson` 1.1.0 ou superior (via `pip` ou venv), `ninja-build`, `ccache`, `tmux` |
| Para gravar e testar | Cartão microSD, leitor de cartão, Raspberry Pi 4, fonte 5V/3A, cabo HDMI, monitor |
| Opcional | Cabo serial/UART (para ver o log de boot) |

---

## 🧭 Passo a passo

### 1. Instalar as dependências Python do build

**Ubuntu 22.04** (como no README):

```bash
sudo pip3 install meson mako jinja2 ply pyyaml
```

**Ubuntu mais novo (erro `externally-managed-environment`)** — use um ambiente virtual:

```bash
sudo apt-get install -y python3-venv
python3 -m venv ~/aosp-venv
source ~/aosp-venv/bin/activate
pip install meson mako jinja2 ply pyyaml
meson --version      # precisa ser 1.1.0 ou superior
```

> O `meson` precisa vir do `pip`, e não do `apt`, porque o `external/mesa3d` exige a versão 1.1.0 ou superior. O pacote `dataclasses` do README não é necessário em Python moderno.

### 2. Abrir uma sessão que não morre com o terminal

```bash
tmux new -s build
```

### 3. Preparar o ambiente de build

Se usou o ambiente virtual, ative-o **antes** do `envsetup`, em todo terminal novo:

```bash
source ~/aosp-venv/bin/activate     # só se usou venv
cd ~/aosp-rpi14
source build/envsetup.sh
lunch aosp_rpi4_fliperama-ap2a-userdebug
```

**Resumo esperado do `lunch` (ambiente de referência):**

```
PLATFORM_VERSION=14
TARGET_PRODUCT=aosp_rpi4_fliperama
TARGET_BUILD_VARIANT=userdebug
TARGET_ARCH=arm64
BUILD_ID=AP2A.240905.003
```

### 4. Ativar o ccache

```bash
export USE_CCACHE=1
ccache -M 50G
```

### 5. Compilar

```bash
make bootimage systemimage vendorimage -j4 2>&1 | tee ~/build.log
```

- Com 16 GB de RAM o README sugere `-j8`. Com menos memória, use `-j4` ou menos.
- O primeiro build leva várias horas; os seguintes são incrementais.
- Para acompanhar de outro terminal: `tail -f ~/build.log`.
- Para sair do `tmux` sem parar o build: `Ctrl+B` e depois `D`. Para voltar: `tmux attach -t build`.

O build termina com a linha:

```
#### build completed successfully ####
```

Os arquivos ficam em `out/target/product/rpi4/`.

### 6. Gerar a imagem gravável

```bash
cd ~/aosp-rpi14
less rpi4-mkimg.sh        # confira os argumentos e o nome do alvo esperado
sudo ./rpi4-mkimg.sh
```

Saída esperada (conforme o README): `out/target/product/rpi4/RaspberryVanillaAOSP14-<DATA>-rpi4_fliperama.img`.

### 7. Gravar no cartão SD

```bash
lsblk                      # identifique o cartão (ex.: /dev/sdX) e confira o tamanho
```

> ⚠️ **Confirme duas vezes o dispositivo.** Gravar no disco errado apaga os dados dele.

Grave o `.img` com o Balena Etcher ou, para atualizar só uma partição de um cartão já formatado, com `./rpi4-wrimg.sh [boot|system|vendor|wipe]`.

### 8. Dar boot na Pi 4 e validar

1. Coloque o cartão na Pi, conecte HDMI e a fonte.
2. Aguarde o boot até o launcher do Android.
3. Conecte a placa ao computador e confira:

```bash
adb devices
```

---

## ✅ Critério de conclusão (confirmação do fluxo funcional)

Marque cada item e guarde as evidências (log ou print):

- [ ] `lunch` mostra `TARGET_PRODUCT=aosp_rpi4_fliperama`
- [ ] `make` termina com `build completed successfully` (guardar `~/build.log`)
- [ ] A imagem `.img` foi gerada em `out/target/product/rpi4/`
- [ ] A Pi 4 dá boot e chega ao launcher
- [ ] `adb devices` enxerga a placa

---

## ⚠️ Dificuldades comuns e soluções

| Problema | Causa provável | Solução |
|---|---|---|
| `Warning: Cannot display lunch menu` | Comportamento do Android 14 | Normal. Informe o alvo: `lunch aosp_rpi4_fliperama-ap2a-userdebug`. Não aceite o padrão do prompt (é um emulador) |
| `Build sandboxing disabled due to nsjail error` | Restrição do Ubuntu recente ao sandbox | Aviso inofensivo: o build continua sem o sandbox |
| `error: externally-managed-environment` no `pip` | Proteção PEP 668 do Python do sistema | Usar o ambiente virtual (passo 1) |
| Erro de `meson` com versão antiga | `meson` instalado pelo `apt` | Instalar via `pip` e confirmar `meson --version` ≥ 1.1.0 |
| `meson: command not found` no build | Venv não ativado no terminal atual | `source ~/aosp-venv/bin/activate` antes do `envsetup` |
| `Killed` / processo morto durante o build | Falta de memória | Reduzir o `-j` (`-j2` ou `-j3`), aumentar o swap, repetir o `make` |
| `lunch` não reconhece o alvo | Repositório do projeto ausente ou fora do caminho | Ver o [Wiki 2](2-Clonar-Repositorio-e-Aplicar-Patches) e `ls device/Hands-On-Fliperama/AndroidProducts.mk` |
| Erro de Soong ou `neverallow` do SELinux | Patch mal aplicado ou política nova | Ler o **primeiro** `error:` ou `FAILED:` do log; conferir `repo status` |
| Erro em script Python do host | Python do sistema muito novo (ex.: 3.14) | Registrar o erro exato na issue; tentar com o venv ativo; pedir apoio à trilha de AOSP |
| Espaço em disco acabou | `out/` cresce muito | Liberar espaço; `df -h .` antes de compilar |
| Build lento | Sem cache | Ativar `ccache`; usar `-eng` só para testes rápidos |
| `rpi4-mkimg.sh` falha | Faltam pacotes (`kpartx`, `dosfstools`, `mtools`, `fdisk`) ou falta de `sudo` | Instalar as dependências do Wiki 1 e rodar com `sudo` |
| Gravou no dispositivo errado | `/dev/sdX` não conferido | Sempre conferir com `lsblk`. Pare e restaure dados se necessário |
| Pi 4 sem vídeo | Fonte fraca, cabo HDMI ruim ou cartão mal gravado | Fonte 5V/3A, trocar o cabo, regravar o cartão, usar console serial (UART) |
| `adb devices` não lista a placa | `adb` desabilitado ou sem rede/USB configurado | Conferir a conexão e a depuração (build `userdebug` permite `adb root`) |

---

## 📝 Registro para a issue

> Compilação concluída para `aosp_rpi4_fliperama-ap2a-userdebug` (`make bootimage systemimage vendorimage`). Imagem gerada em `out/target/product/rpi4/`. Boot validado na Raspberry Pi 4. Log do build anexado.

Preencha só depois de confirmar todos os itens do critério de conclusão.