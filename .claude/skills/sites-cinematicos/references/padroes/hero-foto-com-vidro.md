# Hero: foto cinematográfica com cartões de vidro

**Referência:** Aeris (motionsites, imóveis). Opção sem vídeo.

## Direção visual
- Uma foto em tela cheia com luz de fim de tarde ou de estúdio, tratada para parecer cena de filme.

## Direção de design
- Título grande no canto inferior esquerdo (2 linhas), cartões de vidro no canto inferior direito com informação real.
- Zoom lento de 1.0 para 1.08 na foto enquanto a página rola.

## Receita de código
`next/image` com `priority` e `sizes="100vw"`. Zoom com ScrollTrigger `scrub: true` em `scale`. Cartões em `cards-vidro.md`.
