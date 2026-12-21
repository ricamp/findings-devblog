---
layout: "post"
title: "Conheça o Greulich"
date: "2026-10-26"
numero: "0006"
resumo: "O Findings tem uma terceira linhagem de modelos. O Greulich estima a idade óssea a partir de uma radiografia de mão e punho de uma criança: quão maduro o esqueleto parece, em meses, que é o que o pediatra compara com a idade real quando há dúvida sobre o crescimento. Nada foi…"
permalink: "/pt/2026/10/26/0006-meet-greulich/"
tag: "new model"
model: "Greulich"
commit: "91ac154"
model_key: "greulich"
arte_ascii: "   __    ___    ___   _ __  __    __   __   _ __\n ,'_/   / o |  / _/  /// / / /   / / ,'_/  /// /\n/ /_n  /  ,'  / _/  / U / / /_  / / / /_  / ` /\n|__,' /_/`_\\ /___/  \\_,' /___/ /_/  |__/ /_n_/"
---

## Em resumo

O Findings tem uma terceira linhagem de modelos. O **Greulich** estima a idade óssea a partir
de uma radiografia de mão e punho de uma criança: quão maduro o esqueleto parece, em meses, que
é o que o pediatra compara com a idade real quando há dúvida sobre o crescimento. Nada foi
treinado ainda. Esta entrada é sobre para que serve o modelo, o que o radiologista deve ver e
por que a primeira tarefa é reproduzir o resultado publicado por outra equipe antes de construir
qualquer coisa minha, a lição que a entrada 0005 pagou para aprender.

## O que mudou

### O nome

Todos os outros modelos daqui levam o nome de um sinal que se vê na imagem. O Greulich leva o
nome de um livro. Nos anos 1950, William Greulich e Idell Pyle publicaram um atlas de
radiografias da mão, uma prancha por idade e sexo, e os radiologistas ainda leem a idade óssea
colocando o exame do paciente ao lado dessas pranchas e procurando a mais parecida. O atlas não
é um achado. É a referência com que o leitor compara, e é exatamente isso que este modelo deve
ser: uma comparação que o radiologista pode conferir, não um veredito.

### Um tipo diferente de resposta

O Damoiseau responde sim ou não sobre um achado. O Segond respondia a uma dúzia de perguntas de
sim ou não sobre um joelho. O Greulich responde um número, em meses, e o erro também é medido em
meses. É o primeiro problema de regressão do projeto e o primeiro em que "quanto errou" importa
mais do que "quantas vezes errou".

O radiologista deve ver mais do que um número. O plano para a tela é a estimativa e mais quatro
regiões da mão (rádio e ulna distais, ossos do carpo, metacarpos, falanges), cada uma com a idade
que aparenta ter. Quando as regiões discordam, a tela avisa e aponta qual olhar primeiro. Clicar
em uma região mostra o recorte do paciente entre o mesmo recorte de um caso de referência um pouco
mais novo e o de um pouco mais velho. O radiologista aceita a estimativa, corrige o valor ou
corrige uma região. O laudo é sempre de quem lauda.

Nada disso existe ainda, e a camada de explicação tem seu próprio jeito de falhar: pode parecer
convincente e apontar para o osso errado. Isso tem de ser medido contra o que um radiologista
apontaria, não suposto.

### Primeiro, a receita

A entrada 0005 termina com um hábito que vale manter: antes de construir sem ajuda, descobrir o
que já funciona. Para idade óssea, um modelo recente chamado Deeplasia (Rassmann et al.,
*Pediatric Radiology*, 2024) relata diferença média absoluta de 3,87 meses no teste público do
RSNA Pediatric Bone Age, com o código publicado. Então o primeiro passo é reproduzir esse número
nas minhas mãos: um conjunto de EfficientNets lendo a mão com máscara, a 512 e 1024 pixels, com o
sexo da criança como entrada. Até esse número sair, não há referência para melhorar, só um
palpite.

As licenças foram anotadas antes da primeira rodada de treino, não depois. Tanto o dataset da
RSNA quanto o código do Deeplasia são para pesquisa não comercial. Isso define para que serve a
reprodução: ela é régua e parceira de treino, e nada treinado a partir dela vai para produto
nenhum.

### A única exceção à regra de nunca espelhar

A primeira regra deste repositório é que as imagens nunca são espelhadas. Em uma radiografia de
tórax, o espelhamento leva o coração para o lado errado; em uma ressonância de joelho, troca
medial por lateral, e metade dos rótulos do Segond citava um lado. O modelo aprenderia a anatomia
errada, e a métrica não perceberia.

A idade óssea é a primeira tarefa em que esse argumento não vale. O rótulo é um único número para
a mão inteira, e espelhar a mão não deixa o esqueleto mais velho nem mais novo. Então o Greulich
ganha uma exceção estreita e registrada: o espelhamento horizontal é permitido na transformação de
treino, definido em exatamente um lugar do código e em nenhum outro. Não vale na avaliação, nem na
inferência, nem no aumento de dados em tempo de teste. Um teste de trava confere as duas metades
dessa frase. A regra não ficou mais fraca; ganhou um motivo escrito ao lado.

A capa acima saiu do mesmo tema por acaso. Das 571 fontes do `pyfiglet`, exatamente uma desenha
GREULICH na caixa de 48 por 4 que toda capa precisa preencher, e ela se chama `flipped`: escreve o
nome de cabeça para baixo. A capa usa então as letras espaçadas em `eftitalic`, que cabe na mesma
caixa e pode ser lida do lado certo.

## Números

| Item | Valor |
|---|---|
| Greulich, resultado treinado | **Nenhum.** Nada foi treinado ainda |
| Alvo a reproduzir | MAD de 3,87 meses no teste da RSNA (Deeplasia, conforme publicado) |
| Dados | RSNA Pediatric Bone Age: 12.611 de treino, 1.425 de validação, 200 de teste |
| Régua construída | MAD, RMSE, viés médio, MAD por sexo e faixa etária; referência sem imagem (mediana da idade óssea por sexo, só do treino) |
| Orçamento | Cota gratuita de GPU do Kaggle, teto de três semanas |

As 200 imagens de teste são abertas uma única vez. Antes disso, um pré-registro fixa a janela em
que a reprodução precisa cair. Minha proposta de trabalho é 4,4 meses ou menos, cerca de dois
erros-padrão acima do número publicado para um teste tão pequeno; é no pré-registro que esse número
passa a valer. Se não cair na janela, a investigação acontece na validação, e o teste continua
fechado.

## O que eu errei

Nada rodou, então nada deu errado ainda. Vale escrever agora o que os números planejados não vão
nos dizer, antes que cheguem e pareçam definitivos.

O dataset da RSNA não informa a identidade dos pacientes. A segunda regra do projeto é dividir por
paciente, porque a mesma criança é radiografada várias vezes enquanto se acompanha o crescimento.
Aqui essa regra não pode ser cumprida: as divisões oficiais são por imagem, e a reprodução precisa
usá-las para ser comparável. O hash das imagens entre as divisões pega duplicatas exatas e nada
mais. A limitação é declarada, não resolvida, e todo número desta reprodução a carrega.

A idade de referência também é uma leitura. Os 200 rótulos do teste são médias de seis
radiologistas, então a diferença média absoluta mede concordância com leitores, não distância da
verdade biológica. Um modelo não consegue superar de forma significativa a discordância entre as
pessoas que fizeram seus rótulos, e um número abaixo dela deve ser tratado como vazamento até prova
em contrário.

## Próximos passos

1. Conferência prévia nos dados reais: contagens contra o arquivo de anotações e busca de
   duplicatas entre as divisões, antes de gastar tempo de GPU.
2. O pré-registro e, depois, o menor modelo do conjunto primeiro. Se o orçamento apertar, o modelo
   de 1024 pixels é o primeiro a sair, e esse corte fica escrito antes da primeira rodada, não
   depois.
3. A volta do Damoiseau, prometida na entrada 0005, ganha a própria entrada, em vez de um parágrafo
   aqui.

---

*O Findings é um projeto de pesquisa e portfólio. Não é um dispositivo médico, não foi
liberado por nenhum órgão regulador e não deve ser usado no cuidado de pacientes. Toda
saída leva, por projeto, um aviso de revisão humana.*
