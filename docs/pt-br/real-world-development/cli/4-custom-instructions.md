---
title: "Lição 4 - Orientar o Copilot com instruções personalizadas"
description: "Explore instruções do repositório, adicione um padrão de documentação e aplique-o ao código da filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa precisa ser realizada de uma maneira específica, essa orientação deve estar disponível para o Copilot. Os [arquivos de instruções][instruction-files] descrevem não apenas *o que* você deseja no código, mas *como* ele deve ser estruturado. Agora que você criou a filtragem, explorará as instruções usadas pelo Copilot, adicionará um padrão de documentação e o aplicará ao código.

Nesta lição, você vai:

- explorar como instruções do repositório e instruções específicas por caminho chegam ao agente.
- atualizar o arquivo de instruções para garantir que os padrões de código sejam seguidos.
- observar o impacto dos arquivos de instruções no código.

## Cenário

Como em qualquer boa empresa de desenvolvimento, a Tailspin Toys mantém um conjunto de diretrizes e requisitos. Elas incluem:

- Comentários devem explicar a intenção e decisões não óbvias, em vez de repetir o código.
- Funções exportadas em `db/` e `src/lib/` devem documentar finalidade, parâmetros e valores de retorno com TSDoc/JSDoc, inclusive o argumento `db` injetável quando existir.
- Componentes reutilizáveis do Astro devem documentar seus contratos de `Props`, e os comentários devem permanecer atualizados quando o código relacionado mudar.
- A orientação existente de formatação e lint deve ser preservada.

Os arquivos de instruções garantirão que o Copilot receba as informações certas para executar as tarefas conforme essas práticas.

## Arquivos de instruções

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot em **todas** as solicitações ao repositório.
- Arquivos `.github/instructions/*.instructions.md`, que fornecem orientações para linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> Outros formatos de instruções e o suporte podem variar conforme o ambiente. Consulte a [referência de suporte a instruções personalizadas][custom-instructions-support] antes de depender de um formato específico.

## Explorar os arquivos de instruções personalizadas

Um conjunto de arquivos de instruções já foi incluído no projeto inicial.

1. Volte ao Codespace.
2. No editor (não no terminal), abra `.github/copilot-instructions.md`.
3. Leia a descrição breve do projeto e as orientações de código. Essas instruções se aplicam a todas as interações com o Copilot no repositório.
4. Abra a pasta `.github/instructions` e examine os arquivos. Há instruções para arquivos Astro, a camada Drizzle, testes e outros componentes.
5. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início — ele define um glob que determina quais arquivos recebem essas instruções.
6. Abra `.github/instructions/drizzle.instructions.md` e observe as referências a outros arquivos de instruções e a arquivos existentes no projeto.

## Atualizar os arquivos de instruções

Embora os arquivos existentes sejam um bom começo, ainda há uma lacuna. Modifique o arquivo central `copilot-instructions.md` para exigir comentários TSDoc no TypeScript recém-gerado.

1. Em `.github/copilot-instructions.md`, localize a seção **Code formatting guidance**, próxima da linha 35.
2. Adicione este último item:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

O arquivo será salvo automaticamente.

## Usar a orientação atualizada

O Copilot CLI carrega instruções do repositório quando uma conversa começa. Depois de salvar as instruções atualizadas, saia e retome a conversa da filtragem para que o Copilot comece com a nova orientação sem perder o contexto.

1. Se a conversa da filtragem ainda estiver aberta, insira `/exit`.
2. Na raiz do repositório e no branch `game-filters-cli`, retome a conversa salva:

   ```bash
   copilot --resume
   ```

3. Peça ao Copilot que aplique a orientação atualizada:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Insira `/diff` e examine os arquivos TypeScript alterados. Observe os novos comentários TSDoc e confirme que eles explicam o código corretamente.

## Resumo e próximos passos

Você explorou como o Copilot CLI obtém contexto dos arquivos de instruções e aplicou um novo padrão ao recurso. Em seguida, [personalize e execute a habilidade reutilizável quality-checks][next-lesson] para garantir que lint e testes sejam executados de forma consistente.

## Recursos

- [Adicionar instruções personalizadas ao Copilot CLI][instruction-files]
- [Suporte a instruções personalizadas][custom-instructions-support]
- [Práticas recomendadas para criar instruções personalizadas][instructions-best-practices]
- [Awesome Copilot — uma coleção de arquivos de instruções e outros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
