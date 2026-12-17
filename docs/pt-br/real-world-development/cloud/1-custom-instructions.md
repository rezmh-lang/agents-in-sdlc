---
title: "Exercício 1 - Instruções personalizadas (Agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Agente de nuvem do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Arquivos de instrução permitem fornecer orientação sobre a forma e o padrão esperados para o trabalho. [Arquivos de instrução][instruction-files] ajudam o Copilot a entender não apenas o que você deseja, mas também como deve ser feito.

Neste exercício, você vai:

- explorar como contexto específico do projeto e padrões de código chegam ao Copilot por meio de instruções do repositório e arquivos com escopo por caminho;
- adicionar um novo padrão global ao `.github/copilot-instructions.md`.

## Arquivos de instrução

A Tailspin Toys possui práticas de desenvolvimento que incluem testes unitários para a camada de dados, interface no modo escuro, documentação no código por meio de comentários TSDoc e um bloco de comentários no início de cada arquivo.

Os arquivos de instrução garantem que o Copilot tenha as informações necessárias para agir de acordo com essas práticas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot para que ele compreenda melhor seu estilo e seus requisitos.

Há dois tipos principais:

- `.github/copilot-instructions.md`, um arquivo único enviado ao Copilot para todas as solicitações ao repositório;
- `.github/instructions/*.instructions.md`, arquivos criados para tarefas ou tipos de arquivo específicos.

## Explore os arquivos de instrução deste projeto

1. Abra `.github/copilot-instructions.md`.
2. Explore os campos **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra a pasta `.github/instructions`.
4. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
5. Abra `.github/instructions/drizzle.instructions.md` e revise os links para outros arquivos de instrução.

## Adicione um novo padrão ao repositório

Adicione ao `.github/copilot-instructions.md`, abaixo da seção **Code formatting requirements**, as regras:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Salve o arquivo.

## Confirme, envie e integre a atualização

Crie uma branch, confirme a alteração e abra uma pull request para `main`:

```bash
git checkout -b custom-instructions-cloud
git add .github/copilot-instructions.md
git commit -m "Add doc comment and file-header standards to copilot instructions"
git push -u origin custom-instructions-cloud
```

Abra a pull request no GitHub e integre-a em `main`. Assim, o agente de nuvem usará as novas instruções ao trabalhar nas próximas issues.

## Resumo e próximos passos

Você explorou como o Copilot recebe contexto dos arquivos de instrução e adicionou um novo padrão global ao repositório.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
