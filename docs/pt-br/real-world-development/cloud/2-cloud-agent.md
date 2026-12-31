---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O agente de nuvem do GitHub Copilot pode executar tarefas em segundo plano, como atualizar código e adicionar funcionalidades, de forma autônoma. Quando conclui o trabalho, gera um pull request em rascunho para revisão por uma pessoa desenvolvedora.

Neste exercício, você vai explorar:

- como personalizar o ambiente de geração de código;
- como operar com segurança;
- a importância de atribuir tarefas bem delimitadas;
- como atribuir issues ao Copilot.

## Cenários

A Tailspin Toys quer reduzir sua dívida técnica. A equipe quer adicionar comentários TSDoc a todas as funções exportadas e uma seção de jogos relacionados à página de detalhes de um jogo para testes de aceitação da experiência.

## Introduzir o agente de nuvem

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) trabalha em segundo plano como uma pessoa desenvolvedora. Depois que uma issue é atribuída, o Copilot cria um pull request de acompanhamento, prepara um ambiente e começa a trabalhar.

## A importância de instruções bem delimitadas

Não há mágica no GitHub Copilot: você ainda precisa pensar. Tarefas aparentemente simples podem revelar complexidade. Portanto, [delimite bem as tarefas][cloud-agent-best-practices]. Trate o agente como um par de programação com IA: trabalhe em etapas, aprenda, experimente e adapte-se.

## Adicionar documentação

1. Acesse seu repositório no github.com.
2. Abra a guia **Issues** e selecione **New issue**.
3. Crie uma issue com o título `Code lacks documentation`.
4. Use uma descrição que solicite comentários TSDoc nas funções e métodos existentes sempre que forem úteis.
5. Selecione **Assign to Copilot** e atribua a issue.

Enquanto o trabalho de documentação é executado, atribua também uma segunda issue:

1. Crie uma issue chamada `Show related games on the game details page`.
2. Solicite um auxiliar de acesso a dados em `src/lib/` que retorne outros jogos da mesma categoria, excluindo o jogo atual.
3. Solicite uma seção **Related games** na página de detalhes.
4. Inclua testes unitários e exige a aprovação de todos os testes antes da criação do PR.
5. Atribua a issue ao Copilot.

## Resumo e próximos passos

Você atribuiu issues ao agente de nuvem do Copilot e verá como ele configura o ambiente, planeja e trabalha de forma assíncrona. Em seguida, explore [agentes personalizados][next-lesson].

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
