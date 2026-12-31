---
title: "Lição 3 - Modos do agente: Plan e Autopilot"
description: "Use o Plan para concordar com uma abordagem, o Autopilot para criar a filtragem a partir de uma issue e o modo Interactive para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Começamos adicionando uma pequena funcionalidade ao projeto. Alterações maiores exigem um processo mais robusto. Por sorte, o GitHub Copilot CLI foi criado para trabalhar com o fluxo existente de uma organização e garantir que desenvolvemos os recursos corretos da maneira adequada. Esta é a primeira de várias lições em que você seguirá um processo típico de desenvolvimento orientado por agentes: começará pela issue, definirá um recurso, validará o código e o comportamento e, por fim, mesclará a alteração.

> [!NOTE]
> Você usará a mesma conversa e o mesmo branch enquanto avança pelo fluxo do recurso. Normalmente, tipos de arquivo diferentes ficariam em branches ou PRs diferentes, mas usaremos um atalho para manter o foco nos conceitos principais.

Nesta lição, você vai:

- iniciar uma nova conversa do Copilot a partir de uma issue do GitHub.
- definir os requisitos no modo Plan.
- implementar o novo recurso no modo Autopilot.
- revisar o código.
- validar o recurso manualmente em um navegador encaminhado.

## Cenário

O catálogo da Tailspin Toys está crescendo, e visitantes precisam filtrar os jogos por categoria e editora. A issue do backlog descreve o recurso, mas detalhes como a combinação de categorias exigem acordo antes da implementação. Você usará o modo Plan para decidir esses pontos e, em seguida, autorizará uma implementação limitada com o Autopilot.

## Modos da conversa

O **modo da conversa** controla o nível de autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre os modos:

- **Interactive**: você e o agente trabalham juntos. O agente sugere alterações e aguarda sua entrada antes de prosseguir.
- **Plan**: o agente cria primeiro um plano e não pode editar arquivos do projeto.
- **Autopilot**: o agente trabalha de forma autônoma, escrevendo código, executando testes e iterando até concluir a tarefa.

Comece no modo Plan, revise o plano e use o Autopilot para implementá-lo.

## Começar pela issue

Antes de iniciar o trabalho de filtragem, volte ao Codespace e confirme que o repositório e o terminal estão prontos.

1. Volte ao Codespace e reinicie-o se estiver parado.
2. Confirme que o PR das avaliações por estrelas foi mesclado.
3. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Atualize `main` e crie um branch para a filtragem:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pressione <kbd>Tab</kbd> duas vezes para abrir a guia **Issues**.
7. Pressione <kbd>A</kbd> para exibir todas as issues.
8. Use as teclas de seta para destacar a issue **Allow users to filter games by category and publisher**.
9. Pressione <kbd>C</kbd> para adicionar a issue ao prompt e retornar à guia **Session**.

O prompt agora começa com `#7` ou um número semelhante. O `#` permite incorporar uma issue ou pull request (PR) do GitHub ao contexto.

## Planejar o recurso de filtragem

O planejamento permite definir a abordagem de implementação antes de entregá-la ao Copilot. Para tarefas complexas, vale a pena reservar um tempo para planejar.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Plan. Confirme que o indicador abaixo do prompt mostra **Plan**.
2. Depois da referência à issue adicionada na etapa anterior, insira:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. O Copilot pode fazer perguntas sobre o comportamento da filtragem. Responda com base em suas decisões.
4. Quando o plano estiver pronto, pressione <kbd>Control</kbd>+<kbd>E</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandi-lo.
5. Role para cima e para baixo para revisar o plano.
6. Peça ao Copilot que revise qualquer parte que não corresponda às suas decisões.

## Aprovar o Autopilot

Com o plano escrito e revisado, implemente o recurso permitindo que o Copilot trabalhe.

1. Selecione **Accept plan and build on autopilot (recommended)** ou a opção com nome semelhante na versão instalada.
2. Confirme que o indicador abaixo do prompt mostra **Autopilot**.
3. Observe enquanto o Copilot percorre o plano, gera código e executa testes.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente, portanto revise o plano primeiro. Se o Copilot informar dependências ausentes ou conflito de porta, resolva o problema antes de considerar as verificações concluídas.

## Revisar e verificar a implementação

Depois que o código for gerado, revise-o antes da mesclagem.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Interactive.
2. Insira `/diff` e examine a implementação da filtragem e os testes.
3. Compare o resultado com a issue e com as decisões feitas durante o planejamento.
4. Depois de revisar o código, pressione <kbd>Esc</kbd> para sair da visualização de diff.
5. Revise a saída das verificações do projeto e peça ao Copilot que resolva eventuais falhas.

## Explorar o novo recurso

Agora vamos iniciar o aplicativo e abrir o site pela porta encaminhada do Codespaces.

1. Peça ao Copilot que inicie o aplicativo:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Selecione **Open in Browser** quando o Codespaces informar que a porta `4321` está disponível.
3. Teste a filtragem por categoria, por editora e pelas combinações definidas no plano.
4. Confirme que o comportamento de redefinição e de resultados vazios corresponde à issue e às decisões.
5. Volte ao Codespace e peça ao Copilot que interrompa o servidor.

## Resumo e próximos passos

Você usou diferentes modos de conversa para criar e revisar um recurso. Nesta lição, você iniciou uma conversa a partir de uma issue, definiu requisitos no modo Plan, implementou o recurso no modo Autopilot e validou o resultado. Em seguida, [use instruções personalizadas][next-lesson] para alinhar a geração de código às práticas documentadas.

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
