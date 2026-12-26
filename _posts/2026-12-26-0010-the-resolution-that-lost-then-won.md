---
layout: "post"
title: "The resolution that lost, then won"
date: "2026-12-26"
numero: "0010"
resumo: "Abreu, the chest radiograph model, was weak on nodules, and the obvious suspect was resolution: it reads images shrunk to 224 pixels. In November I trained it at 448 from the start and every one of the seven main findings got worse, nodule most of all. In December the same…"
tag: "model update"
model: "Abreu R3"
commit: "8572bbb"
model_key: "abreu"
---

## The short version

Abreu, the chest radiograph model, was weak on nodules, and the obvious suspect was
resolution: it reads images shrunk to 224 pixels. In November I trained it at 448 from the
start and every one of the seven main findings got worse, nodule most of all. In December
the same 448 pixels, used only as a short last step on a model that had already converged,
raised nodule AUROC from 0.769 to 0.811 (+0.042, 95% CI +0.030 to +0.053). In between, other
rounds showed that the training schedule mattered more than a network three times larger.
Nodule is better, and by the project's own rule it is still not good enough.

## What changed

Entry 0007 ended with a promise: the rounds after v1 would get their own entry. This is it.
Everything here uses the public NIH ChestX-ray14 images, with the same patients in the same
splits as v1. Each round had a written rule before it ran, and each is read against its own
control on the same images.

### Why resolution was the suspect

<pre aria-label="Synthetic drawing of the same 8 millimetre round spot sampled on two grids: a few coarse blocks at 224 pixels, a recognisable disc at 448 pixels" role="img" style="width:max-content;max-width:100%;margin-inline:auto;line-height:1.15;font-size:12px">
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

*The same synthetic round spot, 8 mm across, on two grids. If the film is 40 cm wide, the spot
is about 4.5 pixels wide at 224 and 9 at 448. This is a drawing, not a radiograph.*

A pleural effusion is large and survives being shrunk. A small nodule barely does. In v1,
nodule was the weakest of the seven findings, at 0.746 on the test set and 0.692 on the reserve.

### Round one: 448 from the start, and a clear loss

Abreu v2 kept v1's recipe, doubled the image side and trained for eight epochs instead of
five. The mean of the seven findings fell by 0.0145 against v1. Nodule and mass, the two
findings that should have gained the most, lost the most: −0.038 and −0.022.

The learning curve said why this was not a verdict on resolution. After one epoch v2 was at
0.678 on validation, where v1 had been at 0.812, and it was still climbing when it stopped. The
pretrained network had been knocked over at the start and spent the rest of the run getting up.

### The schedule was the real problem

A second and a third seed of v1 had shown the same symptom at 224 pixels. With nothing changed
but the random seed, the first epoch ended at 0.812, 0.762 or 0.714. The recipe used a constant
learning rate, at full strength from the first batch.

The fix is standard: raise the rate gradually over the first epoch, then let it fall along a
cosine. It won on all three seeds, and it also brought them together:

| Mean AUROC of the seven, own test | Seed 42 | Seed 44 | Seed 43 | Spread |
|---|---|---|---|---|
| Constant rate | 0.8465 | 0.8404 | 0.8306 | 0.016 |
| Warmup + cosine | 0.8579 | 0.8593 | 0.8570 | 0.002 |

A smaller spread is worth as much as the gain. With seeds 0.016 apart, a real improvement of
0.01 cannot be told from luck.

### Three ideas that changed nothing

- **More epochs.** Eight instead of five, under the same cosine: −0.0034. After epoch five
  the training loss kept falling while validation got worse.
- **A lower cap on the class weights.** Rare findings count for more in the loss, up to 100
  times. Capping that at 10 gave +0.0040 and +0.0021 on two seeds. The average, +0.0030, is
  below the +0.0056 the rule asked for, so the cap stays at 100.
- **A bigger network.** DINOv2 ViT-B has 85.7 million parameters against 27.8 million for
  ConvNeXt-Tiny. The difference was −0.0006, and it takes three times as long per image on
  a CPU. The small one stays.

### Round two: 448 as the last step

The final round asked a narrower question. Take the model that has already converged at 224
and train it for three more short epochs, at a low learning rate, with 448-pixel images. A twin
gets exactly the same three epochs at 224. The only difference between the two is resolution, so
whatever separates them can be charged to it.

## Numbers

<!-- grafico:0010-rounds -->
<figure class="grafico">
<figcaption><strong>Six ideas, two kept</strong><span>change in mean AUROC of the seven findings, each run against its own control, 95% CI; <b style="color:var(--achado);font-weight:inherit">terracotta</b> entered the recipe</span></figcaption>
<svg role="img" aria-label="Change in mean test AUROC against each run&#x27;s own control, with 95% confidence intervals: 448 px from the start −0.0145 (−0.0188, −0.0104); Warmup + cosine, seed 42 +0.0138 (+0.0103, +0.0172); Warmup + cosine, seed 44 +0.0189 (+0.0150, +0.0227); Warmup + cosine, seed 43 +0.0264 (+0.0213, +0.0318); 8 epochs instead of 5 −0.0034 (−0.0064, −0.0003); Lower weight cap, seed 42 +0.0040 (+0.0015, +0.0066); Lower weight cap, seed 44 +0.0021 (−0.0003, +0.0043); DINOv2 ViT-B backbone −0.0006 (−0.0037, +0.0026); 448 px as a last step +0.0125 (+0.0094, +0.0156)." width="100%" height="516" fill="currentColor">
<text x="0" y="14" class="g-nome" text-anchor="start">448 px from the start</text>
<text x="100%" y="14" class="g-valor" text-anchor="end">−0.0145</text>
<line x1="0" y1="32" x2="100%" y2="32" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="22" x2="39.71%" y2="42" class="g-corte" stroke="currentColor"></line>
<line x1="7.49%" y1="32" x2="21.89%" y2="32" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="7.49%" y1="27" x2="7.49%" y2="37" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="21.89%" y1="27" x2="21.89%" y2="37" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="14.86%" cy="32" r="6" class="g-ponto g-ref"></circle>
<text x="0" y="68" class="g-nome" text-anchor="start">Warmup + cosine, seed 42</text>
<text x="100%" y="68" class="g-valor" text-anchor="end">+0.0138</text>
<line x1="0" y1="86" x2="100%" y2="86" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="76" x2="39.71%" y2="96" class="g-corte" stroke="currentColor"></line>
<line x1="57.37%" y1="86" x2="69.20%" y2="86" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="57.37%" y1="81" x2="57.37%" y2="91" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="69.20%" y1="81" x2="69.20%" y2="91" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="63.37%" cy="86" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="122" class="g-nome" text-anchor="start">Warmup + cosine, seed 44</text>
<text x="100%" y="122" class="g-valor" text-anchor="end">+0.0189</text>
<line x1="0" y1="140" x2="100%" y2="140" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="130" x2="39.71%" y2="150" class="g-corte" stroke="currentColor"></line>
<line x1="65.43%" y1="140" x2="78.63%" y2="140" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="65.43%" y1="135" x2="65.43%" y2="145" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="78.63%" y1="135" x2="78.63%" y2="145" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="72.11%" cy="140" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="176" class="g-nome" text-anchor="start">Warmup + cosine, seed 43</text>
<text x="100%" y="176" class="g-valor" text-anchor="end">+0.0264</text>
<line x1="0" y1="194" x2="100%" y2="194" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="184" x2="39.71%" y2="204" class="g-corte" stroke="currentColor"></line>
<line x1="76.23%" y1="194" x2="94.23%" y2="194" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="76.23%" y1="189" x2="76.23%" y2="199" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="94.23%" y1="189" x2="94.23%" y2="199" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="84.97%" cy="194" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="230" class="g-nome" text-anchor="start">8 epochs instead of 5</text>
<text x="100%" y="230" class="g-valor" text-anchor="end">−0.0034</text>
<line x1="0" y1="248" x2="100%" y2="248" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="238" x2="39.71%" y2="258" class="g-corte" stroke="currentColor"></line>
<line x1="28.74%" y1="248" x2="39.20%" y2="248" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="28.74%" y1="243" x2="28.74%" y2="253" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="39.20%" y1="243" x2="39.20%" y2="253" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="33.89%" cy="248" r="6" class="g-ponto g-ref"></circle>
<text x="0" y="284" class="g-nome" text-anchor="start">Lower weight cap, seed 42</text>
<text x="100%" y="284" class="g-valor" text-anchor="end">+0.0040</text>
<line x1="0" y1="302" x2="100%" y2="302" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="292" x2="39.71%" y2="312" class="g-corte" stroke="currentColor"></line>
<line x1="42.29%" y1="302" x2="51.03%" y2="302" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="42.29%" y1="297" x2="42.29%" y2="307" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="51.03%" y1="297" x2="51.03%" y2="307" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="46.57%" cy="302" r="6" class="g-ponto g-ref"></circle>
<text x="0" y="338" class="g-nome" text-anchor="start">Lower weight cap, seed 44</text>
<text x="100%" y="338" class="g-valor" text-anchor="end">+0.0021</text>
<line x1="0" y1="356" x2="100%" y2="356" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="346" x2="39.71%" y2="366" class="g-corte" stroke="currentColor"></line>
<line x1="39.20%" y1="356" x2="47.09%" y2="356" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="39.20%" y1="351" x2="39.20%" y2="361" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="47.09%" y1="351" x2="47.09%" y2="361" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="43.31%" cy="356" r="6" class="g-ponto g-ref"></circle>
<text x="0" y="392" class="g-nome" text-anchor="start">DINOv2 ViT-B backbone</text>
<text x="100%" y="392" class="g-valor" text-anchor="end">−0.0006</text>
<line x1="0" y1="410" x2="100%" y2="410" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="400" x2="39.71%" y2="420" class="g-corte" stroke="currentColor"></line>
<line x1="33.37%" y1="410" x2="44.17%" y2="410" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="33.37%" y1="405" x2="33.37%" y2="415" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="44.17%" y1="405" x2="44.17%" y2="415" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="38.69%" cy="410" r="6" class="g-ponto g-ref"></circle>
<text x="0" y="446" class="g-nome" text-anchor="start">448 px as a last step</text>
<text x="100%" y="446" class="g-valor" text-anchor="end">+0.0125</text>
<line x1="0" y1="464" x2="100%" y2="464" class="g-trilho" stroke="currentColor"></line>
<line x1="39.71%" y1="454" x2="39.71%" y2="474" class="g-corte" stroke="currentColor"></line>
<line x1="55.83%" y1="464" x2="66.46%" y2="464" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="55.83%" y1="459" x2="55.83%" y2="469" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="66.46%" y1="459" x2="66.46%" y2="469" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="61.14%" cy="464" r="6" class="g-ponto g-c2"></circle>
<line x1="0" y1="490" x2="100%" y2="490" class="g-eixo" stroke="currentColor"></line>
<line x1="5.43%" y1="490" x2="5.43%" y2="495" class="g-eixo" stroke="currentColor"></line>
<text x="5.43%" y="510" class="g-nota" text-anchor="middle">−0.02</text>
<line x1="22.57%" y1="490" x2="22.57%" y2="495" class="g-eixo" stroke="currentColor"></line>
<text x="22.57%" y="510" class="g-nota" text-anchor="middle">−0.01</text>
<line x1="39.71%" y1="490" x2="39.71%" y2="495" class="g-eixo" stroke="currentColor"></line>
<text x="39.71%" y="510" class="g-nota" text-anchor="middle">0</text>
<line x1="56.86%" y1="490" x2="56.86%" y2="495" class="g-eixo" stroke="currentColor"></line>
<text x="56.86%" y="510" class="g-nota" text-anchor="middle">+0.01</text>
<line x1="74.00%" y1="490" x2="74.00%" y2="495" class="g-eixo" stroke="currentColor"></line>
<text x="74.00%" y="510" class="g-nota" text-anchor="middle">+0.02</text>
<line x1="91.14%" y1="490" x2="91.14%" y2="495" class="g-eixo" stroke="currentColor"></line>
<text x="91.14%" y="510" class="g-nota" text-anchor="middle">+0.03</text>
</svg>
<p class="grafico-nota"><span>NIH ChestX-ray14 · own test set, 15,787 images · aggregates only</span><span>▛ not a medical device</span></p>
</figure>
<!-- /grafico -->

Two intervals in that chart exclude zero without counting as a win or a loss. The interval
covers which patients are in the test. It does not cover how much a run moves when
only the seed changes, so the rules ask for a minimum size as well.

<!-- grafico:0010-two-paths -->
<figure class="grafico">
<figcaption><strong>The same 448 pixels, two outcomes</strong><span>change in AUROC by finding, 95% CI, each path against its own 224 px control</span></figcaption>
<svg role="img" aria-label="Change in test AUROC by finding, 448 pixels from the start and 448 pixels as a last step: Nodule −0.038 / +0.042; Mass −0.022 / +0.012; Pneumothorax −0.004 / +0.012; Edema −0.006 / +0.009; Consolidation −0.004 / +0.005; Cardiomegaly −0.017 / +0.004; Effusion −0.009 / +0.003." width="100%" height="574" fill="currentColor">
<circle cx="7" cy="10" r="6" class="g-ponto g-ref"></circle>
<text x="22" y="14" class="g-nota" text-anchor="start">448 px from the start (vs v1)</text>
<circle cx="7" cy="32" r="6" class="g-ponto g-c2"></circle>
<text x="22" y="36" class="g-nota" text-anchor="start">448 px as a last step (vs same step at 224)</text>
<text x="0" y="70" class="g-nome" text-anchor="start">Nodule</text>
<text x="100%" y="70" class="g-valor" text-anchor="end">−0.038 / +0.042</text>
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
<text x="0" y="140" class="g-nome" text-anchor="start">Mass</text>
<text x="100%" y="140" class="g-valor" text-anchor="end">−0.022 / +0.012</text>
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
<text x="0" y="210" class="g-nome" text-anchor="start">Pneumothorax</text>
<text x="100%" y="210" class="g-valor" text-anchor="end">−0.004 / +0.012</text>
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
<text x="100%" y="280" class="g-valor" text-anchor="end">−0.006 / +0.009</text>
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
<text x="0" y="350" class="g-nome" text-anchor="start">Consolidation</text>
<text x="100%" y="350" class="g-valor" text-anchor="end">−0.004 / +0.005</text>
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
<text x="0" y="420" class="g-nome" text-anchor="start">Cardiomegaly</text>
<text x="100%" y="420" class="g-valor" text-anchor="end">−0.017 / +0.004</text>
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
<text x="0" y="490" class="g-nome" text-anchor="start">Effusion</text>
<text x="100%" y="490" class="g-valor" text-anchor="end">−0.009 / +0.003</text>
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
<text x="16.90%" y="568" class="g-nota" text-anchor="middle">−0.04</text>
<line x1="33.45%" y1="548" x2="33.45%" y2="553" class="g-eixo" stroke="currentColor"></line>
<text x="33.45%" y="568" class="g-nota" text-anchor="middle">−0.02</text>
<line x1="50.00%" y1="548" x2="50.00%" y2="553" class="g-eixo" stroke="currentColor"></line>
<text x="50.00%" y="568" class="g-nota" text-anchor="middle">0</text>
<line x1="66.55%" y1="548" x2="66.55%" y2="553" class="g-eixo" stroke="currentColor"></line>
<text x="66.55%" y="568" class="g-nota" text-anchor="middle">+0.02</text>
<line x1="83.10%" y1="548" x2="83.10%" y2="553" class="g-eixo" stroke="currentColor"></line>
<text x="83.10%" y="568" class="g-nota" text-anchor="middle">+0.04</text>
</svg>
<p class="grafico-nota"><span>NIH ChestX-ray14 · own test set, 15,787 images · aggregates only</span><span>▛ not a medical device</span></p>
</figure>
<!-- /grafico -->

The last step, at 448 against its twin at 224:

| Finding | 224 | 448 | Δ, own test [95% CI] | Δ, reserve [95% CI] |
|---|---|---|---|---|
| **Nodule** | 0.769 | **0.811** | **+0.042** [+0.030, +0.053] | +0.036 [+0.012, +0.060] |
| Mass | 0.834 | 0.846 | +0.012 [+0.003, +0.022] | +0.014 [−0.001, +0.031] |
| Mean of the seven | 0.853 | 0.865 | +0.013 [+0.009, +0.016] | +0.013 [+0.008, +0.019] |

The rule for a win was at least +0.008 on nodule with the interval above zero. Mass alone
would not have passed its own cut, +0.018.

| Cost | 224 | 448 |
|---|---|---|
| One training epoch (RTX 5070 Ti) | about 3 min | about 10.5 min |
| One image on a desktop CPU, network only, median | 31 ms | 108 ms |

Setup: NIH ChestX-ray14, 112,120 frontal radiographs, split by patient. Own test set 15,787
images from 4,466 patients, 939 with nodule; reserve 3,869 images from 1,036 patients, 196 with
nodule. ConvNeXt-Tiny, fourteen outputs, batch 32. Confidence intervals by patient bootstrap,
2,000 resamples. The first rounds ran on a Kaggle T4 and the later ones on a local RTX 5070 Ti,
after a repeat of the same recipe landed within 0.0012 of the original. The mixed-precision
control for seed 42 scored 0.8441; the other two schedule controls ran in full precision.

## What I got wrong

**I changed the resolution and kept a recipe that could not carry it.** The November run looked
like a test of 448 pixels. It was a test of 448 pixels on top of a schedule that was already
damaging the network at 224. Had I stopped there, the conclusion would have been
"resolution does not help", with a confidence interval to back it up.

**I bet against the result.** The expectation written before the last round was a grey
zone or silence, because NIH nodule labels are noisy and more pixels do not fix a label.

**About a third of the average gain is the twin getting worse.** Three more epochs at 224 cost
that model 0.004 on the mean of the seven. The nodule gain does not depend on this on the own
test, where it is the same +0.042 against the starting model. On the reserve it does: against
the starting model the gain is +0.022, and the interval touches zero [−0.002, +0.045].

**Nodule is still weak where it counts.** A finding becomes a target only if the lower end of
its interval reaches 0.75 on both held-out sets. Nodule now passes on the test, at 0.811
[0.793, 0.828], and fails on the reserve, at 0.737 [0.689, 0.784]. At the threshold meant to
catch 90% of nodules, it catches 89% on the test, and about nine in ten of its alerts are wrong.

**The test set is wearing out.** Eighteen checkpoints have now been scored on the same own test.
Every decision was made by a rule written before the run, but the rounds were chosen by someone
who had seen the previous scores. The reserve has been read alongside it every time. And the
last step ran on one seed. The next claim about this model needs images none of these rounds
has touched.

**Some images are in the wrong place twice.** A pixel-by-pixel check found 25 groups of identical
images in the dataset, eight of them filed under different patients. Four of the 15,787
test images have a copy in training. That is too few to move these numbers, and it is the same
for every round, but splitting by patient did not catch it.

## Next

1. Validation, internal and external. Everything above is one public dataset with noisy labels,
   and its test set has been read many times. The next numbers should come from images none of
   these rounds has touched, first from the same source and then from a different one.
2. A second seed of the 448 step, if nodule is ever going to be shown to anyone.

---

*Findings is a research and portfolio project. It is not a medical device, is
not cleared by any regulator, and must not be used for patient care. Every
output carries a human-review flag by design.*
