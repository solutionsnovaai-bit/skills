# Hero: escultura em retícula sobre cor sólida

**Referência:** Logios (motionsites, escola de pensamento). Muito bom para advocacia, consultoria e educação.

## Direção visual
- Fundo vermelho (ou a cor forte da marca) chapado e um busto clássico ou símbolo (balança, coluna) em retícula de pontos, como impressão antiga.
- O cursor ou o scroll faz os pontos se mexerem levemente.

## Direção de design
- Título sans grande à esquerda ("Pensamento que dura"), segunda frase no canto inferior direito.
- Pequenos rótulos com ponto colorido apontando partes da imagem, como notas.

## Receita de código
- Imagem do busto em alto contraste convertida em pontos num canvas (amostragem a cada 6 a 8 px, raio pelo brilho).
- Pontos reagem ao mouse com deslocamento elástico; no scroll, a imagem gira alguns graus em 3D (`rotateY` no canvas) ou dá zoom.

## Mobile
Busto centralizado atrás do título, sem interação de mouse; leve animação de respiração nos pontos.
