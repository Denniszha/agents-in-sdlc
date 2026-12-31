---
title: "Exercício 2 - Modo agente"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O modo agente permite que o Copilot execute tarefas de desenvolvimento de ponta a ponta em seu projeto. O agente pode analisar o repositório, editar arquivos, executar comandos e iterar sobre os resultados.

Neste exercício, você vai:

- iniciar o modo agente no Copilot Chat;
- fornecer uma tarefa bem delimitada;
- revisar o plano e as alterações propostas;
- validar o resultado.

## Cenário

A Tailspin Toys quer melhorar a descoberta de jogos. Primeiro, use o modo agente para implementar uma funcionalidade pequena a partir de uma issue do backlog.

## Usar o modo agente

1. Abra o Copilot Chat no VS Code.
2. Confirme que o modo agente está selecionado.
3. Informe o repositório e a issue em que deseja trabalhar.
4. Peça ao agente que planeje antes de editar quando necessário.
5. Revise a análise e aprova somente ações que sejam adequadas ao seu repositório.

Use prompts claros que especifiquem o comportamento esperado, os arquivos relevantes, os testes necessários e as verificações que devem ser executadas.

## Revisar e validar

1. Examine a lista de arquivos alterados.
2. Revise o diff para confirmar que a implementação corresponde à issue.
3. Execute testes e verificações relevantes.
4. Inicie o aplicativo e valide o comportamento no navegador.

> [!WARNING]
> Agentes podem executar ferramentas e alterar arquivos. Revise cada ação antes de autorizar mudanças que possam afetar o repositório ou sistemas externos.

## Resumo e próximos passos

Você usou o modo agente para criar, revisar e validar uma alteração. Continue no [próximo exercício][next-lesson] para adicionar um servidor MCP.

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
