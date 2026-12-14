# Revelação: máscara de título e texto por palavra

## Direção
- Títulos entram palavra por palavra, de baixo para cima, dentro de uma máscara (a palavra aparece "saindo do chão").
- Uma vez só, na entrada. Nada de fade genérico.

## Receita de código
- Quebrar o título em `<span class="inline-block overflow-hidden"><span class="inline-block">palavra</span></span>`.
- `gsap.from(spansInternos, { yPercent: 110, duration: 0.9, ease: 'power4.out', stagger: 0.06, scrollTrigger: { trigger, start: 'top 80%' } })`.
- Máscara de abertura de seção: `clip-path: inset(15% 15% 15% 15% round 24px)` animando para `inset(0 0 0 0 round 0)` com scrub.
