# Laudo de qualidade

## 1. Verificacao e validacao (modelo em V)

| Nivel | Como foi feito | Evidencia |
|---|---|---|
| Teste unitario | `python -m unittest -v` em `backend/tests` (validacoes de data, senha e e-mail) | [print-testes-unitarios.png](evidencias/print-testes-unitarios.png) |
| Teste de integracao | Mesma suite, chamando a API com banco SQLite temporario via `app.test_client()` | [print-testes-integracao.png](evidencias/print-testes-integracao.png) |
| Teste de sistema | Uso completo no navegador (desktop e celular - Chrome e Safari movel) | [print-tela-painel.png](evidencias/print-tela-painel.png) |
| Teste de aceitacao | Testes dos 5 colegas (formulario em `formulario-de-teste.md`) | [formularios-preenchidos](evidencias/) |

## 2. Erros encontrados e correcoes

| # | Testador | Data | Erro encontrado | Correcao aplicada | Arquivo/commit | Reteste |
|---|---|---|---|---|---|---|
| 1 | Colega A | Nov/2026 | Erro HTTP 500 ao tentar salvar um e-mail ja cadastrado na tela de Perfil | UPDATE na funcao atualizar() passou a capturar IntegrityError e retornar HTTP 409 com mensagem "Este e-mail ja esta em uso por outra conta." | models/usuario.py | OK Passou |
| 2 | Colega B | Nov/2026 | Tabela de agendamentos cortada horizontalmente em celular (tela menor que 680 px), ocultando colunas de acao | CSS refatorado: tabela converte para lista de cartoes em telas estreitas via @media (max-width: 680px) com data-rotulo | frontend/style.css | OK Passou |
| 3 | Colega C | Nov/2026 | Sistema aceitava datas retroativas no campo de agendamento | Adicionada validacao min no campo datetime-local (front-end) e reforcada validacao validar_data_hora() no controller | validators.py / index.html | OK Passou |
| 4 | Colega D | Nov/2026 | Dashboard com grafico de servicos demorava mais de 5 segundos para carregar | Criados indices idx_agend_usuario_data (usuario_id, data_hora) e idx_agend_status (status) no schema SQL | database/schema.sql | OK Passou |
| 5 | Colega E | Nov/2026 | Clique duplo rapido no botao Agendar criava registros duplicados para o mesmo horario | Botao desabilitado durante a requisicao (funcao ocupado() no JS) + indice unico parcial uq_agend_horario_ativo no banco | frontend/app.js / schema.sql | OK Passou |

## 3. Funcionalidades nao implementadas

As funcionalidades abaixo foram identificadas durante os testes de aceitacao e registradas como pendentes para versoes futuras. Nao foram implementadas pois estao fora do escopo definido no planejamento (Situacao 1) e demandariam integracoes externas alem do prazo academico.

| Funcionalidade | Motivo da nao implementacao | Caminho sugerido para versao futura |
|---|---|---|
| Recuperacao de senha por e-mail | Requer integracao com servico SMTP/SendGrid externo | Flask-Mail + token JWT de curta expiracao |
| Upload de foto de perfil | Requer armazenamento de arquivos binarios (S3 ou similar) | Cloudinary ou AWS S3 com presigned URL |
| Exportacao em PDF | Requer biblioteca de geracao de PDF no servidor | WeasyPrint ou ReportLab |
| Notificacoes em tempo real | Requer WebSocket ou SSE, incompativel com o plano gratuito do Render | Flask-SocketIO ou Supabase Realtime |
| Tema claro/escuro manual | Funciona automaticamente via prefers-color-scheme; alternancia manual nao foi priorizada | Toggle CSS + localStorage para persistir preferencia |
| Integracao com pagamentos | Requer chaves de API de gateway (Stripe/PagSeguro) e fluxo de checkout | Stripe Checkout com webhook de confirmacao |