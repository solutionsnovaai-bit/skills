# Hero: palavra gigante com abas

**Referência:** Blendy (motionsites, smoothies).

## Direção visual
- Produto no centro, na frente de uma palavra enorme (o nome da variação), com elementos voando em três profundidades e alguns desfocados na frente.

## Direção de design
- Abas no topo trocam tudo de uma vez: produto, cor de fundo, palavra e elementos.
- Palavra em sans muito grossa, branca, cortada pelo produto.

## Imagens ou vídeo
- Uma imagem por variação com o produto recortado (fundo transparente) e 4 a 6 elementos recortados. Vídeo opcional só para o loop de elementos flutuando.

## Receita de código
- Camadas absolutas: palavra (z-0), elementos de trás (z-10, desfoque 4 px), produto (z-20), elementos da frente (z-30, desfoque 8 px).
- Troca de aba: `gsap.timeline()` que sai com produto descendo e palavra saindo por máscara, troca `--bg` no `:root`, e entra com mola (`ease: 'back.out(1.6)'`).
- Elementos flutuam com `gsap.to(el, { y: '+=12', rotation: '+=6', yoyo: true, repeat: -1, duration: 3 + Math.random() * 2 })` e acompanham o mouse com parallax leve.
