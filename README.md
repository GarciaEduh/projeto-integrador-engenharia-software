# Corte Certo — Sistema de Agendamento de Serviços

Projeto Integrador Transdisciplinar em Engenharia de Software II  
**Instituição:** Cruzeiro do Sul Virtual  
**Aluno:** Eduardo Adelino Garcia Junior  
**RGM:** 31703429

## Sobre o projeto

O **Corte Certo** é uma aplicação web para gerenciamento de agendamentos de serviços de barbearia.

O sistema permite que o cliente:

- realize cadastro e autenticação;
- consulte serviços disponíveis;
- escolha horários para atendimento;
- acompanhe seus agendamentos;
- visualize um painel com informações resumidas dos atendimentos.

A aplicação foi desenvolvida utilizando arquitetura MVC, separando responsabilidades entre modelo, controle e interface.

---

# Tecnologias utilizadas

| Camada | Tecnologia |
|---|---|
| Back-end | Python 3.12 + Flask |
| Arquitetura | MVC (Model-View-Controller) |
| Banco de dados | PostgreSQL em produção e SQLite em desenvolvimento/testes |
| Front-end | HTML, CSS e JavaScript puro |
| Testes | unittest |
| Hospedagem | Render (Web Service + PostgreSQL) |

---

# Estrutura do projeto

```
backend/
 ├── app/
 │   ├── models/        # Camada de acesso aos dados
 │   ├── controllers/   # Rotas e regras da aplicação
 │   ├── db.py          # Conexão e operações com banco
 │   └── validators.py  # Validações do sistema
 └── tests/             # Testes automatizados

frontend/
 ├── index.html
 ├── style.css
 └── app.js

database/
 └── schema.sql         # Estrutura do banco PostgreSQL

docs/
 ├── situacao-1-planejamento
 ├── situacao-2-codificacao
 └── situacao-3-testes

render.yaml              # Configuração de deploy
```

---

# Arquitetura MVC

O projeto utiliza o padrão MVC:

**Model**
- Responsável pela comunicação com o banco de dados.
- Localizado em `backend/app/models`.

**Controller**
- Recebe requisições da aplicação.
- Executa validações e regras de negócio.
- Retorna respostas para o cliente.

**View**
- Interface desenvolvida em HTML, CSS e JavaScript.
- Consome as APIs disponibilizadas pelo back-end.

---

# Execução local

## Instalação

```bash
cd backend

python -m venv .venv
```

Ativar ambiente virtual:

Windows:

```bash
.venv\Scripts\activate
```

Linux/Mac:

```bash
source .venv/bin/activate
```

Instalar dependências:

```bash
pip install -r requirements.txt
```

Executar aplicação:

```bash
python -m flask --app wsgi run --debug
```

A aplicação ficará disponível em:

```
http://127.0.0.1:5000
```

Durante desenvolvimento, o sistema utiliza SQLite.

Para utilizar PostgreSQL localmente, configurar:

```
DATABASE_URL=postgresql://usuario:senha@localhost:5432/corte_certo
```

---

# Testes automatizados

Executar:

```bash
cd backend

python -m unittest -v
```

Os testes validam:

- cadastro e autenticação;
- validação de dados;
- regras de agendamento;
- horários permitidos;
- isolamento entre usuários;
- filtros e paginação;
- funcionalidades do dashboard.

---

# Deploy em produção

A aplicação está hospedada no Render utilizando:

- Web Service para execução do Flask;
- PostgreSQL para armazenamento dos dados.

Configurações principais:

**Build Command**

```
pip install -r backend/requirements.txt
```

**Start Command**

```
gunicorn --chdir backend wsgi:app
```

A aplicação publicada está disponível em:

https://projeto-integrador-engenharia-software.onrender.com

---

# Banco de dados

O banco PostgreSQL possui as principais tabelas:

- `usuarios`
- `servicos`
- `agendamentos`

Também foram aplicadas restrições para garantir integridade dos dados:

- chaves primárias;
- chaves estrangeiras;
- validações de campos;
- controle de status dos agendamentos;
- índices para melhoria de consultas;
- índice único para evitar agendamento duplicado no mesmo horário.

---

# API principal

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/auth/register` | Cadastro de usuário |
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/logout` | Encerramento da sessão |
| GET | `/api/auth/me` | Dados do usuário autenticado |
| PUT | `/api/perfil` | Atualização de perfil |
| PUT | `/api/perfil/senha` | Alteração de senha |
| GET | `/api/servicos` | Lista de serviços |
| GET | `/api/agendamentos` | Consulta de agendamentos |
| POST | `/api/agendamentos` | Criação de agendamento |
| PATCH | `/api/agendamentos/<id>/status` | Alteração de status |
| DELETE | `/api/agendamentos/<id>` | Exclusão de agendamento |
| GET | `/api/dashboard` | Dados do painel |

---

# Correções realizadas após avaliação

| Problema identificado | Solução aplicada |
|---|---|
| Erro ao atualizar e-mail já utilizado | Tratamento de conflito retornando mensagem adequada |
| Tabela com problema em telas pequenas | Adaptação responsiva para dispositivos móveis |
| Permissão de datas retroativas | Validação no front-end e back-end |
| Lentidão no carregamento do gráfico | Criação de índices no banco de dados |
| Duplicidade de agendamentos por clique duplo | Bloqueio temporário do botão e restrição no banco |

---

# Funcionalidades não implementadas

As seguintes funcionalidades ficaram fora do escopo desta versão:

- recuperação de senha por e-mail;
- upload de foto de perfil;
- exportação de relatórios em PDF;
- notificações em tempo real;
- tema claro/escuro manual;
- integração com pagamentos.

---

# Evidências e documentação

Os registros de testes, validações e evidências da aplicação estão disponíveis na pasta:

```
evidencias/
```

incluindo:

- prints de funcionamento;
- testes realizados;
- validações do sistema;
- registros utilizados no laudo de qualidade.
