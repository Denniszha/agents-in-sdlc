---
title: "Lição 9 - Comandos avançados do GitHub Copilot CLI"
description: "Explore comandos de barra para gerenciar contexto, selecionar modelos, compartilhar sessões e delegar opcionalmente para a nuvem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como qualquer boa ferramenta de CLI, o GitHub Copilot CLI inclui vários comandos de barra para interagir com ele. Esses comandos mostram funcionalidades avançadas, informações internas e opções adicionais de configuração. Você já usou comandos como `/diff`, `/mcp`, `/skills`, `/agent` e `/pr`. Agora exploraremos outros úteis.

Nesta lição, você vai:

- usar `/context` e `/compact` para entender como o Copilot gerencia o contexto.
- usar `/model` para explorar os modelos disponíveis.
- aprender como `/share` pode exportar ou compartilhar uma sessão.
- explorar comandos opcionais para trabalho paralelo, worktrees e delegação ao agente de nuvem.

## Explorar o contexto do Copilot CLI

Em tarefas maiores ou mais complexas, você pode atingir o limite da janela de contexto do modelo. O Copilot CLI compacta a conversa automaticamente quando necessário, e você pode inspecionar ou compactar o contexto com comandos de barra.

1. Volte ao Codespace e inicie o Copilot CLI na raiz do repositório.
2. Insira `/context`.
3. Observe o modelo, o uso atual de tokens e como o contexto está dividido entre instruções do sistema, ferramentas, mensagens e espaço livre.
4. Insira `/compact` para compactar a conversa.
5. Insira `/context` novamente e compare o resultado.

> [!NOTE]
> O Copilot CLI compacta o contexto automaticamente quando a janela se aproxima do limite. Use `/compact` para escolher o momento. Use `/clear` ou `/new` ao mudar para uma tarefa não relacionada e iniciar uma conversa nova.

## Escolher o modelo

1. Insira `/model`.
2. Explore os modelos disponíveis e as informações de uso.
3. Mantenha o modelo atual, selecione outro ou pressione <kbd>Esc</kbd> para fechar a lista.

## Compartilhar uma sessão

O comando `/share` pode exportar uma sessão para um arquivo Markdown ou HTML, criar um link compartilhável ou publicar um gist do GitHub.

1. Insira `/help` e revise as opções de `/share` disponíveis na versão instalada.
2. Para compartilhar a sessão, escolha `/share file` para exportar um arquivo Markdown local, por exemplo.
3. Revise o conteúdo exportado antes de enviá-lo ou publicá-lo.

Não publique conteúdo do repositório ou da conversa que sua equipe não pretenda compartilhar.

## Opcional: expandir ou delegar

- `/fleet` divide subtarefas independentes entre subagentes e as executa em paralelo.
- `/worktree` cria um worktree isolado para uma tarefa separada.
- `/delegate` envia uma tarefa ao agente de nuvem do Copilot, que trabalha de forma assíncrona e pode abrir um pull request.

Esses comandos são opcionais porque podem criar worktrees ou trabalho remoto adicional. Comece uma tarefa nova e bem definida e revise o resultado pelo fluxo normal.

## Resumo e próximos passos

Os comandos de barra permitem configurar o Copilot CLI, compartilhar sessões e ver o que ocorre nos bastidores. Agora você pode [concluir a jornada com a revisão][next-lesson] e definir próximos passos para continuar aprendendo.

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
