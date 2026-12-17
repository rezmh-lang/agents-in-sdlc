---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

O agente de nuvem do GitHub Copilot pode executar tarefas em segundo plano de forma autônoma. Após concluir o trabalho, ele gera uma pull request em rascunho para revisão por uma pessoa desenvolvedora.

Neste exercício, você vai:

- personalizar o ambiente usado para gerar código;
- atribuir issues ao agente de nuvem;
- definir tarefas com escopo claro;
- revisar os pull requests gerados.

## Cenários

A Tailspin Toys precisa atualizar documentação técnica e adicionar uma seção de jogos relacionados à página de detalhes. Essas tarefas são adequadas para delegação assíncrona ao agente de nuvem.

## Introdução ao agente de nuvem

[O agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) trabalha em segundo plano de maneira semelhante a uma pessoa desenvolvedora. Ao atribuir uma issue do GitHub a ele, o agente cria uma pull request em rascunho, prepara o ambiente e começa a trabalhar.

## Adicionando documentação

1. Acesse seu repositório no GitHub em uma nova guia.
2. Selecione **Issues** e depois **New issue**.
3. Defina o título como `Code lacks documentation`.
4. Use uma descrição que exija comentários TSDoc úteis em funções e métodos.
5. Selecione **Create**.
6. No painel direito, selecione **Assign to Copilot**.
7. Aguarde a criação da pull request e revise a lista de tarefas e o progresso na sessão do agente.

## Adicione uma seção de jogos relacionados

Crie outra issue com o título `Show related games on the game details page`. A issue deve exigir:

- um helper de acesso a dados em `src/lib/` que retorne jogos da mesma categoria, excluindo o jogo atual;
- uma seção **Related games** na página de detalhes;
- tratamento para a ausência de jogos relacionados;
- testes unitários para o novo helper;
- a execução de todos os testes antes da criação da pull request.

## Próximos passos

Com o agente trabalhando em segundo plano, continue para a criação e o uso de agentes personalizados.

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
