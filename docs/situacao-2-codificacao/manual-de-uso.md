# Manual de uso

## Acesso

A aplicação está disponível em produção no endereço:
**https://corte-certo.onrender.com** _(ou o link gerado pelo Render no seu deploy)_

> É necessário criar uma conta antes de utilizar o sistema. Não há usuário de demonstração pré-cadastrado.

---

## Fluxo de telas

```mermaid
flowchart LR
  A([Início]) --> B[Tela de Login / Criar conta]
  B -->|Login ou Cadastro| C[Painel]
  C --> D[Agendamentos]
  C --> E[Perfil]
  D --> F[Formulário: Novo Agendamento]
  D --> G[Lista com filtros e paginação]
  G --> H{Ação na linha}
  H --> I[Concluir]
  H --> J[Cancelar]
  H --> K[Excluir — pede confirmação]
```

---

## Passo a passo

1. **Criar conta:** na tela inicial, abra *Criar conta*, informe nome, e-mail e senha (8+ caracteres com letras e números).
2. **Agendar:** em *Agendamentos*, escolha o serviço, a data/hora (futura, entre 08h e 20h) e clique em *Agendar*.
3. **Acompanhar:** use a busca, o filtro de status e a ordenação; navegue pelas páginas.
4. **Concluir, cancelar ou excluir:** use os botões da linha. Excluir pede confirmação em modal.
5. **Painel:** mostra o próximo horário agendado, totais por status (agendado / concluído / cancelado) e o gráfico de agendamentos por serviço.
6. **Perfil:** altere nome, e-mail e senha a qualquer momento.

Para rodar o código e os testes localmente, consulte o `README.md` na raiz do repositório.
