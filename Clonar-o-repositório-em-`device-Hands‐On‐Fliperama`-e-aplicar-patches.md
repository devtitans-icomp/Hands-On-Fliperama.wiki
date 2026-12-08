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

Trazer o repositório do projeto para dentro da árvore do AOSP, em `device/Hands-On-Fliperama`, e aplicar os **patches** que ajustam repositórios nativos do AOSP (por exemplo `external/minigbm`).

Esse repositório faz duas coisas:

1. **Define o produto** `aosp_rpi4_fliperama` (herda `device/brcm/rpi4/aosp_rpi4.mk`), com debloat, propriedades (`props.mk`) e overlays.
2. **Guarda patches** (`patches/`) para arquivos de repositórios nativos do AOSP. O script `scripts/apply_patches.sh` aplica todos de uma vez.

---

## 📦 Materiais e ferramentas

| Item | Detalhe |
|---|---|
| Pré-requisito | Wiki 1 concluído (árvore sincronizada em `~/aosp-rpi14`) |
| Repositório | `https://github.com/devtitans-icomp/Hands-On-Fliperama.git` (público) |
| Ferramentas | `git`, `bash` |
| Script principal | `scripts/apply_patches.sh` (idempotente: pula patches já aplicados) |
| Auxiliares | `scripts/setup_manifests.sh`, `scripts/export_patches.sh` |

---

## 🧭 Passo a passo

### 1. Clonar dentro da árvore do AOSP

O caminho precisa ser exatamente `device/Hands-On-Fliperama`, a partir da **raiz do AOSP**:

```bash
cd ~/aosp-rpi14
git clone https://github.com/devtitans-icomp/Hands-On-Fliperama.git device/Hands-On-Fliperama
```

> O repositório é **público**: o clone não precisa de login. Se o Git pedir usuário e senha, confira a URL antes de digitar qualquer coisa (veja a tabela de dificuldades).

### 2. Conhecer o conteúdo antes de executar

```bash
cd ~/aosp-rpi14/device/Hands-On-Fliperama
ls -la
cat README.md
cat scripts/apply_patches.sh
```

Antes de rodar, veja no script em quais repositórios ele aplica os patches e a partir de qual pasta ele espera ser executado.

### 3. Aplicar os patches

```bash
chmod +x scripts/apply_patches.sh
./scripts/apply_patches.sh
```

**Saída esperada (ambiente de referência):**

```
[APLICADO] external/minigbm (external__minigbm.patch)

Concluído: 1 aplicado(s), 0 já estava(m) aplicado(s).
```

Rodar o script de novo deve mostrar `0 aplicado(s), 1 já estava(m) aplicado(s)`.

### 4. Conferir o que foi alterado

```bash
cd ~/aosp-rpi14
git -C external/minigbm status --short
git -C external/minigbm diff --stat
```

O patch altera `external/minigbm/gbm_mesa_driver/Android.mk`, condicionando `libgbm_mesa_wrapper` a `BOARD_MESA3D_BUILD_LIBGBM=true`.

### 5. Confirmar que o produto aparece no build

```bash
cd ~/aosp-rpi14
source build/envsetup.sh
lunch aosp_rpi4_fliperama-ap2a-userdebug
```

Se o resumo mostrar `TARGET_PRODUCT=aosp_rpi4_fliperama`, o clone e o `AndroidProducts.mk` estão corretos. O build completo fica no [Wiki 3](3-Compilar-a-Imagem-e-Confirmar-o-Fluxo).

---

## 🔄 Manter o ambiente atualizado

Quando os colegas publicarem novidades:

```bash
cd ~/aosp-rpi14/device/Hands-On-Fliperama
git pull origin main
./scripts/apply_patches.sh
```

**Trabalhando em uma branch própria:**

```bash
git checkout -b feature/minha-alteracao
git add .
git commit -m "Descreva a mudança"
git push -u origin feature/minha-alteracao
```

Depois, abra um Pull Request. Não faça `git pull` nem mude patches com um `make` rodando.

---

## ⚠️ Dificuldades comuns e soluções

| Problema | Causa provável | Solução |
|---|---|---|
| O Git pede `Username` e `Password` no clone | URL digitada errada, ou uma credencial inválida em cache | Cancele com `Ctrl+C`, confira a URL (`devtitans-icomp/Hands-On-Fliperama`) e tente de novo. Em repositório público não é preciso login |
| `Password authentication is not supported` | O GitHub não aceita mais a senha da conta | Use um **token de acesso pessoal** (escopo `repo`) no lugar da senha, ou SSH |
| Colar `# Username:` no terminal não funciona | O `#` transforma a linha em comentário | Digite apenas o comando e responda aos pedidos do Git quando aparecerem |
| Token exposto em chat, issue ou print | Descuido ao copiar e colar | **Revogue o token** em Settings → Developer settings → Personal access tokens e gere outro. Nunca publique tokens |
| `cd: device/Hands-On-Fliperama: Arquivo ou diretório inexistente` | Clone falhou ou caminho errado (ex.: `~/aosp` em vez de `~/aosp-rpi14`) | Use o caminho real da sua árvore e confirme com `ls device/` |
| `Permission denied` ao rodar o script | Falta permissão de execução | `chmod +x scripts/apply_patches.sh` |
| `Repository not found` | URL errada ou sem acesso | Confira a URL no navegador logado |
| Patch não aplica (`patch does not apply`) | Árvore em revisão diferente de `android-14.0.0_r67` ou com alterações locais | Rode `repo info` para ver a revisão, `repo status` para ver mudanças sujas, e refaça o `repo sync` se necessário |
| Script rodado a partir da pasta errada | O script usa caminhos relativos à raiz do AOSP | Rode a partir de `~/aosp-rpi14` com `./device/Hands-On-Fliperama/scripts/apply_patches.sh` |
| Receio de aplicar duas vezes | — | O script é idempotente: ele avisa `já estava(m) aplicado(s)` |
| `lunch` não lista `aosp_rpi4_fliperama` | Clone fora do caminho certo ou `AndroidProducts.mk` ausente | Confirme `ls device/Hands-On-Fliperama/AndroidProducts.mk` e rode `source build/envsetup.sh` de novo |
| `lunch` mostra "Cannot display lunch menu" | Comportamento esperado do Android 14 | Passe o alvo direto: `lunch aosp_rpi4_fliperama-ap2a-userdebug` |

---

## 📝 Registro para a issue

> Repositório clonado em `device/Hands-On-Fliperama` e `./scripts/apply_patches.sh` executado com sucesso (`external/minigbm` aplicado). `lunch aosp_rpi4_fliperama-ap2a-userdebug` reconhecido (`TARGET_PRODUCT=aosp_rpi4_fliperama`).