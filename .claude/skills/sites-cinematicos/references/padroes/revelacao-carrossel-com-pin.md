# Revelação: carrossel horizontal com pin

## Direção
- A seção fica fixa e os cartões de serviço passam da direita para a esquerda enquanto a pessoa rola para baixo.
- Cada cartão: foto ou ícone grande, nome do serviço, uma linha e o tempo médio.

## Receita de código
- Trilho `flex` com os cartões; `gsap.to(trilho, { x: () => -(trilho.scrollWidth - innerWidth), ease: 'none', scrollTrigger: { trigger: secao, pin: true, scrub: 0.8, end: () => '+=' + trilho.scrollWidth, invalidateOnRefresh: true } })`.
- No mobile (abaixo de 768 px): sem pin, vira rolagem horizontal nativa com `scroll-snap-type: x mandatory`.
