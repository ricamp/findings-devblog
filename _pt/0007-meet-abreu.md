---
layout: "post"
title: "Conheça o Abreu"
date: "2026-11-17"
numero: "0007"
resumo: "O Findings tem uma quarta linhagem de modelos. O Abreu lê uma radiografia frontal de tórax e pontua quatorze achados de uma vez, em vez de um. Sete deles são os que o projeto vai tentar levar para o texto do laudo: derrame pleural, pneumotórax, cardiomegalia, edema,…"
permalink: "/pt/2026/11/17/0007-meet-abreu/"
tag: "new model"
model: "Abreu v1"
commit: "cf3928e"
model_key: "abreu"
arte_ascii: "   _        ___       ____       ___       _  _\n  )_\\      ) _ )     /  _ \\     ) __(     ) () (\n /( )\\     | _ \\     )  ' /     | _)      | \\/ |\n)_/ \\_(    )___/     |_()_\\     )___(     )____("
---

## Em resumo

O Findings tem uma quarta linhagem de modelos. O **Abreu** lê uma radiografia frontal de tórax e
pontua quatorze achados de uma vez, em vez de um. Sete deles são os que o projeto vai tentar levar
para o texto do laudo: derrame pleural, pneumotórax, cardiomegalia, edema, consolidação, nódulo e
massa. Ele foi treinado exatamente com os mesmos pacientes, divisões e receita do Damoiseau, o
modelo de achado único para derrame, para que os dois possam ser comparados imagem a imagem. A
primeira rodada respondeu a uma pergunta e deixou outra em aberto. No derrame, a comparação
terminou em **silêncio**: o Abreu não é claramente tão bom quanto o Damoiseau nem claramente pior.
Nos outros seis, ela produziu as primeiras referências do projeto. Quatro achados são utilizáveis
nos dois conjuntos reservados, um é utilizável em apenas um deles, e o nódulo é fraco.

## O que mudou

### O Damoiseau voltou e depois congelou

A entrada 0004 pausou o Damoiseau com AUROC de 0,879, treinado em um quinto do dataset NIH
ChestX-ray14. A entrada 0006 prometeu a volta. No início de outubro ele teve a rodada que
esperava: a versão 2, treinada em todas as 112.120 imagens. Só mudou a quantidade de dados.

Comparar a v2 com a v1 exigiu um truque. A comparação óbvia é inválida. As duas versões sortearam
pacientes diferentes, então a única coisa que o contraste entre elas consegue medir são dois
modelos em duas provas diferentes, uma diferença de amostra tanto quanto de modelo. A solução foi
pegar todos os pacientes do teste da v1 e separá-los como **reserva** antes de sortear as divisões
da v2. Assim, nenhum dos dois modelos jamais os viu, ambos podem ser pontuados nas mesmas imagens,
e a diferença é pareada. Nessa reserva, a v2 superou a v1 em **+0,0102 de AUROC** (IC 95% por
paciente, +0,0007 a +0,0194). No próprio teste, muito maior, a v2 fez 0,8796, que por acaso é o
mesmo nível do 0,8792 da v1. "Foi de 0,879 para 0,889" é uma frase que este projeto agora proíbe.
Ela mistura um nível medido em um conjunto com um nível medido em outro.

Depois veio uma segunda semente de treino, rodada sob uma regra escrita antes. Na reserva, as duas
sementes concordam dentro de 0,001, então o ganho é da receita, não da sorte. No teste próprio, a
segunda semente fica **0,0068 abaixo** da primeira, com um intervalo que exclui o zero. Duas rodadas
da mesma receita diferem em dois terços do ganho que a receita trouxe. Esse número virou a régua de
tudo o que veio depois, inclusive desta entrada.

Depois disso, o Damoiseau parou. O checkpoint da v2 está congelado como referência para derrame.
Uma v3 planejada, a 448 pixels, foi arquivada antes de rodar.

### Por que uma linhagem nova, e não a v3

A cota gratuita de GPU não comporta dois modelos de tórax, e mal percebe a diferença entre uma
saída e quatorze: a rede de base faz quase todo o trabalho, e uma cabeça mais larga sai quase de
graça. Um modelo que só sabe dizer "derrame" consegue escrever uma frase de um laudo de tórax. Um
radiologista diante de uma radiografia de tórax procura uma dúzia de coisas. Então o próximo modelo
lê a dúzia, e o papel do Damoiseau encolhe para o de controle, o que hoje ele está em melhor posição
de cumprir.

### O nome

Manoel de Abreu foi um médico brasileiro que, em 1936, descobriu como fotografar a tela de
fluoroscopia em filme pequeno. Isso tornou a radiografia de tórax rápida e barata o bastante para
ser feita em populações inteiras, e por décadas foi a forma padrão de rastrear tuberculose. No
Brasil, o exame ainda leva o nome dele: *abreugrafia*.

Isso quebra a regra de nomes do projeto, pela segunda vez. Damoiseau e Segond levam o nome de sinais
que se veem na imagem. Greulich leva o nome de um atlas. Abreu leva o nome de uma pessoa. A regra
agora diz: um sinal, ou uma pessoa ou referência a quem a leitura desse tipo de imagem deve alguma
coisa. Para um modelo cuja função é ler o tórax inteiro, o homem que tornou rotina a leitura do
tórax inteiro pareceu melhor do que qualquer sinal isolado.

### O que muda e o que fica

A comparação só significa algo se quase nada se mexer, então a lista de mudanças é curta:

- **A cabeça:** uma saída vira quatorze, uma para cada rótulo do NIH.
- **A função de perda:** a média de quatorze perdas binárias, cada uma ponderada pelo próprio
  desequilíbrio de classes, com teto de 100. Nas prevalências do NIH, o teto só atua na hérnia.
- **Escolha do checkpoint:** pela média do AUROC de validação dos sete achados principais. Escolher
  pelo derrame teria inclinado o veredito do derrame a favor do Abreu antes da leitura.

Todo o resto é idêntico ao Damoiseau v2: as divisões, a reserva, a semente, a `convnext_tiny` com
pesos do ImageNet, 224 pixels, cinco épocas, tamanho de lote, taxa de aprendizado, nada de
espelhamento. Antes da primeira época, a rodada aborta se os quatro arquivos de divisão não baterem
com os da v2 linha por linha e se a coluna de derrame não for igual à coluna de rótulo da v2. Sem
isso, a comparação pareada seria uma comparação de dois datasets.

### Duas réguas, escritas antes da rodada

O derrame é lido de forma **pareada**, contra as duas sementes do Damoiseau, no teste próprio e na
reserva. A margem de não inferioridade é −0,010, o tamanho de todo o ganho da v1 para a v2. Perder
mais do que isso desfaria tudo o que o dataset completo trouxe.

Os outros seis não têm controle: nenhum modelo anterior nesta partição foi treinado neles. Então
recebem **referências**, lidas contra linhas fixas. Um limite inferior de confiança de pelo menos
0,75 conta como *utilizável*; abaixo disso, *fraco*. Qualquer AUROC igual ou superior a 0,95 é
tratado como suspeito e investigado para vazamento antes de ser relatado. O 0,75 fica logo abaixo do
mais fraco destes seis nos resultados publicados do CheXNet. É uma checagem de sanidade, não uma
comparação, porque as partições são diferentes.

## Números

**Derrame, pareado.** Δ AUROC = Abreu − controle, IC 95% por bootstrap de pacientes.

| Controle | Teste próprio | Reserva |
|---|---|---|
| Damoiseau v2 | −0,0072 [−0,0120; −0,0023] | +0,0021 [−0,0055; +0,0100] |
| Damoiseau v2, segunda semente | −0,0003 [−0,0053; +0,0049] | +0,0012 [−0,0078; +0,0107] |

AUROC do Abreu para derrame: 0,872 no teste próprio, 0,892 na reserva. Veredito: **silêncio**. A
fonte para derrame continua sendo o Damoiseau v2.

**Os outros seis, referência.** AUROC [IC 95% por paciente], com o número de positivos em cada
conjunto.

| Achado | Teste próprio | Reserva | Leitura |
|---|---|---|---|
| Cardiomegalia | 0,915 [0,895; 0,932], n=380 | 0,899 [0,860; 0,933], n=75 | utilizável |
| Edema | 0,897 [0,875; 0,916], n=302 | 0,909 [0,877; 0,937], n=83 | utilizável |
| Pneumotórax | 0,856 [0,832; 0,877], n=629 | 0,849 [0,766; 0,906], n=170 | utilizável |
| Massa | 0,831 [0,809; 0,853], n=830 | 0,872 [0,831; 0,906], n=161 | utilizável |
| Consolidação | 0,808 [0,788; 0,827], n=689 | 0,772 [0,729; 0,810], n=144 | utilizável no teste, fraco na reserva |
| Nódulo | 0,746 [0,721; 0,768], n=939 | 0,692 [0,641; 0,740], n=196 | fraco |

Nenhum achado principal chegou a 0,95. Os sete rótulos secundários (atelectasia, infiltração,
pneumonia, enfisema, fibrose, espessamento pleural, hérnia) são treinados e relatados, mas não
recebem veredito. A calibração se sustentou: o Brier calibrado para derrame na reserva é 0,0754,
contra 0,0756 das duas sementes do Damoiseau.

Configuração: NIH ChestX-ray14, 112.120 radiografias frontais, divisão por paciente. Teste próprio
com 15.787 imagens de 4.466 pacientes; reserva com 3.869 imagens de 1.036 pacientes. Kaggle T4, 177
minutos no total, cinco épocas de cerca de 27 minutos. A média do AUROC de validação dos sete teve
pico na época 4 (0,853) e caiu na época 5, então mais épocas não eram o próximo passo óbvio.

## O que eu errei

**A pergunta sobre o derrame era mais fina do que a régua.** Contra a primeira semente do
Damoiseau, o limite inferior do Abreu (−0,0120) cruza a margem de −0,010, então o resultado não é
"preservado". Contra a segunda, a diferença é −0,0003, então também não é "perdido". A distância
para a primeira semente, −0,0072, tem o mesmo tamanho da distância entre as duas sementes do
próprio Damoiseau, −0,0068. Com duas sementes de controle, a comparação não consegue distinguir
nada mais fino do que o que muda de uma semente para outra. A margem foi definida sem medições
suficientes do ruído de semente para saber disso.

**O ponto de operação não viaja.** O limiar de cada achado foi escolhido na validação para pegar
pelo menos 90% dos positivos. No pneumotórax ele pega 82%, tanto no teste próprio quanto na
reserva, com 629 e 170 positivos. Não é ruído de amostragem. Na reserva, cardiomegalia,
consolidação e nódulo ficam em 84–85%. Então nenhum limiar do NIH vai para lugar nenhum com a
etiqueta "sensibilidade 0,9". Todo local novo precisa recalcular o próprio ponto de operação nos
próprios dados.

**Um piso que disparou sem ninguém ouvir.** A regra pré-registrada do derrame pergunta se as
respostas mais confiantes do modelo atingem um valor preditivo positivo de 0,80. Em uma fatia fina
da validação, atingiram, com 0,82, como já tinha acontecido com as duas sementes do Damoiseau. Lido
na cobertura em que a v1 foi julgada, cai para 0,74. É ruído de cauda, não uma propriedade do
modelo, e toda frase positiva mantém o aviso de revisão humana. O próprio registro da rodada não
apontou a queda: o código comparava o piso com a zona errada de previsões. A revisão adversarial
pegou, e a correção entrou no commit seguinte.

**Conhecido e não medido.** No NIH, muitas radiografias positivas para pneumotórax já mostram um
dreno de tórax. Um bom AUROC para pneumotórax pode ser, em parte, um bom detector de dreno. Sem
anotações de dreno, isso fica declarado aqui, e não medido.

**Uma regra foi escrita depois do resultado.** Depois da v1, um achado só conta como alvo se for
*utilizável* nos dois conjuntos reservados. Essa regra foi escrita com estes números à vista, então
vale a partir da próxima rodada e não reclassifica esta.

## Próximos passos

1. As rodadas depois da v1: uma segunda semente, 448 pixels, uma agenda de taxa de aprendizado. Cada
   uma é pré-registrada contra esta rodada e suas sementes, e juntas ganham a própria entrada.
2. Validação externa nas radiografias de tórax de uma clínica, sob um protocolo fixado antes de ver
   qualquer previsão. Os rótulos de referência vêm dos laudos assinados da clínica, lidos por um
   modelo que roda localmente. Nem imagens nem textos de laudo saem das máquinas da clínica, e nada
   disso entra neste repositório. O ponto de operação é recalculado lá, com esses dados.

---

*O Findings é um projeto de pesquisa e portfólio. Não é um dispositivo médico, não foi
liberado por nenhum órgão regulador e não deve ser usado no cuidado de pacientes. Toda
saída leva, por projeto, um aviso de revisão humana.*
