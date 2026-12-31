---
title: "Lição 6 - Usar o Playwright MCP"
description: "Configure o servidor Playwright MCP e use-o para explorar a interface em um navegador real."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Neste exercício, você conectará o Copilot CLI a Playwright por meio do Model Context Protocol (MCP). Isso permitirá ao agente controlar um navegador real, navegar pela interface e reunir evidências visuais sobre a funcionalidade.

## Cenário

Testes automatizados verificam o comportamento esperado, mas o navegador pode revelar problemas de layout, acessibilidade ou interação que não aparecem em uma asserção isolada.

## Configurar o servidor MCP

1. Em uma conversa ativa no Copilot CLI, revise os servidores MCP disponíveis.
2. Confirme que o servidor Playwright está configurado e pronto.
3. Solicite ao Copilot que use o navegador para abrir o aplicativo.

> [!NOTE]
> MCP pode permitir acesso a navegador e ferramentas externas. Revise as permissões antes de permitir ações que afetem sistemas externos.

## Validar a interface

Peça ao Copilot que navegue pela página de jogos e confirme:

- a filtragem por categoria;
- a filtragem por editora;
- combinações de filtros;
- o estado de resultados vazios;
- o comportamento de redefinição.

Revise as capturas de tela, a saída do navegador e as ações realizadas pelo agente. Não aceite o resultado apenas com base no resumo; confirme os elementos visíveis e reproduza eventuais problemas.

## Resumo e próximos passos

Você adicionou ferramentas do navegador ao fluxo do Copilot e obteve evidências reais da interface. Continue no [próximo exercício][next-lesson] para criar um agente de QA.

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
