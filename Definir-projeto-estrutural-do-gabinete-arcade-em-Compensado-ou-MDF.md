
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


# Gabinete: espaço interno e layout do painel ( Obs: aqui todo esse protótipo pode ser mudado)
 
Dimensões internas e mapa de furação do painel do **Control Deck duplo** (BN-08).
Para o projeto estrutural e a montagem, veja também [`gabinete-mdf.md`](gabinete-mdf.md).
 
> **Status:** rascunho. As medidas do protótipo de referência estão registradas, mas a espessura do material, o modelo do manche, o diâmetro dos botões e os botões de serviço ainda não foram definidos. Os números do layout são uma proposta e devem ser validados com um gabarito em escala 1:1 antes de furar.
 
## 1. Referência
 
O protótipo de base é a **"Caixa controle arcade dupla"** da Romer Games (madeira compensada), usada apenas como referência de layout.
 
| Característica | Valor |
|---|---|
| Comprimento | 690 mm |
| Largura | 240 mm |
| Altura | 100 mm |
| Peso | 4 kg |
| Material | madeira compensada |
| Furos (segundo o anúncio) | 14 |
 
Na foto do protótipo aparecem **2 furos de manche e 16 furos de botão** (8 por jogador), mais do que os 14 do anúncio. A contagem do anúncio não deve ser tomada como especificação.
 
## 2. Espaço interno
 
A espessura do material define o espaço interno disponível (tampo e fundo fechados):
 
| Espessura | Comprimento interno | Largura interna | Altura interna |
|---|---|---|---|
| 9 mm | 672 mm | 222 mm | 82 mm |
| 12 mm | 666 mm | 216 mm | 76 mm |
| 15 mm | 660 mm | 210 mm | 70 mm |
 
**Cálculo:** comprimento interno = 690 − 2 × espessura; largura interna = 240 − 2 × espessura; altura interna = 100 − 2 × espessura.
 
**Sobre o peso de 4 kg.** Como pista, numa estimativa grosseira, 4 kg correspondem a cerca de **10 mm** em MDF (≈ 750 kg/m³) ou a **12 a 15 mm** em compensado (≈ 600 kg/m³). O peso do anúncio pode incluir embalagem e ferragens, então não é uma medida confiável. O BN-08 prevê MDF, enquanto a referência é de compensado: o MDF segura menos os parafusos nas bordas e incha com a umidade, por isso exige pré-furação e reforço nos pontos de fixação dos manches.
 
### Altura: o ponto crítico
 
O mecanismo de um manche arcade costuma ocupar alguns centímetros abaixo do painel. Muitos modelos ficam na faixa de **5 a 7 cm**, mas o valor deve ser **medido no manche comprado**. Com 70 a 82 mm de altura interna sobra pouco espaço para os micro-switches e a fiação.
 
Também ocupam altura interna:
 
- a Raspberry Pi 4B sobre espaçadores isolantes, com dissipadores e cooler (issue #14);
- a curva do cabo micro-HDMI;
- as caixas de som.
 
A Pi deve ficar longe dos dois manches. Para economizar espaço e calor, a fonte de alimentação pode ficar **fora** da caixa, com alívio de tração na entrada do cabo.
 
## 3. Layout do painel
 
O painel de 690 × 240 mm é dividido em duas metades de 345 mm, uma por jogador, na mesma ordem do protótipo: manche à esquerda e botões à direita. O jogador fica junto à borda de 690 mm, no lado de Y = 240 mm.
 
Desenho de referência: [`img/painel-furacao-rascunho.svg`](img/painel-furacao-rascunho.svg).

![alt](/home/perceu/Documentos/DevTitans/Hands-On-Fliperama/Embarcados/Embarcados 2/painel-furacao-rascunho.svg)

![Rascunho da furação do painel](img/painel-furacao-rascunho.svg)
 
### Diâmetros assumidos
 
| Peça | Diâmetro | Situação |
|---|---|---|
| Manche | Ø 25 mm | a confirmar no modelo comprado |
| Botões de ação | Ø 30 mm, centros a 36 mm | a confirmar no modelo comprado |
| Botões de serviço | a definir | |
 
### Coordenadas dos furos
 
Medidas em mm, a partir do canto superior esquerdo da metade do jogador (X para a direita, Y para baixo). Para o Player 2, **some 345 mm ao X**.
 
| Peça | X | Y | Uso |
|---|---|---|---|
| Manche | 60 | 130 | usado |
| A | 170 | 141 | usado |
| B | 206 | 141 | usado |
| E | 242 | 141 | reserva |
| C | 170 | 105 | usado |
| D | 206 | 105 | usado |
| F | 242 | 105 | reserva |
| START | 206 | 69 | usado |
| COIN | 242 | 69 | reserva |
 
Os furos de reserva (E, F e COIN) não têm GPIO atribuído na pinagem atual. Uma decisão simples é **furar só o necessário**: um furo sobrando se tampa, mas um furo faltando obriga a refazer o painel.
 
### Botões de serviço
 
Dois furos (S1 e S2) na região central do painel, longe das mãos dos jogadores, em torno de X = 325 e X = 365 mm e Y = 40 mm. A quantidade, as funções e o diâmetro ainda dependem de decisão da equipe. O botão de desligamento seguro (issue #15) fica **dentro** do gabinete, acessível pela tampa de manutenção, e não no painel.
 
## 4. Mapa de furos por GPIO
 
Cada furo do painel corresponde a uma chave ligada a um GPIO. Os quatro sentidos do manche são microswitches do próprio manche e não têm furo individual.
 
### Player 1
 
| Furo | Chave | Pino do header | GPIO BCM |
|---|---|---|---|
| Manche, cima | S1 UP | 7 | GPIO4 |
| Manche, baixo | S2 DOWN | 29 | GPIO5 |
| Manche, esquerda | S3 LEFT | 31 | GPIO6 |
| Manche, direita | S4 RIGHT | 32 | GPIO12 |
| A | S5 A | 33 | GPIO13 |
| B | S6 B | 36 | GPIO16 |
| C | S7 C | 11 | GPIO17 |
| D | S8 D | 12 | GPIO18 |
| START | S9 START | 35 | GPIO19 |
 
### Player 2
 
| Furo | Chave | Pino do header | GPIO BCM |
|---|---|---|---|
| Manche, cima | S1 UP | 38 | GPIO20 |
| Manche, baixo | S2 DOWN | 40 | GPIO21 |
| Manche, esquerda | S3 LEFT | 15 | GPIO22 |
| Manche, direita | S4 RIGHT | 16 | GPIO23 |
| A | S5 A | 18 | GPIO24 |
| B | S6 B | 22 | GPIO25 |
| C | S7 C | 37 | GPIO26 |
| D | S8 D | 13 | GPIO27 |
| START | S9 START | 8 | GPIO14 |
 
O P2 START no GPIO14 ainda tem conflito com a UART (`enable_uart=1`). A tabela completa, até o Android KeyCode, está em [`pinagem.md`](pinagem.md).
 
## 5. Decisões e dados que faltam
 
1. **Material e espessura** (compensado ou MDF; 9, 12 ou 15 mm).
2. **Modelo do manche:** altura abaixo do painel e posição dos parafusos de fixação.
3. **Diâmetro real dos botões** comprados.
4. **Botões de serviço:** quantidade, funções e diâmetro.
5. **Aberturas:** saída de HDMI e de energia, acesso ao cartão microSD, ventilação (issue #14) e posição das caixas de som.
 
## 6. Como validar o layout
 
1. Imprima o desenho em **escala 1:1** (ou faça um gabarito de papel de 690 × 240 mm).
2. Coloque as mãos sobre ele, como dois jogadores, e ajuste a distância entre manche e botões e a altura do painel.
3. Teste o furo com as peças reais, numa sobra de material, antes de furar o painel definitivo.
4. Só depois transfira as coordenadas para o painel.
 
## 7. Relação com outras tarefas
 
| Tarefa | Relação |
|---|---|
| BN-08 (gabinete) | este documento é a base de furação e de espaço interno |
| BN-10 (documentação de hardware) | o mapa de furos por GPIO acompanha a [`pinagem.md`](pinagem.md) |
| #14 (térmica e áudio) | dissipadores, cooler e aberturas de ventilação consomem altura e furos |
| #15 (desligamento seguro) | o botão interno precisa de acesso pela tampa de manutenção |
 