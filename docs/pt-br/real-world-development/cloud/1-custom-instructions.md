---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa precisa ser realizada de uma maneira específica — ou o Copilot precisa conhecer informações adicionais — esse contexto deve estar acessível. Os [arquivos de instruções][instruction-files] fornecem essa orientação para que o Copilot entenda não apenas *o que* fazer, mas *como* fazê-lo.

Neste exercício, você vai:

- explorar como contexto específico do projeto, orientações de código e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos específicos por caminho;
- adicionar um novo padrão global ao `.github/copilot-instructions.md`.

> [!NOTE]
> Ao contrário dos formatos do VS Code e CLI, você não executará um prompt de antes/depois aqui. O agente de nuvem do Copilot trabalha de forma assíncrona em issues do GitHub, portanto o efeito é mais fácil de observar nos pull requests gerados.

## Cenário

A Tailspin Toys mantém diretrizes de desenvolvimento que incluem:

- a camada de dados sempre precisa de testes unitários;
- a interface deve usar o modo escuro e uma aparência moderna;
- a documentação deve ser adicionada ao código por meio de comentários TSDoc;
- cada arquivo deve começar com um bloco de comentários que explique sua finalidade.

## Explorar os arquivos de instruções

1. Abra `.github/copilot-instructions.md`.
2. Observe a descrição do projeto e seções como **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions/unit-tests.instructions.md` e veja o campo `applyTo`.
4. Abra `.github/instructions/drizzle.instructions.md` e observe as referências a outros arquivos de instruções e a arquivos existentes no projeto.

## Adicionar um novo padrão ao repositório

1. Na raiz do codespace, crie e selecione um novo branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abra `.github/copilot-instructions.md`.
3. Localize a seção **Code formatting requirements** e adicione:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

## Confirmar, enviar e mesclar

1. Prepare e confirme a alteração:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie o branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra um pull request de `custom-instructions-cloud` para `main` no github.com e mescle-o.

## Resumo e próximos passos

Você adicionou um padrão global ao repositório. Continue no [próximo exercício][next-lesson] e atribua sua primeira issue ao agente de nuvem do Copilot.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
