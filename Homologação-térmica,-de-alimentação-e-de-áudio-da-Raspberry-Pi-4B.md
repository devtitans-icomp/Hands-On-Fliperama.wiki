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

<html><head></head><body><h1>Homologação térmica, de alimentação e de áudio da Raspberry Pi 4B</h1>
<p>Issue <strong>#14</strong> (código no cronograma: <strong>BN-07A</strong>, janela 08/12 a 10/12).
Pré-requisitos: #4 (AOSP base funcionando) e #6 (pinagem definitiva).</p>
<blockquote>
<p><strong>Status:</strong> modelo para preencher durante a homologação. Os campos marcados como <em>a preencher</em> dependem de medições na placa. Nenhum resultado foi registrado ainda.</p>
</blockquote>
<h2>1. Objetivo</h2>
<p>Garantir que a Raspberry Pi 4B (4 GB) opere de forma contínua dentro do gabinete fechado, sem estrangulamento térmico, sem queda de tensão e com áudio limpo nas caixas acústicas.</p>
<p><strong>Por quê:</strong> o SoC BCM2711 reduz a frequência da CPU a partir de <strong>80 °C</strong>. Em um gabinete fechado de madeira, sem dissipação adequada, isso derruba a taxa de quadros do emulador depois de 15 a 20 minutos de uso.</p>
<h2>2. Critérios de aceitação</h2>

Critério | Meta | Resultado
-- | -- | --
Dissipadores e ventilação ativa fixados mecanicamente | instalados | a preencher
Temperatura do SoC após 30 min de carga | < 75 °C | a preencher
Frequência da CPU (scaling_cur_freq) | estável, sem redução | a preencher
Flags de throttling | 0x0 | a preencher
Áudio nas caixas | volume adequado, sem ruído parasitário | a preencher
dmesg | sem registros de under-voltage | a preencher


<h2>9. Decisões e pendências</h2>
<ul>
<li><em>a preencher</em></li>
</ul>
<h2>10. Referências</h2>
<ul>
<li>Script de carga: <code>scripts/thermal_stress.sh</code></li>
<li>Documentação de hardware: <code>docs/hardware/</code></li>
<li>Issues #4, #6, #14 e #15</li>
</ul></body></html>