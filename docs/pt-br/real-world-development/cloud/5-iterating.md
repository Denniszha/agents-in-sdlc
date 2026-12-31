---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nesta etapa, você revisará as alterações geradas pelo GitHub Copilot e, se necessário, fornecerá feedback para melhorar o trabalho.

## Segurança e agente de nuvem

Como o agente de nuvem executa tarefas de forma assíncrona e sem supervisão direta, existem restrições de segurança:

- o Copilot recebe acesso de leitura ao repositório e acesso de escrita somente ao branch usado pelo agente;
- o agente roda em um ambiente efêmero criado pelo GitHub Actions;
- fluxos de trabalho do GitHub Actions exigem aprovação humana;
- o acesso a recursos externos é limitado por padrão, inclusive para servidores MCP.

## Revisar a documentação gerada

1. Volte ao repositório no github.com.
2. Selecione **Pull Requests** e abra o PR sobre documentação.
3. Na guia **Files changed**, revise os comentários TSDoc, convenções de TypeScript e cabeçalhos de arquivo.
4. Se os fluxos de trabalho estiverem aguardando aprovação, selecione **Approve and run workflows**.
5. Aguarde até que as verificações do projeto sejam concluídas.

## Solicitar alterações

Você pode comentar no PR e mencionar `@copilot`, como faria com qualquer membro da equipe. Exemplos de solicitações:

- adicionar cabeçalhos de comentários no início de cada arquivo;
- adicionar comentários TSDoc a arquivos TypeScript e Astro;
- criar um README com a estrutura do aplicativo Astro.

Continue iterando até ficar satisfeito. Em seguida, transforme o PR de rascunho em pronto para revisão e mescle-o.

## Revisar os jogos relacionados

Abra o PR que adiciona jogos relacionados à página de detalhes e revise a implementação, os testes e as verificações. Opcionalmente, mude para o branch no Codespace e execute o aplicativo para testar o recurso.

```bash
git fetch origin
git checkout <branch-name>
```

## Revisar os recursos de acessibilidade

Abra o PR do modo de alto contraste e revise:

- os componentes que alternam os modos;
- o uso de local storage para persistir preferências;
- as alterações de CSS;
- os atributos de acessibilidade e a navegação pelo teclado;
- o código que gerencia a troca de modos.

Se houver problemas de acessibilidade, solicite alterações ao `@copilot` em um comentário.

## Resumo

Você concluiu o formato do agente de nuvem. Ao longo das lições, você:

- observou como instruções personalizadas influenciam o resultado do agente;
- atribuiu issues ao agente de nuvem;
- criou e usou um agente personalizado de acessibilidade;
- monitorou e orientou uma sessão em andamento;
- revisou e iterou sobre pull requests.

## Próximos passos

Compare o que você aprendeu aqui com o [formato do VS Code](../../vscode/) e o [formato de CLI](../../cli/).

[previous-lesson]: ../4-managing-agents/
