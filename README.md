# Kit visual · Licenciatura em Dança (IFB Campus Brasília)

Página com a paleta por período, os modelos de banner e imagem do curso e os trechos HTML prontos para as salas do NEaD.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `kit-lidanca`).
2. Envie **o conteúdo desta pasta** para a raiz do repositório, com `index.html` no topo e as pastas `img/`, `html/` e `previews/` ao lado dele. Pelo site do GitHub: *Add file > Upload files* e arraste tudo.
3. Vá em *Settings > Pages*. Em *Build and deployment*, escolha *Deploy from a branch*, depois a branch `main` e a pasta `/ (root)`, e salve.
4. Em um ou dois minutos a página fica disponível em `https://SEU-USUARIO.github.io/kit-lidanca/`.

Para abrir a página já num período, acrescente `#periodo-N` ao endereço (por exemplo, `#periodo-2`).

## Conteúdo

| Pasta / arquivo | O que é |
|---|---|
| `index.html` | A página. Os trechos HTML de todos os períodos estão embutidos nela. |
| `img/` | Imagens dos blocos: `pN_apresentacao`, `pN_apoio`, `pN_biblioteca`, `pN_marca`. |
| `html/` | Os mesmos trechos da página em arquivos soltos (`pN_botoes`, `pN_apresentacao`, `pN_cronograma`, `pN_cabecalho`, `pN_apoio`). |
| `previews/` | Prévias do banner e da imagem do curso usadas na página. |

## Botão "Copiar HTML"

O botão usa a área de transferência do navegador, que só é liberada em páginas com `https://`. No GitHub Pages isso já vem garantido. Se o arquivo for aberto direto do computador, a página tenta um método alternativo. Se nada funcionar, use os arquivos da pasta `html/`.
