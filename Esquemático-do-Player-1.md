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

# Esquemático do Player 1
  
Esquema elétrico do Player 1, ligado direto ao header de 40 pinos de uma **Raspberry Pi 4 Model B** (desenho feito no Fritzing).
 
## Visão geral
 
São **9 chaves normalmente abertas**: 4 direções do manche, 4 botões de ação e o START. Cada chave tem dois terminais:
 
- **Terminal 2:** vai a um pino GPIO da Pi.
- **Terminal 1:** vai ao barramento comum de **GND**.
 
O desenho não tem resistores, transistores nem alimentação de 5 V ou 3,3 V. Cada botão é só um contato que liga o GPIO ao terra.
 
## Princípio elétrico: entrada ativa em nível baixo
 
```
3,3 V ── [pull-up interno da Pi] ──┬── GPIO (entrada)
                                   │
                                chave NA
                                   │
                                  GND
```
 
- **Botão solto:** o pull-up mantém o GPIO em 3,3 V (lido como 1).
- **Botão pressionado:** a chave liga o GPIO ao GND e o nível cai a 0 V (lido como 0).
 
Como não há resistores de pull-up no desenho, o circuito depende do **pull-up interno, habilitado por software** no overlay (`brcm,pull = <2>`, veja [`device-tree.md`](https://github.com/devtitans-icomp/Hands-On-Fliperama/wiki/Device-Tree-Overlay-(entrada-do-Fliperama))). Por isso o `gpio-keys` declara os botões como `GPIO_ACTIVE_LOW`.
 
## Ligações
 
| Chave | Pino do header | GPIO (BCM) |
|---|---|---|
| S1 UP | 7 | GPIO4 |
| S2 DOWN | 29 | GPIO5 |
| S3 LEFT | 31 | GPIO6 |
| S4 RIGHT | 32 | GPIO12 |
| S5 A | 33 | GPIO13 |
| S6 B | 36 | GPIO16 |
| S7 C | 11 | GPIO17 |
| S8 D | 12 | GPIO18 |
| S9 START | 35 | GPIO19 |
 
A tabela completa, até o Android KeyCode, está em [`pinagem.md`](pinagem.md).
 
## Barramento de GND
 
Os terminais 1 de todas as chaves estão em uma linha horizontal única, na parte de baixo do desenho. Os **pontos pretos** marcam as junções; onde duas linhas se cruzam sem ponto, não há contato. Esse barramento se liga aos **pinos 30 e 34 (GND)** do header.
 
## Pontos de atenção
 
1. **Sem proteção nos pinos.** Os GPIO da Pi toleram só 3,3 V e não têm proteção forte contra descarga eletrostática ou curto. Um resistor em série (na faixa de 100 Ω a 330 Ω) em cada linha é uma melhoria possível para uso intenso.
2. **Debounce.** As chaves mecânicas oscilam por alguns milissegundos ao fechar. O desenho não tem filtro, então a rejeição de repique é feita em software (`debounce-interval` no `gpio-keys`).
3. **Funções alternativas.** GPIO12, 13, 18 e 19 também podem ser PWM ou I2S/PCM. Isso só atrapalha se algum overlay usar esses pinos com essas funções, o que o `config.txt` atual não faz.
4. **Fora deste desenho:** os botões de serviço e o de desligamento não aparecem aqui, e o Player 2 está em outro esquemático.
 
## Correção em relação à versão anterior
 
O **S9 START** passou do GPIO10 (pino 19) para o **GPIO19 (pino 35)**.
 


<img width="1098" height="717" alt="image" src="https://github.com/user-attachments/assets/20b4a399-a963-4d7e-81d2-a08012cf2728" />






