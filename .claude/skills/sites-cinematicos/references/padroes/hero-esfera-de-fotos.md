# Hero: esfera de fotos girando

**Referência:** Astrosphere (motionsites, viagem espacial). Vista de perto em 14/12/2026. Serve para agência, portfólio, turismo, evento e qualquer negócio com muitas fotos boas.

## Direção visual
- Fundo claro, quase branco. No centro, uma esfera formada por dezenas de fotos pequenas e curvas, como um globo de azulejos.
- Título em dois cantos opostos misturando sans e caligrafia: em cima à esquerda "Órbita que você alcança", embaixo à direita "Planetas onde você pisa".
- Texto pequeno nos outros cantos e um controle redondo embaixo no centro.

## Movimento
- A esfera gira sozinha devagar e acelera com o scroll; arrastar gira na mão, com inércia.
- Ao clicar numa foto, ela sai da esfera e abre grande.

## Receita de código
React Three Fiber: posicione planos com textura em pontos de uma esfera (distribuição de Fibonacci), cada um olhando para fora (`lookAt`). Grupo com rotação ligada ao scroll pelo `ScrollTrigger`. Use texturas WebP pequenas (256 px) e no máximo 60 fotos. Fallback sem WebGL: grade de fotos com parallax.

## Mobile
Esfera menor e no máximo 30 fotos; títulos empilhados em cima e embaixo.
