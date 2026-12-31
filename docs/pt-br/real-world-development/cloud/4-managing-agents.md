---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Mesmo com o agente de nuvem funcionando de forma assíncrona e autônoma, monitorar as tarefas continua importante. A [página de agentes][agents-page] no GitHub permite ver todas as tarefas com pull requests abertos, examinar suas operações e orientar uma sessão em andamento.

Nesta lição, você vai:

- explorar a página de agentes para monitorar tarefas do agente de nuvem;
- orientar uma sessão ativa para solicitar funcionalidade adicional.

## Cenário

Depois de atribuir a criação do modo de alto contraste, a equipe decidiu que seria útil adicionar também um modo claro. Como o trabalho já atualiza o estilo e implementa alternadores, você orientará o agente para incluir ambos.

## Revisar as tarefas do agente de nuvem

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo.
3. Selecione uma tarefa em execução e revise as operações realizadas pelo Copilot.
4. Use o painel direito para acompanhar o pull request e os arquivos alterados.

> [!NOTE]
> As etapas exibidas variam conforme o estado do trabalho e a abordagem adotada pelo Copilot.

## Orientar o agente de nuvem

1. Selecione a sessão relacionada ao modo de alto contraste.
2. Aguarde até que ela indique que concluiu a configuração e iniciou o trabalho.
3. Na caixa **Steer active session while Copilot is working**, envie:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece a solicitação e a incorpora ao fluxo.

## Resumo e próximos passos

Você monitorou tarefas do agente de nuvem e redirecionou uma sessão ativa para ajustar seu trabalho. Agora, continue [iterando sobre os pull requests][next-lesson] criados pelo Copilot.

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
