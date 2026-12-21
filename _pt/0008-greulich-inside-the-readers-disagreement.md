---
layout: "post"
title: "Greulich, dentro da discordância entre leitores"
date: "2026-12-14"
numero: "0008"
resumo: "O Greulich, o modelo de idade óssea, tem sua primeira versão treinada, e ela foi treinada com imagens clínicas, não públicas. Em um teste lacrado de 555 radiografias de mão, aberto uma única vez, a estimativa ficou em média a 6,14 meses do laudo do radiologista (IC 95%…"
permalink: "/pt/2026/12/14/0008-greulich-inside-the-readers-disagreement/"
tag: "major model update"
model: "Greulich v0"
commit: "fe7f504"
model_key: "greulich"
arte_ascii: "   __    ___    ___   _ __  __    __   __   _ __\n ,'_/   / o |  / _/  /// / / /   / / ,'_/  /// /\n/ /_n  /  ,'  / _/  / U / / /_  / / / /_  / ` /\n|__,' /_/`_\\ /___/  \\_,' /___/ /_/  |__/ /_n_/"
---

## Em resumo

O Greulich, o modelo de idade óssea, tem sua primeira versão treinada, e ela foi treinada com
imagens clínicas, não públicas. Em um teste lacrado de 555 radiografias de mão, aberto uma única
vez, a estimativa ficou em média a 6,14 meses do laudo do radiologista (IC 95% 5,74–6,56). Dois
radiologistas lendo os mesmos exames discordaram em 7,43 meses. Ou seja, o modelo fica dentro da
discordância entre leitores humanos, que é o máximo que um único laudo consegue mostrar. Ele está
congelado como **Greulich v0** para uso interno em modo sombra. Não escreve laudos e não é um
dispositivo médico. O número vem de uma única clínica e de um único período, e ainda não sei quão
bem ele se sustenta fora deles.

<figure class="ilustracao">
  <img src="/assets/posts/0008-cianotipia.jpg" width="1672" height="941"
       loading="lazy" decoding="async" alt="Duas impressões azuis de mãos sobrepostas coincidem no punho e se afastam na ponta dos dedos.">
  <figcaption><span aria-hidden="true">/</span> Duas leituras da mesma mão. Ilustração conceitual.</figcaption>
</figure>

## O que mudou

### De uma receita emprestada para a nossa

A entrada 0006 prometeu reproduzir um modelo publicado antes de construir qualquer coisa minha.
Isso aconteceu. A trilha de pesquisa (P1) reproduziu o Deeplasia no teste público da RSNA com 4,35
meses, contra os 3,87 publicados, dentro da janela fixada antes. Depois a P1 foi levada às imagens
da própria clínica e piorou: 7,59 meses em relação aos laudos, lendo em média 3,5 meses a mais do
que o radiologista.

Essa diferença podia significar que o modelo não viaja bem. Também podia significar que a régua tem
ruído. O laudo da clínica é a leitura de um radiologista, então reli 120 desses exames sem ver o
laudo nem o modelo, com a idade da criança na tela, como a clínica lê. Minhas leituras diferiram
dos laudos em 7,43 meses. Não se pode esperar que um modelo concorde com um leitor mais do que um
segundo leitor concorda, e esse número virou o corte para tudo o que veio depois.

A trilha comercial (C2) não podia reaproveitar nada da P1. Os dados da RSNA e o código do Deeplasia
são para pesquisa não comercial, então nem os pesos, nem o código, nem o segmentador treinado na
RSNA podiam passar para cá. A C2 começa do zero:

- **Imagens:** imagens privadas de uma clínica de diagnóstico por imagem em São Paulo. São 2.890
  exames, divididos por paciente em treino, validação e um teste lacrado. Os 120 pacientes com dupla
  leitura ficam no teste.
- **Rede de base:** DINOv2 ViT-B/14, com código e pesos sob licença Apache 2.0. Um dataset do
  tamanho de uma clínica não chega a lugar nenhum sem pré-treino. A mesma rede, treinada a partir de
  pesos aleatórios, estacionou em 28,9 meses na validação, contra 6,1 com o DINOv2.
- **Recorte:** nenhuma rede localiza a mão. Um limiar entre o fundo e as partes moles desenha a
  silhueta, um fechamento morfológico une os dedos, e uma margem de 10% envolve o conjunto.

### O recorte reprovou primeiro

Antes de qualquer treino, olhei 120 recortes, com uma regra escrita antes: mais de três recortes
ruins reprovam. A primeira versão cortava a ponta dos dedos em quase todos os exames. O limiar
estava no nível do osso, então as falanges distais saíam como ilhas soltas, e a caixa parava antes
delas. É uma falha barata de ver a olho e cara de descobrir em uma curva de perda. A correção põe o
limiar a um quarto do caminho entre o fundo e o osso, o que pega as partes moles da mão inteira. Ela
passou por uma segunda prova, em 120 recortes novos, sem nenhum ruim. A mudança foi registrada como
desvio datado antes que qualquer modelo visse uma imagem.

### v0: congelado e com permissão para dizer não

O modelo é a média de duas sementes, e os pesos estão congelados com somas de verificação conferidas
a cada carregamento. Em volta deles há uma camada fina que faz duas coisas de que o treino nunca
precisou:

- **Recusa imagens que não se parecem com as do treino:** pequenas demais, quase em branco ou com
  uma silhueta que não tem forma de mão. Os limites vêm das imagens de treino e rejeitam 2 das 1.986
  imagens de treino e nenhuma das 349 da validação.
- **Sinaliza saídas em que não se deve confiar:** idades fora da faixa de 15–228 meses em que foi
  treinado e casos em que as duas sementes discordam em mais de 10 meses.

Toda saída leva a mesma linha: sugestão para revisão de um radiologista, não um laudo.

## Números

<!-- grafico:0008-readers-ladder -->
<figure class="grafico">
<figcaption><strong>Dentro da discordância entre leitores</strong><span>diferença média absoluta em relação ao laudo, em meses; menor é melhor</span></figcaption>
<svg role="img" aria-label="Diferença média absoluta em relação ao laudo, em meses, com intervalos de confiança de 95%: radiologista contra radiologista 7,43 (6,08 a 8,85, n = 120); o modelo de pesquisa P1, de dados públicos, 7,50 no mesmo teste de 555 exames; Greulich C2 6,14 (5,74 a 6,56), à esquerda do corte pré-registrado de 7,4." width="100%" height="300" fill="currentColor">
<text x="0" y="14" class="g-nome" text-anchor="start">Radiologista × radiologista</text>
<text x="100%" y="14" class="g-valor" text-anchor="end">7,43</text>
<line x1="0" y1="36" x2="100%" y2="36" class="g-trilho" stroke="currentColor"></line>
<line x1="59.60%" y1="25" x2="59.60%" y2="47" class="g-corte" stroke="currentColor"></line>
<line x1="27.92%" y1="36" x2="94.40%" y2="36" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="27.92%" y1="31" x2="27.92%" y2="41" class="g-ic g-ref" stroke="currentColor"></line>
<line x1="94.40%" y1="31" x2="94.40%" y2="41" class="g-ic g-ref" stroke="currentColor"></line>
<circle cx="60.32%" cy="36" r="6" class="g-ponto g-ref"></circle>
<text x="0" y="61" class="g-nota" text-anchor="start">n = 120 · IC 95% 6,08–8,85</text>
<text x="0" y="98" class="g-nome" text-anchor="start">P1 · dados públicos</text>
<text x="100%" y="98" class="g-valor" text-anchor="end">7,50</text>
<line x1="0" y1="120" x2="100%" y2="120" class="g-trilho" stroke="currentColor"></line>
<line x1="59.60%" y1="109" x2="59.60%" y2="131" class="g-corte" stroke="currentColor"></line>
<circle cx="62.00%" cy="120" r="6" class="g-ponto g-ref"></circle>
<text x="0" y="145" class="g-nota" text-anchor="start">n = 555</text>
<text x="0" y="182" class="g-nome" text-anchor="start">Greulich C2 · dados da clínica</text>
<text x="100%" y="182" class="g-valor" text-anchor="end">6,14</text>
<line x1="0" y1="204" x2="100%" y2="204" class="g-trilho" stroke="currentColor"></line>
<line x1="59.60%" y1="193" x2="59.60%" y2="215" class="g-corte" stroke="currentColor"></line>
<line x1="19.76%" y1="204" x2="39.44%" y2="204" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="19.76%" y1="199" x2="19.76%" y2="209" class="g-ic g-c2" stroke="currentColor"></line>
<line x1="39.44%" y1="199" x2="39.44%" y2="209" class="g-ic g-c2" stroke="currentColor"></line>
<circle cx="29.36%" cy="204" r="6" class="g-ponto g-c2"></circle>
<text x="0" y="229" class="g-nota" text-anchor="start">n = 555 · IC 95% 5,74–6,56</text>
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
<text x="59.60%" y="294" class="g-nota" text-anchor="middle">corte pré-registrado: 7,4</text>
</svg>
<p class="grafico-nota"><span>imagens privadas de uma clínica de diagnóstico por imagem em São Paulo · só agregados</span><span>▛ não é um dispositivo médico</span></p>
</figure>
<!-- /grafico -->

| Métrica (teste lacrado, n = 555 exames, 481 pacientes) | Valor |
|---|---|
| Diferença média absoluta em relação ao laudo | **6,14 meses** (IC 95% 5,74–6,56, bootstrap por paciente) |
| Viés médio (modelo − laudo) | −0,41 mês |
| Leitura pré-registrada | no nível de um segundo leitor (corte 7,4) |
| Contra a P1, mesmos exames | −1,36 mês (IC 95% −1,87 a −0,82) |
| Nos 120 exames com dupla leitura | 5,58 contra o laudo, 7,52 contra o segundo leitor, 5,04 contra a média dos dois |
| Por sexo | F 5,73, M 6,64 |
| Por idade | 0–5 a 7,57 (n = 24), 5–10 a 6,53, 10–15 a 5,93, 15+ a 4,93 |

<!-- grafico:0008-error-tails -->
<figure class="grafico">
<figcaption><strong>Com que frequência ele erra feio</strong><span>proporção dos 555 exames do teste lacrado com erro acima de cada limite</span></figcaption>
<svg role="img" aria-label="Proporção de exames do teste com erro acima de 12, 18 e 24 meses: P1 21,1%, 7,6% e 0,9%; Greulich C2 11,9%, 2,2% e 0,4%." width="100%" height="256" fill="currentColor">
<defs><pattern id="g-hachura" width="6" height="6" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><line x1="0" y1="0" x2="0" y2="6" class="g-risco" stroke="currentColor"></line></pattern></defs>
<text x="0" y="14" class="g-nome" text-anchor="start">mais de 12 meses</text>
<g transform="translate(34 0)"><line x1="0" y1="21" x2="0" y2="69" class="g-eixo" stroke="currentColor"></line></g>
<text x="0" y="38" class="g-nota" text-anchor="start">P1</text>
<g transform="translate(34 0)">
<rect x="0" y="24" width="72.00%" height="18" class="g-barra g-p1"></rect>
<g transform="translate(8 0)"><text x="72.00%" y="38" class="g-valor" text-anchor="start">21,1%</text></g>
</g>
<text x="0" y="62" class="g-nota" text-anchor="start">C2</text>
<g transform="translate(34 0)">
<rect x="0" y="48" width="40.61%" height="18" class="g-barra g-c2"></rect>
<g transform="translate(8 0)"><text x="40.61%" y="62" class="g-valor" text-anchor="start">11,9%</text></g>
</g>
<text x="0" y="102" class="g-nome" text-anchor="start">mais de 18 meses</text>
<g transform="translate(34 0)"><line x1="0" y1="109" x2="0" y2="157" class="g-eixo" stroke="currentColor"></line></g>
<text x="0" y="126" class="g-nota" text-anchor="start">P1</text>
<g transform="translate(34 0)">
<rect x="0" y="112" width="25.93%" height="18" class="g-barra g-p1"></rect>
<g transform="translate(8 0)"><text x="25.93%" y="126" class="g-valor" text-anchor="start">7,6%</text></g>
</g>
<text x="0" y="150" class="g-nota" text-anchor="start">C2</text>
<g transform="translate(34 0)">
<rect x="0" y="136" width="7.51%" height="18" class="g-barra g-c2"></rect>
<g transform="translate(8 0)"><text x="7.51%" y="150" class="g-valor" text-anchor="start">2,2%</text></g>
</g>
<text x="0" y="190" class="g-nome" text-anchor="start">mais de 24 meses</text>
<g transform="translate(34 0)"><line x1="0" y1="197" x2="0" y2="245" class="g-eixo" stroke="currentColor"></line></g>
<text x="0" y="214" class="g-nota" text-anchor="start">P1</text>
<g transform="translate(34 0)">
<rect x="0" y="200" width="3.07%" height="18" class="g-barra g-p1"></rect>
<g transform="translate(8 0)"><text x="3.07%" y="214" class="g-valor" text-anchor="start">0,9%</text></g>
</g>
<text x="0" y="238" class="g-nota" text-anchor="start">C2</text>
<g transform="translate(34 0)">
<rect x="0" y="224" width="1.36%" height="18" class="g-barra g-c2"></rect>
<g transform="translate(8 0)"><text x="1.36%" y="238" class="g-valor" text-anchor="start">0,4%</text></g>
</g>
</svg>
<p class="grafico-nota"><span>imagens privadas de uma clínica de diagnóstico por imagem em São Paulo · só agregados</span><span>▛ não é um dispositivo médico</span></p>
</figure>
<!-- /grafico -->

Uma média esconde a cauda, então o segundo gráfico mostra a cauda. Cerca de um exame em cada oito
ainda erra por mais de um ano, e cerca de um em cinquenta, por mais de um ano e meio.

Configuração: DINOv2 ViT-B/14 a 448 px, imagem mais sexo, perda L1, AdamW com agenda de cosseno,
bf16, 30 épocas, lotes de 16. Média de duas sementes, cerca de 20 minutos cada em uma RTX 5070 Ti. As
divisões são por paciente, com semente fixa, e o teste foi lido uma vez, atrás de um arquivo de
trava, depois que a regra de leitura já tinha sido registrada em commit.

## O que eu errei

- **O primeiro recorte.** Ajustei para o osso porque é o osso que o radiologista lê. O modelo precisa
  da mão inteira no quadro, e só o osso não a mantém unida. A prova pegou, e é para isso que ela
  serve.
- **O sinal de incerteza que eu esperava.** Supus que, onde as duas sementes discordassem, o modelo
  estaria errado. Na validação, a correlação entre a discordância das sementes e o erro é 0,06. O
  aviso continua como alerta de instabilidade, mas não prevê erro, e a v0 não finge que prevê.
- **O que o número ainda não mostra.** Ele vem de uma clínica, um período e um laudo por exame. Os
  menores de cinco anos são o grupo mais fraco e o menor. A camada de recusa pega imagens em branco e
  malformadas, mas não uma radiografia da parte errada do corpo que por acaso tenha contorno de mão. E
  o modelo ainda não consegue mostrar para onde olhou.

## Próximos passos

1. Mais exames da mesma clínica, de outros anos. Isso dá mais dados de treino e, acima de tudo, um
   teste novo que o modelo nunca tocou.
2. C3: uma explicação visual por região da mão, para que o radiologista veja quais ossos puxaram a
   estimativa e possa discordar de um deles em particular.
3. Modo sombra: a v0 roda ao lado do radiologista, as sugestões são registradas, e ninguém age com
   base nelas.

---

*O Findings é um projeto de pesquisa e portfólio. Não é um dispositivo médico, não foi
liberado por nenhum órgão regulador e não deve ser usado no cuidado de pacientes. Toda
saída leva, por projeto, um aviso de revisão humana.*
