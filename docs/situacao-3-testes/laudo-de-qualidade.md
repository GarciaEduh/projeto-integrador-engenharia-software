# Laudo de Qualidade

## 1. Verificação e validação (Modelo em V)

| **Nível** | **Como foi realizado** | **Evidência** |
|---|---|---|
| Teste unitário | Execução de `python -m unittest -v` em `backend/tests`, validando regras como data, senha e e-mail. | Evidências disponíveis em `docs/situacao-3-testes/evidencias/print-testes-unitarios.png` |
| Teste de integração | Execução da suíte utilizando `app.test_client()` com banco SQLite temporário para validação das rotas da API. | Evidências disponíveis em `docs/situacao-3-testes/evidencias/print-testes-integracao.png` |
| Teste de sistema | Validação completa da aplicação pelo navegador, utilizando ambiente desktop com Google Chrome e Microsoft Edge. | Evidências disponíveis em `docs/situacao-3-testes/evidencias/print-tela-painel.png` |
| Teste de aceitação | Aplicação testada por usuários convidados, conforme formulário de testes preenchido. | Evidências disponíveis em `docs/situacao-3-testes/evidencias/formularios-preenchidos` |

---

# 2. Testes de aceitação realizados

Os testes foram realizados em **03/12/2026** utilizando computadores com sistema operacional Windows.

Navegadores utilizados:

- Google Chrome (maioria dos testes);
- Microsoft Edge (um dos testes realizados).

Participantes:

- Caio;
- Bryan;
- Murilo;
- Gabriel;
- Maria Eduarda.

Foram avaliados os principais fluxos da aplicação:

- cadastro de usuário;
- autenticação;
- criação de agendamento;
- validação de regras de negócio;
- bloqueio de informações inválidas;
- comportamento responsivo da interface.

---

# 3. Erros encontrados e correções aplicadas

| # | Problema identificado | Correção aplicada | Arquivo relacionado | Reteste |
|---|---|---|---|---|
| 1 | Erro HTTP 500 ao tentar salvar um e-mail já cadastrado no perfil. | Tratamento da exceção de conflito no cadastro/atualização, retornando mensagem adequada ao usuário. | `models/usuario.py` | OK |
| 2 | Tabela de agendamentos apresentava corte horizontal em telas menores. | Adaptação responsiva transformando a tabela em cartões em telas estreitas. | `frontend/style.css` | OK |
| 3 | Sistema permitia tentativa de cadastro de agendamento com data retroativa. | Implementação de validação no front-end e reforço da regra no controller. | `validators.py` / `index.html` | OK |
| 4 | Dashboard apresentava lentidão no carregamento de informações. | Criação de índices no banco para otimizar consultas de agendamento. | `database/schema.sql` | OK |
| 5 | Clique duplo no botão de agendamento poderia gerar duplicidade. | Bloqueio temporário do botão durante requisição e restrição de horário no banco. | `frontend/app.js` / `schema.sql` | OK |

---

# 4. Funcionalidades não implementadas

As funcionalidades abaixo foram identificadas como possibilidades de evolução futura e permaneceram fora do escopo da versão entregue.

| Funcionalidade | Motivo da não implementação | Possível evolução futura |
|---|---|---|
| Recuperação de senha por e-mail | Necessita integração com serviço externo de envio de mensagens. | Flask-Mail com tokens temporários. |
| Upload de foto de perfil | Necessita armazenamento externo de arquivos. | Integração com Cloudinary ou AWS S3. |
| Exportação em PDF | Necessita geração de documentos no servidor. | Uso de bibliotecas como ReportLab ou WeasyPrint. |
| Notificações em tempo real | Necessita comunicação persistente entre cliente e servidor. | Flask-SocketIO ou serviços de realtime. |
| Tema claro/escuro manual | Não foi priorizado dentro do prazo do projeto. | Alternância utilizando CSS e armazenamento da preferência. |
| Integração com pagamentos | Necessita gateway externo e fluxo financeiro. | Integração com APIs como Stripe ou PagSeguro. |

---

# 5. Conclusão

Os testes realizados demonstraram que as principais funcionalidades do sistema Corte Certo estão funcionando conforme esperado.

A aplicação apresentou comportamento adequado nos cenários avaliados, incluindo cadastro, autenticação, gerenciamento de serviços, criação de agendamentos e validações das regras de negócio.
