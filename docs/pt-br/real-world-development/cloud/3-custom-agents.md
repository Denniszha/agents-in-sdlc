---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

[Agentes personalizados][custom-agents-concept] permitem criar assistentes especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Eles são definidos por arquivos Markdown na pasta `.github/agents` do repositório ou globalmente em `~/.copilot/agents`.

Cada arquivo possui frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt que define o comportamento e as instruções do agente.

### Agentes personalizados e habilidades de agente

Os agentes personalizados e as [habilidades de agente][agent-skills-concept] são definidos com arquivos Markdown, mas têm papéis diferentes: um **agente personalizado** é o executor, enquanto **habilidades** são ferramentas que ele pode usar.

Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site conforme as diretrizes de acessibilidade e pode usar habilidades como uma habilidade de fluxo de trabalho de pull request ou uma habilidade que executa testes.

> [!NOTE]
> Não existe uma única maneira correta de criar um agente personalizado. Teste e ajuste o agente conforme seus ambientes e cenários.

## Cenário

A Tailspin Toys quer garantir que sua plataforma seja acessível a todas as pessoas. Recentemente, a equipe recebeu feedback de que o tema escuro atual não oferece contraste suficiente. Foi solicitado um modo de alto contraste que possa ser ativado e desativado.

## Revisar o agente personalizado de acessibilidade

1. Volte ao codespace e abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.
3. Revise as responsabilidades principais, as práticas recomendadas, os exemplos de código e os erros comuns.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios.

## Criar e atribuir uma issue

1. Acesse o repositório e selecione **Issues**.
2. Crie uma issue em branco com o título `Add high contrast mode to website`.
3. Solicite um alternador de alto contraste que persista a preferência no local storage do navegador.
4. Selecione **Assign to Copilot** e escolha o **Accessibility agent**.
5. Selecione **Assign**.

## Resumo e próximos passos

Os agentes personalizados codificam conhecimentos especializados e padrões reutilizáveis. Agora você pode [monitorar e orientar a sessão do agente][next-lesson].

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
