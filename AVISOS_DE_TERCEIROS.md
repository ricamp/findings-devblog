# Avisos de terceiros — devblog Findings

O site é do autor (ver [`LICENSE`](LICENSE)). Abaixo, o que nele é de terceiros e vai junto do
site publicado. Levantado em 14/dez/2026 sobre os arquivos versionados no git: `assets/`
(fontes, ícones, imagens, scripts e a cópia do motor do kit em `assets/marca/`), `_layouts/`,
`_includes/`, imagens citadas nos posts e carregamentos externos. Origem e licença estão como
constam nos próprios arquivos.

## Fontes tipográficas

Servidas pelo próprio site, a partir de `assets/fontes/` (sem Google Fonts nem CDN). São cópias
idênticas às do kit de marca `findings-marca/fontes/`.

| Fonte | Arquivo | Versão (tabela `name`) | Licença | Copyright |
|---|---|---|---|---|
| JetBrains Mono | `assets/fontes/JetBrainsMono[wght].ttf` | 2.304 | SIL Open Font License 1.1 (`assets/fontes/OFL-JetBrainsMono.txt`) | Copyright 2020 The JetBrains Mono Project Authors (https://github.com/JetBrains/JetBrainsMono) |
| Source Serif 4 | `assets/fontes/SourceSerif4Variable-Roman.ttf` | 4.005 | SIL Open Font License 1.1 (`assets/fontes/OFL-SourceSerif4.txt`) | Copyright 2014 - 2023 Adobe (http://www.adobe.com/), with Reserved Font Name ‘Source’. Source is a trademark of Adobe in the United States and/or other countries. |

A OFL 1.1 permite servir as fontes num site, inclusive comercial, desde que a licença acompanhe os
arquivos (os `OFL-*.txt` estão na mesma pasta e são publicados junto).

## Serviço externo carregado pelo site

| Serviço | Como entra | Observação |
|---|---|---|
| GoatCounter (contador de visitas, sem cookies) | `<script>` de `https://gc.zgo.at/count.js` em `_layouts/default.html`, só quando `goatcounter:` está no `_config.yml` | Não vai no repositório: é carregado do servidor do serviço. A licença do script não consta em nenhum arquivo daqui. |

## Bibliotecas, ícones e imagens

- **Nenhuma biblioteca JavaScript de terceiros.** `assets/ascii-fx.js`, `assets/eggs.js`,
  `assets/threshold.js`, `assets/js/editorial.mjs` e o motor em `assets/marca/` (cópia gerada do
  kit `findings-marca`) são código próprio, sem dependências; nenhum traz aviso de outra autoria.
- **Ícones** (`assets/icone/`), **capas** (`assets/capas/`) e **figuras dos posts**
  (`assets/posts/`) são gerados pelo kit ou pelo código do projeto. As figuras são gráficos de
  resultados, não imagens de exame.
- **Construção.** Jekyll 4.4.1, jekyll-feed 0.17.0, kramdown 2.5.2, rouge 4.7.0 e webrick 1.9.2
  (versões do `Gemfile.lock` local) só montam o site; o GitHub Pages compila no servidor. Nenhum
  código deles vai para as páginas publicadas.

## Pendências

Nenhuma fonte sem licença identificável.
