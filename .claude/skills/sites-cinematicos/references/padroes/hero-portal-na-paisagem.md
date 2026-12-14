# Hero: portal de vidro na paisagem

**Referência:** Portale (motionsites, cartão de crédito para quem muda de país). Vista de perto em 14/12/2026. Serve para consórcio, cartão, viagem, mudança, imóvel na planta: tudo que vende "o lugar onde você vai chegar".

## Direção visual
- Paisagem ampla ao pôr do sol (deserto, montanhas, nuvens).
- No centro, um retângulo vertical de vidro com cantos arredondados, como uma porta, mostrando a mesma paisagem um pouco mais nítida e iluminada.
- Título grande em sans no canto inferior esquerdo ("Entre em novos lugares sem começar do zero"), com dois botões pequenos abaixo.
- Parágrafo curto à direita, alinhado ao fim do título.

## Movimento
- No scroll, a câmera avança para dentro do portal até ele ocupar a tela; a cena de dentro vira a próxima seção.
- Leve parallax entre fundo e portal ao mover o mouse.

## Receita de código
Fundo em `ScrollFilm` (ou imagem com parallax, se não houver vídeo). O portal é um `div` com `backdrop-filter: blur(2px) saturate(1.3)`, borda de 1 px clara e `scale` animado de 1 a 8 com `ScrollTrigger`; `overflow: hidden` no pai.

## Para consórcio
Dentro do portal: a casa ou o carro que a pessoa quer. Fora: a vida de hoje.
