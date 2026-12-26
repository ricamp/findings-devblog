---
layout: "post"
title: "A resolução que perdeu e depois ganhou"
date: "2026-12-26"
numero: "0010"
resumo: "O Abreu, o modelo de radiografia de tórax, era fraco em nódulo, e o suspeito óbvio era a resolução: ele lê imagens reduzidas a 224 pixels. Em novembro, treinei com 448 desde o início e os sete achados principais pioraram, o nódulo mais que todos. Em dezembro, os mesmos 448…"
permalink: "/pt/2026/12/26/0010-the-resolution-that-lost-then-won/"
tag: "model update"
model: "Abreu R3"
commit: "8572bbb"
model_key: "abreu"
---

## Em resumo

O Abreu, o modelo de radiografia de tórax, era fraco em nódulo, e o suspeito óbvio era a resolução:
ele lê imagens reduzidas a 224 pixels. Em novembro, treinei com 448 desde o início e os sete achados
principais pioraram, o nódulo mais que todos. Em dezembro, os mesmos 448 pixels, usados só como uma
última etapa curta em um modelo que já tinha convergido, levaram o AUROC do nódulo de 0,769 para
0,811 (+0,042, IC 95% de +0,030 a +0,053). No meio do caminho, outras rodadas mostraram que a agenda
de treino importava mais do que uma rede três vezes maior. O nódulo melhorou e, pela regra do próprio
projeto, ainda não é bom o bastante.

## O que mudou

A entrada 0007 terminou com uma promessa: as rodadas depois da v1 teriam a própria entrada. É esta.
Tudo aqui usa as imagens públicas do NIH ChestX-ray14, com os mesmos pacientes nas mesmas divisões da
v1. Cada rodada teve uma regra escrita antes de rodar, e cada uma é lida contra o próprio controle,
nas mesmas imagens.

### Por que a resolução era a suspeita

<pre aria-label="Desenho sintético da mesma mancha redonda de 8 milímetros em duas grades: poucos blocos grossos a 224 pixels, um disco reconhecível a 448 pixels" role="img" style="width:max-content;max-width:100%;margin-inline:auto;line-height:1.15;font-size:12px">
224 px
····································
····································
····································
····································
············====****++++············
············====****++++············
········----############++++········
········----############++++········
········----############****········
········----############****········
········::::############====········
········::::############====········
············::::====----············
············::::====----············
····································
····································
····································
····································
448 px
····································
····································
····································
····································
··············--==++==--············
············==**######**==··········
··········--**##########**--········
··········++##############++········
········::**##############++········
··········++##############++········
··········==##############==········
··········::++##########++::········
············::==******==::··········
················::::::··············
····································
····································
····································
····································
</pre>

*A mesma mancha redonda sintética, de 8 mm, em duas grades. Se o filme tem 40 cm de largura, ela
ocupa cerca de 4,5 pixels a 224 e 9 a 448. É um desenho, não uma radiografia.*

Um derrame pleural é grande e sobrevive à redução. Um nódulo pequeno, quase não. Na v1, o nódulo era
o mais fraco dos sete achados, com 0,746 no teste e 0,692 na reserva.

### Primeira tentativa: 448 desde o início, e uma perda clara

O Abreu v2 manteve a receita da v1, dobrou o lado da imagem e treinou por oito épocas em vez de cinco.
A média dos sete achados caiu 0,0145 contra a v1. Nódulo e massa, os dois que mais deveriam ganhar,
foram os que mais perderam: −0,038 e −0,022.

A curva de aprendizado mostrava por que isso não era um veredito sobre a resolução. Depois de uma
época, a v2 estava em 0,678 na validação, onde a v1 tinha chegado a 0,812, e ainda subia quando
parou. A rede pré-treinada tinha sido derrubada no início e passou o resto da rodada se levantando.

### O problema de verdade era a agenda

Uma segunda e uma terceira semente da v1 já tinham mostrado o mesmo sintoma a 224 pixels. Sem mudar
nada além da semente aleatória, a primeira época terminava em 0,812, 0,762 ou 0,714. A receita usava
uma taxa de aprendizado constante, com força total desde o primeiro lote.

A correção é padrão: subir a taxa aos poucos durante a primeira época e depois deixá-la cair em
cosseno. Ela ganhou nas três sementes e também as aproximou:

| Média do AUROC dos sete, teste próprio | Semente 42 | Semente 44 | Semente 43 | Distância |
|---|---|---|---|---|
| Taxa constante | 0,8465 | 0,8404 | 0,8306 | 0,016 |
| Aquecimento + cosseno | 0,8579 | 0,8593 | 0,8570 | 0,002 |

Uma distância menor vale tanto quanto o ganho. Com sementes separadas por 0,016, não dá para
distinguir uma melhora real de 0,01 de sorte.

### Três ideias que não mudaram nada

- **Mais épocas.** Oito em vez de cinco, sob o mesmo cosseno: −0,0034. Depois da quinta época, a
  perda no treino continuava caindo enquanto a validação piorava.
- **Um teto menor nos pesos das classes.** Achados raros contam mais na função de perda, até 100
  vezes. Limitar isso a 10 deu +0,0040 e +0,0021 em duas sementes. A média, +0,0030, fica abaixo dos
  +0,0056 que a regra pedia, então o teto continua em 100.
- **Uma rede maior.** O DINOv2 ViT-B tem 85,7 milhões de parâmetros, contra 27,8 milhões do
  ConvNeXt-Tiny. A diferença foi de −0,0006, e ele leva três vezes mais tempo por imagem na CPU.
  A rede pequena fica.

### Segunda tentativa: 448 como última etapa

A última rodada fez uma pergunta mais estreita. Pegar o modelo que já convergiu a 224 e treiná-lo por
mais três épocas curtas, com taxa de aprendizado baixa e imagens de 448 pixels. Um gêmeo recebe
exatamente as mesmas três épocas a 224. A única diferença entre os dois é a resolução, então o que
os separa pode ser atribuído a ela.

## Números

<!-- grafico:0010-rounds -->
<figure class="grafico">
<figcaption><strong>Seis ideias, duas ficaram</strong><span>mudança na média do AUROC dos sete achados, cada rodada contra o próprio controle, IC 95%; em <b style="color:var(--achado);font-weight:inherit">terracota</b>, o que entrou na receita</span></figcaption>
<svg role="img" aria-label="Mudança na média do AUROC no teste contra o controle de cada rodada, com intervalos de confiança de 95%: 448 px desde o início −0,0145 (−0,0188; −0,0104); Aquecimento + cosseno, sem. 42 +0,0138 (+0,0103; +0,0172); Aquecimento + cosseno, sem. 44 +0,0189 (+0,0150; +0,0227); Aquecimento + cosseno, sem. 43 +0,0264 (+0,0213; +0,0318); 8 épocas em vez de 5 −0,0034 (−0,0064; −0,0003); Teto de peso menor, sem. 42 +0,0040 (+0,0015; +0,0066); Teto de peso menor, sem. 44 +0,0021 (−0,0003; +0,0043); Backbone DINOv2 ViT-B −0,0006 (−0,0037; +0,0026); 448 px como última etapa +0,0125 (+0,0094; +0,0156)." width="100%" height="516" fill="currentColor">
<text x="0" y="14" class="g-nome" text-anchor="start">448 px desde o início</text>
<text x="100%" y="14" class="g-valor" text-anchor="end">−0,0145</text>
<line x1="0" y1="32" x2="100%" y2="32" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="22" x2="39.71%" y2="42" class="g-corte" stroke="currentColor"></line>
<line x1="7.49%" y1="32" x2="21.89%" y2="32" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="7.49%" y1="27" x2="7.49%" y2="37" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="21.89%" y1="27" x2="21.89%" y2="37" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="14.86%" cy="32" r="6" class="g-ponto g-ref"></circle>
<text x="0" y="68" class="g-nome" text-anchor="start">Aquecimento + cosseno, sem. 42</text>
<text x="100%" y="68" class="g-valor" text-anchor="end">+0,0138</text>
<line x1="0" y1="86" x2="100%" y2="86" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="76" x2="39.71%" y2="96" class="g-corte" stroke="currentColor"></line>
<line x1="57.37%" y1="86" x2="69.20%" y2="86" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="57.37%" y1="81" x2="57.37%" y2="91" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="69.20%" y1="81" x2="69.20%" y2="91" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="63.37%" cy="86" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="122" class="g-nome" text-anchor="start">Aquecimento + cosseno, sem. 44</text>
<text x="100%" y="122" class="g-valor" text-anchor="end">+0,0189</text>
<line x1="0" y1="140" x2="100%" y2="140" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="130" x2="39.71%" y2="150" class="g-corte" stroke="currentColor"></line>
<line x1="65.43%" y1="140" x2="78.63%" y2="140" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="65.43%" y1="135" x2="65.43%" y2="145" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="78.63%" y1="135" x2="78.63%" y2="145" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="72.11%" cy="140" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="176" class="g-nome" text-anchor="start">Aquecimento + cosseno, sem. 43</text>
<text x="100%" y="176" class="g-valor" text-anchor="end">+0,0264</text>
<line x1="0" y1="194" x2="100%" y2="194" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="184" x2="39.71%" y2="204" class="g-corte" stroke="currentColor"></line>
<line x1="76.23%" y1="194" x2="94.23%" y2="194" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="76.23%" y1="189" x2="76.23%" y2="199" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="94.23%" y1="189" x2="94.23%" y2="199" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="84.97%" cy="194" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="230" class="g-nome" text-anchor="start">8 épocas em vez de 5</text>
<text x="100%" y="230" class="g-valor" text-anchor="end">−0,0034</text>
<line x1="0" y1="248" x2="100%" y2="248" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="238" x2="39.71%" y2="258" class="g-corte" stroke="currentColor"></line>
<line x1="28.74%" y1="248" x2="39.20%" y2="248" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="28.74%" y1="243" x2="28.74%" y2="253" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="39.20%" y1="243" x2="39.20%" y2="253" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="33.89%" cy="248" r="6" class="g-ponto g-ref"></circle>
<text x="0" y="284" class="g-nome" text-anchor="start">Teto de peso menor, sem. 42</text>
<text x="100%" y="284" class="g-valor" text-anchor="end">+0,0040</text>
<line x1="0" y1="302" x2="100%" y2="302" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="292" x2="39.71%" y2="312" class="g-corte" stroke="currentColor"></line>
<line x1="42.29%" y1="302" x2="51.03%" y2="302" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="42.29%" y1="297" x2="42.29%" y2="307" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="51.03%" y1="297" x2="51.03%" y2="307" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="46.57%" cy="302" r="6" class="g-ponto g-ref"></circle>
<text x="0" y="338" class="g-nome" text-anchor="start">Teto de peso menor, sem. 44</text>
<text x="100%" y="338" class="g-valor" text-anchor="end">+0,0021</text>
<line x1="0" y1="356" x2="100%" y2="356" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="346" x2="39.71%" y2="366" class="g-corte" stroke="currentColor"></line>
<line x1="39.20%" y1="356" x2="47.09%" y2="356" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="39.20%" y1="351" x2="39.20%" y2="361" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="47.09%" y1="351" x2="47.09%" y2="361" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="43.31%" cy="356" r="6" class="g-ponto g-ref"></circle>
<text x="0" y="392" class="g-nome" text-anchor="start">Backbone DINOv2 ViT-B</text>
<text x="100%" y="392" class="g-valor" text-anchor="end">−0,0006</text>
<line x1="0" y1="410" x2="100%" y2="410" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="400" x2="39.71%" y2="420" class="g-corte" stroke="currentColor"></line>
<line x1="33.37%" y1="410" x2="44.17%" y2="410" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="33.37%" y1="405" x2="33.37%" y2="415" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="44.17%" y1="405" x2="44.17%" y2="415" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="38.69%" cy="410" r="6" class="g-ponto g-ref"></circle>
<text x="0" y="446" class="g-nome" text-anchor="start">448 px como última etapa</text>
<text x="100%" y="446" class="g-valor" text-anchor="end">+0,0125</text>
<line x1="0" y1="464" x2="100%" y2="464" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="454" x2="39.71%" y2="474" class="g-corte" stroke="currentColor"></line>
<line x1="55.83%" y1="464" x2="66.46%" y2="464" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="55.83%" y1="459" x2="55.83%" y2="469" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="66.46%" y1="459" x2="66.46%" y2="469" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="61.14%" cy="464" r="6" class="g-ponto g-c2"></circle>
<line x1="0" y1="490" x2="100%" y2="490" class="g-eixo" stroke="currentColor"></line>
<line x1="5.43%" y1="490" x2="5.43%" y2="495" class="g-eixo" stroke="currentColor"></line>
<text x="5.43%" y="510" class="g-nota" text-anchor="middle">−0,02</text>
<line x1="22.57%" y1="490" x2="22.57%" y2="495" class="g-eixo" stroke="currentColor"></line>
<text x="22.57%" y="510" class="g-nota" text-anchor="middle">−0,01</text>
<line x1="39.71%" y1="490" x2="39.71%" y2="495" class="g-eixo" stroke="currentColor"></line>
<text x="39.71%" y="510" class="g-nota" text-anchor="middle">0</text>
<line x1="56.86%" y1="490" x2="56.86%" y2="495" class="g-eixo" stroke="currentColor"></line>
<text x="56.86%" y="510" class="g-nota" text-anchor="middle">+0,01</text>
<line x1="74.00%" y1="490" x2="74.00%" y2="495" class="g-eixo" stroke="currentColor"></line>
<text x="74.00%" y="510" class="g-nota" text-anchor="middle">+0,02</text>
<line x1="91.14%" y1="490" x2="91.14%" y2="495" class="g-eixo" stroke="currentColor"></line>
<text x="91.14%" y="510" class="g-nota" text-anchor="middle">+0,03</text>
</svg>
<p class="grafico-nota"><span>NIH ChestX-ray14 · teste próprio, 15.787 imagens · só agregados</span><span>▛ não é um dispositivo médico</span></p>
</figure>
<!-- /grafico -->

Dois intervalos nesse gráfico excluem o zero sem contar como ganho nem como perda. O intervalo cobre
quais pacientes estão no teste. Ele não cobre quanto uma rodada se mexe quando só a semente muda, e
por isso as regras também pedem um tamanho mínimo.

<!-- grafico:0010-two-paths -->
<figure class="grafico">
<figcaption><strong>Os mesmos 448 pixels, dois resultados</strong><span>mudança no AUROC por achado, IC 95%, cada caminho contra o próprio controle a 224 px</span></figcaption>
<svg role="img" aria-label="Mudança no AUROC do teste por achado, 448 pixels desde o início e 448 pixels como última etapa: Nódulo −0,038 / +0,042; Massa −0,022 / +0,012; Pneumotórax −0,004 / +0,012; Edema −0,006 / +0,009; Consolidação −0,004 / +0,005; Cardiomegalia −0,017 / +0,004; Derrame −0,009 / +0,003." width="100%" height="574" fill="currentColor">
<circle cx="7" cy="10" r="6" class="g-ponto g-ref"></circle>
<text x="22" y="14" class="g-nota" text-anchor="start">448 px desde o início (contra a v1)</text>
<circle cx="7" cy="32" r="6" class="g-ponto g-c2"></circle>
<text x="22" y="36" class="g-nota" text-anchor="start">448 px no fim (contra o mesmo a 224)</text>
<text x="0" y="70" class="g-nome" text-anchor="start">Nódulo</text>
<text x="100%" y="70" class="g-valor" text-anchor="end">−0,038 / +0,042</text>
<line x1="50.00%" y1="78" x2="50.00%" y2="114" class="g-corte" stroke="currentColor"></line>
<line x1="0" y1="87" x2="100%" y2="87" class="g-trilho" stroke="currentColor"></line>
<line x1="4.48%" y1="87" x2="32.21%" y2="87" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="4.48%" y1="82" x2="4.48%" y2="92" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="32.21%" y1="82" x2="32.21%" y2="92" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="18.34%" cy="87" r="6" class="g-ponto g-ref"></circle>
<line x1="0" y1="105" x2="100%" y2="105" class="g-trilho" stroke="currentColor"></line>
<line x1="75.16%" y1="105" x2="93.78%" y2="105" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="75.16%" y1="100" x2="75.16%" y2="110" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="93.78%" y1="100" x2="93.78%" y2="110" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="84.62%" cy="105" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="140" class="g-nome" text-anchor="start">Massa</text>
<text x="100%" y="140" class="g-valor" text-anchor="end">−0,022 / +0,012</text>
<line x1="50.00%" y1="148" x2="50.00%" y2="184" class="g-corte" stroke="currentColor"></line>
<line x1="0" y1="157" x2="100%" y2="157" class="g-trilho" stroke="currentColor"></line>
<line x1="20.04%" y1="157" x2="42.30%" y2="157" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="20.04%" y1="152" x2="20.04%" y2="162" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="42.30%" y1="152" x2="42.30%" y2="162" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="31.42%" cy="157" r="6" class="g-ponto g-ref"></circle>
<line x1="0" y1="175" x2="100%" y2="175" class="g-trilho" stroke="currentColor"></line>
<line x1="52.90%" y1="175" x2="67.88%" y2="175" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="52.90%" y1="170" x2="52.90%" y2="180" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="67.88%" y1="170" x2="67.88%" y2="180" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="60.33%" cy="175" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="210" class="g-nome" text-anchor="start">Pneumotórax</text>
<text x="100%" y="210" class="g-valor" text-anchor="end">−0,004 / +0,012</text>
<line x1="50.00%" y1="218" x2="50.00%" y2="254" class="g-corte" stroke="currentColor"></line>
<line x1="0" y1="227" x2="100%" y2="227" class="g-trilho" stroke="currentColor"></line>
<line x1="39.49%" y1="227" x2="53.56%" y2="227" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="39.49%" y1="222" x2="39.49%" y2="232" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="53.56%" y1="222" x2="53.56%" y2="232" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="46.35%" cy="227" r="6" class="g-ponto g-ref"></circle>
<line x1="0" y1="245" x2="100%" y2="245" class="g-trilho" stroke="currentColor"></line>
<line x1="52.81%" y1="245" x2="66.47%" y2="245" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="52.81%" y1="240" x2="52.81%" y2="250" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="66.47%" y1="240" x2="66.47%" y2="250" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="59.62%" cy="245" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="280" class="g-nome" text-anchor="start">Edema</text>
<text x="100%" y="280" class="g-valor" text-anchor="end">−0,006 / +0,009</text>
<line x1="50.00%" y1="288" x2="50.00%" y2="324" class="g-corte" stroke="currentColor"></line>
<line x1="0" y1="297" x2="100%" y2="297" class="g-trilho" stroke="currentColor"></line>
<line x1="37.26%" y1="297" x2="51.90%" y2="297" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="37.26%" y1="292" x2="37.26%" y2="302" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="51.90%" y1="292" x2="51.90%" y2="302" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="44.64%" cy="297" r="6" class="g-ponto g-ref"></circle>
<line x1="0" y1="315" x2="100%" y2="315" class="g-trilho" stroke="currentColor"></line>
<line x1="51.57%" y1="315" x2="63.24%" y2="315" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="51.57%" y1="310" x2="51.57%" y2="320" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="63.24%" y1="310" x2="63.24%" y2="320" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="57.53%" cy="315" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="350" class="g-nome" text-anchor="start">Consolidação</text>
<text x="100%" y="350" class="g-valor" text-anchor="end">−0,004 / +0,005</text>
<line x1="50.00%" y1="358" x2="50.00%" y2="394" class="g-corte" stroke="currentColor"></line>
<line x1="0" y1="367" x2="100%" y2="367" class="g-trilho" stroke="currentColor"></line>
<line x1="40.32%" y1="367" x2="53.64%" y2="367" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="40.32%" y1="362" x2="40.32%" y2="372" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="53.64%" y1="362" x2="53.64%" y2="372" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="46.84%" cy="367" r="6" class="g-ponto g-ref"></circle>
<line x1="0" y1="385" x2="100%" y2="385" class="g-trilho" stroke="currentColor"></line>
<line x1="48.51%" y1="385" x2="59.60%" y2="385" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="48.51%" y1="380" x2="48.51%" y2="390" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="59.60%" y1="380" x2="59.60%" y2="390" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="54.49%" cy="385" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="420" class="g-nome" text-anchor="start">Cardiomegalia</text>
<text x="100%" y="420" class="g-valor" text-anchor="end">−0,017 / +0,004</text>
<line x1="50.00%" y1="428" x2="50.00%" y2="464" class="g-corte" stroke="currentColor"></line>
<line x1="0" y1="437" x2="100%" y2="437" class="g-trilho" stroke="currentColor"></line>
<line x1="26.33%" y1="437" x2="45.61%" y2="437" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="26.33%" y1="432" x2="26.33%" y2="442" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="45.61%" y1="432" x2="45.61%" y2="442" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="36.15%" cy="437" r="6" class="g-ponto g-ref"></circle>
<line x1="0" y1="455" x2="100%" y2="455" class="g-trilho" stroke="currentColor"></line>
<line x1="47.85%" y1="455" x2="59.60%" y2="455" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="47.85%" y1="450" x2="47.85%" y2="460" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="59.60%" y1="450" x2="59.60%" y2="460" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="53.59%" cy="455" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="490" class="g-nome" text-anchor="start">Derrame</text>
<text x="100%" y="490" class="g-valor" text-anchor="end">−0,009 / +0,003</text>
<line x1="50.00%" y1="498" x2="50.00%" y2="534" class="g-corte" stroke="currentColor"></line>
<line x1="0" y1="507" x2="100%" y2="507" class="g-trilho" stroke="currentColor"></line>
<line x1="38.33%" y1="507" x2="45.86%" y2="507" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="38.33%" y1="502" x2="38.33%" y2="512" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="45.86%" y1="502" x2="45.86%" y2="512" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="42.31%" cy="507" r="6" class="g-ponto g-ref"></circle>
<line x1="0" y1="525" x2="100%" y2="525" class="g-trilho" stroke="currentColor"></line>
<line x1="50.33%" y1="525" x2="54.72%" y2="525" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="50.33%" y1="520" x2="50.33%" y2="530" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="54.72%" y1="520" x2="54.72%" y2="530" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="52.48%" cy="525" r="6" class="g-ponto g-c2"></circle>
<line x1="0" y1="548" x2="100%" y2="548" class="g-eixo" stroke="currentColor"></line>
<line x1="16.90%" y1="548" x2="16.90%" y2="553" class="g-eixo" stroke="currentColor"></line>
<text x="16.90%" y="568" class="g-nota" text-anchor="middle">−0,04</text>
<line x1="33.45%" y1="548" x2="33.45%" y2="553" class="g-eixo" stroke="currentColor"></line>
<text x="33.45%" y="568" class="g-nota" text-anchor="middle">−0,02</text>
<line x1="50.00%" y1="548" x2="50.00%" y2="553" class="g-eixo" stroke="currentColor"></line>
<text x="50.00%" y="568" class="g-nota" text-anchor="middle">0</text>
<line x1="66.55%" y1="548" x2="66.55%" y2="553" class="g-eixo" stroke="currentColor"></line>
<text x="66.55%" y="568" class="g-nota" text-anchor="middle">+0,02</text>
<line x1="83.10%" y1="548" x2="83.10%" y2="553" class="g-eixo" stroke="currentColor"></line>
<text x="83.10%" y="568" class="g-nota" text-anchor="middle">+0,04</text>
</svg>
<p class="grafico-nota"><span>NIH ChestX-ray14 · teste próprio, 15.787 imagens · só agregados</span><span>▛ não é um dispositivo médico</span></p>
</figure>
<!-- /grafico -->

A última etapa, a 448 contra o gêmeo a 224:

| Achado | 224 | 448 | Δ, teste próprio [IC 95%] | Δ, reserva [IC 95%] |
|---|---|---|---|---|
| **Nódulo** | 0,769 | **0,811** | **+0,042** [+0,030; +0,053] | +0,036 [+0,012; +0,060] |
| Massa | 0,834 | 0,846 | +0,012 [+0,003; +0,022] | +0,014 [−0,001; +0,031] |
| Média dos sete | 0,853 | 0,865 | +0,013 [+0,009; +0,016] | +0,013 [+0,008; +0,019] |

A regra para ganho era pelo menos +0,008 no nódulo, com o intervalo acima de zero. A massa sozinha não
passaria no próprio corte, de +0,018.

| Custo | 224 | 448 |
|---|---|---|
| Uma época de treino (RTX 5070 Ti) | cerca de 3 min | cerca de 10,5 min |
| Uma imagem em CPU de desktop, só a rede, mediana | 31 ms | 108 ms |

Configuração: NIH ChestX-ray14, 112.120 radiografias frontais, divisão por paciente. Teste próprio com
15.787 imagens de 4.466 pacientes, 939 com nódulo; reserva com 3.869 imagens de 1.036 pacientes, 196
com nódulo. ConvNeXt-Tiny, quatorze saídas, lote de 32. Intervalos de confiança por bootstrap de
pacientes, 2.000 reamostras. As primeiras rodadas foram em uma T4 do Kaggle e as últimas em uma RTX
5070 Ti local, depois que uma repetição da mesma receita ficou a 0,0012 da original. O controle em
precisão mista da semente 42 fez 0,8441; os outros dois controles da agenda rodaram em precisão
completa.

## O que eu errei

**Mudei a resolução e mantive uma receita que não aguentava a mudança.** A rodada de novembro parecia
um teste de 448 pixels. Era um teste de 448 pixels em cima de uma agenda que já danificava a rede a
224. Se eu tivesse parado ali, a conclusão seria "resolução não ajuda", com intervalo de confiança
e tudo.

**Apostei contra o resultado.** A expectativa escrita antes da última rodada era zona cinza ou
silêncio, porque os rótulos de nódulo do NIH são ruidosos e mais pixels não consertam um rótulo.

**Cerca de um terço do ganho médio é o gêmeo piorando.** Mais três épocas a 224 custaram àquele modelo
0,004 na média dos sete. No teste próprio, o ganho do nódulo não depende disso: é o mesmo +0,042
contra o modelo de partida. Na reserva, depende: contra o modelo de partida o ganho é de +0,022, e o
intervalo encosta no zero [−0,002; +0,045].

**O nódulo continua fraco onde importa.** Um achado só vira alvo se o limite inferior do intervalo
chegar a 0,75 nos dois conjuntos reservados. O nódulo agora passa no teste, com 0,811 [0,793; 0,828],
e reprova na reserva, com 0,737 [0,689; 0,784]. No limiar feito para pegar 90% dos nódulos, ele pega
89% no teste, e cerca de nove em cada dez alertas estão errados.

**O teste está se gastando.** Dezoito checkpoints já foram pontuados no mesmo teste próprio. Toda
decisão saiu de uma regra escrita antes da rodada, mas quem escolheu as rodadas tinha visto as notas
anteriores. A reserva foi lida junto todas as vezes. E a última etapa rodou em uma semente só. A
próxima afirmação sobre este modelo precisa de imagens em que nenhuma destas rodadas tocou.

**Algumas imagens estão em dois lugares.** Uma conferência pixel a pixel achou 25 grupos de imagens
idênticas no dataset, oito deles registrados em pacientes diferentes. Quatro das 15.787 imagens do
teste têm cópia no treino. É pouco para mexer nestes números, e vale igual para todas as rodadas, mas
a divisão por paciente não pegou.

## Próximos passos

1. Validação interna e externa. Tudo acima é um único dataset público, com rótulos ruidosos, e o
   teste dele já foi lido muitas vezes. Os próximos números devem vir de imagens em que nenhuma
   destas rodadas tocou, primeiro da mesma origem e depois de outra.
2. Uma segunda semente da etapa a 448, se um dia o nódulo for mostrado a alguém.

---

*O Findings é um projeto de pesquisa e portfólio. Não é um dispositivo médico, não foi
liberado por nenhum órgão regulador e não deve ser usado no cuidado de pacientes. Toda
saída leva, por projeto, um aviso de revisão humana.*
