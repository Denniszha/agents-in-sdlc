---
title: "Exercício 3 - Model Context Protocol"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Model Context Protocol (MCP) permite conectar o GitHub Copilot a servidores externos que fornecem ferramentas e contexto adicionais.

Neste exercício, você configurará um servidor MCP e usará suas ferramentas para realizar uma tarefa no VS Code.

## Configurar um servidor MCP

1. Abra a configuração de MCP no VS Code.
2. Adicione o servidor necessário com suas configurações fornecidas pelo workshop.
3. Confirme que o servidor aparece como conectado.
4. Abra o Copilot Chat e confirme que as ferramentas do servidor estão disponíveis.

> [!NOTE]
> MCP pode permitir acesso a serviços externos. Revise as permissões e conceda somente o acesso necessário.

## Usar o MCP

Peça ao agente que use a ferramenta MCP para executar uma tarefa delimitada. Em seguida:

1. Revise a solicitação realizada pelo servidor.
2. Confirme a resposta e o efeito no projeto.
3. Execute testes relevantes.
4. Não trate o resultado como correto sem revisar os dados e as alterações.

## Resumo e próximos passos

Você conectou o Copilot a uma ferramenta externa por MCP e validou seu uso. Continue no [próximo exercício][next-lesson] para criar agentes personalizados.

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
