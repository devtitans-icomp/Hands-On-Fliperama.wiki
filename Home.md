# 🕹️ Hands-On Fliperama — Projeto de Desenvolvimento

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

## 👥 1. Equipe e Divisão por Trilhas

| 👤 Integrante | 🐙 GitHub | 🧭 Trilha | 📌 Status |
| :--- | :--- | :--- | :--- |
| **Pedro** | `@Prd225` | Trilha AOSP | Em andamento |
| **João Victor** | `@TavaresVictor` | Trilha AOSP | Em andamento |
| **Kevyn** | `@gondimkevyn` | Trilha AOSP | Em andamento |
| **Jhonathas** | `@jhonathasmoutinhoo` | Trilha Embarcado | Em andamento |
| **Sergio** | `@SergioCarmo-ro` | Trilha Embarcado | Em andamento |
| **Murilo** | `@Murillo-Rafael` | Trilha Embarcado | Em andamento |

---

## 🎯 2. Metas e Objetivos

* Estabelecer um ambiente **reproduzível** de build do AOSP 14 (`android-14.0.0_r67`) com os manifests do Raspberry Vanilla.
* Integrar o repositório do projeto em `device/Hands-On-Fliperama` e aplicar os patches necessários.
* Compilar a imagem do alvo `aosp_rpi4_fliperama-ap2a-userdebug` (`bootimage`, `systemimage` e `vendorimage`) e validar o fluxo funcional na Raspberry Pi 4.
* Integrar o **controle arcade** (manete e botões) ao sistema, garantindo comunicação plena com o emulador rodando sobre o AOSP.

---

## 📋 3. Plano de Execução — Atividades e Subatividades

### 🔵 A. Ambiente de Build (Trilha AOSP e Trilha Embarcado)
- [ ] Preparar a máquina host (Ubuntu 22.04, RAM, swap e espaço em disco recomendados conforme `README.md`)
- [ ] Instalar dependências do sistema (incluindo `meson` via `pip3`) e a ferramenta `repo`
- [ ] Executar `repo init` na tag `android-14.0.0_r67` (`--depth=1`)
- [ ] Configurar os manifests locais do Raspberry Vanilla (`./device/Hands-On-Fliperama/scripts/setup_manifests.sh`)
- [ ] Executar `repo sync`

### 🟣 B. Integração do Projeto
- [ ] Clonar o repositório em `device/Hands-On-Fliperama`
- [ ] Executar `./scripts/apply_patches.sh`
- [ ] Validar a integridade da árvore com `repo status`

### 🟠 C. Compilação e Validação de Boot
- [ ] Carregar o ambiente (`source build/envsetup.sh`) e selecionar o alvo (`lunch aosp_rpi4_fliperama-ap2a-userdebug`)
- [ ] Compilar as partições principais (`make bootimage systemimage vendorimage`)
- [ ] Gerar a imagem gravável, gravar no cartão SD e validar o boot na Raspberry Pi 4 (logs de build, boot e `adb devices`)

### 🟢 D. Integração do Controle Arcade (Trilha Embarcado & Trilha AOSP)
- [ ] Definir a interface de hardware entre **encoder USB** e **GPIO direto**
- [ ] Validar a captura de eventos de entrada via `adb shell getevent -lt`
- [ ] Configurar o mapeamento de teclas (`.kl`), caso aplicável
- [ ] Validar a resposta dos comandos dentro do emulador
- [ ] *(Caso GPIO)* Implementar serviço de injeção via `uinput` (`libgpiod`) com as respectivas regras de SELinux

### ⚫ E. Documentação Técnica
- [ ] Registrar comandos executados, versões de ferramentas, erros encontrados e soluções aplicadas

---

## 📌 4. Atribuições Individuais por Trilha

### 🧭 Trilha AOSP
* **Pedro (`@Prd225`)**
  * Configurar área de trabalho com AOSP 14 (`android-14.0.0_r67`) e manifests do Raspberry Vanilla
  * Clonar o repositório em `device/Hands-On-Fliperama` e aplicar patches (`./scripts/apply_patches.sh`)
  * Compilar a imagem (`lunch aosp_rpi4_fliperama-ap2a-userdebug` e `make bootimage systemimage vendorimage`) confirmando o fluxo funcional
* **João Victor (`@TavaresVictor`)**
  * Configurar área de trabalho com AOSP 14 (`android-14.0.0_r67`) e manifests do Raspberry Vanilla
  * Clonar o repositório em `device/Hands-On-Fliperama` e aplicar patches (`./scripts/apply_patches.sh`)
  * Compilar a imagem (`lunch aosp_rpi4_fliperama-ap2a-userdebug` e `make bootimage systemimage vendorimage`) confirmando o fluxo funcional
* **Kevyn (`@gondimkevyn`)**
  * Configurar área de trabalho com AOSP 14 (`android-14.0.0_r67`) e manifests do Raspberry Vanilla
  * Clonar o repositório em `device/Hands-On-Fliperama` e aplicar patches (`./scripts/apply_patches.sh`)
  * Compilar a imagem (`lunch aosp_rpi4_fliperama-ap2a-userdebug` e `make bootimage systemimage vendorimage`) confirmando o fluxo funcional

### ⚙️ Trilha Embarcado
* **Jhonathas (`@jhonathasmoutinhoo`)**
  * Configurar área de trabalho com AOSP 14 (`android-14.0.0_r67`) e manifests do Raspberry Vanilla
  * Clonar o repositório em `device/Hands-On-Fliperama` e aplicar patches (`./scripts/apply_patches.sh`)
  * Compilar a imagem (`lunch aosp_rpi4_fliperama-ap2a-userdebug` e `make bootimage systemimage vendorimage`) confirmando o fluxo funcional
* **Sergio (`@SergioCarmo-ro`)**
  * Configurar área de trabalho com AOSP 14 (`android-14.0.0_r67`) e manifests do Raspberry Vanilla
  * Clonar o repositório em `device/Hands-On-Fliperama` e aplicar patches (`./scripts/apply_patches.sh`)
  * Compilar a imagem (`lunch aosp_rpi4_fliperama-ap2a-userdebug` e `make bootimage systemimage vendorimage`) confirmando o fluxo funcional
* **Murilo (`@Murillo-Rafael`)**
  * Configurar área de trabalho com AOSP 14 (`android-14.0.0_r67`) e manifests do Raspberry Vanilla
  * Clonar o repositório em `device/Hands-On-Fliperama` e aplicar patches (`./scripts/apply_patches.sh`)
  * Compilar a imagem (`lunch aosp_rpi4_fliperama-ap2a-userdebug` e `make bootimage systemimage vendorimage`) confirmando o fluxo funcional

> **📝 Observações Técnicas:**
> * Seguir rigorosamente os requisitos e o passo a passo documentados no `README.md` do repositório (atenção especial à instalação do `meson` via `pip3` e ao espaço livre em disco recomendado).
> * Integrantes que já possuam uma árvore AOSP 14 baixada anteriormente podem atualizar a tag executando `repo init -b android-14.0.0_r67 --depth=1` antes de rodar `./device/Hands-On-Fliperama/scripts/setup_manifests.sh` e `repo sync`.

---

## ⚠️ 5. Riscos, Barreiras e Mitigações

| Etapa | Problema Provável | Mitigação |
| :--- | :--- | :--- |
| 🔵 **Ambiente** | Espaço em disco ou RAM insuficientes | SSD com $\ge 300\text{ GB}$, swap $\ge 16\text{ GB}$ e uso de `--depth=1` no `repo init` |
| 🔵 **Ambiente** | Instabilidade de rede durante `repo sync` | Reexecutar o comando para retomada automática e reduzir paralelismo (`-j`) |
| 🟣 **Manifests** | Incompatibilidade do Raspberry Vanilla com a tag `r67` | Verificar branch `android-14.0` e fixar revisão no manifest do projeto |
| 🟡 **Patches** | Falha ou falta de idempotência em `apply_patches.sh` | Garantir árvore limpa (`repo status`) antes da execução e documentar reset |
| 🟠 **Build** | Processo encerrado por OOM (falta de memória) | Reduzir flag `-j` no `make` e ampliar área de swap |
| 🟠 **Build** | Alvo não reconhecido pelo comando `lunch` | Reiniciar shell, executar `source build/envsetup.sh` e conferir `device/Hands-On-Fliperama` |
| 🟠 **Build** | Erros de Soong ou violações `neverallow` de SELinux | Analisar o primeiro erro do log e revisar os patches aplicados |
| 🟠 **Build** | Tempo elevado de compilação | Habilitar e configurar `ccache` |
| 🔴 **Boot** | Raspberry Pi 4 sem vídeo ou falha de inicialização | Verificar fonte ($5\text{V}/3\text{A}$), cabo HDMI, regravar cartão SD e depurar via UART |
| 🟢 **Controle** | Botões ou eixos não reconhecidos no Android | Utilizar encoder USB (HID nativo) e ajustar arquivo `.kl` |
| 🟢 **Controle** | Sinais GPIO não convertidos em eventos de tecla | Desenvolver daemon com `libgpiod` + `uinput` ou adotar encoder USB |
| 🟢 **Controle** | Emulador não responde aos comandos do arcade | Configurar o mapeamento de controles diretamente nas opções do emulador |
| ⚪ **Equipe** | Desalinhamento entre hardware e camada Android | Sincronizar especificações de controle, pinagem e display entre as trilhas AOSP e Embarcado |

---

## ✅ 6. Critérios de Aceitação

- [ ] Metas, objetivos e escopo técnico formalizados
- [ ] Atividades e atribuições individuais distribuídas entre as trilhas **AOSP** e **Embarcado**
- [ ] Ambiente AOSP 14 (`android-14.0.0_r67`) sincronizado, patchado e compilado com sucesso (`aosp_rpi4_fliperama-ap2a-userdebug`)
- [ ] Riscos técnicos mapeados e documento divulgado a todos os integrantes do projeto
