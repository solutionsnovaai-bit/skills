# Hero: tour por ambientes

**Referência:** Deepfrost (motionsites, cabana na Noruega). Favorito do dono.

## Direção visual
- A câmera atravessa o espaço físico: entrada, sala, cozinha. Cada parada é um quadro bonito, com luz quente e janelas.
- Para loja: fachada, balcão, bancada de conserto, vitrine.

## Direção de design
- Em cada parada, um cartão de vidro no canto inferior esquerdo: nome do ambiente, uma frase, e botões "anterior" e "próximo".
- Topo mínimo: logo no centro, 2 pílulas à esquerda (Início, A loja) e contato à direita.

## Vídeo
- Trechos encadeados, um por travessia (último quadro real vira o primeiro do próximo). 5 s cada. Ou um take só de 10 a 15 s se a planta for simples.

## Receita de código
- `ScrollFilm` com uma parada por capítulo: o scrub pausa visualmente segurando 15% da rolagem em cada parada (timeline com `to` vazio).
- Os botões "anterior/próximo" chamam `lenis.scrollTo(posicaoDoCapitulo)` com duração 1,2 s.
- No mobile, o cartão vira faixa inferior com altura automática.
