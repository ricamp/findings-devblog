---
layout: "post"
title: "Greulich, inside the readers’ disagreement"
date: "2026-12-14"
numero: "0008"
resumo: "Greulich, the bone-age model, has its first trained version, and it was trained on clinical images rather than public ones. On a sealed test of 555 hand radiographs, opened once, its estimate was 6.14 months away from the radiologist's report on average (95% CI 5.74–6.56).…"
tag: "major model update"
model: "Greulich v0"
commit: "fe7f504"
model_key: "greulich"
arte_ascii: "   __    ___    ___   _ __  __    __   __   _ __\n ,'_/   / o |  / _/  /// / / /   / / ,'_/  /// /\n/ /_n  /  ,'  / _/  / U / / /_  / / / /_  / ` /\n|__,' /_/`_\\ /___/  \\_,' /___/ /_/  |__/ /_n_/"
---

## The short version

Greulich, the bone-age model, has its first trained version, and it was trained on
clinical images rather than public ones. On a sealed test of 555 hand radiographs, opened
once, its estimate was 6.14 months away from the radiologist's report on average (95% CI
5.74–6.56). Two radiologists reading the same films disagreed by 7.43 months. So
the model lands inside the disagreement between human readers, which is the most a single
report can show. It is frozen as **Greulich v0** for internal shadow use. It does not write
reports and is not a medical device. The number comes from one clinic and one period, and
I don't yet know how well it travels beyond them.

<figure class="ilustracao">
  <img src="/assets/posts/0008-cianotipia.jpg" width="1672" height="941"
       loading="lazy" decoding="async" alt="Two overlapping blue handprints line up at the wrist and diverge at the fingertips.">
  <figcaption><span aria-hidden="true">/</span> Two readings of the same hand. Conceptual illustration.</figcaption>
</figure>

## What changed

### From a borrowed recipe to our own

Entry 0006 promised to reproduce a published model before building anything of mine. That
happened. The research track (P1) reproduced Deeplasia on the public RSNA test set at 4.35
months against the 3.87 published, inside the window fixed in advance. Then P1 was taken to
the clinic's own images, and it got worse there: 7.59 months against the reports, reading
older than the radiologist by 3.5 months on average.

That gap could mean the model fails to travel. It could also mean the ruler is noisy. A
clinic report is one radiologist's reading, so I re-read 120 of those films blind to the
report and to the model, with the child's age on screen, as the clinic reads them. My
readings differed from the reports by 7.43 months. A model cannot be expected to agree with
one reader better than a second reader does, and that number became the cut for everything
after it.

The commercial track (C2) could not reuse any of P1. The RSNA data and Deeplasia's code are
for non-commercial research, so neither the weights nor the code nor the segmenter trained
on RSNA could move across. C2 starts from scratch:

- **Images:** private images from a diagnostic imaging clinic in São Paulo, Brazil. There
  are 2,890 exams, split by patient into train, validation and a sealed test. The 120
  double-read patients sit in the test.
- **Backbone:** DINOv2 ViT-B/14, whose code and weights are Apache 2.0. A clinic-sized
  dataset gets nowhere without pretraining. The same network trained from random weights
  stalled at 28.9 months on validation, against 6.1 with DINOv2.
- **Crop:** no network finds the hand. A threshold between background and soft tissue
  draws the silhouette, a morphological closing joins the fingers, and a 10% margin goes
  around it.

### The crop failed its gate first

Before any training, I looked at 120 crops, with a rule written in advance that more than
three bad crops fails the gate. The first version cut off the tips of the fingers on almost
every film. It thresholded at the level of bone, so the distal phalanges came out as loose
islands, and the box stopped before them. That failure is cheap to see by eye and expensive
to find from a loss curve. The fix thresholds a quarter of the way from background to bone,
which catches the soft tissue of the whole hand. It went through a second gate on 120 new
crops with zero bad ones. The change was written down as a dated deviation before any model
saw an image.

### v0: frozen, and allowed to say no

The model is the average of two seeds, and the weights are frozen with checksums that are
verified at every load. Around them is a thin layer that does two things the training run
never needed:

- **It refuses images that do not look like what it was trained on:** too small, nearly
  blank, or with a silhouette that is not hand-shaped. The limits come from the training
  images, and they reject 2 of 1,986 training images and none of the 349 in validation.
- **It flags outputs it should not be trusted on:** ages outside the 15–228 month range it
  was trained on, and cases where the two seeds disagree by more than 10 months.

Every output carries the same line: a suggestion for a radiologist to review, not a
report.

## Numbers

<!-- grafico:0008-readers-ladder -->
<figure class="grafico">
<figcaption><strong>Inside the readers’ disagreement</strong><span>mean absolute difference from the report, in months; lower is better</span></figcaption>
<svg role="img" aria-label="Mean absolute difference from the report, in months, with 95% confidence intervals: radiologist versus radiologist 7.43 (6.08 to 8.85, n = 120); the public-data research model P1 7.50 on the same 555-exam test; Greulich C2 6.14 (5.74 to 6.56), left of the pre-registered cut at 7.4." width="100%" height="300" fill="currentColor">
<text x="0" y="14" class="g-nome" text-anchor="start">Radiologist vs radiologist</text>
<text x="100%" y="14" class="g-valor" text-anchor="end">7.43</text>
<line x1="0" y1="36" x2="100%" y2="36" class="g-trilho" stroke="currentColor"></line>
<line x1="59.60%" y1="25" x2="59.60%" y2="47" class="g-corte" stroke="currentColor"></line>
<line x1="27.92%" y1="36" x2="94.40%" y2="36" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="27.92%" y1="31" x2="27.92%" y2="41" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="94.40%" y1="31" x2="94.40%" y2="41" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="60.32%" cy="36" r="6" class="g-ponto g-ref"></circle>
<text x="0" y="61" class="g-nota" text-anchor="start">n = 120 · 95% CI 6.08–8.85</text>
<text x="0" y="98" class="g-nome" text-anchor="start">P1 · public-data model</text>
<text x="100%" y="98" class="g-valor" text-anchor="end">7.50</text>
<line x1="0" y1="120" x2="100%" y2="120" class="g-trilho" stroke="currentColor"></line>
<line x1="59.60%" y1="109" x2="59.60%" y2="131" class="g-corte" stroke="currentColor"></line>
<circle cx="62.00%" cy="120" r="6" class="g-ponto g-ref"></circle>
<text x="0" y="145" class="g-nota" text-anchor="start">n = 555</text>
<text x="0" y="182" class="g-nome" text-anchor="start">Greulich C2 · clinic-trained</text>
<text x="100%" y="182" class="g-valor" text-anchor="end">6.14</text>
<line x1="0" y1="204" x2="100%" y2="204" class="g-trilho" stroke="currentColor"></line>
<line x1="59.60%" y1="193" x2="59.60%" y2="215" class="g-corte" stroke="currentColor"></line>
<line x1="19.76%" y1="204" x2="39.44%" y2="204" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="19.76%" y1="199" x2="19.76%" y2="209" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="39.44%" y1="199" x2="39.44%" y2="209" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="29.36%" cy="204" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="229" class="g-nota" text-anchor="start">n = 555 · 95% CI 5.74–6.56</text>
<line x1="0" y1="252" x2="100%" y2="252" class="g-eixo" stroke="currentColor"></line>
<line x1="2.00%" y1="252" x2="2.00%" y2="257" class="g-eixo" stroke="currentColor"></line>
<text x="2.00%" y="272" class="g-nota" text-anchor="middle">5</text>
<line x1="26.00%" y1="252" x2="26.00%" y2="257" class="g-eixo" stroke="currentColor"></line>
<text x="26.00%" y="272" class="g-nota" text-anchor="middle">6</text>
<line x1="50.00%" y1="252" x2="50.00%" y2="257" class="g-eixo" stroke="currentColor"></line>
<text x="50.00%" y="272" class="g-nota" text-anchor="middle">7</text>
<line x1="74.00%" y1="252" x2="74.00%" y2="257" class="g-eixo" stroke="currentColor"></line>
<text x="74.00%" y="272" class="g-nota" text-anchor="middle">8</text>
<line x1="98.00%" y1="252" x2="98.00%" y2="257" class="g-eixo" stroke="currentColor"></line>
<text x="98.00%" y="272" class="g-nota" text-anchor="middle">9</text>
<line x1="59.60%" y1="244" x2="59.60%" y2="280" class="g-corte" stroke="currentColor"></line>
<text x="59.60%" y="294" class="g-nota" text-anchor="middle">pre-registered cut: 7.4</text>
</svg>
<p class="grafico-nota"><span>private images from a diagnostic imaging clinic in São Paulo, Brazil · aggregates only</span><span>▛ not a medical device</span></p>
</figure>
<!-- /grafico -->

| Metric (sealed test, n = 555 exams, 481 patients) | Value |
|---|---|
| Mean absolute difference from the report | **6.14 months** (95% CI 5.74–6.56, bootstrap by patient) |
| Mean bias (model − report) | −0.41 months |
| Pre-registered reading | at the level of a second reader (cut 7.4) |
| Against P1, same exams | −1.36 months (95% CI −1.87 to −0.82) |
| On the 120 double-read exams | 5.58 vs report, 7.52 vs second reader, 5.04 vs the mean of both |
| By sex | F 5.73, M 6.64 |
| By age | 0–5 y 7.57 (n = 24), 5–10 y 6.53, 10–15 y 5.93, 15+ y 4.93 |

<!-- grafico:0008-error-tails -->
<figure class="grafico">
<figcaption><strong>How often it is badly wrong</strong><span>share of the 555 sealed-test exams whose error exceeds each limit</span></figcaption>
<svg role="img" aria-label="Share of test exams with an error above 12, 18 and 24 months: P1 21.1%, 7.6% and 0.9%; Greulich C2 11.9%, 2.2% and 0.4%." width="100%" height="256" fill="currentColor">
<defs><pattern id="g-hachura" width="6" height="6" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><line x1="0" y1="0" x2="0" y2="6" class="g-risco" stroke="currentColor"></line></pattern></defs>
<text x="0" y="14" class="g-nome" text-anchor="start">more than 12 months</text>
<g transform="translate(34 0)"><line x1="0" y1="21" x2="0" y2="69" class="g-eixo" stroke="currentColor"></line></g>
<text x="0" y="38" class="g-nota" text-anchor="start">P1</text>
<g transform="translate(34 0)">
<rect x="0" y="24" width="72.00%" height="18" class="g-barra g-p1"></rect>
<g transform="translate(8 0)"><text x="72.00%" y="38" class="g-valor" text-anchor="start">21.1%</text></g>
</g>
<text x="0" y="62" class="g-nota" text-anchor="start">C2</text>
<g transform="translate(34 0)">
<rect x="0" y="48" width="40.61%" height="18" class="g-barra g-c2"></rect>
<g transform="translate(8 0)"><text x="40.61%" y="62" class="g-valor" text-anchor="start">11.9%</text></g>
</g>
<text x="0" y="102" class="g-nome" text-anchor="start">more than 18 months</text>
<g transform="translate(34 0)"><line x1="0" y1="109" x2="0" y2="157" class="g-eixo" stroke="currentColor"></line></g>
<text x="0" y="126" class="g-nota" text-anchor="start">P1</text>
<g transform="translate(34 0)">
<rect x="0" y="112" width="25.93%" height="18" class="g-barra g-p1"></rect>
<g transform="translate(8 0)"><text x="25.93%" y="126" class="g-valor" text-anchor="start">7.6%</text></g>
</g>
<text x="0" y="150" class="g-nota" text-anchor="start">C2</text>
<g transform="translate(34 0)">
<rect x="0" y="136" width="7.51%" height="18" class="g-barra g-c2"></rect>
<g transform="translate(8 0)"><text x="7.51%" y="150" class="g-valor" text-anchor="start">2.2%</text></g>
</g>
<text x="0" y="190" class="g-nome" text-anchor="start">more than 24 months</text>
<g transform="translate(34 0)"><line x1="0" y1="197" x2="0" y2="245" class="g-eixo" stroke="currentColor"></line></g>
<text x="0" y="214" class="g-nota" text-anchor="start">P1</text>
<g transform="translate(34 0)">
<rect x="0" y="200" width="3.07%" height="18" class="g-barra g-p1"></rect>
<g transform="translate(8 0)"><text x="3.07%" y="214" class="g-valor" text-anchor="start">0.9%</text></g>
</g>
<text x="0" y="238" class="g-nota" text-anchor="start">C2</text>
<g transform="translate(34 0)">
<rect x="0" y="224" width="1.36%" height="18" class="g-barra g-c2"></rect>
<g transform="translate(8 0)"><text x="1.36%" y="238" class="g-valor" text-anchor="start">0.4%</text></g>
</g>
</svg>
<p class="grafico-nota"><span>private images from a diagnostic imaging clinic in São Paulo, Brazil · aggregates only</span><span>▛ not a medical device</span></p>
</figure>
<!-- /grafico -->

An average hides the tail, so the second chart shows the tail. Roughly one exam in eight is
still off by more than a year, and about one in fifty by more than a year and a half.

Setup: DINOv2 ViT-B/14 at 448 px, image plus sex, L1 loss, AdamW with cosine schedule, bf16,
30 epochs, batch 16. Two seeds were averaged, at about 20 minutes each on one RTX 5070 Ti.
Splits are by patient with a fixed seed, and the test set was read once, behind a lock
file, after the reading rule had been committed.

## What I got wrong

- **The first crop.** I tuned it to bone because bone is what the radiologist reads. The
  model needs the whole hand in the frame, and bone alone does not hold it together. The
  gate caught it, and that is what the gate is for.
- **The uncertainty signal I expected.** I assumed that where the two seeds disagree, the
  model would be wrong. On validation, the correlation between seed disagreement and error
  is 0.06. The flag stays as a warning of instability, but it does not predict error, and
  v0 does not pretend it does.
- **What the number still does not show.** It comes from one clinic, one period, and one
  report per film. The under-fives are the weakest group and the smallest. The refusal
  layer catches blank and malformed images, not a radiograph of the wrong body part that
  happens to have a hand-like outline. And the model cannot yet show where it looked.

## Next

1. More exams from the same clinic, from other years. That gives more training data, and
   above all a new test set the model has never touched.
2. C3: a visual explanation by hand region, so the radiologist sees which bones drove the
   estimate and can disagree with a specific one.
3. Shadow mode: v0 runs next to the radiologist, its suggestions are logged, and nobody
   acts on them.

---

*Findings is a research and portfolio project. It is not a medical device, is
not cleared by any regulator, and must not be used for patient care. Every
output carries a human-review flag by design.*
