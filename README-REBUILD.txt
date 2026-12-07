SYNAPSE LOGIC — RECONSTRUÇÃO DA INTERFACE E BACKEND

O QUE ESTA VERSÃO ENTREGA
- Interface de chat responsiva para desktop, tablet e celular.
- Histórico por usuário, criação de conversas e exclusão individual.
- Persistência no Supabase/Postgres quando SUPABASE_URL e SUPABASE_SECRET_KEY estão configuradas.
- Compatibilidade de fallback local em data/store.json quando as credenciais de banco não estão configuradas (não recomendado no Render, pois o disco pode ser efêmero).
- Login/cadastro e recuperação de senha via Supabase Auth.
- Seleção dinâmica de modelos gratuitos do Gemini e OpenRouter.
- Pesquisa web opcional via Tavily, com lista de fontes clicáveis nas respostas.
- Ditado por voz no navegador compatível.
- Anexos de texto TXT, MD, CSV, JSON e LOG (até 500 KB).
- Copiar respostas, copiar conversa e exportar conversa em Markdown.
- Análise de dados por endpoint e ingestão de telemetria Edge/IoT (a telemetria atual é mantida em memória, não é um serviço IoT persistente).

CONFIGURAÇÃO OBRIGATÓRIA NO RENDER
- SUPABASE_URL
- SUPABASE_ANON_KEY
- SUPABASE_SECRET_KEY (chave secreta/service role do projeto; somente no servidor)
- GEMINI_API_KEY e/ou OPENROUTER_API_KEY
- GEMINI_MODEL (opcional; padrão gemini-2.5-flash)
- DEFAULT_AI_PROVIDER (opcional: gemini ou openrouter)
- APP_URL (opcional, URL pública do app para redirecionamento de recuperação)
- TAVILY_API_KEY (opcional; habilita pesquisa web)

BANCO DE DADOS
1. Abra o Supabase > SQL Editor.
2. Execute o arquivo SUPABASE_SETUP.sql.
3. Confira as variáveis do Render. Nunca coloque SUPABASE_SECRET_KEY, GEMINI_API_KEY, OPENROUTER_API_KEY ou TAVILY_API_KEY no frontend.
4. Reinicie/redeploy o serviço.

LIMITAÇÕES REAIS (NÃO SIMULAR)
- O anexo atual extrai texto de TXT/MD/CSV/JSON/LOG. PDF, DOCX e imagens ainda não têm extração nesta versão.
- O microfone é ditado para texto, não conversa de voz em tempo real.
- Respostas não usam streaming token a token.
- Não há sistema genérico de plugins, execução arbitrária de ferramentas nem memória semântica de longo prazo.
- Sessões de login ficam em memória no processo; reiniciar o servidor pode exigir novo login.
- Telemetria Edge/IoT é apenas ingestão/demonstração em memória; não há conexão MQTT, dispositivos reais ou persistência.
- A API dos provedores, credenciais, limites gratuitos, permissões e políticas podem mudar.

VALIDAÇÃO LOCAL
- npm install
- npm run check
- npm start
- Abra http://localhost:3000

A validação de sintaxe não substitui teste real com credenciais e navegação no browser. Faça testes de cadastro, login, recuperação, envio de mensagens, pesquisa web, histórico e exclusão antes de publicar.
