# Formulário de teste (envie uma cópia para cada colega)

Link da aplicação: _cole aqui o link do Render_

- **Nome de quem testou:**
- **Data do teste:**
- **Dispositivo / navegador utilizado** (ex: Chrome 124, Safari, Firefox):
- **Sistema operacional** (ex: Windows 11, macOS 14, Android 13):
- **O que testou e funcionou** (descreva a funcionalidade):
- **O que testou e não funcionou** (descreva a funcionalidade e o que deve ser corrigido; anexe print da tela com o erro):
- **Funcionalidade não testada** (por que faltou, ou se existe no projeto e não foi realizada):
- **Sugestões de melhoria:**

---

## Roteiro de testes sugerido

Use os cenários abaixo como guia. Para cada um, registre o resultado real e, se divergir do esperado, anexe um print.

---

### CT01 — Cadastro de nova conta

**Pré-condição:** Nenhuma conta cadastrada com o e-mail utilizado.

**Passos:**
1. Acesse a URL da aplicação.
2. Clique na aba **Criar conta**.
3. Preencha nome, e-mail válido e senha com 8+ caracteres (letras e números).
4. Clique em **Criar conta**.

**Resultado esperado:** Toast "Conta criada. Bem-vindo!" é exibido e o sistema redireciona para o Painel.

---

### CT02 — Cadastro com e-mail já existente (RF01 — validação de duplicidade)

**Pré-condição:** Já existe uma conta com o e-mail `teste@email.com`.

**Passos:**
1. Clique em **Criar conta**.
2. Preencha os campos usando o e-mail `teste@email.com`.
3. Clique em **Criar conta**.

**Resultado esperado:** Mensagem de erro "Este e-mail já está cadastrado." aparece abaixo do campo de e-mail. Nenhum redirecionamento ocorre.

---

### CT03 — Criar agendamento com data passada (RN01)

**Pré-condição:** Usuário autenticado na aplicação.

**Passos:**
1. Acesse a seção **Agendamentos**.
2. Selecione qualquer serviço.
3. No campo Data e hora, tente inserir manualmente uma data anterior à atual (ex: `2020-01-01T10:00`).
4. Clique em **Agendar**.

**Resultado esperado:** Mensagem de erro "Escolha uma data e hora no futuro." é exibida no formulário. O agendamento não é criado.

---

### CT04 — Criar agendamento com horário já ocupado (RN03)

**Pré-condição:** Já existe um agendamento ativo para o horário `10:00` do dia seguinte.

**Passos:**
1. Acesse a seção **Agendamentos**.
2. Selecione qualquer serviço.
3. Informe exatamente o mesmo horário já ocupado.
4. Clique em **Agendar**.

**Resultado esperado:** Mensagem de erro "Esse horário já está ocupado. Escolha outro." é exibida. Nenhum registro duplicado é criado.

---

### CT05 — Responsividade em dispositivo móvel (RNF02)

**Pré-condição:** Acesso à aplicação via smartphone ou modo responsivo do navegador (DevTools, largura ≤ 680 px).

**Passos:**
1. Acesse a URL da aplicação em um celular (ou redimensione o navegador para menos de 680 px de largura).
2. Faça login.
3. Acesse a seção **Agendamentos** e observe a tabela de registros.

**Resultado esperado:** A tabela se transforma em uma lista de cartões (cada linha vira um bloco com rótulos visíveis à esquerda). Nenhum conteúdo é cortado horizontalmente.
