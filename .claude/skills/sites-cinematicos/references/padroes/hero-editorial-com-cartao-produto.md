# Hero: foto editorial com cartão de produto

**Referência:** Aura (motionsites, joalheria). Vista de perto em 14/12/2026. Serve para joias, semijoias, moda, ótica, estética e qualquer produto pequeno e caro.

## Direção visual
- Foto de moda em tela cheia, escura, com a pessoa sentada usando a peça (anel, colar).
- Título grande em caixa alta à esquerda, misturando serifa itálica dourada com sans: "ESCULPIDO PELO TEMPO. FEITO PRA VOCÊ".
- Cartão branco flutuando à direita com a foto da peça em destaque, nome em cima e preço embaixo.
- Textos pequenos nos cantos de cima e de baixo, como numa revista.

## Movimento
- No scroll a câmera se aproxima da mão com a peça (frames de vídeo ou zoom na foto).
- O cartão troca de peça a cada passo do scroll, com a foto girando em 3D leve; o preço gira como contador.

## Receita de código
Foto ou `ScrollFilm` no fundo; cartão é um `GlassCard` com fundo branco sólido e `AnimatePresence` para trocar a peça. Peças e preços vêm de `lib/site.ts`; sem preço real, mostre "consulte no WhatsApp".

## Mobile
Foto em cima, título sobre ela, cartão vira uma faixa fixa embaixo com a peça e o botão.
