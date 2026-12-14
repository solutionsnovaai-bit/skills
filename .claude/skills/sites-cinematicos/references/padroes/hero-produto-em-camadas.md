# Hero: produto em camadas

**Referência:** Ember & Bun (motionsites, hamburgueria). Favorito do dono.

## Direção visual
- Fundo escuro liso, o produto inteiro no centro; com o scroll ele se abre em vista explodida, camada por camada, e segura no fim.
- Para celular: tela, moldura, bateria, placa, câmera e tampa separadas em profundidade.

## Direção de design
- Título serifado em caixa alta, curto, sobre o produto ("cada peça no lugar").
- Logo depois: a linha de serviços ou produtos em pedestais (ver `galeria-pedestais.md`).
- Botão em pílula na cor de acento.

## Vídeo
- Imagem de início (produto inteiro) e de fim (vista explodida, gerada com a de início como referência). Vídeo de primeiro e último quadro, 5 s, 1080p, sem áudio. Wan 3.0 no Higgsfield, cerca de 15 créditos.

## Receita de código
`ScrollFilm` (ver `hero-filme-com-capitulos.md`) com `heightVh={250}`. Título entra com revelação por palavra no início do scrub e um segundo título ("o que a gente conserta") entra nos últimos 20%.
