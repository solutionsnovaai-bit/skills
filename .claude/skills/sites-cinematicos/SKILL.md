---
name: sites-cinematicos
description: Padrão da casa para todo site, landing page ou redesign. Define a stack, a montagem, a direção visual e os recursos cinematográficos (vídeo gerado por IA controlado pelo scroll, produto que se desmonta em camadas, palavra gigante atrás do produto, cartões de vidro, tipografia mista, movimento com mola, balão de WhatsApp com inércia). Esses recursos podem ir no site inteiro ou só numa seção. Use sempre que for criar ou refazer um site, com ou sem vídeo, inclusive com Higgsfield, Google Flow, Veo ou Kling.
---

# Sites cinematográficos — o padrão da casa

Esta é a skill padrão para qualquer site. Ela decide a stack, a montagem e o nível visual, para que ninguém precise escolher nada técnico. As outras skills do repositório entram como especialidades (lista no fim).

O objetivo é o site que a pessoa vê no Instagram e pensa "como fizeram isso?". O caminho para isso é **um conceito visual forte por site, executado inteiro**, não dez efeitos soltos.

## 1. Antes de abrir o editor

1. **Dados reais primeiro.** Nome, endereço, horário, telefone, WhatsApp, nota e número de avaliações do Google, serviços e fotos vêm do Google Maps, do Instagram e do site atual do cliente. Nunca invente avaliação, preço, serviço ou número. O que faltar vira uma lista no fim da entrega.
2. **Paleta (passo fixo, sempre antes do código).** Veja a seção 1.1.
3. **Escolha o conceito visual** (seção 3) em uma frase, ligado ao que o negócio faz. Exemplo: "o celular se abre em camadas como no conserto" para uma assistência técnica.
4. **Decida o alcance do recurso cinematográfico:**
   - **Site inteiro:** o filme acompanha a página toda (capítulos por cima do vídeo).
   - **Uma seção:** o hero ou uma seção de destaque com vídeo no scroll, e o resto do site com motion em código.
   - **Sem vídeo:** só motion em código (seção 5). Continua sendo padrão premium.

## 1.1 Paleta de cores (todo site)

A paleta parte sempre da marca do cliente: cores do logo, da fachada, do uniforme e das fotos. Referência favorita da casa: **coolors.co**.

1. Tire 2 ou 3 cores do logo e das fotos (o extrator de cor por imagem do Coolors faz isso no navegador).
2. Monte cinco papéis:

| Papel | Uso | Regra |
| --- | --- | --- |
| Fundo | fundo principal da página | escuro com temperatura ou claro quente, nunca preto ou branco puros no site todo |
| Superfície | cartões, faixas, seções alternadas | 4 a 8% mais claro ou mais escuro que o fundo |
| Texto | corpo e títulos | contraste AA com o fundo e com a superfície (4,5:1 no corpo, 3:1 em título grande) |
| Acento | botões, palavra de destaque, links | a cor mais forte da marca, em pouca área |
| Acento 2 | detalhes, ícones, estados | apoio do acento, nunca competindo com ele |

3. Confira o contraste no verificador de contraste do Coolors (ou em qualquer verificador WCAG) e ajuste a luminosidade, não a cor.
4. Registre a paleta em `tailwind` como variáveis CSS (`--bg`, `--surface`, `--text`, `--accent`, `--accent-2`) e use só essas no código.
5. Salve o link da paleta do Coolors (formato `coolors.co/<hex>-<hex>-…`) no README do projeto.

O Coolors não tem uma API pública oficial e gratuita documentada; use o site no navegador, sem login. Para gerar variações por código, calcule tons a partir do acento (mais claro e mais escuro em HSL) dentro do próprio projeto.

## 1.2 Como escolher os padrões (decida sozinho)

Cada site usa **um padrão de hero + 1 ou 2 padrões de apoio**, da [biblioteca de padrões](references/padroes/README.md). Mais que três tira a identidade; menos que dois fica comum.

| Nicho | Hero | Apoio |
| --- | --- | --- |
| Assistência técnica, eletrônicos | produto em camadas, queda em câmera lenta ou vitrine com ficha técnica | vitrine em pedestais, carrossel com pin |
| Loja física premium, clínica, escritório | tour por ambientes | cartões de vidro, CTA com contadores |
| Negócio com processo (oficina, cozinha, fábrica) | filme contínuo com capítulos | carrossel com pin |
| Produto com variações (sabores, cores, modelos) | palavra gigante com abas ou produto girando com setas | vitrine em pedestais |
| Comida, lanche, hambúrguer | ingrediente explodindo, cardápio escuro com prato, produto em camadas ou queda em câmera lenta | vitrine em pedestais |
| Advocacia, consultoria | escultura em retícula ou tríptico de vídeos | revelação por máscara, cartões de vidro |
| Consórcio, finanças, seguro, cartão | objeto flutuando sobre paisagem, portal de vidro na paisagem ou palavra texturizada | CTA com contadores, carrossel com pin |
| Imóvel, hotel, turismo | tour por ambientes, paisagem dramática com clima ou foto com vidro | manifesto com números e faixa de fotos, corredor em 3D (só se a vitrine for o assunto) |
| Tecnologia e IA | partículas ou vidro facetado | revelação por máscara |
| Carro, moto, aluguel de veículo | produto no escuro com título partido ou vitrine com ficha técnica | carrossel com pin, CTA com contadores |
| Joias, moda, ótica, estética | foto editorial com cartão de produto ou produto girando com setas | vitrine em pedestais, cartões de vidro |
| Doces, chocolate, cosméticos, perfume | produto girando com setas ou ingrediente explodindo | palavra gigante com abas |
| Agência, portfólio, evento | esfera de fotos ou corredor em 3D | revelação por máscara |

Regras:
- Em lote de sites do mesmo nicho, **nenhum hero se repete** entre dois sites seguidos; mude o padrão, a paleta e a tipografia.
- Balão de WhatsApp, revelação por palavra e cartões de vidro entram em todo site de negócio local e não contam no limite.
- Sem verba para vídeo: foto com vidro no hero e motion em código no resto.

## 2. Stack fixa (não escolher outra)

| Camada | Escolha |
| --- | --- |
| Framework | Next.js (App Router) + TypeScript |
| Estilo | Tailwind CSS |
| Scroll e timeline | GSAP + ScrollTrigger (gratuitos) |
| Rolagem suave | Lenis, ligado ao ticker do GSAP (ver `lenis-com-scrolltrigger`) |
| Mola e microinterações | Motion (antigo Framer Motion), só nos componentes que precisam |
| Imagens | `next/image`, WebP/AVIF, tamanhos por breakpoint |
| Fontes | `next/font` (Google Fonts), no máximo 2 famílias |
| Hospedagem | GitHub + Vercel (plano grátis), deploy automático a cada push |

Nada pago, nada que peça cartão.

### Estrutura de pastas

```text
app/
  layout.tsx          fontes, metadados, schema LocalBusiness
  page.tsx            composição das seções
components/
  ScrollFilm.tsx      canvas + frames + ScrollTrigger (um por filme)
  GlassCard.tsx
  WhatsAppBubble.tsx
  sections/           Hero, Servicos, Confianca, Galeria, Faq, ComoChegar, Cta
lib/
  site.ts             todos os dados reais do cliente num lugar só
public/
  frames/<filme>/desktop/frame_0001.webp …
  frames/<filme>/mobile/frame_0001.webp …
  img/                fotos tratadas
```

### Nomes

- Repositório, projeto e deploy da Vercel com o nome do cliente em minúsculas e hífens (`ajp-phone`, `cleaning-stars`).
- Nada de agência, dono ou deste repositório no código, nos comentários, nos metadados ou nos nomes de arquivo.
- Rodapé: só a linha de crédito da agência, discreta, quando o dono pedir para esse cliente.

## 3. Os padrões que mais impressionam (em ordem de impacto)

Estudados em motionsites.ai e na vitrine de sites do Higgsfield (dez/2026). Ficha de cada exemplo em [references/galeria.md](references/galeria.md); receita completa de cada padrão (direção visual, design e código) em [references/padroes/](references/padroes/README.md). Use a técnica, nunca o código, o texto ou a imagem deles.

1. **Filme contínuo com capítulos (o mais forte).** Um único take de câmera percorre a história do negócio (da horta ao engarrafamento, por exemplo) e o scroll controla o tempo do vídeo. Cada capítulo troca o título grande e um parágrafo curto por cima do vídeo, alternando lado esquerdo e direito, e o menu marca o capítulo atual. Parece documentário de marca.
2. **Produto que se desmonta em camadas.** O produto se abre numa vista explodida ("cada camada", "cada peça"), segura um instante, e a seção seguinte mostra a linha completa de produtos lado a lado, cada um com rótulo pequeno. Perfeito para eletrônicos, hambúrguer, cosméticos, móveis.
3. **Produto na frente de uma palavra gigante.** O produto fica no centro, na frente de uma palavra enorme (o sabor, o serviço), com elementos do produto voando em profundidade, alguns desfocados na frente. Abas trocam produto, cor de fundo e palavra de uma vez.
4. **Tour por dentro do lugar.** A câmera atravessa os ambientes (sala, cozinha, bancada) e cada parada ganha um cartão de vidro com nome, uma frase e botões de próximo/anterior. Ótimo para loja física.
5. **Ingredientes caindo com título serifado enorme.** Fundo claro e limpo, objetos caindo num recipiente em câmera lenta, título serifado de três linhas, numeração de capítulo grande (01, 02) e um trilho vertical de progresso na lateral.
6. **Mundo em 3D estilo animação** para marcas leves (viagem, infantil, lazer): uma personagem e um cenário único que a câmera atravessa.
7. **Pessoa ou objeto feito de partículas** com texto em pixel, para tecnologia e IA.

Favoritos do dono como régua de nível: o da padaria (Crumb), o do hambúrguer (Ember & Bun) e o tour da cabana (Deepfrost). Fora do padrão, porque o dono não gostou: configurador de carro com abas técnicas e retrato simples de pessoa segurando produto sem movimento de câmera. Visual infantil (dentista com bonequinhos) só se o cliente pedir.

O que todos os bons têm em comum:

- **Um herói só** (produto, lugar ou personagem), centralizado, com espaço vazio onde o texto senta.
- **Fundo que aguenta texto:** escuro, liso ou desfocado atrás das palavras.
- **Título enorme**, entrelinha apertada, e às vezes uma palavra trocada para itálico serifado ou para a cor de acento.
- **2 ou 3 cartões de vidro** sobre a imagem com uma informação útil cada (nota, horário de hoje, reserva).
- **Começo ≠ fim:** o último quadro do vídeo é o "momento bonito" e paga o scroll.

## 4. Vídeo gerado: como pedir e como usar

### Gerar (Higgsfield, Flow, Veo ou Kling)

- **Sempre avisar o custo antes de gerar** e respeitar o teto que o dono der.
- **Imagens-chave primeiro:** uma de início e uma de fim, com a mesma câmera, luz e fundo. A de fim é gerada usando a de início como referência.
- **Vídeo com primeiro e último quadro**, 5 a 10 s, 16:9, 1080p, **sem áudio**. No Higgsfield, o Wan 3.0 sai por cerca de 15 créditos em 5 s/1080p e o Seedance 2.5 por cerca de 80; prefira o Wan 3.0 e só suba de modelo se o resultado não servir.
- **Contrato da filmagem** (escrever no prompt):
  - um movimento contínuo, sem corte;
  - câmera lenta e constante, sem tremer;
  - exposição e cor travadas, sem piscar, pouco desfoque de movimento;
  - herói no centro, bordas descartáveis (o vídeo é recortado em telas diferentes);
  - nenhum texto, logo ou marca d'água no vídeo; todo texto é HTML por cima.
- **Para um site inteiro com vários ambientes**, gere trechos encadeados: o último quadro real de um trecho vira o primeiro do próximo. Só use isso quando a história realmente muda de lugar.

### Montar no site

A engine de scroll está na skill `scroll-video-website`; siga ela para o canvas. Ajustes desta casa:

- **Frames:** extrair com ffmpeg em WebP, qualidade ~78, cerca de 24 fps.
  - Desktop: 1600 px de largura, 120 a 150 frames para 5 s.
  - Mobile: recorte vertical centralizado, 720 px de largura, metade dos frames.

  ```bash
  ffmpeg -i film.mp4 -vf "fps=24,scale=1600:-2" -c:v libwebp -quality 78 public/frames/hero/desktop/frame_%04d.webp
  ffmpeg -i film.mp4 -vf "fps=12,crop=ih*9/16:ih,scale=720:-2" -c:v libwebp -quality 75 public/frames/hero/mobile/frame_%04d.webp
  ```

- **Primeiro frame na hora:** o frame 1 entra como `<img>` com prioridade, antes de qualquer JS. O canvas assume quando os frames próximos já estão carregados.
- **Carregamento progressivo:** primeiro um a cada 4 frames, depois o resto em segundo plano.
- **Nunca vira foto parada:** em aparelho fraco ou conexão lenta, reduza o número de frames, não desligue a animação. Só `prefers-reduced-motion` mostra a versão estática.
- **Pin + scrub:** a seção fica fixa durante o filme (`pin: true`, `scrub: 0.5` a `1`), com 250 a 400 vh de rolagem por filme. Os textos dos capítulos entram por cima em etapas.
- **Peso:** até ~8 MB de frames no desktop e ~3 MB no mobile por filme.
- **Filme longo (mais de 10 s):** usar MP4 com quadro-chave frequente em vez de milhares de imagens (ver `scroll-video-website`).

## 5. Motion em código (vale para todo site)

- **Mola em tudo que o usuário toca:** botões afundam e voltam, cartões sobem com leve rotação. Nada linear.
- **Título revelado palavra por palavra** (ou por máscara), uma vez só, na entrada.
- **Parallax leve** nas fotos (no máximo 10 a 15% de deslocamento).
- **Contadores que giram** até o número real (anos, aparelhos consertados, nota).
- **Carrossel horizontal com pin** para serviços e produtos.
- **Cursor customizado** só no desktop.
- Animar apenas `transform` e `opacity`. Nunca estado do React por frame.

## 6. Componentes da casa

### Cartões de vidro

Fundo branco ou preto com 8 a 14% de opacidade, `backdrop-blur` de 12 a 20 px, borda de 1 px clara, canto 16 a 20 px, sombra suave. Cada cartão leva **uma** informação útil e real: nota do Google com estrelas, "aberto até 19h hoje", botão de WhatsApp.

### Tipografia mista

Uma sans grossa e condensada para títulos e uma serifada itálica para uma ou duas palavras de destaque por título. Títulos de 64 a 140 px no desktop, entrelinha 0,9, tracking negativo. Corpo de 15 a 17 px.

### Balão de WhatsApp (obrigatório em site de negócio local)

- Aparece depois do hero, entrando com um pulo de mola.
- Segue o scroll com atraso elástico (inércia) e volta ao lugar quando a rolagem para.
- Ao tocar, abre um balão com uma mensagem pronta (`wa.me/<número>?text=…`) antes de ir ao WhatsApp.
- No mobile fica no canto inferior direito, respeita a área segura e nunca cobre o CTA principal nem o rodapé.
- Some durante o filme do hero se atrapalhar a leitura e volta no fim.

## 7. Seções de um site de negócio local

1. Hero (filme no scroll ou imagem cinematográfica com cartões de vidro).
2. Serviços em carrossel com pin (só os que o negócio faz).
3. Por que confiar: selo grande da nota do Google, 3 depoimentos reais, garantia.
4. Galeria com as fotos tratadas.
5. FAQ em duas colunas.
6. Como chegar: mapa, endereço, horário de hoje, botão de rota.
7. CTA final: frase grande em caixa alta com uma palavra na cor de acento, botão em pílula.
8. Rodapé.

## 8. Desempenho e responsividade

- Lighthouse mobile 90+, LCP abaixo de 2,5 s, CLS perto de 0.
- Nenhuma medida fixa em px para layout; `clamp()` para tipografia.
- Conferir em 375, 768, 1280 e 1920 px de largura.
- SEO local: título e descrição com bairro e serviço, schema `LocalBusiness`, imagem OG 1200×630 e favicon do logo.

## 9. Entrega

1. Repositório no GitHub com o nome do cliente.
2. Deploy na Vercel ligado ao repositório.
3. Resposta curta: nome do cliente, link do site e link do repositório, e a lista do que faltou de dado real.

## Especialidades a consultar

- Canvas e frames: `scroll-video-website`
- GSAP: `gsap-scrolltrigger`, `gsap-timeline`, `gsap-performance`; Lenis: `lenis-com-scrolltrigger`
- Imagens e heroes: `assets-para-sites`
- Polimento de motion: `emil-design-eng`, `apple-design`, `review-animations`
- Desempenho: `animation-performance`, `mobile-native`
- Revisão final: `web-design-guidelines`, `break-ui`, `playwright-cli`
- Estilo Lando Norris: `referencia-lando-norris`, quando fizer sentido
