---
layout: "post"
title: "O limiar que nunca disparou"
date: "2026-08-15"
numero: "0003"
resumo: "A calibração chegou, ajustada pela primeira vez em previsões reais. Platt venceu no Brier fora da amostra. Depois fui ver o que a distribuição calibrada fazia com os limiares de laudo que o projeto vinha carregando e encontrei algo pior do que imprecisão: a zona positiva…"
permalink: "/pt/2026/08/15/0003-the-threshold-that-never-fired/"
tag: "bugfix"
model: "Damoiseau v1"
commit: "63d7925"
model_key: "damoiseau"
---

## Em resumo

A calibração chegou, ajustada pela primeira vez em previsões reais. Platt venceu no Brier
fora da amostra. Depois fui ver o que a distribuição calibrada fazia com os limiares de
laudo que o projeto vinha carregando e encontrei algo pior do que imprecisão: a zona
positiva estava morta. A maior probabilidade calibrada em toda a validação é 0,6764. O
limiar superior era 0,70. Nenhum dos 3.533 casos conseguia alcançá-lo, então o trecho do
gerador que escreve uma frase afirmativa nunca poderia ser executado, e nada em lugar nenhum
teria avisado. Os limiares agora são derivados da distribuição, em vez de chutados, e a
derivação trouxe um segundo achado: nenhum limiar torna este modelo confiável o bastante
para afirmar sozinho.

<figure class="ilustracao">
  <img src="/assets/posts/0003-relevo.jpg" width="1672" height="941"
       loading="lazy" decoding="async" alt="Um traço terracota marca a distância entre a crista mais alta e uma linha reta acima dela.">
  <figcaption><span aria-hidden="true">/</span> Nem a maior pontuação alcançou o limiar. Ilustração, fora de escala.</figcaption>
</figure>

## O que mudou

Um classificador que pontua radiografias é só metade do Findings. A outra metade transforma
uma probabilidade em frase de laudo, e escolhe a frase comparando a probabilidade com dois
limiares: abaixo do inferior, escreve uma negativa; acima do superior, uma afirmativa; no
meio, não se compromete. Esses dois números eram 0,20 e 0,70 desde antes de existir um
modelo treinado para alimentá-los.

A entrada anterior mostrou que o Damoiseau v1 ordena bem as radiografias e as mede mal: a
ordem está certa, a escala de probabilidade está inflada. Ela terminava com uma ferramenta
de calibração que existia, mas só tinha rodado em dados sintéticos, à espera de mais uma
rodada no Kaggle para exportar as probabilidades da validação em CSV. Essa rodada
aconteceu. Platt e isotônica foram ajustadas em previsões reais, a vencedora foi aplicada, e
os limiares de laudo foram derivados de novo da distribuição corrigida, em vez de herdados
da não calibrada.

Os artefatos da rodada (previsões, calibrador, limiares, divisões) agora são versionados no
repositório, em vez de viverem em uma sessão de notebook.

## Números

Validação, n = 3.533, prevalência 10,70%.

| Método | Brier (fora da amostra) |
|---|---|
| sem calibração | 0,0878 |
| **Platt** | **0,0734** |
| isotônica | 0,0739 |

Platt vence onde importa. Fora da amostra é a única comparação válida aqui: dentro dela, a
isotônica lidera e depois perde fora, o padrão esperado de um método que ajusta 41 nós a 378
positivos. A margem fora da amostra é estreita, 0,0005, bem dentro do que outra semente de
divisão moveria, e um empate já é um argumento a favor do método com menos graus de
liberdade para decorar. Parâmetros ajustados: `a = 0.7573`, `b = -1.0215`.

A correção cai onde a entrada anterior previa. Na faixa mais alta, 0,7790 previsto contra
uma frequência observada de 0,5028; depois de Platt, 0,4944. A escala agora significa
aproximadamente o que diz.

Configuração, igual à da rodada da entrada 0002: NIH ChestX-ray14, subconjunto de 25.000
imagens, 224 px, `convnext_tiny` pré-treinada no ImageNet, cinco épocas, lotes de 32, Kaggle
T4. Nada foi treinado de novo para esta entrada: a calibração é ajustada depois, na
validação, nunca no teste, e custa segundos em uma CPU.

Ao versionar os artefatos, também acertei uma contagem que eu vinha repetindo sem rigor. O
subconjunto cobre **6.907 pacientes** (4.835 no treino, 1.036 na validação e 1.036 no
teste), com prevalência de 12,40 / 10,70 / 12,28%. O número maior que eu tinha na cabeça era
o do NIH completo, não o do subconjunto. As divisões são por paciente, com sobreposição zero
entre qualquer par, verificada de novo nos arquivos versionados.

## O que os limiares escondiam

A maior probabilidade calibrada entre os 3.533 casos da validação é **0,6764**. Acima de
0,50 há 153 casos, 4,3% do total, e o decil mais alto tem média de 0,4939. O limiar superior
ficava acima de tudo o que o modelo era capaz de produzir.

<div class="thr-vivo" data-inicio="0.70" data-fonte="validação · n = 3.533 · 378 positivos · Damoiseau v1">
<script type="application/json">
{ "n": 3533, "positivos": 378, "max": 0.6764,
  "ancoras": [[0, 3533, 378], [0.0382, 1696, 341], [0.40, 304, 159], [0.466, 200, 108],
              [0.543, 104, 63], [0.594, 52, 33], [0.630, 30, 22], [0.649, 21, 17],
              [0.658, 14, 12], [0.6764, 1, 1], [0.6765, 0, 0]] }
</script>
</div>

Ou seja, o sistema tinha dois estados que funcionavam, "negativo" e "não sei", e um terceiro
inalcançável. Ele não teria travado, lançado erro nem registrado nada. Teria simplesmente
deixado, em silêncio, de produzir qualquer frase afirmativa, e o único sintoma seria uma
ausência: uma categoria que nunca aparece na saída. A ausência é a falha mais difícil de
notar, porque não chega nada para ser examinado. Uma frase errada é pega pela primeira
pessoa que a lê. Uma frase que nunca aparece espera alguém perguntar por quê.

Os limiares agora são derivados da distribuição calibrada e versionados em um arquivo JSON,
junto das métricas que os justificam:

| | Antigo | Novo | Derivação |
|---|---|---|---|
| negativo | 0,20 | **0,0382** | o ponto de operação com sensibilidade ≥ 0,90 já registrado, reescrito na escala calibrada |
| positivo | 0,70 | **0,40** | menor corte redondo com VPP ≥ 0,50 |

O corte negativo não é um número novo. É o ponto de operação que a rodada já tinha, passado
pelo calibrador, e ele reproduz a matriz de confusão registrada dígito por dígito: 341 /
1.355 / 37 / 1.800, sensibilidade 0,902, VPN 0,980. Reproduzir exatamente é a prova de que a
calibração foi aplicada na direção certa; um erro de sinal aqui teria ficado invisível nas
métricas agregadas.

O corte superior dá VPP de 0,523, especificidade de 0,954, e afirma em 8,6% dos casos. **O
intervalo de confiança de 95% é 0,467–0,580, o que não exclui 0,50.** O corte foi escolhido
pela regra "VPP de pelo menos 0,50", e o intervalo em torno do resultado contém 0,50.
Sozinha, a estimativa pontual pareceria cumprir a regra. Ela não cumpre com nenhuma folga.

Zonas na validação: 52,0% negativa (prevalência observada de 2,0%) · 39,4% indeterminada
(13,1%) · 8,6% positiva (52,3%).

## O teto é uma curva, não um número

A pergunta óbvia seguinte é se existe um limiar melhor, algum corte em que o modelo afirme e
acerte com frequência suficiente para importar. Respondê-la produziu a coisa mais útil desta
entrada, e errei duas vezes antes de acertar.

"O teto de VPP deste modelo" não é um número. É uma curva em função de quanta cobertura você
aceita perder:

| n mínimo | VPP | Corte | n afirmados | VP/FP |
|---|---|---|---|---|
| 1 | 0,857 | 0,658 | 14 | 12/2 |
| 20 | 0,810 | 0,649 | 21 | 17/4 |
| 30 | 0,733 | 0,630 | 30 | 22/8 |
| **50** | **0,635** | **0,594** | **52** | **33/19** |
| 100 | 0,606 | 0,543 | 104 | 63/41 |
| 200 | 0,540 | 0,466 | 200 | 108/92 |

Leia a primeira linha como a armadilha que ela é. Um VPP de 0,857 parece o de um modelo
utilizável. São doze acertos em quatorze, na ponta extrema da distribuição. Esse número não
descreve o modelo; descreve quão pouca amostra sobrou depois do corte. Exigindo pelo menos 50
afirmações para um corte valer, o teto é **0,635**, no corte 0,594: 52 casos, 1,5% do total.

Publicar um único número esconde a troca por completo. Onde você para *é* a decisão, e ela
precisa ficar à vista.

## O limiar parou de decidir a revisão

O corte superior fazia dois trabalhos ao mesmo tempo: escolher qual frase sai e decidir se a
saída é marcada para revisão humana obrigatória. São perguntas diferentes. Qual frase depende
de onde o caso cai na distribuição. Se precisa de revisão depende de quão confiável aquela
zona se mostrou. Com as duas amarradas, o único jeito de evitar afirmações sem sentido era
subir o corte até a frase quase nunca aparecer, trocando dano por inutilidade.

Agora elas estão separadas por um piso: uma afirmação só pode dispensar o encaminhamento para
revisão se vier de uma zona com VPP medido de pelo menos 0,80, quatro acertos em cinco. O
teto do Damoiseau v1 é 0,635 em qualquer tamanho de amostra utilizável, então **toda frase
afirmativa que este modelo produz é marcada para revisão.**

Esse é o resultado correto, não uma limitação a contornar. O v1 não conquistou o direito de
afirmar sozinho, e agora quem diz isso é a estrutura do sistema, e não a minha memória de
tomar cuidado. O piso é um parâmetro, então um modelo futuro pode superá-lo; nada neste
desenho supõe que a resposta será sempre não.

## O que eu errei

**A primeira versão do número do teto não tinha critério nenhum por trás.** Escrevi "cerca de
0,63 em qualquer corte" a partir de uma varredura feita à mão, que parei em 0,60 porque os
números tinham parado de mudar muito. O 0,63 sobreviveu à conferência, mas por sorte: parar
em 0,60 não foi uma decisão, foi onde bateu o tédio. Transformar a varredura em código foi o
que revelou a cauda de 0,857 e trouxe à tona a questão da amostra mínima, a que transformou
um número na curva acima.

**Depois, a própria nota de correção saiu com um número não verificado.** Ela dizia que o
máximo sem restrição era de seis acertos em sete afirmações. São doze em quatorze. O artefato
dos limiares sempre registrou quatorze corretamente; uma docstring reduziu 12/14 a 6/7, e a
nota copiou a docstring em vez do artefato. O erro corta pela metade o tamanho aparente da
cauda, o que enfraquece justamente o argumento da nota. Os dois foram corrigidos, e há um
adendo registrado no lugar da afirmação original.

Três entradas depois, o erro continua chegando com o mesmo formato: um número escrito sem
artefato por trás. Na 0002 foi um AUROC de validação transcrito à mão da saída do notebook.
Aqui foi um limiar de uma varredura manual e, depois, uma fração vinda de uma docstring. O
padrão não é descuido com aritmética; cada um deles estava aritmeticamente certo quando foi
escrito. É que um número sem artefato não tem como ser conferido depois, então sobrevive por
ser plausível até que algo o force a virar código.

O que estes números ainda não dizem: tudo isto é uma única validação de uma única rodada em
um único subconjunto. Os parâmetros de calibração, os limiares e a curva do teto são todos
estimativas a partir de 3.533 casos com 378 positivos, e a cauda dessa distribuição é tão fina
que as primeiras linhas da curva são quase anedóticas. Nada aqui foi confirmado no teste, de
propósito: o teste se gasta uma vez, em um modelo que esteja pronto para ele.

## Próximos passos

1. Rodada 2: uma única execução, com cache do índice, cinco épocas em vez de oito. O tempo de
   sessão do Kaggle não estica até oito, e planejar oito desperdiça uma rodada para descobrir
   isso.
2. Derivar os limiares de novo com a rodada 2. A derivação agora é código, então é um comando,
   e não uma tarde.
3. A ponte entre o classificador e o texto do laudo continua desligada até que uma rodada
   produza uma zona acima do piso de 0,80, ou até que o desenho aceite de vez que frases
   afirmativas sempre passam por revisão. Hoje a segunda opção é verdade por medição, não por
   escolha.

---

*O Findings é um projeto de pesquisa e portfólio. Não é um dispositivo médico, não foi
liberado por nenhum órgão regulador e não deve ser usado no cuidado de pacientes. Toda
saída leva, por projeto, um aviso de revisão humana. Todos os dados usados aqui vêm de
datasets públicos de pesquisa.*
