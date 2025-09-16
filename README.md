# Fluxo-de-Conversa-Personalizado-no-Microsoft-Copilot-Studio
Copilot com um fluxo de conversa personalizado no Microsoft Copilot Studio

1. Iniciando um copiloto do zero

Acesse o Microsoft Copilot Studio.

Clique em Criar copiloto.

Configure:

Nome do copiloto (ex.: Atendimento Virtual).

Idioma: Português (Brasil).

Canal inicial: pode ser Web, Teams ou outro canal disponível.

2. Customizando um tópico

Vá em Tópicos > Novo tópico.

Dê um nome (ex.: Consultar status do pedido).

Adicione frases de gatilho:

“Quero saber meu pedido”

“Onde está minha compra?”

“Status da entrega”

Construa o fluxo de conversa:

Pergunte: “Qual é o número do seu pedido?”

Valide a resposta (ex.: se é um número válido).

Chame uma ação (via Power Automate ou API REST) para buscar os dados.

Retorne a resposta personalizada:

“Encontrei o pedido nº 12345. Ele está em transporte e deve chegar amanhã.”

3. Personalizando mensagens de erro

Vá em Configurações > Mensagens do sistema.

Substitua o texto padrão de quando o copiloto não entende a pergunta.

Exemplo:

❌ Padrão: “Desculpe, não entendi.”

✅ Customizado: “Desculpe, não consegui entender sua pergunta. Você pode reformular ou prefere falar com um atendente humano?”

4. Ajustando a qualidade das respostas com GenAI

Ative o recurso de IA generativa (GenAI) no Copilot Studio.

Configure fontes de conhecimento (SharePoint, sites corporativos, FAQs).

Defina limite de confiança (confidence score) para evitar respostas incorretas.

Crie respostas híbridas:

Resposta estruturada (com dados do sistema).

Complemento GenAI para explicar melhor.

Exemplo:

Estruturado: “O pedido nº 12345 está em separação.”

GenAI: “Isso significa que ele já está sendo preparado para envio. Normalmente, este processo leva até 24 horas.”

5. Publicação e otimização

Publique o copiloto no canal desejado (Web, Teams, WhatsApp, etc.).

Use o painel de análise para medir:

Quantas conversas foram resolvidas sem intervenção humana.

Pontos onde os usuários abandonam a conversa.

Ajuste tópicos e fluxos regularmente para melhorar a precisão.

✅ Ao final, você terá um copiloto:

Em português do Brasil.

Com fluxo de conversa personalizado.

Mensagens de erro mais empáticas.

Respostas otimizadas com GenAI, trazendo clareza e eficiência.
