---
layout: "post"
title: "Conheça o Damoiseau"
date: "2026-08-15"
numero: "0001"
resumo: "Exerço a medicina e estou construindo um modelo de visão computacional que lê radiografias de tórax e transforma o que vê em uma frase de laudo. O primeiro modelo já tem nome, Damoiseau, um primeiro achado como alvo, o derrame pleural, e um primeiro número no placar. Esta…"
permalink: "/pt/2026/08/15/0001-meet-damoiseau/"
tag: "new model"
model: "Damoiseau"
commit: "af88f02"
model_key: "damoiseau"
arte_ascii: " ___   __   __  __  __  __  ___  ___   __  _  _\n(   \\ (  ) (  \\/  )/  \\(  )/ __)(  _) (  )( )( )\n ) ) )/__\\  )    (( () ))( \\__ \\ ) _) /__\\ )()(\n(___/(_)(_)(_/\\/\\_)\\__/(__)(___/(___)(_)(_)\\__/"
---

## Em resumo

Exerço a medicina e estou construindo um modelo de visão computacional que lê
radiografias de tórax e transforma o que vê em uma frase de laudo. O primeiro modelo já
tem nome, **Damoiseau**, um primeiro achado como alvo, o derrame pleural, e um primeiro
número no placar. Esta entrada é a linha de largada: o que é o projeto, por que ele é
construído assim e o que precisaria ser verdade para funcionar. Os números vêm na próxima
entrada.

## O que mudou

O projeto tem nome, forma e, agora, um modelo para mostrar.

O **Findings** detecta e para por aí. Transformar um achado em texto final de laudo é
outra tarefa, deixada de propósito fora deste projeto. Manter as duas separadas é a
grande aposta do desenho, e ela vai contra a corrente: o caminho óbvio em 2026 é um único
modelo de visão e linguagem, em que entra imagem e sai parágrafo. Não é o que estou
fazendo. O Findings são três peças substituíveis:

```
codificador de imagem → cabeça de achados → gerador de texto
```

O motivo é que um achado que você pode inspecionar antes de virar texto é um achado que
você pode contestar. Quando um modelo de ponta a ponta escreve "pequeno derrame pleural à
direita", não dá para perguntar em qual metade da frase ele confiava. Quando a cabeça
devolve uma probabilidade e o gerador converte probabilidade em redação, dá. Isso vale
alguma perda de acurácia, e imagino que vá custar alguma.

**O primeiro modelo se chama Damoiseau.** Em uma radiografia de tórax em pé, o líquido
pleural não fica plano. Ele sobe pela parede lateral do tórax e desenha uma borda superior
em S, a curva de Ellis–Damoiseau, descrita no século XIX pela percussão, muito antes de
alguém poder fotografá-la. O derrame pleural é o primeiro achado do projeto, então o modelo
leva o nome do sinal.

O nome segue uma convenção, não é enfeite. `Damoiseau` é a linhagem do modelo; `v1` e `v2`
são rodadas de treino dentro dela. Mudar a arquitetura ou o dataset de base rende um nome
novo, vindo de outro sinal radiológico, e não um número maior. Os nomes dos arquivos de
checkpoint continuam mecânicos e separados.

**Por que começar pela radiografia de tórax.** Não por ser o problema mais valioso, mas por
ser aquele em que eu mesmo consigo fazer a revisão. O derrame pleural é visualmente
robusto, está bem representado no dataset público NIH ChestX-ray14, e consigo confirmar ou
rejeitar uma resposta do modelo em uns dois segundos. Um projeto em que você não consegue
conferir o rótulo é um projeto em que você vai acreditar nas próprias métricas por meses.

**Três regras que o código impõe, e não só a documentação.** Elas estão no `CLAUDE.md` do
repositório e são verificadas em testes:

1. **Nunca espelhar a imagem na horizontal.** É o aumento de dados padrão de todo tutorial
   de visão computacional e, aqui, está clinicamente errado: o espelhamento transforma um
   derrame à direita em um à esquerda e mantém o rótulo original. Uma trava percorre a
   sequência de transformações e interrompe a execução, inclusive com `RandAugment` e
   similares, que escondem um espelhamento lá dentro.
2. **Divisão por paciente, nunca por imagem.** Um paciente com doze radiografias espalhadas
   entre treino e teste é vazamento, e vazamento tem exatamente a cara do sucesso. Uma
   segunda trava calcula o hash das imagens e falha se a mesma foto aparecer em duas
   partes com nomes de arquivo diferentes.
3. **Dados com acesso credenciado nunca saem da máquina local.** O NIH é de uso livre. O
   MIMIC-CXR não é, e seu termo de uso é um contrato.

O número que merece desconfiança é 0,99. O AUROC publicado para derrame pleural fica em
torno de 0,88–0,93. Qualquer coisa quase perfeita na primeira tentativa significa que eu
quebrei algo, não que resolvi algo.

## Números

Ainda não há o que relatar, de propósito: esta entrada é o anúncio. O Damoiseau v1 foi
treinado uma vez, em um subconjunto, em uma GPU alugada, e ficou dentro da faixa esperada.
Também saiu mal calibrado, de um jeito que importa mais do que a pontuação. Isso é assunto
da entrada 0002.

## O que eu errei

É cedo demais para ter errado sobre o modelo. O que posso apontar é a aposta que pode
falhar: a arquitetura em três peças supõe que um achado inspecionável vale mais do que a
acurácia de ponta a ponta. Se a diferença for grande, essa suposição fica cara, e prefiro
descobrir cedo e dizer aqui a descobrir em silêncio e parar de publicar.

A segunda ressalva sobre esta entrada: anunciar um projeto é a coisa mais barata de
escrever e a mais fácil de escrever com confiança. Nada aqui foi testado contra a
realidade ainda.

## Próximos passos

1. Entrada 0002, Damoiseau v1: o primeiro número de verdade e o problema de calibração que
   impede ligar o classificador ao texto do laudo.
2. Calibração posterior ao treino, ajustada na validação.
3. Credenciamento no PhysioNet, que libera o MIMIC-CXR e, mais adiante, a geração de laudos
   em vez da classificação.

## Nota de 15/08/2026

Esta entrada citava originalmente um aplicativo separado, o **Laudo**, como a peça que
transforma um achado em texto de laudo, e trazia a frase "O Findings detecta, o Laudo
escreve". Essa apresentação foi retirada do texto inteiro.

O Laudo é outro projeto meu, e juntar os dois em público sugeria uma dependência que não
existe. O Findings se sustenta sozinho: ele desenvolve os modelos. Quando se fala aqui em
texto de laudo, trata-se do gerador de texto dentro do Findings, não de outro produto.

A tese de arquitetura não mudou: detecção e escrita continuam sendo componentes separados,
e este projeto não é um modelo único em que entra imagem e sai parágrafo. Só saiu o nome do
que ficava do outro lado dessa linha.

---

*O Findings é um projeto de pesquisa e portfólio. Não é um dispositivo médico, não foi
liberado por nenhum órgão regulador e não deve ser usado no cuidado de pacientes. Toda
saída leva, por projeto, um aviso de revisão humana. Todos os dados usados aqui vêm de
datasets públicos de pesquisa.*
