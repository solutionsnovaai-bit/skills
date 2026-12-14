# Hero: queda em câmera lenta

**Referência:** Crumb (motionsites, padaria). Favorito do dono.

## Direção visual
- Fundo claro e limpo (creme, branco). Objetos caem em câmera lenta num recipiente ou se juntam no ar.
- Para assistência: tela, bateria e chip caindo e se encaixando no celular.

## Direção de design
- Título serifado enorme em 3 linhas à esquerda, cor escura da marca.
- Numeração grande do capítulo (01) no canto inferior esquerdo e um trilho vertical de progresso na lateral direita com marcadores.
- Um texto curto e um único botão escuro em pílula à direita.

## Vídeo
- 5 s, 16:9, sem áudio, fundo claro sem textura. Prompt: "slow motion, objects falling and settling, clean cream seamless background, soft daylight, no text".

## Receita de código
`ScrollFilm` com fundo claro (`bg-[#f5efe6]`). O trilho lateral é uma linha de 1 px com um ponto que acompanha `scrollTrigger.progress`. Capítulos 02 e 03 trocam o título com máscara (ver `revelacao-mascara-e-palavras.md`).
