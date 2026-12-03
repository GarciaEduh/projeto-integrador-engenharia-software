# Situação 1 — Planejamento revisado

## Escopo

Sistema web para um estabelecimento de serviços de barbearia. O cliente cadastra-se, agenda horários,
acompanha, conclui, cancela ou exclui agendamentos e consulta um painel de resumo.
Fora do escopo: pagamentos, notificações em tempo real, múltiplos profissionais.

---

## Requisitos

### Funcionais

- **RF01** — Permitir que o cliente crie uma conta informando nome, e-mail e senha.
- **RF02** — Permitir que o cliente altere seu nome, e-mail e senha após autenticado.
- **RF03** — Exibir a lista de serviços disponíveis com nome, duração e preço.
- **RF04** — Permitir que o cliente crie um agendamento escolhendo serviço, data e hora.
- **RF05** — Listar os agendamentos do cliente com busca por serviço, filtro por status, ordenação e paginação.
- **RF06** — Permitir que o cliente marque um agendamento como concluído ou o cancele.
- **RF07** — Permitir que o cliente exclua um agendamento (com confirmação prévia em modal).
- **RF08** — Exibir um painel com o próximo horário agendado, totais por status e gráfico de agendamentos por serviço.

### Não Funcionais

- **RNF01** — O painel deve carregar em até 2 segundos (garantido por índices no banco de dados).
- **RNF02** — A interface deve ser responsiva, funcionando em desktop e celular.
- **RNF03** — As senhas devem ser armazenadas exclusivamente como hash (PBKDF2-SHA256 via Werkzeug).
- **RNF04** — Mensagens de erro devem ser claras, indicar o campo com problema e orientar a correção.
- **RNF05** — O sistema não deve permitir dois agendamentos ativos para o mesmo horário.

### Regras de Negócio

- **RN01** — A data e hora do agendamento devem ser sempre futuras em relação ao momento da criação.
- **RN02** — O atendimento ocorre somente entre 08h e 20h (horário de Brasília).
- **RN03** — Um mesmo horário só pode ter um agendamento com status diferente de "cancelado".
- **RN04** — Cada cliente visualiza e manipula apenas os seus próprios agendamentos.

---

## Casos de uso

```mermaid
flowchart LR
  C([Cliente]) --> UC1(Criar conta / Entrar)
  C --> UC2(Editar perfil e senha)
  C --> UC3(Agendar serviço)
  C --> UC4(Consultar agendamentos)
  C --> UC5(Concluir / Cancelar / Excluir)
  C --> UC6(Ver painel)
  UC3 -.inclui.-> V(Validar data e horário)
```

> **Nota:** diagrama simplificado de casos de uso representado como flowchart por limitação da ferramenta Mermaid, que não suporta nativamente o diagrama de Casos de Uso da UML. A semântica do relacionamento `<<include>>` é preservada através do rótulo na seta tracejada.

---

### UC03 — Criar agendamento (descrição formal)

| Campo | Descrição |
|---|---|
| **Ator principal** | Cliente (usuário autenticado) |
| **Pré-condições** | O cliente está autenticado no sistema; existe ao menos um serviço cadastrado; a data/hora escolhida é futura e está dentro do horário comercial (08h–20h). |
| **Fluxo principal** | 1. O cliente acessa a seção "Agendamentos". <br>2. Seleciona o serviço desejado. <br>3. Informa a data e hora do atendimento. <br>4. Opcionalmente, preenche uma observação (até 200 caracteres). <br>5. Clica em "Agendar". <br>6. O sistema valida os dados (data futura, horário comercial, horário livre). <br>7. O sistema registra o agendamento com status "agendado" e exibe toast de confirmação. |
| **Fluxo alternativo A** | Se o horário já estiver ocupado (RN03), o sistema retorna HTTP 409 e exibe "Esse horário já está ocupado. Escolha outro." |
| **Fluxo alternativo B** | Se a data for passada ou fora do horário comercial, o sistema retorna HTTP 422 e indica o campo inválido com a mensagem correspondente. |
| **Pós-condições** | O agendamento é persistido no banco com status "agendado" e aparece na listagem do cliente. |

---

## Diagrama de classes (persistência)

> **Nota:** o diagrama abaixo representa o **modelo físico de dados** (estrutura das tabelas e seus relacionamentos), não um diagrama de classes de domínio com métodos. Os comportamentos de cada entidade estão implementados nas funções dos módulos `backend/app/models/usuario.py` e `backend/app/models/agendamento.py`. Os principais métodos estão listados abaixo para fins de rastreabilidade.

```mermaid
classDiagram
  class Usuario {
    +int id
    +string nome
    +string email
    +string senha_hash
    +datetime criado_em
    +criar(nome, email, senha) int
    +autenticar(email, senha) Usuario
    +atualizar(uid, nome, email)
    +trocar_senha(uid, atual, nova) bool
  }
  class Servico {
    +int id
    +string nome
    +int duracao_min
    +decimal preco
  }
  class Agendamento {
    +int id
    +datetime data_hora
    +string status
    +string observacao
    +datetime criado_em
    +criar(uid, servico_id, data_hora, obs) int
    +mudar_status(uid, ag_id, status)
    +excluir(uid, ag_id)
  }
  Usuario "1" --> "0..*" Agendamento : faz
  Servico "1" --> "0..*" Agendamento : é do tipo
```

---

## Diagrama de sequência — criar agendamento

```mermaid
sequenceDiagram
  actor C as Cliente
  participant V as View (app.js)
  participant K as Controller
  participant M as Model
  participant B as PostgreSQL
  C->>V: preenche e clica em Agendar
  V->>V: desabilita botão, valida data mínima
  V->>K: POST /api/agendamentos
  K->>K: valida serviço, data futura, horário comercial
  K->>M: criar(...)
  M->>B: INSERT
  B-->>M: ok ou violação do índice único
  M-->>K: id ou Conflito
  K-->>V: 201 ou 409/422 com mensagem
  V-->>C: toast de sucesso ou erro no formulário
```

---

## IHC — telas e mensagens

**Telas:** Entrar/Criar conta · Painel · Agendamentos (formulário, filtros, tabela, paginação) · Perfil.

As decisões de design seguem as **Heurísticas de Usabilidade de Nielsen (1994)**:

| Heurística | Aplicação no sistema |
|---|---|
| **H1 — Visibilidade do estado do sistema** | Toasts de feedback imediato informam o resultado de cada ação (ex: "Agendamento criado.", "Conta criada. Bem-vindo!"). O campo com erro recebe `aria-invalid="true"` e destaque visual em vermelho. |
| **H3 — Controle e liberdade do usuário** | O usuário pode cancelar ou excluir um agendamento a qualquer momento. A exclusão é precedida por modal de confirmação, evitando ações irreversíveis acidentais. |
| **H4 — Consistência e padrões** | Todos os formulários seguem o mesmo layout (rótulo acima do campo), mesma paleta de cores para status (azul = agendado, verde = concluído, vermelho = cancelado) e mesmo padrão de botão primário azul. |
| **H9 — Ajudar usuários a reconhecer, diagnosticar e corrigir erros** | Mensagens de erro são específicas por campo e orientam a correção sem culpar o usuário (ex: "Atendemos das 08h às 20h." ao invés de "Erro de validação"). |

### Tabela de mensagens de erro

| Situação | Mensagem exibida |
|---|---|
| Login inválido | E-mail ou senha incorretos. |
| Data passada | Escolha uma data e hora no futuro. |
| Fora do expediente | Atendemos das 08h às 20h. |
| Horário ocupado | Esse horário já está ocupado. Escolha outro. |
| E-mail repetido | Este e-mail já está em uso por outra conta. |

---

## Projeto de dados

### Modelo conceitual e lógico

**Conceitual:** `Usuario 1—N Agendamento N—1 Servico`.

**Lógico:** O esquema está na **3ª Forma Normal (3FN)**:
- Todos os atributos de `agendamentos` dependem exclusivamente da chave primária `id` — não há dependências transitivas. Por exemplo, `nome` e `email` do usuário **não aparecem** na tabela `agendamentos`; são consultados via JOIN em `usuarios`. Da mesma forma, `preco` e `duracao_min` do serviço ficam exclusivamente em `servicos`, eliminando qualquer redundância.
- Não há grupos repetitivos nem atributos multivalorados em nenhuma das três tabelas, satisfazendo também a 1FN e a 2FN.

**Físico:** `database/schema.sql`.

### Dicionário de dados

**usuarios**

| Campo | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | SERIAL | PK | Identificador |
| nome | VARCHAR(100) | NOT NULL | Nome do cliente |
| email | VARCHAR(150) | NOT NULL, UNIQUE | Login (minúsculo) |
| senha_hash | VARCHAR(255) | NOT NULL | Hash da senha |
| criado_em | TIMESTAMP | NOT NULL, default agora | Data de cadastro |

**servicos**

| Campo | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | SERIAL | PK | Identificador |
| nome | VARCHAR(80) | NOT NULL, UNIQUE | Nome do serviço |
| duracao_min | INTEGER | CHECK 10–240 | Duração em minutos |
| preco | NUMERIC(8,2) | CHECK ≥ 0 | Valor em reais |

**agendamentos**

| Campo | Tipo | Restrições | Descrição |
|---|---|---|---|
| id | SERIAL | PK | Identificador |
| usuario_id | INTEGER | FK usuarios, ON DELETE CASCADE | Dono do agendamento |
| servico_id | INTEGER | FK servicos | Serviço contratado |
| data_hora | TIMESTAMP | NOT NULL | Início do atendimento |
| status | VARCHAR(12) | CHECK agendado/concluido/cancelado | Situação |
| observacao | VARCHAR(200) | opcional | Texto livre |
| criado_em | TIMESTAMP | NOT NULL, default agora | Criação do registro |

Índices: `(usuario_id, data_hora)`, `(status)` e índice único parcial em `data_hora` onde `status <> 'cancelado'`.
