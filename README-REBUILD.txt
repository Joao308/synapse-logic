SYNAPSE LOGIC — REBUILD DE INTERFACE

Esta versão substitui a interface antiga por uma experiência de chat inspirada nos padrões de uso do ChatGPT: barra lateral com histórico, nova conversa, seletor de modelo, tela inicial com sugestões, mensagens, compositor fixo e adaptação para celular/tablet. A marca continua sendo Synapse Logic; não copia logotipo, nome ou ativos proprietários do ChatGPT.

BACKEND PRESERVADO
- Node.js e endpoints existentes em server.js.
- Autenticação Supabase existente: cadastro, login, sessão e recuperação de senha.
- Seleção dinâmica dos modelos que o endpoint /api/ai/models retornar.
- Chat via /api/chat usando provider e model selecionados.
- Histórico via /api/conversations.

RECURSOS DA INTERFACE
- Sidebar responsiva e recolhível no celular.
- Criar conversa, listar e reabrir histórico.
- Seletor de modelos obtidos do servidor (não há lista fictícia hardcoded).
- Mensagens com formatação básica e blocos de código.
- Copiar respostas e compartilhar conversa copiando o texto.
- Anexar TXT, MD, CSV, JSON e LOG (texto extraído no navegador; limite 500 KB e 25 mil caracteres enviados).
- Ditado por voz usando SpeechRecognition quando suportado pelo navegador.
- Recuperação de senha usando endpoint Supabase já existente.

LIMITAÇÕES IMPORTANTES
- Não é uma cópia literal ou pixel-perfect do ChatGPT, nem usa a marca OpenAI. A interface reproduz padrões de interação familiares com identidade Synapse Logic.
- Anexos PDF, DOCX, imagens e áudio não estão implementados no chat nesta versão.
- O botão de pesquisa web permanece desativado; não há busca web conectada ao backend.
- O microfone implementa ditado para texto, não conversa de voz em tempo real.
- Compartilhar copia o conteúdo da conversa; não cria link público.
- O histórico continua no armazenamento local do servidor (store.json), conforme o backend original; em hospedagem com filesystem efêmero, é necessário migrar conversas para Supabase/Postgres antes de depender de persistência entre deploys.
- O backend original mantém sessões em memória. Reiniciar o processo pode encerrar sessões; deve-se migrar para cookies assinados ou sessão persistente.

CONFIGURAÇÃO
Manter as variáveis já usadas pelo Render/Supabase e provedores Gemini/OpenRouter. Não colocar chaves secretas no frontend.

VALIDAÇÃO EXECUTADA
- node --check server.js
- node --check app.js
- npm run check
Não foi executado teste de navegador, teste real das APIs externas nem deploy automático.
