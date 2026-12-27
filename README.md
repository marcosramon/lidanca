# Kit visual · Licenciatura em Dança (IFB Campus Brasília)

Página de apoio docente com a paleta por período, modelos de banner/capa e **editor visual de HTML** para montar e personalizar as salas do NEaD (Moodle) no computador ou celular — sem precisar mexer em código.

Instagram do curso: [instagram.com/dancaifb](https://www.instagram.com/dancaifb/)

## Recursos da página

- **Paleta por período (1º ao 8º):** ao trocar de período, todos os blocos e o HTML gerado mudam automaticamente para as cores daquele período, preservando os textos editados.
- **Editor visual para todos os blocos HTML:** Botões abaixo do banner, Apresentação, Cronograma (com adição/remoção de aulas e alternância *Presencial* / *EaD*), Cabeçalho de seção e Apoio às estudantes.
- **Salvamento automático no navegador:** rascunhos editados ficam salvos localmente (`localStorage`), com opção *Restaurar padrão* em cada bloco.
- **Pronto para PC e celular:** visualização lado a lado no computador e abas *Editar / Prévia* no celular.

## Publicar no GitHub Pages

1. Envie o conteúdo desta pasta para a raiz do repositório (`index.html` no topo e as pastas `img/`, `html/` e `previews/` ao lado).
2. Vá em *Settings > Pages*, escolha *Deploy from a branch*, branch `main` e pasta `/ (root)`, e salve.
3. Para abrir a página já num período específico, acrescente `#periodo-N` ao endereço (por exemplo, `#periodo-2`).

## Conteúdo

| Pasta / arquivo | O que é |
|---|---|
| `index.html` | Página principal com o editor visual e os geradores de HTML para todos os 8 períodos. |
| `img/` | Logo do IFB (`logo_ifb.png`), marca da Licenciatura em Dança (`marca_lidanca.png`) e imagens dos blocos (`pN_apresentacao`, `pN_apoio`, `pN_biblioteca`, `pN_marca`). |
| `html/` | Trechos HTML padrão em arquivos avulsos (`pN_botoes`, `pN_apresentacao`, `pN_cronograma`, `pN_cabecalho`, `pN_apoio`). |
| `previews/` | Prévias do banner e da imagem do curso usadas na página. |
