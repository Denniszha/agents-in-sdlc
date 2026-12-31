---
title: "Lição 8 - Abrir o pull request"
description: "Revise a alteração completa, prepare o pull request e solicite o Agent Merge após a aprovação das verificações."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Depois de implementar e validar a filtragem, você reunirá todas as alterações em um pull request. Revise o diff, as verificações e as evidências antes de solicitar a mesclagem.

## Preparar o pull request

1. Insira `/diff` e revise todos os arquivos alterados.
2. Confirme que a implementação corresponde à issue e às decisões registradas no plano.
3. Execute as verificações relevantes e corrija eventuais falhas.
4. Revise os testes adicionados e a evidência do navegador.

## Criar o PR

Use o comando ou a interface apropriada do Copilot CLI para criar o pull request. Informe um título e uma descrição claros que expliquem:

- a funcionalidade implementada;
- as alterações relacionadas à filtragem;
- os testes e verificações executados;
- os riscos ou limitações conhecidos.

## Revisar e mesclar

1. Abra o pull request no GitHub.
2. Revise o diff na guia **Files changed**.
3. Aguarde a conclusão das verificações exigidas.
4. Autorize o Agent Merge somente depois de concluir a revisão.

> [!WARNING]
> Não mescle automaticamente sem revisar o código, os testes e o estado do repositório.

## Resumo e próximos passos

Você criou e revisou o pull request da funcionalidade de filtragem. Continue no [próximo exercício][next-lesson] para explorar comandos avançados do CLI.

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
