---
layout: "post"
title: "Damoiseau em pausa, e a máquina que gasta a GPU"
date: "2026-08-18"
numero: "0004"
resumo: "O Damoiseau, o modelo de radiografia de tórax que foi o assunto deste blog por três entradas, está em pausa. Não foi abandonado nem fracassou: está pausado, com AUROC de 0,8792 em dados de teste reservados e a calibração no lugar. Apareceu uma competição com prazo, e prazo é…"
permalink: "/pt/2026/08/18/0004-damoiseau-on-pause/"
tag: "new model"
model: "Segond"
commit: "86adba5"
model_key: "segond"
arte_ascii: " _______ _______ _______ _______ _______ _____\n|     __|    ___|     __|       |    |  |     \\\n|__     |    ___|    |  |   -   |       |  --  |\n|_______|_______|_______|_______|__|____|_____/"
---

## Em resumo

O Damoiseau, o modelo de radiografia de tórax que foi o assunto deste blog por três
entradas, está em pausa. Não foi abandonado nem fracassou: está pausado, com AUROC de 0,8792
em dados de teste reservados e a calibração no lugar. Apareceu uma competição com prazo, e
prazo é a única coisa que um projeto de portfólio nunca tem. Então agora existe uma segunda
linhagem de modelos, chamada **Segond**, que lê ressonância de joelho em vez de radiografia
de tórax. E existe uma terceira coisa, chamada **Ernst**, que não é um modelo: ela decide
para onde vai o tempo de GPU.

Esta entrada é sobre por que um prazo mudou a forma do projeto, e não sobre como vai a
competição. Essa parte vem depois, e a última seção explica por quê.

## O que mudou

### Damoiseau, congelado onde está

A entrada 0002 o mediu e a 0003 o calibrou. O estado em que ele fica pausado: AUROC de
0,8792 no teste, IC 95% 0,859–0,900, treinado em um subconjunto do NIH ChestX-ray14, com
escala de Platt ajustada em previsões reais da validação. Nada disso está terminado. O
modelo nunca foi treinado no dataset completo, os limiares foram derivados de novo uma vez e
nunca revalidados, e o plano de dividir o teste por instituição, e não só por paciente,
continua sendo só um plano.

É desconfortável escrever que se pausou algo nesse estado, e esse é o principal motivo para
escrever.

### Por que um prazo muda a natureza do trabalho

Sem prazo, o custo de um experimento ruim é o experimento. Você roda, não funciona, roda
outro. A computação é uma despesa de fundo, e a atenção é o orçamento de verdade.

Com prazo e uma cota fixa de horas de GPU, isso se inverte. A pergunta deixa de ser *quão bem
consigo treinar este modelo* e passa a ser *qual experimento merece a próxima hora*. São
problemas diferentes, e ser bom no primeiro não resolve o segundo. Dá para perder uma
competição sem nunca rodar um treino ruim, só por rodar os treinos certos na ordem errada.

É por isso, e só por isso, que o projeto ganhou um terceiro componente, e não apenas um
segundo modelo.

### Segond

Batizado do mesmo jeito que o Damoiseau, com o nome do sinal radiológico que procura. A
fratura de Segond é uma lasca de osso arrancada da borda externa da tíbia, no joelho. É
pequena, fácil de passar despercebida, e importa sobretudo pelo que vem junto: encontre a
lasca, e o ligamento cruzado anterior está rompido quase sempre. Um achado minúsculo que
testemunha outro, grande, o que descreve bem o que este projeto inteiro está tentando
construir.

Duas coisas fazem dele um problema de engenharia diferente do Damoiseau, e não o mesmo
problema com imagens novas. Ele lê exames de ressonância, que são pilhas de cortes, e não um
quadro único. E é multirrótulo: em vez de responder a uma pergunta de sim ou não sobre
derrame, responde a uma dúzia de perguntas sobre um joelho de uma só vez, em que as respostas
são correlacionadas e algumas são raras.

A arquitetura não mudou, de propósito: codificador de imagem → cabeça de achados → gerador de
texto, três peças substituíveis, com o achado inspecionável antes de virar frase. Se essa
decomposição só funcionasse para um achado em uma modalidade, nunca teria valido muito.

### Ernst

O Ernst é a camada que responde "para onde vai a próxima hora de GPU". Não é um framework de
AutoML nem um otimizador aprendido. São três peças: um executor que transforma uma
configuração em uma rodada padronizada e registrada; um modelo substituto que aprende com as
rodadas registradas a prever, pelo começo, como uma rodada vai terminar, para que uma ruim
possa ser interrompida cedo; e um proponente que rascunha lotes de experimentos para uma
pessoa aprovar. Ele nunca lança uma rodada completa por conta própria.

O nome vem da ressonância magnética nuclear. Richard Ernst ganhou um Nobel por tornar a
ressonância rápida, por mudar como o sinal é adquirido, e não o que ele mostra. O ângulo de
Ernst é o ângulo de inclinação que rende mais sinal por unidade de tempo. É otimização com
orçamento de tempo, exatamente a função em questão. Os outros nomes do projeto são epônimos de
coisas que se veem em uma imagem; este é o epônimo de como se gasta o relógio, o nível certo
para algo que nunca olha para um pixel.

## Números

| Métrica | Valor |
|---|---|
| Damoiseau, congelado | AUROC 0,8792 (teste), IC 95% 0,859–0,900, Hanley–McNeil |
| Damoiseau, calibração | Platt, ajustada em previsões da validação (entrada 0003) |
| Segond, resultado treinado | **Nenhum.** Nada foi treinado ainda |
| Ernst, rodadas registradas | **Zero.** O registro existe e está vazio |

Não há números do Segond nesta entrada, e isso é uma escolha, não um esquecimento. A
competição está aberta. As regras proíbem republicar os dados e, além das regras, as medidas
mais interessantes de contar são exatamente as que economizariam várias semanas a um
concorrente. Publicá-las agora seria pagar o trabalho dos outros com o meu próprio prazo.

Então as entradas técnicas sobre o Segond estão escritas e não publicadas. Elas entram no ar
depois que a competição fechar, datadas e sem edição. Um devblog que só publica o que convém
não merece ser lido, então vale dizer com clareza que este está segurando coisas, por quanto
tempo e por quê.

## O que eu errei

Construí o Ernst inteiro antes de rodá-lo uma única vez.

Três módulos, 868 linhas, 50 testes passando. O registro em que ele escreve nunca teve uma
linha. E as próprias regras do Ernst o impedem de trabalhar nesse estado: ele não pode
classificar uma configuração acima de outra até que duas coisas tenham sido medidas, quão bem
rodadas curtas e baratas preveem a ordem das completas e quanto a pontuação se move entre duas
rodadas idênticas que só diferem na semente aleatória. Nenhuma das duas é mensurável com zero
rodadas registradas.

Ou seja, construí um sistema para tomar decisões cuja primeira decisão está travada por dados
que eu não tinha coletado. Os testes passam, e são testes honestos, mas verificam que a coisa
se recusa corretamente a responder. Não é o mesmo que verificar que ela responde certo, e por
um tempo deixei os sinais verdes ocuparem o lugar dessa diferença.

A segunda metade daquela medida de ruído é o que eu diria para qualquer pessoa fazer primeiro
em um projeto assim. Até saber quanto a sua pontuação se move quando nada muda, toda
comparação é um palpite vestido de número, e você vai levar meses para descobrir.

## Próximos passos

1. A primeira rodada de GPU do Segond, cujo propósito real não é uma pontuação, e sim o piso
   de ruído: a mesma configuração e o mesmo código, duas vezes, mudando só a semente. Tudo o
   que o Ernst fizer depois se apoia nesse número.
2. O Ernst ganha a própria entrada quando o registro tiver rodadas e o modelo substituto tiver
   sido conferido com algo além de histórico sintético.

---

*O Findings é um projeto de pesquisa e portfólio. Não é um dispositivo médico, não foi
liberado por nenhum órgão regulador e não deve ser usado no cuidado de pacientes. Toda
saída leva, por projeto, um aviso de revisão humana.*
