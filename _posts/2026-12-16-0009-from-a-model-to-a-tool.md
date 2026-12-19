---
layout: "post"
title: "From a model to something you can use"
date: "2026-12-16"
numero: "0009"
resumo: "Greulich now has a place to live. Until this week the bone-age model was a set of frozen weights and a script. It is now an application where a radiologist opens a hand radiograph, sees an estimate, and accepts or corrects it with one key. It runs on one machine, for internal…"
tag: "feature"
model: "Greulich v0"
commit: "66e36f7"
model_key: "greulich"
---

## The short version

Greulich now has a place to live. Until this week the bone-age model was a set of frozen
weights and a script. It is now an application where a radiologist opens a hand
radiograph, sees an estimate, and accepts or corrects it with one key. It runs on one machine, for
internal use, in shadow mode. The most useful results of the week were two things that did
not ship as planned: a feature that failed its own test and is switched off, and an
annotation effort I stopped because it would never scale to the next model.

<pre aria-label="A child's hand radiograph drawn in text characters" role="img" style="width:max-content;max-width:100%;margin-inline:auto;line-height:1.15;font-size:12px">
                    ·                   
                   -=·                  
          ·:·     ·-=·                  
          ·=:      ··      :-·          
          ·:·     ·--:     ·:·          
          ·--·    :+=-      ·           
          -**-    :=+:     ·:·          
          -++-    ·--·    :=+:   ··     
          ·--·     ··     -*+:   ·:     
          ·-=-    :++=    :=-·          
          :***·   -**+·   ···    ··     
          :+**:   -*+=·  ·-=-    ::·    
  :·      ·===:   :++-·  ·=-=     ·     
  -=:     ·--=-   :++=·  ·+=-           
  :=:      ·:-·   ·-=-·  :=-:   :::     
  ·:·                    ·:··   -::     
  -+=·       ··     ··         ·--:     
  :+*-     ·-++-  ·:--·         ···     
  ·=++·    :+**=  -==+:  ···            
   ·=+:    ·+**=  -+=+· --=-   ·:·      
    -++-:· ·=++=  =+== ·=:-·  ---:      
   ·+***=::·=**+··+++- :=--  :=-:·      
   ·=***+-::-***--*+*-·=++: ·==-:       
    ·-+**+-:-***++***=:+++··===-        
      :=+++=-+***++*+::==-·=+=-·        
       ·-==-:-===-:::  ··  ::·          
          ···::-::=++::++=·             
            ·····:+**=+**-·             
             ····:+*+-·:·               
                  ···   ::·             
             ····    ·                  
            ·=++=-:                     
            :+***++-·                   
           ·+****+++-··---:             
           ·=++++++=: ·+**+:            
           ·=+++++=·   -**+:            
            =++++=:    :**+·            
            =**++-     :+*=·            
            =*+++:     -+*=·            
           ·=+++=·     -++-             
           ·=+++-·     -++-             
           ·=++=-     ·-++:             
</pre>

*The hand that greets you in the app, redrawn in text from an 1896 radiograph by Eder and
Valenta (CC0, The Metropolitan Museum of Art).*

## What changed

![The sign-in screen: a quiet card over a moving trabecular bone pattern drawn in text characters.](/findings-devblog/assets/posts/0009-sign-in.png)

### One screen, one decision

![The reading screen with a hand radiograph from 1896: the queue on the left, the image in the middle with two outlined regions, and on the right the estimate, 3 years 0 months, above the Accept, Correct and Not assessable buttons.](/findings-devblog/assets/posts/0009-reading-screen.png)

*The interface is in Portuguese. The radiograph is public domain: the hand of a
four-year-old child, published by Eder and Valenta in 1896, a year after X-rays were
discovered (CC0, The Metropolitan Museum of Art). The estimate and the two regions are the model's real output. The
plate does not give the child's sex, which the model needs, so I entered female.*

The first design was a blind reading: the radiologist typed an age before seeing the
model's. That is the right way to run a study and the wrong way to build a tool. I read
films for a living, and I would not use software that asks me for more work than the film
does. So the flow was inverted. The model reads first, and the radiologist reviews:

- **Enter** accepts, **C** corrects, **N** marks the film as not assessable.
- The next exam opens by itself. For seven seconds a notice offers to copy the report
  sentence or undo the review.
- The sentence is built from the reviewed age, never from the raw suggestion.

![The same exam with the correction form open: a field for years, a field for months and a Save button, right under the Correct button.](/findings-devblog/assets/posts/0009-correction.png)

Nothing is overwritten. An undone review stays in the database next to the record that
cancels it, so the history of what a person decided, and changed, is still there.

<figure class="ilustracao">
  <img src="/findings-devblog/assets/posts/0009-colagem.jpg" width="1672" height="941"
       loading="lazy" decoding="async" alt="A finger presses Enter and a folded strip of green paper unfurls into a report.">
  <figcaption><span aria-hidden="true">/</span> Enter accepts the estimate. The report sentence uses the age the reader reviewed.</figcaption>
</figure>

### Showing what moved the number

Entry 0008 ended with a promise: a visual explanation, so a radiologist can disagree with a
specific region and not just with a number. The first version works by occlusion. The app
blurs one patch of the image at a time, asks the model again, and measures how far the
estimate moves. Regions that move it by two months or more are outlined, with the size and
direction of the pull.

It explains the model, not the child. A region that pulls the estimate up is a fact about
the network, not a radiographic sign, and the screen says so.

### The wrong-patient second

The bug I am happiest about never reached a real exam. After a keypress, the panel kept
showing the previous exam until the next one had loaded. Press the down arrow and
then Enter too fast, and the decision would land on the exam you had just left. It was
found in code review, before release. Now nothing can be decided from the moment an exam is requested until its image
is on screen, and a test delays the server by a second to prove it.

## Numbers

| What | Value |
|---|---|
| Bone names: same name as the radiologist | 60.4% of 2,038 simulated patches |
| Bone names: partly the same | 11.7% |
| Bone names: wrong | 0.3% (limit 5%) |
| Bone names: no name given | **27.6%** (limit 15%), so the feature failed |
| Time to measure the highlights, per exam | 15 to 23 seconds (6 exams, one Mac) |
| Times the model is asked again for that, per exam | 111 to 151 (first four exams measured) |

The 1896 plate came out at 36.4 months as a girl and 43.0 as a boy, for a child described
as four years old. It is one image, and the caption gives the child's age, not a bone age,
so this is a demonstration and says nothing about accuracy.

Setup: the naming head is a linear layer on frozen DINOv2 features, trained on 8 exams and
measured once on 6 others. The rule was written before those 6 were opened. Patches from
the same exam overlap, so the real sample is 6 exams, not 2,038 patches. That is enough to
reject the feature and far too little to claim an accuracy. No confidence interval is given for that reason.

## What I got wrong

- **Drawing bones by hand.** To tell the app that a region is the carpus or the distal
  radius, I started outlining bones myself. After 14 exams I stopped. It was slow, and I
  would have had to repeat it for every other body part, then for CT, then for MRI. The
  rule for every model from now on is to look first for public data or a ready-made model
  whose license allows the use.
- **The names.** The head trained on those outlines almost never gives a wrong name. It
  stays silent too often. I could have made an exception and shipped it. The rule said no,
  so the screen says "region 1", which is uglier and true.
- **A wait that looked like a failure.** I tested the app, saw no highlights and reported a
  bug. They were just slow, and nothing on the image said so. Now the screen shows that it
  is calculating, and the app starts on the next exam while you read the current one.
- **What none of this shows.** There is no evidence here that the tool makes a reading
  better or faster. I have not measured that, and a screen that is pleasant to use can make
  a wrong suggestion easier to accept.

## Next

1. Names for the bones, with no new outlines: learn from the 14 exams and from unlabelled
   ones, then pass the same limits on exams it has never seen.
2. Performance measurements inside the app, so the next optimisation starts from where the
   time goes and not from a guess.
3. Shadow mode with real use: how often the estimate is accepted, how often it is
   corrected, and by how much.

---

*Findings is a research and portfolio project. It is not a medical device, is
not cleared by any regulator, and must not be used for patient care. Every
output carries a human-review flag by design.*
