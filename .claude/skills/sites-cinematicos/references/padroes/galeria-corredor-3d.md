# Galeria: corredor em 3D

**Referência:** Ghost Gallery (motionsites, loja de quadros).

## Direção
- Um corredor curvo com os produtos nas paredes. A pessoa avança rolando, arrasta para olhar em volta e clica num item para abrir.
- Usar só quando a vitrine for o assunto do site (acessórios, capinhas).

## Receita de código
- Sem 3D pesado: `perspective: 1200px` num contêiner e cada quadro com `transform: rotateY()` e `translateZ()` em arco. O scroll anima o `translateZ` da câmera (contêiner) com scrub.
- Arrastar: `pointermove` altera `rotateY` do contêiner com mola (Motion `useSpring`).
- Versão rica, se o projeto pedir: three.js com React Three Fiber (ver `r3f-best-practices`).
