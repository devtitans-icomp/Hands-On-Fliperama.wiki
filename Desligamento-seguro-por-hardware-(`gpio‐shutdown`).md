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
![Fliperama](https://img.shields.io/badge/Fliperama-arcade-FF1E6E?style=for-the-badge&logo=arcade&logoColor=white)



<html><head></head><body><h1>Desligamento seguro por hardware (<code>gpio-shutdown</code>)</h1>
<p>Issue <strong>#15</strong> (código no cronograma: <strong>BN-07B</strong>, janela 10/12 a 11/12).
Pré-requisitos: #6 (pinagem definitiva dos controles) e #11 (overlay <code>gpio-keys</code>).</p>
<h2>1. Objetivo</h2>
<p>Permitir desligar o fliperama sem puxar o cabo da tomada. Um botão físico interno, inacessível ao jogador, aciona o encerramento limpo do Android 14 antes do corte de energia.</p>
<p><strong>Por quê:</strong> a partição <code>userdata</code> (<code>/data</code>, ext4) guarda as configurações e o estado do emulador. Cortar a energia durante uma escrita corrompe o sistema de arquivos e pode impedir o boot seguinte.</p>
<h2>2. Como funciona</h2>
<pre><code>botão interno (normalmente aberto)
  → GPIO3 (pino 5), nível baixo = pressionado
  → overlay gpio-shutdown do kernel (gera KEY_POWER)
  → Android: tecla POWER (Generic.kl: "key 116 POWER")
  → PhoneWindowManager lê config_longPressOnPowerBehavior
  → desligamento sem diálogo de confirmação
  → partições desmontadas e halt
  → LED ACT parado: pode cortar a energia
</code></pre>
<h2>3. O que foi implementado</h2>
<h3>3.1 Hardware</h3>

Item | Valor
-- | --
Botão | chave táctil normalmente aberta, dentro do gabinete
Pino | GPIO3 (pino 5)
Retorno | GND (pino 6), ao lado
Lógica | ativa em nível baixo, pull-up


<h2>8. Riscos conhecidos</h2>
<ul>
<li><strong>O desligamento pode virar reinício.</strong> Em algumas imagens de Raspberry Pi com Android, o <code>poweroff</code> reinicia em vez de parar. Se isso ocorrer, é questão de kernel ou firmware e muda o escopo.</li>
<li><strong>Sem evento no <code>getevent</code>.</strong> Verifique o pino, o GND, o pull-up e se o <code>.dtbo</code> foi para <code>overlays/</code> e a linha está no <code>config.txt</code>.</li>
<li><strong>Toque acidental.</strong> O botão fica dentro do gabinete; 500 ms de toque longo já filtra toques rápidos.</li>
<li><strong>Despertar.</strong> O GPIO3 também pode acordar a Pi do halt. Isso é uma possibilidade a testar, não um requisito.</li>
</ul>
<h2>9. Solução de problemas: <code>adb: no devices/emulators found</code></h2>
<p>O ADB só enxerga a Pi se houver um dispositivo USB visível. Confira, nesta ordem:</p>
<ol>
<li>A Pi iniciou? Tela com Android e LED ACT piscando no boot.</li>
<li>O <code>config.txt</code> tem <code>dtoverlay=dwc2,dr_mode=peripheral</code>, então o ADB por USB só funciona pela <strong>USB-C da Pi, ligada ao computador com um cabo de dados</strong>. A USB-C também é a entrada de energia: se a fonte estiver nela, o computador não pode ficar ligado ao mesmo tempo. Alimente a Pi pelos pinos de 5 V (pinos 2 ou 4, GND no 6) ou use um cabo que separe energia e dados.</li>
<li>Rode <code>lsusb</code> e <code>adb devices -l</code> logo depois de conectar o cabo. Se aparecer <code>no permissions</code>, use <code>sudo adb kill-server &amp;&amp; sudo adb devices</code> e instale as regras de udev.</li>
<li>Compilações <code>user</code> vêm com o ADB desligado. Confira qual <code>lunch</code> foi usado (<code>userdebug</code> ou <code>eng</code> habilitam o ADB).</li>
<li>Alternativas: <code>adb connect IP:5555</code> (se o <code>adbd</code> ouve na rede) ou console serial de 3,3 V (<code>enable_uart=1</code> já está no <code>config.txt</code>, com <code>picocom -b 115200 /dev/ttyUSB0</code>). Nunca use um adaptador de 5 V.</li>
</ol>
<h2>10. Documentação relacionada</h2>
<p>Após a validação, atualizar:</p>
<ul>
<li><code>docs/hardware/pinagem.md</code>: linha "Shutdown" (GPIO3, pino 5, <code>KEY_POWER</code> 116, <code>POWER</code> 26).</li>
<li><code>docs/hardware/device-tree.md</code>: seção <code>gpio-shutdown</code>.</li>
<li>Esquemático: ainda não mostra o botão de desligamento.</li>
</ul>
<h2>11. Referências no repositório</h2>
<ul>
<li><code>patches/device__brcm__rpi4.patch</code></li>
<li><code>overlay/FliperamaFrameworkOverlay/res/values/config.xml</code></li>
<li><code>scripts/export_patches.sh</code> e <code>scripts/apply_patches.sh</code></li>
<li>Issues #6, #11 e #15</li>
</ul></body></html>