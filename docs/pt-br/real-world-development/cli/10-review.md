---
title: "Lição 10 - Encerramento e próximos passos"
description: "Recapitule o fluxo do Copilot CLI, os dois pull requests, as personalizações reutilizáveis e recursos adicionais."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Você usou o GitHub Copilot CLI em um fluxo contínuo da Tailspin Toys. Nesta jornada, você:

- preparou um Codespace e instalou o Copilot CLI.
- explorou o projeto e encontrou a issue de filtragem preparada.
- adicionou avaliações por estrelas e mesclou seu primeiro pull request.
- iniciou pelo plano de filtragem, definiu a abordagem no modo Plan e implementou-a no modo Autopilot.
- orientou o agente com instruções personalizadas e executou testes, lint e verificações de tipos.
- adicionou o servidor Playwright Model Context Protocol (MCP) e explorou a filtragem em um navegador real.
- criou e selecionou um agente personalizado de garantia de qualidade (QA).
- revisou a alteração completa e autorizou o Agent Merge.
- explorou comandos de barra para contexto, modelos, compartilhamento e delegação opcional.

## O que você entregou

O workshop possui dois marcos de PR, cada um em seu próprio branch a partir de `main` atualizado:

1. **Avaliações por estrelas:** mostrar `starRating` e um estado explícito de ausência de avaliação nos cartões.
2. **Filtragem e fluxo de qualidade:** implementar a filtragem, aplicar instruções atualizadas e executar verificações e testes.

Da definição da filtragem até a abertura do PR, você usou a mesma conversa e o mesmo branch. As alterações foram combinadas em um único PR para simplificar o workshop.

## Diferentes tipos de verificação

Você verificou o código por meio de testes automatizados, inspeção no navegador e exploração pelo navegador feita pelo Copilot com MCP. As habilidades executaram testes unitários, lint e verificações de tipos. QA reuniu esses resultados com uma revisão dos requisitos e da cobertura.

Os testes adicionados devem fechar lacunas reais. Uma execução de QA sem novos testes pode estar correta. Sempre revise o código e as evidências antes de autorizar a mesclagem e atualize as evidências afetadas após alterações.

## Práticas recomendadas

O contexto e as ferramentas fornecidas ao Copilot moldam seu trabalho. Neste workshop, você atualizou instruções, personalizou uma habilidade, criou um perfil de QA e configurou um servidor MCP. Reutilize essas personalizações e ajuste-as conforme as necessidades da equipe. Revise as alterações reais e os resultados das ferramentas, não apenas o resumo do agente.

Combine o **modo** e o **modelo** com a tarefa. Use **Plan** para pensar na abordagem antes de construir, **Interactive** para acompanhar alterações focadas e **Autopilot** para tarefas bem definidas.

O contexto continua tão importante quanto a infraestrutura. Descrever claramente *o que* deve ser construído, *por quê* e *como* altera significativamente o resultado.

## Mais para explorar

- `/review` para pedir ao agente de revisão de código que analise as alterações.
- `/rubber-duck` para discutir um problema e obter outra perspectiva.
- `/fleet` para orquestrar subtarefas independentes em paralelo.
- `/worktree` para isolar uma tarefa separada.
- `/delegate` para enviar uma tarefa ao agente de nuvem do Copilot.

## Próximos passos

A melhor maneira de melhorar com qualquer ferramenta é continuar usando-a em código de produção, projetos pessoais e nas ideias que você queira construir. Compartilhe os aprendizados com sua equipe e aprenda com ela.

Para comparar outros ambientes, explore o [workshop do VS Code][vscode], o [workshop do aplicativo GitHub Copilot][app] ou o [workshop do agente de nuvem do Copilot][cloud].

[previous-lesson]: ../9-cli-power-tools/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
