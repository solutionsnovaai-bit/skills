# Hero: cardápio escuro com prato em destaque

**Referência:** Seoul Street (motionsites, restaurante coreano). Vista de perto em 14/12/2026. Serve para restaurante, lanchonete, açaí, doceria e qualquer negócio com poucos produtos estrela.

## Direção visual
- Fundo quase preto, quente, com fumaça subindo do prato.
- Prato grande à direita, levemente de cima, ocupando metade da tela, com iluminação de estúdio e vapor.
- Texto à esquerda: nome do prato em serifa grande (2 linhas), uma linha curta de ingredientes, preço grande, seletor de quantidade e botão claro de pedir.

## Direção de design
- Logo espaçado à esquerda, menu central curto, sacola à direita.
- Abas finas acima do conteúdo com os pratos estrela (sublinhado na ativa). Trocar a aba troca prato, nome, descrição e preço com transição cruzada.
- Seta pequena para baixo no centro inferior.

## Movimento
- Fumaça: vídeo curto em loop do próprio prato (5 s) ou camada de fumaça em WebP animado por cima da foto.
- Troca de aba: prato sai girando 15° e escala 0,9; o novo entra girando do outro lado (Motion, mola). Texto troca com máscara de baixo para cima.

## Receita de código
Componente `MenuHero` com `items: {nome, descricao, preco, imagem, video?}[]` vindos de `lib/site.ts`. `AnimatePresence mode="wait"` para prato e texto. Botão de pedir abre o WhatsApp com o prato e a quantidade na mensagem.

## Mobile
Prato no topo (60% da altura), texto embaixo, abas viram rolagem horizontal.
