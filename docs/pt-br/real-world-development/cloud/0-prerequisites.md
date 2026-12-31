---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de iniciar os exercícios do agente de nuvem do Copilot, prepare o ambiente. Você criará sua própria cópia do repositório Tailspin Toys e iniciará um [codespace][codespaces] para editar arquivos de instruções e revisar o trabalho produzido pelo agente de nuvem.

## Configurar o repositório do laboratório

1. Em uma nova janela do navegador, acesse o [modelo Tailspin Toys][tailspin-template].
2. Selecione **Use this template** e depois **Create a new repository** para criar sua própria cópia.

    ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver participando de um evento conduzido pelo GitHub ou Microsoft, siga as instruções fornecidas pelas pessoas mentoras. Caso contrário, crie o repositório em uma organização onde tenha acesso ao GitHub Copilot.

    ![Configurações do repositório criado a partir do modelo](../../../_images/ex0-repository-settings.png)

4. Anote o caminho criado (**organization-or-user-name/repository-name**), pois você o usará posteriormente.

## Criar um codespace

[GitHub Codespaces][codespaces] é um ambiente de desenvolvimento baseado em nuvem que permite escrever, executar e depurar código diretamente no navegador.

1. Acesse o repositório recém-criado.
2. Selecione o botão verde **Code**.

    ![Selecione o botão Code](../../../_images/ex0-code-button.png)

3. Selecione a guia **Codespaces** e o botão **+** para criar um Codespace.

    ![Crie um codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> Você retornará a este codespace em um exercício futuro. Por enquanto, mantenha-o aberto em uma guia do navegador.

> [!NOTE]
> Este workshop pode ser executado em um codespace ou em um [dev container][dev-containers] local. Ambos garantem os pré-requisitos necessários para uma experiência consistente.

## Resumo

Você criou uma cópia do repositório do laboratório e iniciou a criação de um codespace que usará com o agente de nuvem do Copilot.

## Próximo passo

Adicione instruções personalizadas que o agente de nuvem seguirá. Continue no [Exercício 1 - Instruções personalizadas][next-lesson].

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[next-lesson]: ../1-custom-instructions/
