---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de iniciar os exercícios do VS Code, prepare o ambiente. Você criará sua própria cópia do repositório Tailspin Toys, iniciará um [codespace][codespaces] e confirmará que o GitHub Copilot Chat está ativo no editor.

## Configurar o repositório do laboratório

1. Em uma nova janela do navegador, acesse o [modelo Tailspin Toys][tailspin-template].
2. Selecione **Use this template** e depois **Create a new repository**.

    ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver participando de um evento conduzido pelo GitHub ou Microsoft, siga as instruções fornecidas pelas pessoas mentoras. Caso contrário, crie o repositório em uma organização onde tenha acesso ao GitHub Copilot.

4. Anote o caminho criado (**organization-or-user-name/repository-name**).

> [!NOTE]
> Ao criar o repositório a partir do modelo, um backlog de issues será criado automaticamente. Você trabalhará com essas issues durante todo o workshop.

## Criar um codespace

[GitHub Codespaces][codespaces] é um ambiente de desenvolvimento baseado em nuvem que permite escrever, executar e depurar código diretamente no navegador.

1. Acesse o repositório recém-criado.
2. Selecione o botão verde **Code**.
3. Selecione a guia **Codespaces** e o botão **+** para criar um Codespace.

    ![Crie um codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> Você retornará ao codespace em um exercício futuro.

> [!NOTE]
> Este workshop pode ser executado em um codespace ou em um [dev container][dev-containers] local. Ambos garantem os pré-requisitos necessários.

## Usar o GitHub Copilot Chat e o modo agente

Para acessar o modo agente do GitHub Copilot Chat, você precisa ter a extensão instalada no IDE.

> [!TIP]
> Se não tiver a extensão, [instale-a pelo Marketplace do Visual Studio Code][copilot-chat-extension]. Também é possível abrir a visualização Extensões no Visual Studio Code, procurar **GitHub Copilot Chat** e selecionar **Install**.

1. Volte ao codespace.
2. Se o Copilot Chat não estiver visível à direita do editor, selecione o ícone **Copilot Chat** na parte superior.
3. Envie uma mensagem como "Hello world" na janela do Copilot Chat e pressione <kbd>Enter</kbd>.
4. Se necessário, autentique-se com sua conta do GitHub.

## Próximo passo

Continue no [Exercício 1 - Instruções personalizadas][next-lesson].

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
