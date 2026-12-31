---
slug: pt-br/real-world-development/cloud
title: "Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O **[Agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** permite que o GitHub Copilot trabalhe de forma assíncrona na nuvem. Você atribui trabalho no GitHub e o agente o executa em segundo plano, explorando o repositório, fazendo alterações e abrindo um pull request enquanto você realiza outras atividades.

Nesta série de exercícios, você adicionará instruções personalizadas que o agente de nuvem seguirá, atribuirá uma issue do GitHub e permitirá que o agente implemente o trabalho. Você revisará o trabalho, usará agentes personalizados para orientar sua abordagem, monitorará e direcionará sessões no painel de agentes e concluirá revisando pull requests e iterando sobre os resultados.

## Exercícios

| Exercício | Tema | Descrição |
|----------|------|-----------|
| [0. Pré-requisitos][ex0] | Configuração | Criar o repositório e o codespace |
| [1. Instruções personalizadas][ex1] | Contexto | Adicionar instruções que o agente de nuvem seguirá |
| [2. Agente de nuvem][ex2] | Agente assíncrono | Atribuir issues ao agente de nuvem do Copilot |
| [3. Agentes personalizados][ex3] | Agentes especializados | Revisar e usar agentes personalizados |
| [4. Gerenciar agentes][ex4] | Monitoramento | Monitorar e orientar sessões de agentes |
| [5. Iterar][ex5] | Revisão | Revisar PRs, iterar sobre o trabalho do Copilot e escolher próximos passos |

## Pré-requisitos

Antes de participar deste workshop, confirme que você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] O agente de nuvem do Copilot habilitado para sua conta ou organização

> [!TIP]
> Não tem um plano pago? Estudantes verificados podem obter o GitHub Copilot gratuitamente pelo [GitHub Education][callout-student-plan-education].

> [!NOTE]
> O agente de nuvem está disponível nos planos **Student, Pro, Pro+, Business e Enterprise** — todos, exceto o Copilot Free. No Copilot Business ou Enterprise, um administrador precisa habilitá-lo para sua organização.

> [!NOTE]
> MCP não é abordado neste formato. Para explorar servidores MCP com o Copilot, consulte o [formato de CLI](../cli/) ou o [formato de VS Code](../vscode/).

## Começar

**[Começar pelo Exercício 0: Pré-requisitos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
[callout-student-plan-education]: https://github.com/education/students
