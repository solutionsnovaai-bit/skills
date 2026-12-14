# Hero: vitrine com palavra gigante e ficha técnica

**Referência:** Halven (motionsites, showroom de motos). Vista de perto em 14/12/2026. Serve para moto, carro, bicicleta, celular, eletrodoméstico: produto que se compara por especificação.

## Direção visual
- Fundo em degradê suave (lilás para azul). Palavra gigante em branco atrás dos produtos, cortada nas bordas ("RIDE OUT").
- Dois ou três produtos lado a lado na frente da palavra; o do centro em destaque, os outros menores e cortados nas laterais.
- Pontos amarelos sobre o produto marcam partes clicáveis.
- Barra branca embaixo com a ficha técnica em 5 colunas (ícone, rótulo pequeno, valor) e um botão de ver mais.

## Movimento
- Setas ou arraste trocam o produto do centro: os produtos deslizam como carrossel, a cor do fundo muda e os valores da ficha giram como contador.
- Pontos amarelos abrem um balão com o nome da peça.

## Receita de código
Parecido com `hero-palavra-gigante-com-abas.md`, mas a troca é por carrossel e a ficha é uma `div` de 5 colunas alimentada por `lib/site.ts`. Para celular: armazenamento, câmera, bateria, tela e garantia.

## Mobile
Um produto por vez, palavra gigante atrás, ficha vira grade de 2 colunas.
