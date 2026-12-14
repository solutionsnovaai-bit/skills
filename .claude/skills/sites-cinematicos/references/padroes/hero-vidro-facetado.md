# Hero: vidro facetado

**Referência:** Facet (motionsites, software 3D). Vista de perto em 14/12/2026. Serve para tecnologia, agência, joalheria e marca que quer parecer sofisticada sem foto.

## Direção visual
- Tela inteira dividida em 5 ou 6 placas de vidro escuro com bordas brilhantes, separadas por rachaduras finas que se cruzam.
- Tons de preto e grafite com reflexos suaves; as placas parecem ter espessura.
- Título grande em 2 linhas à esquerda ("Desenhado em vidro"), uma linha pequena acima, dois botões abaixo.

## Movimento
- As placas reagem ao mouse: cada uma inclina alguns graus e o reflexo corre pela superfície.
- No scroll, as placas se separam e se afastam como estilhaços em câmera lenta, abrindo para a próxima seção.

## Receita de código
Com 3D: React Three Fiber com `MeshTransmissionMaterial` em formas extrudadas de polígonos. Sem 3D: cada placa é um `clip-path: polygon()` com gradiente e borda via `drop-shadow`, inclinação com `transform: perspective() rotateX/Y` (Motion). Prefira a versão sem 3D em site de negócio local, por desempenho.

## Mobile
Três placas grandes, sem reação ao mouse; a separação no scroll continua.
