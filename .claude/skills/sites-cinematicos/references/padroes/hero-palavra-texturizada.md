# Hero: palavra gigante texturizada sobre a cena

**Referência:** Savarra (motionsites, investimento em lodge de safári).

## Direção visual
- Cena ampla de pôr do sol vista de dentro de um lugar (varanda, janela), e o nome da marca enorme na base, com letras feitas de brilho, galhos ou textura da cena.

## Direção de design
- Rótulo pequeno "PROJETO DE INVESTIMENTO" no topo esquerdo, 3 colunas de dados curtos embaixo da palavra (prazo, retorno, garantias).
- Botão de ação pequeno no canto superior direito.

## Receita de código
- Palavra em SVG com `<pattern>` ou `background-clip: text` usando uma imagem ou vídeo da própria cena.
- No scroll, a palavra cresce de 0.9 para 1 e o brilho percorre as letras (`background-position` animado).

## Mobile
Palavra quebra em duas linhas, dados viram lista.
