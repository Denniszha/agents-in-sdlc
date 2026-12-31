---
title: "Lição 7 - Criar um agente de QA"
description: "Crie um agente personalizado que reúna requisitos, cobertura de testes, resultados de habilidades e evidências do navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Neste exercício, você criará um agente personalizado especializado em garantia de qualidade. O agente revisará o recurso implementado e reunirá evidências de requisitos, testes, lint, verificações de tipos e navegador.

## Cenário

Uma ferramenta de IA pode gerar código útil, mas ainda é necessário revisar o resultado. Um agente de QA ajuda a aplicar critérios consistentes e separar lacunas reais de verificações opcionais.

## Revisar o perfil do agente

1. Abra o arquivo do agente personalizado fornecido pelo projeto.
2. Revise seu nome, descrição e instruções.
3. Confirme que ele sabe quais requisitos avaliar e quais resultados considerar.

## Executar a revisão de QA

1. Selecione o agente de QA.
2. Solicite que ele compare a implementação com a issue e os critérios da filtragem.
3. Peça que revise os testes unitários, os resultados de lint e typecheck e a evidência do Playwright.
4. Use uma decisão clara: adicionar testes quando houver lacunas genuínas ou concluir que a cobertura atual é suficiente.

> [!NOTE]
> Um agente de QA não substitui a revisão humana. Revise o resultado e valide as evidências antes de mesclar.

## Resumo e próximos passos

Você criou um fluxo de revisão que combina requisitos, código e evidências. Continue no [próximo exercício][next-lesson] para abrir o pull request.

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
