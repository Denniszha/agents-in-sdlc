---
title: "Lição 2 - Adicionar avaliações por estrelas: uma conquista rápida"
description: "Use o Copilot CLI para fazer uma pequena alteração nos cartões dos jogos, revise-a em um navegador encaminhado e mescle-a como seu primeiro pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou o Copilot CLI e tentou uma conversa, é hora de fazer sua primeira alteração no projeto. Começaremos com uma mudança pequena: os jogos já têm uma avaliação por estrelas nos dados, mas os cartões da página inicial ainda não a exibem. Você pedirá ao agente que a apresente, revisará a alteração e mesclará seu primeiro pull request.

Nesta lição, você vai:

- iniciar uma conversa focada no Copilot em um branch de recurso.
- pedir ao agente que faça uma pequena alteração no projeto.
- revisar a alteração com `/diff`.
- executar o aplicativo para confirmar a alteração em um navegador encaminhado.
- abrir e mesclar seu primeiro pull request.

## Cenário

Cada jogo da Tailspin Toys pode ter uma avaliação por estrelas, que já aparece na página de detalhes do jogo. Porém, os cartões da página inicial exibem somente o título, a categoria, a editora e a descrição. Como aquecimento, peça ao agente que mostre a avaliação existente em cada cartão — uma alteração pequena e autocontida, ideal para sua primeira sessão.

## Anatomia de uma conversa

Uma **conversa** é o espaço onde você trabalha com o Copilot CLI em uma tarefa. Diferentemente do aplicativo Copilot, uma conversa comum no CLI usa o repositório e o branch Git que estiverem ativos no terminal, em vez de criar um worktree dedicado. Conversas salvas permitem retornar à mesma discussão posteriormente, enquanto os arquivos e o branch permanecem como estado comum do Git no disco.

Dentro de uma conversa, você verá os prompts e respostas do agente, a atividade das ferramentas enquanto ele explora e edita arquivos e as alterações que pode inspecionar com `/diff`.

## Inicie uma conversa e solicite a alteração

Vamos iniciar uma nova conversa para implementar o recurso.

1. Volte ao seu Codespace.
2. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Se ainda não estiver aberto, inicie o Copilot com o comando:

   ```bash
   copilot --yolo
   ```

4. Use `/new` e pressione <kbd>Enter</kbd> para garantir que uma nova sessão será iniciada.
5. Use o seguinte prompt para solicitar a alteração:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

O Copilot explora o projeto, localiza os arquivos usados para exibir detalhes dos jogos e cria o código necessário.

## Revisar o diff

Todas as alterações geradas por IA devem ser revisadas antes da mesclagem, mesmo as pequenas.

1. Insira `/diff` e examine cada arquivo alterado.
2. Confirme que o cartão mostra a avaliação numérica quando ela existir e `No rating yet` quando `starRating` for `null`.
3. Confirme que os testes cobrem os dois estados.
4. Revise os resultados das verificações executadas pelo Copilot e peça que ele corrija eventuais falhas.
5. Após concluir a revisão, pressione <kbd>Esc</kbd> para sair da tela de diff.

> [!NOTE]
> Como o Copilot, assim como todas as ferramentas de IA generativa, é probabilístico e não determinístico, seu código pode variar. Revise o comportamento em vez de esperar uma implementação exata.

## Verificar as alterações

Não devemos apenas ler o código e presumir que ele funciona. Peça ao Copilot que inicie o site para examinar a interface atualizada no navegador encaminhado pelo Codespaces.

1. Peça ao Copilot que inicie o aplicativo:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Quando o Codespaces informar que a porta `4321` está disponível, selecione **Open in Browser**.
3. Confirme que os cartões mostram a avaliação em uma escala de cinco.
4. Volte ao Copilot e peça que ele interrompa o servidor iniciado:

   ```plaintext
   Stop the development server you started.
   ```

## Abrir e mesclar seu primeiro pull request

1. Peça ao agente padrão que confirme a alteração:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Insira `/pr create`. O Copilot CLI envia o commit existente ao criar o PR e exibe a URL do PR.
3. Abra o PR mantendo <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecionando a URL exibida pelo Copilot CLI.
4. Revise os arquivos alterados e as verificações.
5. Quando estiver pronto, selecione **Merge pull request** e confirme a mesclagem.
6. Volte ao Codespace e saia do Copilot CLI com `/exit`.
7. Atualize seu `main` local:

   ```bash
   git checkout main
   git pull
   ```

## Resumo e próximos passos

Parabéns! Você entregou sua primeira alteração usando o GitHub Copilot CLI. Agora que iniciou uma conversa focada, fez uma alteração pequena, revisou o diff e abriu um pull request, continue na [próxima lição][next-lesson] para usar os modos Plan e Autopilot.

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
