---
layout: "post"
title: "Segond, depois do prazo"
date: "2026-10-25"
numero: "0005"
resumo: "A competição RSNA Knee Abnormality Detection fechou em 22 de outubro. O Segond, o modelo de ressonância de joelho apresentado na entrada 0004, terminou com 0,958 no placar público e 0,942 no privado, entre cerca de 6.400 equipes. Esse número não é a parte interessante. A…"
permalink: "/pt/2026/10/25/0005-segond-after-the-deadline/"
tag: "model update"
model: "Segond"
commit: "eb66c1b"
model_key: "segond"
---

## Em resumo

A competição RSNA Knee Abnormality Detection fechou em 22 de outubro. O Segond, o modelo de
ressonância de joelho apresentado na entrada 0004, terminou com 0,958 no placar público e
0,942 no privado, entre cerca de 6.400 equipes. Esse número não é a parte interessante. A
parte interessante é a distância entre o modelo que eu construí e a pontuação com que
terminei: minha própria receita estacionou em 0,882, e a maior parte do caminho depois disso
foi percorrida estudando, treinando de novo e combinando receitas que a comunidade publicou.
Esta entrada é sobre o que tornou o problema difícil, onde o meu trabalho parou de andar e por
que o projeto agora volta para onde começou.

## O que mudou

### O que tornou o problema difícil

A entrada 0004 descreveu o problema por fora: uma dúzia de achados por joelho, lidos em
pilhas de cortes de ressonância, e não em uma única radiografia. Por dentro, três coisas
importaram mais do que a arquitetura.

**A maior parte dos rótulos não era rótulo.** Dos 4.407 exames de treino, só 58 vinham com a
resposta de um radiologista para os doze achados. Os outros 4.349 vinham com o texto livre do
laudo e nada mais, escritos em vários idiomas, por várias instituições, cada uma com seu jeito
de dizer "normal" ou de simplesmente não mencionar algo. Cada alvo de treino teve de ser
garimpado nesses laudos antes, e o teste era pontuado contra anotações independentes de
radiologistas, não contra laudos. Ou seja, o modelo sempre aprendia uma coisa e era avaliado
em outra, um pouco diferente.

**A régua tinha ruído.** Com 58 casos confiáveis e rótulos garimpados no resto, a validação
local se movia em valores comparáveis aos efeitos que eu tentava medir. Pré-registrei
experimentos, escrevi critérios de interrupção antes de ver os resultados e rodei sementes em
pares. Essa disciplina impediu que eu me enganasse. Não deixou a régua mais precisa, e muitos
experimentos terminaram no mesmo veredito: nenhuma diferença detectável.

**O orçamento era fixo.** A inferência precisava rodar sem internet, em menos de nove horas,
no hardware do Kaggle, e o treino tinha de caber em uma cota semanal de GPU ou em uma placa
alugada. Uma configuração que pontuava bem, mas rodava em nove horas e dez minutos, valia
zero. Algumas das lições mais caras foram de infraestrutura, não de modelagem: um único
arquivo DICOM truncado derrubando uma rodada com a GPU já alocada, um modo de meia precisão que
as GPUs gratuitas não suportam e não avisam.

### Onde o meu trabalho parou de andar

Do fim de agosto a meados de setembro, iterei em uma receita própria: séries sagitais,
dezesseis cortes, uma rede 2D com agregação ao longo da pilha. Ela subiu de 0,857 para 0,882
no placar público e estacionou. Variações de número de cortes, alvos suaves, agregação por
plano, entradas de vários planos e mais capacidade não mudaram nada.

No fim de setembro fiz o que deveria ter feito na segunda semana: peguei a receita mais forte
publicada no fórum da competição e a treinei do zero na minha conta. Ela chegou a 0,928–0,933
na primeira tentativa, já muito acima de tudo o que a minha receita tinha produzido. O melhor
modelo que treinei de ponta a ponta, com duas variantes dessa receita, uma delas com rótulos
que extraí dos laudos com um modelo de linguagem, combinadas pela média dos postos, chegou a
0,936.

Dali até 0,958, os ganhos vieram de combinar modelos e de explorar os notebooks públicos:
entender quais componentes sustentavam a pontuação, de quais pesos pré-treinados externos eles
dependiam e como misturá-los dentro do limite de tempo. Foi útil, e aprendi mais sobre como se
monta um sistema competitivo de ressonância nessas três semanas do que nas cinco anteriores.
Também é honesto dizer que, àquela altura, a pontuação já não media algo que o Segond tivesse
aprendido e os outros não.

<figure class="ilustracao">
  <img src="/assets/posts/0005-tecido.jpg" width="1672" height="941"
       loading="lazy" decoding="async" alt="Fios soltos se encontram em um ponto vermelho e seguem como um tecido.">
  <figcaption><span aria-hidden="true">/</span> O Segond combinou várias abordagens compartilhadas no fórum da competição.</figcaption>
</figure>

## Números

| Etapa | Placar público | Placar privado |
|---|---|---|
| Primeira submissão (receita própria), 28/ago | 0,857 | 0,839 |
| Receita própria, melhor (5 modelos combinados por posto), 14/set | 0,882 | 0,865 |
| Receita pública treinada na minha conta, 26/set | 0,933 | 0,918 |
| Melhor modelo que treinei de ponta a ponta, 1/out | 0,936 | 0,923 |
| Submissão final, 18/out | **0,958** | **0,942** |

Métrica: média do AUROC dos 12 achados, calculada pelo Kaggle em um teste oculto anotado por
radiologistas. Foram 50 submissões pontuadas no total.

Sobre a incerteza: o placar mostra três casas decimais e nenhum intervalo, então estes não são
intervalos de confiança. Duas coisas fazem as vezes de um. Primeiro, no fechamento, bem mais de
mil equipes estavam empatadas em exatos 0,958 no placar público; a competição estava sendo
decidida na terceira casa, que fica dentro do ruído de um teste desse tamanho. Segundo, todas as
minhas submissões perderam entre 0,013 e 0,016 do público para o privado, de forma consistente,
da primeira à última. A parte privada era mais difícil, mas não mudava a ordem: a classificação
entre as minhas próprias submissões se manteve. A posição pública no fechamento era por volta da
1.600ª; a classificação privada ainda não era definitiva quando este texto foi escrito.

## O que eu errei

O ritmo, não as ideias. Passei cinco semanas otimizando uma receita fraca com uma régua ruidosa
antes de medir o que a melhor referência pública faria nas minhas mãos. Cada experimento
daquelas semanas foi bem desenhado e lido corretamente. Quase nenhum poderia ter mudado a
pontuação o bastante para importar, e uma comparação barata com a referência pública teria
mostrado isso em um dia. Rigor aplicado à pergunta errada continua sendo a pergunta errada.

O segundo erro está na entrada 0004. Escrevi que havia entradas técnicas detalhadas sobre o
Segond prontas, à espera do fim da competição. Não havia. O que existia eram notas de trabalho,
e a maioria descreve experimentos que terminaram em silêncio. Esta entrada as substitui. Se
algum daqueles becos sem saída se mostrar útil para alguém, ele ganha a própria entrada, com
seus números, e não uma promessa.

## Próximos passos

1. De volta ao ponto de partida do projeto. A próxima entrada é sobre o Damoiseau, o modelo de
   radiografia de tórax pausado na entrada 0004, e sobre o modelo que vem depois dele: o
   **Greulich**, que estima a idade óssea a partir de uma radiografia de mão e punho, batizado
   em homenagem ao atlas de Greulich–Pyle, que os radiologistas ainda usam como referência.
2. O que a competição deixa de fato: um sistema que lê pilhas de ressonância, o hábito de
   pré-registrar rodadas e uma noção muito mais clara de quando parar de construir sem ajuda e
   olhar para o que já funciona.

---

*O Findings é um projeto de pesquisa e portfólio. Não é um dispositivo médico, não foi
liberado por nenhum órgão regulador e não deve ser usado no cuidado de pacientes. Toda
saída leva, por projeto, um aviso de revisão humana.*
