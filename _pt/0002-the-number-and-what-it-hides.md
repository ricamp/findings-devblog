---
layout: "post"
title: "Damoiseau v1: o número e o que ele esconde"
date: "2026-08-15"
numero: "0002"
resumo: "O Damoiseau v1 alcançou um AUROC de 0,879 para derrame pleural em dados de teste reservados: dentro da faixa publicada, com 22% do dataset, em uma GPU gratuita do Kaggle. Essa é a boa notícia, e é a parte menos interessante desta entrada. O modelo ordena bem as radiografias e…"
permalink: "/pt/2026/08/15/0002-the-number-and-what-it-hides/"
tag: "model update"
model: "Damoiseau v1"
commit: "8b83b17"
model_key: "damoiseau"
---

## Em resumo

O Damoiseau v1 alcançou um AUROC de **0,879** para derrame pleural em dados de teste
reservados: dentro da faixa publicada, com 22% do dataset, em uma GPU gratuita do Kaggle.
Essa é a boa notícia, e é a parte menos interessante desta entrada. O modelo ordena bem as
radiografias e as *mede* mal: quando diz 0,70, a resposta real está mais perto de 0,30. O
AUROC não enxerga isso, e é exatamente por isso que o número parecia bom. A correção não
exige treinar de novo, e tudo o que vem depois fica bloqueado até ela chegar.

## O que mudou

Primeira rodada de treino de verdade. NIH ChestX-ray14, subconjunto de 25.000 imagens
(cerca de 22% do total), 224 px, `convnext_tiny` pré-treinada no ImageNet, cinco épocas,
lotes de 32, `pos_weight` calculado no treino para compensar o desequilíbrio entre classes.
Kaggle T4.

A divisão é por paciente, verificada com sobreposição zero, e a prevalência se mantém perto
de 12% em treino, validação e teste. A segunda trava, que calcula o hash das imagens para
pegar a mesma foto em duas partes com nomes diferentes, também passou. É a verificação que
mais me importa, porque vazamento é a falha que tem cara de sucesso, e é a que mais me
envergonharia publicar.

## Números

Teste, n = 3.869, prevalência 12,3%:

| Métrica | Valor |
|---|---|
| **AUROC (teste)** | **0,8792**, IC 95% 0,859–0,900 (Hanley–McNeil, n⁺=475, n⁻=3.394) |
| AUROC (validação, melhor época 3/5) | 0,8497, *corrigido, ver nota abaixo* |
| Brier | 0,1048 |
| Limiar de operação (da validação, sensibilidade ≥ 0,90) | 0,0517 |
| Sensibilidade / Especificidade | 0,962 / 0,542 |
| VPP / VPN | 0,227 / 0,990 |
| VP / FP / FN / VN | 457 / 1.556 / 18 / 1.838 |

O AUROC publicado para derrame pleural fica em torno de 0,88–0,93, então 0,879 com um
quinto dos dados é onde uma primeira rodada deveria cair. A diferença entre validação e
teste cabe no intervalo de confiança e não quer dizer nada. Nenhum sinal de vazamento.

**Leia as contagens antes de comemorar o AUROC.** Com um limiar ajustado para
sensibilidade, o modelo sinaliza 2.013 radiografias e acerta em 457. Setenta e sete por
cento dos alarmes são falsos. É uma troca defensável para rastreamento, já que ele perde 18
de 475 derrames, mas "AUROC 0,879" e "três em cada quatro alertas estão errados" são o
mesmo modelo, e só uma dessas frases aparece nos resumos de artigos.

## O que eu errei

**O modelo tem excesso de confiança sistemático, e a métrica principal não enxerga isso.**

Agrupando por probabilidade prevista, as frequências prevista e observada se separam na
mesma direção em toda a escala:

```
faixa         média prevista    frequência observada
-----------   --------------    --------------------
mais alta          0,82                0,57
seguinte           0,66                0,28
```

Todas as faixas superestimam. A causa é quase certamente o `pos_weight` na
`BCEWithLogitsLoss`: ele corrige o desequilíbrio de classes dentro da função de perda e
cobra por isso inflando a escala de probabilidade na saída. A ordem sobrevive: a frequência
observada ainda sobe de forma monotônica junto com a probabilidade prevista, e é justamente
por isso que o AUROC está satisfeito. O AUROC não muda com nenhuma transformação monotônica
das pontuações. Ele mede se o modelo ordena. Não diz nada sobre os números significarem
alguma coisa.

Não é uma queixa acadêmica. O Findings foi feito para entregar uma probabilidade a um
gerador de texto que converte probabilidade em redação. Os limiares que hoje estão no
`report.py`, 0,20 e 0,70, foram escritos supondo que o número significa o que diz. Ligar o
classificador ao gerador agora produziria frases de laudo com confiança inflada, que é
exatamente a falha que a regra de revisão humana existe para conter. **Por isso a ponte
continua desligada.** Não é teatro de cautela: o componente está comprovadamente
inadequado, por medição, para o trabalho que lhe caberia.

Eu planejava ligar os dois neste mês. Foi a tabela de calibração que impediu, e eu não a
teria lido se o AUROC tivesse saído pior. Uma pontuação medíocre é auditada. Uma pontuação
boa é aceita.

A parte recuperável: a monotonicidade significa que a ordenação está certa e que a escala
pode ser consertada depois. A calibração posterior, por Platt ou isotônica, ajustada na
**validação** e nunca no teste, custa segundos e nenhuma GPU.

## Próximos passos

1. A ferramenta de calibração já existe no repositório (`src/calibrate.py`, commit
   `ccfec7b`): ela ajusta Platt e isotônica lado a lado e relata o resultado dentro e fora
   da amostra, porque dentro da amostra a isotônica leva vantagem por construção, já que
   tem liberdade para decorar a validação. Ela ainda não rodou nas previsões reais do
   Damoiseau, só em dados sintéticos. Para isso falta mais uma rodada no Kaggle, para
   exportar as probabilidades da validação em CSV; os 45 GB de imagens ficam lá, mas as
   probabilidades cabem em uma planilha.
2. Entrada 0003: calibração aplicada a previsões reais, antes e depois.
3. Só então, a ponte para o texto do laudo.

## Correção de 15/08/2026

Esta entrada informava originalmente um AUROC de validação de **0,8557 na melhor época
4/5**. O número estava errado. O checkpoint guarda a própria procedência:

```
epoca: 3
val_auroc: 0.8496968782230272
```

Refazer a avaliação na validação com o mesmo `best.pt` devolveu `0.8496968782230272`,
idêntico até o décimo sexto dígito, com o limiar de operação em `0.05170226842164993`, o
mesmo valor já registrado na rodada original. A divisão se reproduziu exatamente, com 3.533
imagens.

O número antigo também contradiz o código de treino: o `train.py` só grava o `best.pt`
quando o AUROC de validação supera o melhor anterior, então um pico de 0,8557 na época 4
teria deixado `epoca: 4` no checkpoint. Não deixou. A curva por época foi transcrita à mão
da saída do notebook, porque o `history.json` nunca foi recuperado da sessão, e o erro
entrou ali.

**Os números do teste não foram afetados.** AUROC 0,8792, Brier 0,1048 e as contagens
vieram todos deste mesmo checkpoint e já tinham sido reproduzidos a partir dele.

Existe uma piada óbvia aqui, e não vou fugir dela: uma entrada sobre como um número bonito
escapa da conferência saiu com um número que eu não tinha conferido no próprio artefato. O
AUROC de validação nunca sustentou nada; nenhuma parte do argumento depende dele, e foi
exatamente por isso que passou. O achado de calibração continua de pé, a conclusão continua
de pé, e o número agora é o que o checkpoint diz. Daqui em diante, o `history.json` é um
artefato obrigatório.

---

*O Findings é um projeto de pesquisa e portfólio. Não é um dispositivo médico, não foi
liberado por nenhum órgão regulador e não deve ser usado no cuidado de pacientes. Toda
saída leva, por projeto, um aviso de revisão humana. Todos os dados usados aqui vêm de
datasets públicos de pesquisa.*
