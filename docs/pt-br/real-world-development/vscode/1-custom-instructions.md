---
title: "Exercício 1 - Instruções personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O contexto é essencial ao trabalhar com IA generativa. Os arquivos de instruções permitem informar ao Copilot não apenas *o que* você deseja, mas *como* o código deve ser estruturado.

Neste exercício, você vai:

- explorar instruções do repositório e instruções específicas por caminho;
- criar uma instrução que exija comentários TSDoc;
- observar como o Copilot usa essa orientação.

## Arquivos de instruções

Há dois tipos principais:

- `.github/copilot-instructions.md`, enviado ao Copilot em todas as solicitações ao repositório;
- `.github/instructions/*.instructions.md`, aplicadas a linguagens, tipos de arquivo ou tarefas específicas por meio do campo `applyTo`.

> [!NOTE]
> Consulte a [referência de suporte a instruções personalizadas][custom-instructions-support] para confirmar quais formatos seu ambiente suporta.

## Explorar as instruções existentes

1. Abra `.github/copilot-instructions.md`.
2. Examine a descrição do projeto e os padrões de código.
3. Abra `.github/instructions/unit-tests.instructions.md`.
4. Observe que `applyTo` limita suas instruções aos arquivos TypeScript de teste.
5. Abra `.github/instructions/drizzle.instructions.md` e observe como ele referencia outros arquivos de instruções e exemplos do projeto.

## Adicionar uma instrução de documentação

Na seção **Code formatting requirements** de `.github/copilot-instructions.md`, adicione a regra:

```markdown
- All new TypeScript should contain TSDoc comments for documentation purposes.
```

Salve o arquivo.

## Usar a nova orientação

No Copilot Chat, peça ao agente que revise ou atualize uma função exportada conforme a instrução recém-adicionada. Em seguida:

1. Revise o diff.
2. Confirme que os comentários TSDoc descrevem finalidade, parâmetros e retorno.
3. Solicite correções caso a documentação esteja incorreta ou incompleta.

## Resumo e próximos passos

Você criou uma instrução reutilizável e viu como ela orienta a geração de código. Continue no [próximo exercício][next-lesson] para usar o modo agente.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
