# Hero: tríptico de vídeos

**Referência:** BCR Law LLP (Awwwards, indicado em fev/2026). Bom para advocacia e escritórios.

## Direção visual
- A tela dividida em 3 painéis verticais, cada um com um vídeo diferente (paisagem, retrato em close, detalhe de mãos e papéis), todos com a mesma cor tratada.
- Os painéis se movem em velocidades diferentes no scroll.

## Direção de design
- Nome ou sigla do escritório em letras finas espaçadas dentro de um quadro de linha fina, uma cor por painel.
- Muito espaço, tipografia serifada clássica, tom sóbrio.

## Vídeo
- 3 clipes curtos de 5 s, sem áudio, mesma paleta e luz. Retratos sem rosto identificável de pessoa real.

## Receita de código
- Grade de 3 colunas com `<video muted playsinline loop>` em loop (não precisa de frames); `object-fit: cover`.
- Parallax: coluna do meio sobe 10% mais devagar que as laterais.

## Mobile
Vira um painel só com os 3 clipes em sequência, trocando por fade.
