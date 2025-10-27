🤖 Agente-Gerador-de-Postagens

Criei um agente de IA integrado ao WhatsApp que gera postagens para redes sociais a partir de um único prompt.

🧠 Como funciona?

O agente é conectado ao WhatsApp do usuário por meio de uma ferramenta de API (no meu caso, utilizei a Evolution API).

Quando o usuário envia um prompt pelo WhatsApp, a API encaminha uma webhook contendo a solicitação de conteúdo. Ao receber essa requisição, o agente processa o texto, gera o conteúdo solicitado e envia primeiro o texto da postagem. Em seguida, ele cria e envia uma imagem coerente com o conteúdo gerado, pronta para ser usada como arte da publicação.
