# Extra: partículas que formam a figura

**Referência:** Kin (motionsites, assistente de IA). Só para tecnologia.

## Direção
- Uma figura (pessoa, aparelho) feita de milhares de pontos brilhantes, que se forma ao carregar e se desfaz com o scroll. Texto em letras de pixel.

## Receita de código
- Amostrar os pixels de uma imagem recortada num `<canvas>` escondido, gerar pontos e desenhar num canvas visível (2D até ~8 mil pontos; acima disso, three.js com `Points`).
- Scroll espalha os pontos com ruído; mouse empurra os pontos próximos.
