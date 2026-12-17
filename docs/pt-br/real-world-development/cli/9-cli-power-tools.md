---
title: "Lição 9 - Recursos avançados do Copilot CLI"
description: "Explore worktrees, delegação, contexto e outros recursos avançados do Copilot CLI."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O Copilot CLI oferece recursos avançados para tarefas maiores e trabalho paralelo.

## Worktrees

Use `/worktree` para criar uma área de trabalho isolada para uma tarefa específica. Isso permite trabalhar em uma branch separada sem interferir na sessão atual.

## Delegação

Use `/delegate` para enviar uma tarefa ao agente de nuvem do Copilot. Revise a pull request gerada antes da integração.

## Contexto

Use `/context` para visualizar o uso do contexto e `/compact` para comprimir a conversa. Use `/clear` ou `/new` ao mudar para uma tarefa não relacionada.

> [!TIP]
> Mantenha tarefas de trabalho paralelo pequenas e bem definidas. O custo de revisão aumenta quando cada agente modifica o repositório de forma independente.

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
