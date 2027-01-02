---
layout: "post"
title: "Conheça o Colles"
date: "2027-01-01"
numero: "0011"
resumo: "O Findings tem uma nova linha de modelo. O Colles lê uma radiografia de punho, diz se há fratura e desenha uma caixa onde acha que ela está. Foi treinado só com imagens públicas de crianças e adolescentes de um único hospital. Em pacientes de teste que nunca tinha visto, no…"
permalink: "/pt/2027/01/01/0011-meet-colles/"
tag: "new model"
model: "Colles v1"
commit: "b15cfcd"
model_key: "colles"
arte_ascii: ".----.   .---.   .-.     .-.     .----.   .----.\n| }`-'  / {-. \\  } |     } |     } |__}  { {__-`\n| },-.  \\ '-} /  } '--.  } '--.  } '__}  .-._} }\n`----'   `---'   `----'  `----'  `----'  `----'"
---

## Em resumo

O Findings tem uma nova linha de modelo. O **Colles** lê uma radiografia de punho, diz se há fratura e
desenha uma caixa onde acha que ela está. Foi treinado só com imagens públicas de crianças e adolescentes
de um único hospital. Em pacientes de teste que nunca tinha visto, no primeiro exame, sem gesso e sem
metal, pegou 94% dos estudos com fratura e liberou corretamente 87% dos que não tinham. Quando pegou a fratura, ao menos uma caixa estava no lugar
certo em 98,6% das vezes. As duas etapas passaram em metas escritas antes do treino. Nada disso diz ainda
alguma coisa sobre adultos ou sobre outro hospital.

## O que mudou

### O nome

Abraham Colles foi um cirurgião de Dublin que descreveu a fratura do rádio distal em 1814, oito décadas
antes de alguém poder vê-la em uma radiografia. O nome ficou na lesão. A fratura de Colles clássica é
sobretudo de adultos mais velhos, e esta primeira versão só viu pacientes de até 19 anos. O nome diz para
onde a linha deve ir, não o que a v1 sabe fazer.

### Os dados

O GRAZPEDWRI-DX é uma coleção pública de 20.327 radiografias de punho de 6.091 pacientes jovens, feitas em
Graz, na Áustria, entre 2008 e 2018. As fraturas já tinham sido marcadas com caixas por pessoas, então
ninguém deste projeto desenhou nada. Dividi por paciente: 60% para treinar, 20% para escolher, 20% para
testar.

Boa parte do trabalho foi decidir quais exames deveriam contar. Gesso, placa de metal ou consulta de
controle entregam a fratura sem que o modelo precise vê-la. O modelo treina com tudo, mas o veredito sai
só dos **primeiros exames, sem gesso e sem metal**. Sobraram 1.113 estudos no teste: 524 com fratura e 589
sem.

### Uma parte decide, a outra aponta

<pre aria-label="Desenho esquemático dos dois ossos do antebraço no punho, com uma linha irregular na ponta do maior e um retângulo em volta dela" role="img" style="width:max-content;max-width:100%;margin-inline:auto;line-height:1.1;font-size:12px">
···········#+:::+#··········+::+········
···········#+:::+#··········+::+········
···········#+:::+#··········+::+········
···········#+:::+#··········+::+········
···········#+:::+#··········+::+········
···········#+:::+#··········+::+········
·····<span style="color:var(--achado)">┌──────────────────┐</span>···+::+········
·····<span style="color:var(--achado)">│</span>·····#+:::+#······<span style="color:var(--achado)">│</span>···+::+········
·····<span style="color:var(--achado)">│</span>···· #+:: +##·····<span style="color:var(--achado)">│</span>···+::+········
·····<span style="color:var(--achado)">│</span>····  +:   +#·····<span style="color:var(--achado)">│</span>···+::+········
·····<span style="color:var(--achado)">│</span>·····   :::   #···<span style="color:var(--achado)">│</span>···+::+········
·····<span style="color:var(--achado)">│</span>·····# +:::: ##···<span style="color:var(--achado)">│</span>···+::+········
·····<span style="color:var(--achado)">│</span>·····#+:::::++#···<span style="color:var(--achado)">│</span>··#+::+#·······
·····<span style="color:var(--achado)">└──────────────────┘</span>··#+::+#·······
··········#++::::::+##·····#+::+#·······
·········##++::::::++##····#+::+#·······
·········##++::::::++##·················
········································
·········++:++··++::++··+:::+···········
········+:::::+·+::::+·+:::::+··········
·········++:++··++::++··+++++···········
····························++··········
·······+::::+·+:::+·++::+·+::::+········
·······+::::+·+:::+·+::::++::::+········
·········++····+++···+++················
······::····#:#···#:#···#:#···#:#·······
······::····#:#···#:#···#:#···#:#·······
</pre>

*Como é a saída, em caracteres. É um desenho, não uma radiografia nem um resultado do modelo.*

O Colles são duas redes com funções separadas. Um classificador (ConvNeXt-Tiny) olha todas as imagens do
estudo e decide: tem fratura ou não. Só quando ele diz que sim, um detector (FCOS, montado sobre o mesmo
encoder) desenha as caixas. O detector não pode mudar a decisão. Se não achar nada, a saída é "fratura
provável, região não localizada".

As licenças tiraram os atalhos de sempre. O YOLO da Ultralytics é AGPL, e os termos comerciais dos pesos
pré-treinados no COCO não são claros, então as camadas próprias do detector começaram do zero.

## Números

Antes de treinar cada etapa, commitei um arquivo com as metas e o que cada resultado significaria. Para
passar, o limite inferior do intervalo de 95% tinha de superar o corte, não só o valor medido.

<!-- grafico:0011-targets -->
<figure class="grafico">
<figcaption><strong>Cinco metas, fixadas antes do treino</strong><span>resultado no teste com IC 95%; a linha vertical é o corte que o intervalo inteiro tinha de superar</span></figcaption>
<svg role="img" aria-label="Resultados no teste com intervalos de confiança de 95% e o corte pré-registrado do limite inferior: Classificador · AUROC 0,971 (0,960–0,979), corte 0,90; Classificador · fraturas pegas 94,1% (91,9%–96,0%), corte 85%; Classificador · normais liberados 86,8% (83,9%–89,5%), corte 70%; Detector · região certa 98,6% (97,5%–99,6%), corte 90%; Detector · caixas certas 92,2% (90,5%–93,8%), corte 80%." width="100%" height="372" fill="currentColor">
<text x="0" y="14" class="g-nome" text-anchor="start">Classificador · AUROC</text>
<text x="100%" y="14" class="g-valor" text-anchor="end">0,971</text>
<line x1="0" y1="32" x2="100%" y2="32" class="g-trilho" stroke="currentColor"></line>
<line x1="68.00%" y1="22" x2="68.00%" y2="42" class="g-corte" stroke="currentColor"></line>
<line x1="86.00%" y1="32" x2="91.70%" y2="32" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="86.00%" y1="27" x2="86.00%" y2="37" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="91.70%" y1="27" x2="91.70%" y2="37" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="89.30%" cy="32" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="57" class="g-nota" text-anchor="start">IC 95% 0,960–0,979 · corte 0,90</text>
<text x="0" y="90" class="g-nome" text-anchor="start">Classificador · fraturas pegas</text>
<text x="100%" y="90" class="g-valor" text-anchor="end">94,1%</text>
<line x1="0" y1="108" x2="100%" y2="108" class="g-trilho" stroke="currentColor"></line>
<line x1="53.00%" y1="98" x2="53.00%" y2="118" class="g-corte" stroke="currentColor"></line>
<line x1="73.70%" y1="108" x2="86.00%" y2="108" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="73.70%" y1="103" x2="73.70%" y2="113" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="86.00%" y1="103" x2="86.00%" y2="113" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="80.30%" cy="108" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="133" class="g-nota" text-anchor="start">IC 95% 91,9%–96,0% · corte 85%</text>
<text x="0" y="166" class="g-nome" text-anchor="start">Classificador · normais liberados</text>
<text x="100%" y="166" class="g-valor" text-anchor="end">86,8%</text>
<line x1="0" y1="184" x2="100%" y2="184" class="g-trilho" stroke="currentColor"></line>
<line x1="8.00%" y1="174" x2="8.00%" y2="194" class="g-corte" stroke="currentColor"></line>
<line x1="49.70%" y1="184" x2="66.50%" y2="184" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="49.70%" y1="179" x2="49.70%" y2="189" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="66.50%" y1="179" x2="66.50%" y2="189" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="58.40%" cy="184" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="209" class="g-nota" text-anchor="start">IC 95% 83,9%–89,5% · corte 70%</text>
<text x="0" y="242" class="g-nome" text-anchor="start">Detector · região certa</text>
<text x="100%" y="242" class="g-valor" text-anchor="end">98,6%</text>
<line x1="0" y1="260" x2="100%" y2="260" class="g-trilho" stroke="currentColor"></line>
<line x1="68.00%" y1="250" x2="68.00%" y2="270" class="g-corte" stroke="currentColor"></line>
<line x1="90.50%" y1="260" x2="96.80%" y2="260" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="90.50%" y1="255" x2="90.50%" y2="265" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="96.80%" y1="255" x2="96.80%" y2="265" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="93.80%" cy="260" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="285" class="g-nota" text-anchor="start">IC 95% 97,5%–99,6% · corte 90%</text>
<text x="0" y="318" class="g-nome" text-anchor="start">Detector · caixas certas</text>
<text x="100%" y="318" class="g-valor" text-anchor="end">92,2%</text>
<line x1="0" y1="336" x2="100%" y2="336" class="g-trilho" stroke="currentColor"></line>
<line x1="38.00%" y1="326" x2="38.00%" y2="346" class="g-corte" stroke="currentColor"></line>
<line x1="69.50%" y1="336" x2="79.40%" y2="336" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="69.50%" y1="331" x2="69.50%" y2="341" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="79.40%" y1="331" x2="79.40%" y2="341" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="74.60%" cy="336" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="361" class="g-nota" text-anchor="start">IC 95% 90,5%–93,8% · corte 80%</text>
</svg>
<p class="grafico-nota"><span>GRAZPEDWRI-DX · teste, primeiro exame, sem gesso e sem metal · só agregados</span><span>▛ não é um dispositivo médico</span></p>
</figure>
<!-- /grafico -->

Uma caixa conta como certa quando se sobrepõe à caixa de referência com IoU de pelo menos 0,30. Parece
frouxo, então há duas conferências ao lado. Com 0,50, a região certa cai só de 98,6% para 98,2%. E uma
caixa fixa, sempre no melhor lugar achado no treino, faz 32,3%. Para dar escala, os autores do dataset
relatam sobreposição média de 0,70 entre os próprios leitores.

De ponta a ponta, é isto que acontece com os 524 estudos com fratura:

<!-- grafico:0011-path -->
<figure class="grafico">
<figcaption><strong>Da fratura à caixa</strong><span>estudos do teste com fratura que passam por cada etapa</span></figcaption>
<svg role="img" aria-label="Dos 524 estudos do teste com fratura, 493 (94,1%) são chamados positivos e 486 (92,7%) também recebem uma caixa no lugar certo." width="100%" height="160" fill="currentColor">
<defs><pattern id="g-hachura" width="6" height="6" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><line x1="0" y1="0" x2="0" y2="6" class="g-risco" stroke="currentColor"></line></pattern></defs>
<text x="0" y="14" class="g-nome" text-anchor="start">Com fratura</text>
<text x="100%" y="14" class="g-valor" text-anchor="end">524</text>
<line x1="0" y1="32" x2="100%" y2="32" class="g-trilho" stroke="currentColor"></line>
<rect x="0" y="23" width="100.00%" height="18" class="g-barra g-p1"></rect>
<text x="0" y="70" class="g-nome" text-anchor="start">Chamados positivos</text>
<text x="100%" y="70" class="g-valor" text-anchor="end">493 · 94,1%</text>
<line x1="0" y1="88" x2="100%" y2="88" class="g-trilho" stroke="currentColor"></line>
<rect x="0" y="79" width="94.08%" height="18" class="g-barra g-p1"></rect>
<text x="0" y="126" class="g-nome" text-anchor="start">E com caixa no lugar certo</text>
<text x="100%" y="126" class="g-valor" text-anchor="end">486 · 92,7%</text>
<line x1="0" y1="144" x2="100%" y2="144" class="g-trilho" stroke="currentColor"></line>
<rect x="0" y="135" width="92.75%" height="18" class="g-barra g-c2"></rect>
</svg>
<p class="grafico-nota"><span>GRAZPEDWRI-DX · teste, primeiro exame, sem gesso e sem metal · só agregados</span><span>▛ não é um dispositivo médico</span></p>
</figure>
<!-- /grafico -->

A maior parte do que se perde é perdida pelo classificador, que deixa passar 31. O detector erra o lugar em
mais 7: 4 sem caixa nenhuma e 3 só com caixas no lugar errado.

| Semente | Região certa | Caixas certas |
|---|---|---|
| **42** (escolhida antes do treino) | 98,6% | 92,2% |
| 43 | 98,4% | 89,3% |
| 44 | 98,0% | 86,7% |

Configuração: imagens de 448 px, 15 épocas por rede, três sementes, uma RTX 5070 Ti. O treino do detector
levou cerca de 35 minutos por semente. Intervalos por bootstrap de paciente, 2.000 reamostras.
Classificador e detector juntos levam 0,93 s por estudo em uma CPU de desktop e 0,06 s na GPU, a partir de
imagens já reduzidas.

## O que eu errei

**Escrevi que as caixas do teste nunca tinham sido abertas, e não era bem verdade.** Uma checagem do começo
tinha lido esses arquivos para confirmar quais imagens tinham caixa de fratura, sim ou não. Ela nunca usou
as posições. Corrigi a frase antes de commitar as regras.

**O mesmo teste respondeu a duas perguntas.** Primeiro avaliei nele o classificador, depois o detector. O
segundo conjunto de regras foi escrito já sabendo quantas fraturas o classificador tinha pegado. As
posições das caixas ainda não tinham sido usadas, mas este teste já não é novo.

**Eu não citaria 92% para as caixas.** A semente 42 foi fixada de antemão e, além disso, saiu a mais
sortuda das três. Algo perto de 90% é uma expectativa mais justa.

**Uma caixa certa não é toda fratura.** "Região certa" pede um único acerto por estudo. Em 61 dos 493
estudos, ao menos uma fratura anotada ficou sem caixa. Uma tela que mostre essas caixas não pode sugerir
que elas são tudo o que existe.

**Alarme falso também ganha caixa.** O classificador chamou de positivos 78 estudos sem fratura. Em 37 das
150 imagens deles, o detector desenhou ao menos uma caixa, e todas essas estão erradas.

**As probabilidades exageram no meio da escala.** Onde o classificador diz 57%, em média, havia fratura em
47% das vezes.

**Um hospital, uma faixa de idade.** Treino e teste vêm do mesmo lugar, então um atalho ligado ao aparelho
ou à rotina de lá ajudaria nos dois e continuaria invisível. E nada aqui mede se a caixa ajuda ou distrai
quem lê o exame.

## Próximos passos

1. Pôr a caixa em um protótipo de tela, com revisão humana, e ver como ela funciona na prática.
2. Testar em imagens de outro hospital, sem mudar nada no modelo.
3. Adultos, com dados, teste e regras próprios. Até lá, o Colles v1 é um modelo para crianças e
   adolescentes, seja o que for que o nome sugira.

Dados: Nagy et al., [GRAZPEDWRI-DX](https://doi.org/10.1038/s41597-022-01328-z), *Scientific Data*, 2022,
CC BY 4.0. As imagens foram reduzidas e convertidas para 8 bits para o treino.

---

*O Findings é um projeto de pesquisa e portfólio. Não é um dispositivo médico, não foi
liberado por nenhum órgão regulador e não deve ser usado no cuidado de pacientes. Toda
saída leva, por projeto, um aviso de revisão humana.*
