# findings-devblog

Site público do devblog do **Findings**: modelos de visão computacional para imagem
médica (tórax, joelho, idade óssea e fratura de punho). Publicado em inglês em
<https://devblog.findings.com.br/> e em português em <https://devblog.findings.com.br/pt/>.

## Este repositório não é a fonte dos textos

As entradas nascem em `devblog/*.md` no repositório `ricamp/findings`, que é
privado. Aqui ficam apenas o site e os posts **gerados**.

As traduções nascem em `devblog/pt/*.md`, com o mesmo nome de arquivo, e são geradas em `_pt/`.

Não edite `_posts/` nem `_pt/` à mão. Uma correção feita aqui é perdida na próxima
publicação, e passa a divergir da versão que o repositório do código considera
verdadeira. Corrija na origem e publique de novo.

## Como publicar

A partir da raiz do repositório `findings`:

```bash
python scripts/publicar_devblog.py --destino ../findings-devblog --conferir  # o que mudaria
python scripts/publicar_devblog.py --destino ../findings-devblog             # aplica
```

Depois, aqui: revise o diff, commite e dê push. O GitHub Pages compila sozinho —
não há build local. O script não commita de propósito: publicar é decisão
tomada olhando o diff.

## Estrutura

| Caminho | O que é |
|---|---|
| `_config.yml` | Configuração do Jekyll. O domínio próprio usa `baseurl` vazio e imagens em `/assets/posts/` |
| `CNAME` | Domínio personalizado do GitHub Pages. No DNS, `devblog` aponta para `ricamp.github.io` |
| `index.html` | Índice das entradas |
| `_layouts/` | `default.html` (moldura, tema claro/escuro) e `post.html` (entrada) |
| `assets/style.css` | Identidade visual v1.3 — serifa = voz humana, mono = voz da máquina |
| `_posts/`, `_pt/` | **Gerado.** Não editar |
| `pt/` | Páginas em português: índice, modelos, contato e feed |
| `textos` no `_config.yml` | Textos da moldura e dos modelos, nas duas línguas. Modelo novo precisa de entrada em `sobre` e `fichas` |

## Ilustrações editoriais

A capa ASCII e a arte dentro do artigo têm funções diferentes. O guia local do kit em `findings-marca/ilustracao/index.html`
orienta a segunda. O publicador copia os arquivos de `devblog/assets/` para
`assets/posts/`. A classe `ilustracao` controla a largura e a legenda no texto.

## Tema

Claro por padrão, escuro seguindo `prefers-color-scheme`, alternável pelo botão
no topo ou pela tecla `t`. A escolha fica no `localStorage`.

---

Findings é um projeto de pesquisa e portfólio. **Não é dispositivo médico**, não
tem aprovação da ANVISA, da FDA ou de qualquer órgão regulador, e nada que ele
produz deve ser usado para decidir sobre um paciente. Damoiseau, Segond, Abreu e Colles usam
datasets públicos de pesquisa; o Greulich v0 foi treinado com imagens privadas de uma clínica de
diagnóstico por imagem em São Paulo, e nenhuma imagem da clínica é publicada aqui.

## Direitos

Copyright © 2026 ricamp. Todos os direitos reservados. Textos, imagens, o nome Findings, o
logotipo e a identidade visual são do autor; o uso sem autorização escrita não é permitido. Termos
em [`LICENSE`](LICENSE); as fontes e demais componentes de terceiros seguem as próprias licenças,
listadas em [`AVISOS_DE_TERCEIROS.md`](AVISOS_DE_TERCEIROS.md).
