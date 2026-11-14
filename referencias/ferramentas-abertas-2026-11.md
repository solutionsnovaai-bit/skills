# Ferramentas abertas para a Nova — catálogo de uso

Consulta: 14/11/2026. Fontes: README dos nove repositórios originais, consultados diretamente no GitHub. Este documento é um catálogo e plano de adoção; não instala aplicativos, não habilita integrações e não comprova desempenho.

## O que guardar neste acervo

Guardar referências, guias e, quando forem avaliadas, skills compatíveis. Aplicativos completos devem ter instalação própria; um fork separado faz sentido quando houver personalização de código. Copiar o código de um aplicativo para uma pasta de skills não executa seus serviços nem conecta suas APIs.

## Projetos

| Projeto e fonte | Uso | Como começar | Dependências e limites |
| --- | --- | --- | --- |
| [Open Generative AI](https://github.com/Anil-matcha/Open-Generative-AI) | Estúdio de imagens, vídeos, áudio e lip sync | Aplicativo desktop, versão hospedada ou execução própria | MuAPI nos fluxos por API; modelos locais selecionados no desktop. Não equivale a acesso gratuito ilimitado aos modelos proprietários. |
| [VoiceStudio](https://github.com/debpalash/VoiceStudio) | Narração, criação de vozes, clonagem autorizada, dublagem e transcrição | Instalador oficial adequado ao sistema e download dos modelos necessários | Processamento local depende do hardware e do motor escolhido. API local e MCP disponíveis segundo o README. |
| [OpenSEO](https://github.com/every-app/open-seo) | Palavras-chave, posições, concorrentes, backlinks e auditorias | Versão hospedada ou instalação Docker/Cloudflare | Dados via DataForSEO, com cobrança por uso. Tem MCP e skills próprias; a conexão ao serviço precisa existir para os fluxos dependentes dele funcionarem. |
| [AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) | Documentos, conhecimento, tarefas e organização, na categoria do Notion | Instalar aplicativo oficial; avaliar hospedagem própria para necessidades de colaboração | Aplicativo em Flutter/Rust. Copiar o repositório não configura sincronização, colaboração ou IA. |
| [OpenWhispr](https://github.com/OpenWhispr/openwhispr) | Ditado em aplicativos, transcrição, reuniões e notas | Instalar a versão oficial para o sistema | Pode usar reconhecimento local ou provedores de nuvem. Modelos locais precisam de download e recursos da máquina. |
| [OpenProject](https://github.com/opf/openproject) | Gestão de projetos, tarefas, cronogramas, tempo e colaboração | Community Edition em servidor próprio, seguindo o guia de instalação | Requer infraestrutura e manutenção. Recursos Enterprise são uma oferta separada. |
| [Cal.diy](https://github.com/calcom/cal.diy) | Agendamento em instância própria | Ambiente de testes com aplicação e PostgreSQL; há caminho via Docker | Os autores recomendam uso pessoal, fora de produção. Recursos Enterprise como Teams, Organizations e Workflows foram removidos. |
| [Chatwoot](https://github.com/chatwoot/chatwoot) | Central de atendimento com conversas de vários canais | Serviço hospedado ou instalação própria seguindo documentação oficial | Canais, credenciais e integrações precisam ser configurados. Não substitui automaticamente os agentes de IA nem os cenários Make existentes. |
| [Cap](https://github.com/CapSoftware/Cap) | Gravação de tela, edição e compartilhamento de demonstrações | Aplicativo desktop oficial; hospedagem própria opcional | Compartilhamento próprio envolve aplicação web, banco, serviço de mídia e armazenamento. |

## Aplicação sugerida na Nova

Ordem editorial sugerida, ainda sem testes na máquina de Victor:

1. **OpenWhispr e Cap:** experimentar ditado para prompts e gravações de apresentações para clientes.
2. **VoiceStudio:** testar uma narração curta em português brasileiro e medir qualidade, tempo e consumo de memória antes de usar em entregas.
3. **Open Generative AI:** comparar um fluxo de imagem/vídeo com as ferramentas já usadas, separando custo de API e capacidade local.
4. **OpenSEO:** avaliar dados e integração para sites de clientes; definir orçamento do DataForSEO antes de consultas em volume.
5. **Chatwoot:** testar em ambiente separado se houver necessidade de centralizar atendimento e transferência para humanos.
6. **AppFlowy ou OpenProject:** escolher conforme a necessidade principal: conhecimento/documentos ou gestão de projetos.
7. **Cal.diy:** manter como laboratório pessoal enquanto não houver uma avaliação específica para o uso pretendido.

## Pontos que mudam a escolha

### Open Generative AI

O README descreve dois caminhos locais no desktop: sd.cpp para imagens e Wan2GP, com instalação própria, para modelos compatíveis de vídeo e imagens. Wan2GP depende de GPU compatível no computador que executa o motor. Os fluxos via MuAPI pedem chave da API. Ter o aplicativo não fornece os pesos nem acesso ilimitado gratuito a modelos proprietários.

### VoiceStudio

O README oferece processamento local e modelos escolhidos pelo usuário. A compatibilidade varia por sistema, GPU e motor. O aplicativo, os pesos dos modelos, as vozes e os resultados não devem ser tratados como uma única licença; o próprio projeto mantém um inventário específico. A qualidade em PT-BR ainda precisa ser testada.

### OpenSEO

É o candidato mais direto desta lista para uma integração com skills, porque o projeto documenta workflows de agentes e MCP. Consultar os guias oficiais antes de escolher quais importar:

- [Configuração no ChatGPT](https://openseo.so/docs/chatgpt)
- [Configuração no Codex](https://openseo.so/docs/codex-plugin)
- [MCP](https://openseo.so/docs/mcp)
- [Skills](https://openseo.so/docs/skills/setup)

Este acervo já contém `tools/clis/dataforseo.js` conforme o índice de CLIs. Avaliar a sobreposição antes de acrescentar outra integração.

### Cal.diy

O aviso de uso pessoal e fora de produção vem dos próprios mantenedores. Não adotar como agenda operacional de clientes apenas por ser aberto.

## Próxima etapa de instalação

Identificar sistema operacional, RAM, processador/GPU e o primeiro aplicativo desejado. Para serviços web, identificar onde ficarão hospedados e quais contas serão usadas. Instalar e validar um aplicativo por vez, com um teste representativo do trabalho real.

Credenciais, gravações privadas e bases de clientes não pertencem ao repositório público. Licenças e condições devem ser conferidas na versão escolhida antes de redistribuir código, modelos ou oferecer uma versão personalizada.

## Estado desta inclusão

- Nove repositórios públicos identificados e seus READMEs consultados.
- Catálogo adicionado ao acervo.
- Nenhum aplicativo instalado, modelo baixado, servidor publicado ou serviço pago contratado.
- Nenhuma skill de terceiros importada nesta etapa.
