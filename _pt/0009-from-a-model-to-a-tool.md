---
layout: "post"
title: "De um modelo a algo que se pode usar"
date: "2026-12-16"
numero: "0009"
resumo: "O Greulich agora tem onde morar. Até esta semana, o modelo de idade óssea era um conjunto de pesos congelados e um script. Agora é um aplicativo em que o radiologista abre uma radiografia de mão, vê uma estimativa e a aceita ou corrige com uma tecla. Roda em uma máquina só,…"
permalink: "/pt/2026/12/16/0009-from-a-model-to-a-tool/"
tag: "feature"
model: "Greulich v0"
commit: "66e36f7"
model_key: "greulich"
---

## Em resumo

O Greulich agora tem onde morar. Até esta semana, o modelo de idade óssea era um conjunto de pesos
congelados e um script. Agora é um aplicativo em que o radiologista abre uma radiografia de mão, vê
uma estimativa e a aceita ou corrige com uma tecla. Roda em uma máquina só, para uso interno, em modo
sombra. Os resultados mais úteis da semana foram duas coisas que não saíram como planejado: um
recurso que reprovou no próprio teste e está desligado, e um esforço de anotação que interrompi
porque nunca serviria para o próximo modelo.

<pre aria-label="Radiografia da mão de uma criança desenhada com caracteres de texto" role="img" style="width:max-content;max-width:100%;margin-inline:auto;line-height:1.15;font-size:12px">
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

*A mão que recebe você no aplicativo, redesenhada em texto a partir de uma radiografia de 1896 de
Eder e Valenta (CC0, The Metropolitan Museum of Art).*

## O que mudou

![A tela de entrada: um cartão discreto sobre um padrão de osso trabecular em movimento, desenhado com caracteres de texto.](/assets/posts/0009-sign-in.png)

### Uma tela, uma decisão

![A tela de leitura com uma radiografia de mão de 1896: a fila à esquerda, a imagem no meio com duas regiões contornadas e, à direita, a estimativa, 3 anos e 0 mês, acima dos botões Aceitar, Corrigir e Não avaliável.](/assets/posts/0009-reading-screen.png)

*A radiografia é de domínio público: a mão de uma criança de quatro anos, publicada por Eder e Valenta
em 1896, um ano depois da descoberta dos raios X (CC0, The Metropolitan Museum of Art). A estimativa e
as duas regiões são a saída real do modelo. A prancha não informa o sexo da criança, de que o modelo
precisa, então preenchi feminino.*

O primeiro desenho era uma leitura às cegas: o radiologista digitava uma idade antes de ver a do
modelo. É o jeito certo de conduzir um estudo e o jeito errado de construir uma ferramenta. Laudar é o
meu trabalho, e eu não usaria um programa que me pede mais esforço do que o próprio exame. Então o
fluxo foi invertido. O modelo lê primeiro, e o radiologista revisa:

- **Enter** aceita, **C** corrige, **N** marca o exame como não avaliável.
- O próximo exame abre sozinho. Por sete segundos, um aviso oferece copiar a frase do laudo ou
  desfazer a revisão.
- A frase é montada com a idade revisada, nunca com a sugestão bruta.

![O mesmo exame com o formulário de correção aberto: um campo para anos, um para meses e um botão Salvar, logo abaixo do botão Corrigir.](/assets/posts/0009-correction.png)

Nada é sobrescrito. Uma revisão desfeita continua no banco de dados, ao lado do registro que a
cancela, então o histórico do que uma pessoa decidiu, e mudou, ainda está lá.

<figure class="ilustracao">
  <img src="/assets/posts/0009-colagem.jpg" width="1672" height="941"
       loading="lazy" decoding="async" alt="Um dedo aperta Enter, e uma tira dobrada de papel verde se desenrola em um laudo.">
  <figcaption><span aria-hidden="true">/</span> Enter aceita a estimativa. A frase do laudo usa a idade revisada por quem leu.</figcaption>
</figure>

### Mostrar o que moveu o número

A entrada 0008 terminou com uma promessa: uma explicação visual, para que o radiologista possa
discordar de uma região específica, e não só de um número. A primeira versão funciona por oclusão. O
aplicativo desfoca um pedaço da imagem por vez, pergunta de novo ao modelo e mede quanto a estimativa se
move. As regiões que a movem em dois meses ou mais são contornadas, com o tamanho e a direção do efeito.

Isso explica o modelo, não a criança. Uma região que puxa a estimativa para cima é um fato sobre a rede,
não um sinal radiológico, e a tela diz isso.

### O segundo do paciente errado

O bug que mais me alegra nunca chegou a um exame real. Depois de uma tecla, o painel continuava mostrando
o exame anterior até o próximo carregar. Aperte a seta para baixo e depois Enter, rápido demais, e a
decisão cairia no exame que você acabou de deixar. Foi encontrado na revisão de código, antes do
lançamento. Agora nada pode ser decidido entre o momento em que um exame é solicitado e o momento em que
a imagem dele está na tela, e um teste atrasa o servidor em um segundo para provar.

## Números

| O quê | Valor |
|---|---|
| Nomes dos ossos: mesmo nome dado pelo radiologista | 60,4% de 2.038 recortes simulados |
| Nomes dos ossos: parcialmente iguais | 11,7% |
| Nomes dos ossos: errados | 0,3% (limite de 5%) |
| Nomes dos ossos: nenhum nome dado | **27,6%** (limite de 15%), então o recurso reprovou |
| Tempo para medir os destaques, por exame | 15 a 23 segundos (6 exames, um Mac) |
| Vezes que o modelo é consultado de novo para isso, por exame | 111 a 151 (nos quatro primeiros exames medidos) |

A prancha de 1896 saiu com 36,4 meses como menina e 43,0 como menino, para uma criança descrita como
tendo quatro anos. É uma única imagem, e a legenda traz a idade da criança, não a idade óssea, então isto
é uma demonstração e não diz nada sobre acurácia.

Configuração: a cabeça que dá os nomes é uma camada linear sobre características congeladas do DINOv2,
treinada em 8 exames e medida uma vez em outros 6. A regra foi escrita antes de abrir esses 6. Os
recortes de um mesmo exame se sobrepõem, então a amostra real são 6 exames, não 2.038 recortes. É o
bastante para reprovar o recurso e muito pouco para afirmar uma acurácia. Por isso não há intervalo de
confiança.

## O que eu errei

- **Desenhar ossos à mão.** Para dizer ao aplicativo que uma região é o carpo ou o rádio distal, comecei
  a contornar os ossos pessoalmente. Depois de 14 exames, parei. Era lento, e eu teria de repetir para cada
  outra parte do corpo, depois para tomografia, depois para ressonância. A regra para todo modelo daqui em
  diante é procurar primeiro dados públicos ou um modelo pronto cuja licença permita o uso.
- **Os nomes.** A cabeça treinada nesses contornos quase nunca dá um nome errado. Ela se cala vezes demais.
  Eu poderia ter aberto uma exceção e lançado assim. A regra disse não, então a tela diz "região 1", que é
  mais feio e é verdade.
- **Uma espera que parecia falha.** Testei o aplicativo, não vi destaque nenhum e relatei um bug. Eles só
  eram lentos, e nada na imagem dizia isso. Agora a tela mostra que está calculando, e o aplicativo já
  começa o próximo exame enquanto você lê o atual.
- **O que nada disso mostra.** Não há aqui evidência de que a ferramenta torne a leitura melhor ou mais
  rápida. Não medi isso, e uma tela agradável de usar pode tornar uma sugestão errada mais fácil de aceitar.

## Próximos passos

1. Nomes para os ossos, sem contornos novos: aprender com os 14 exames e com outros sem rótulo e depois
   passar pelos mesmos limites em exames nunca vistos.
2. Medições de desempenho dentro do aplicativo, para que a próxima otimização parta de onde o tempo é gasto,
   e não de um palpite.
3. Modo sombra com uso real: com que frequência a estimativa é aceita, com que frequência é corrigida e por
   quanto.

---

*O Findings é um projeto de pesquisa e portfólio. Não é um dispositivo médico, não foi
liberado por nenhum órgão regulador e não deve ser usado no cuidado de pacientes. Toda
saída leva, por projeto, um aviso de revisão humana.*
