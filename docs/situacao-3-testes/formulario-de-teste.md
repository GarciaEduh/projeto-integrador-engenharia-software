# Formulário de Testes — Sistema Corte Certo

## Link da aplicação

https://projeto-integrador-engenharia-software.onrender.com

---

# Participantes dos testes

Os testes foram realizados no dia **03/12/2026** por usuários convidados para validação da aplicação.

| Nome do testador | Navegador utilizado | Sistema operacional | Observação |
|---|---|---|---|
| Caio | Google Chrome | Windows | Realizou testes funcionais da aplicação |
| Bryan | Google Chrome | Windows | Realizou testes funcionais da aplicação |
| Murilo | Google Chrome | Windows | Realizou testes funcionais da aplicação |
| Gabriel | Microsoft Edge | Windows | Realizou testes funcionais da aplicação |
| Maria Eduarda | Google Chrome | Windows | Realizou testes funcionais e validação geral da aplicação |

---

# Resumo dos testes realizados

Foram realizados testes de navegação, cadastro de usuários, autenticação, criação de agendamentos, validações das regras de negócio e comportamento da interface.

A maioria dos testes foi executada utilizando o navegador **Google Chrome**, com uma validação realizada utilizando **Microsoft Edge**, todos em ambiente **Windows**.

Os participantes enviaram capturas de tela como evidência dos testes realizados.

---

# Resultados dos cenários de teste

## CT01 — Cadastro de nova conta

**Resultado:** Aprovado ✅

**Testadores envolvidos:**
- Caio
- Bryan
- Murilo
- Gabriel
- Maria Eduarda

**Resultado observado:**

A criação de novas contas foi realizada com sucesso. Após o preenchimento dos dados obrigatórios, o sistema permitiu o cadastro e acesso às funcionalidades disponíveis.

---

## CT02 — Cadastro com e-mail já existente

**Resultado:** Aprovado ✅

**Testadores envolvidos:**
- Maria Eduarda
- Participantes que validaram a regra de duplicidade

**Resultado observado:**

O sistema identificou tentativa de cadastro utilizando e-mail já registrado e impediu a criação de uma nova conta duplicada.

---

## CT03 — Criar agendamento com data passada

**Resultado:** Aprovado ✅

**Testadores envolvidos:**
- Maria Eduarda
- Participantes que validaram o fluxo de agendamento

**Resultado observado:**

A aplicação bloqueou o envio de agendamentos com datas anteriores e apresentou mensagem informativa ao usuário.

---

## CT04 — Criar agendamento com horário já ocupado

**Resultado:** Aprovado ✅

**Testadores envolvidos:**
- Maria Eduarda
- Participantes que realizaram testes de agendamento

**Resultado observado:**

O sistema impediu o cadastro de dois agendamentos ativos para o mesmo horário, evitando duplicidade.

---

## CT05 — Responsividade em dispositivo móvel

**Resultado:** Aprovado ✅

**Testador envolvido:**
- Maria Eduarda

**Resultado observado:**

Foi realizada validação utilizando o modo responsivo do navegador Chrome. A interface apresentou adaptação para telas menores, mantendo as informações organizadas e acessíveis.

---

# Problemas encontrados

Durante a execução dos testes não foram identificados erros críticos que impedissem a utilização da aplicação.

As evidências coletadas pelos participantes foram utilizadas para comprovação dos cenários executados.

---

# Funcionalidades não testadas

Algumas funcionalidades não foram validadas por todos os participantes devido ao tempo disponível para execução.

Não foram realizados testes das funcionalidades:

- recuperação de senha por e-mail;
- upload de foto;
- exportação de PDF;
- notificações em tempo real;
- integração com pagamentos.

Essas funcionalidades não fazem parte da versão atual entregue.

---

# Sugestões de melhoria

Como melhorias futuras, foram identificadas possibilidades como:

- implementação de recuperação de senha;
- criação de notificações automáticas;
- expansão de relatórios;
- melhoria de personalização visual;
- inclusão de novos recursos administrativos.

---

# Conclusão

Os testes realizados demonstraram que as principais funcionalidades do sistema Corte Certo estão funcionando conforme esperado.

A aplicação apresentou funcionamento adequado nos cenários avaliados, incluindo cadastro, autenticação, gerenciamento de serviços e criação de agendamentos.
