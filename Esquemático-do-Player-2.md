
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


# Esquemático do Player 2
 
![Esquemático do Player 2](img/esquematico-player2.png)
 
Esquema elétrico do Player 2, ligado direto ao header de 40 pinos de uma **Raspberry Pi 4 Model B** (desenho feito no Fritzing). O Player 1 está em [`Esquematico-player1.md`](https://github.com/devtitans-icomp/Hands-On-Fliperama/wiki/Esquem%C3%A1tico-do-Player-1); os dois jogadores usam a mesma placa e o mesmo GND comum, com GPIO diferentes.
 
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
 
Como não há resistores de pull-up no desenho, o circuito depende do **pull-up interno, habilitado por software** no overlay (`brcm,pull = <2>`, veja [`device-tree.md`](device-tree.md)). Por isso o `gpio-keys` declara os botões como `GPIO_ACTIVE_LOW`. O overlay já define o grupo de pinos `fliperama_p2_pins` e o dispositivo de entrada `fliperama-p2`.
 
## Ligações
 
| Chave | Pino do header | GPIO (BCM) |
|---|---|---|
| S1 UP | 38 | GPIO20 |
| S2 DOWN | 40 | GPIO21 |
| S3 LEFT | 15 | GPIO22 |
| S4 RIGHT | 16 | GPIO23 |
| S5 A | 18 | GPIO24 |
| S6 B | 22 | GPIO25 |
| S7 C | 37 | GPIO26 |
| S8 D | 13 | GPIO27 |
| S9 START | 8 | GPIO14 |
 
A tabela completa, até o Android KeyCode, está em [`pinagem.md`](https://github.com/devtitans-icomp/Hands-On-Fliperama/wiki/Pinagem-e-rastreabilidade).
 
## Barramento de GND
 
Os terminais 1 de todas as chaves estão em uma linha horizontal única, na parte de baixo do desenho. Os **pontos pretos** marcam as junções; onde duas linhas se cruzam sem ponto, não há contato (isso acontece em vários fios dos botões de ação). Esse barramento sobe pela direita e se liga aos **pinos 30 e 34 (GND)** do header, os mesmos usados pelo Player 1.
 
## Diferenças em relação ao Player 1
 
| Aspecto | Player 1 | Player 2 |
|---|---|---|
| GPIO usados | 4, 5, 6, 12, 13, 16, 17, 18, 19 | 14, 20, 21, 22, 23, 24, 25, 26, 27 |
| START | GPIO19 (pino 35) | GPIO14 (pino 8) |
| Dispositivo de entrada | `fliperama-p1` | `fliperama-p2` |
| GND | pinos 30 e 34 | pinos 30 e 34 |



# Esquemático do Player 2



<img width="1098" height="778" alt="esquematico-player2" src="https://github.com/user-attachments/assets/ad3d1926-85c4-4cef-bf09-394302548228" />



 
## Pontos de atenção
 
1. **START no GPIO14 (pino 8).** Este pino é o TX da UART, e o `config.txt` do produto tem `enable_uart=1`. Enquanto o console serial estiver ativo, o pino está ocupado, e o START do Player 2 pode não funcionar ou interferir no console. Decisão pendente: mover o botão para um pino livre ou desabilitar a UART. Os pinos de GPIO livres, considerando os dois jogadores, são o GPIO2 (pino 3), o GPIO7 (pino 26), o GPIO8 (pino 24), o GPIO9 (pino 21), o GPIO10 (pino 19) e o GPIO11 (pino 23). O GPIO3 (pino 5) está reservado ao botão de desligamento.
2. **Sem proteção nos pinos.** Os GPIO da Pi toleram só 3,3 V e não têm proteção forte contra descarga eletrostática ou curto. Um resistor em série (na faixa de 100 Ω a 330 Ω) em cada linha é uma melhoria possível para uso intenso.
3. **Debounce.** As chaves mecânicas oscilam por alguns milissegundos ao fechar. O desenho não tem filtro, então a rejeição de repique é feita em software (`debounce-interval` no `gpio-keys`).
4. **Sem botão de COIN.** Nenhum GPIO está atribuído a moeda ou a botões de reserva nos esquemáticos.
5. **Fora deste desenho:** os botões de serviço e o de desligamento não aparecem aqui.