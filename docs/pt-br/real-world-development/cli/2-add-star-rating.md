---
title: "Lição 2 - Adicionar avaliações por estrelas: uma vitória rápida"
description: "Use o Copilot CLI para fazer uma pequena alteração nos cards dos jogos, revisar a aplicação em um navegador encaminhado e integrar sua primeira pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou o Copilot CLI e tentou uma conversa, é hora de fazer sua primeira alteração no projeto. Ela será pequena: os jogos já têm uma avaliação por estrelas nos dados, mas os cards da página inicial ainda não a exibem. Peça ao agente para mostrar essa avaliação, revise a alteração e integre-a na sua primeira pull request.

Nesta lição, você vai:

- iniciar uma conversa focada em uma branch de recurso;
- pedir ao agente para fazer uma pequena alteração no projeto;
- revisar a alteração com `/diff`;
- executar a aplicação e confirmar a alteração em um navegador encaminhado;
- abrir e integrar sua primeira pull request.

## Cenário

Cada jogo da Tailspin Toys pode ter uma avaliação por estrelas. Ela já aparece na página de detalhes, mas os cards da página inicial mostram apenas título, categoria, editora e descrição. Como aquecimento, peça ao agente que apresente a avaliação existente em cada card.

## Inicie uma conversa

1. Retorne ao seu Codespace.
2. Abra o terminal se ele ainda não estiver aberto.
3. Inicie o Copilot:

   ```bash
   copilot --yolo
   ```

4. Inicie uma nova sessão com `/new` e pressione <kbd>Enter</kbd>.
5. Use o seguinte prompt:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## Revise o diff

1. Digite `/diff` e examine todos os arquivos alterados.
2. Confirme que o card exibe a avaliação numérica quando ela existe e `No rating yet` quando `starRating` é `null`.
3. Confirme que os testes cobrem ambos os estados.
4. Revise os resultados das verificações e peça ao Copilot para corrigir eventuais falhas.

> [!NOTE]
> Como o Copilot é probabilístico e não determinístico, o código exato pode variar.

## Abra e integre a pull request

1. Peça ao agente padrão que confirme a alteração.
2. Execute `/pr create`.
3. Abra a pull request criada e revise o diff e as verificações.
4. Selecione **Merge pull request** e confirme a integração.
5. Saia do Copilot CLI com `/exit`.

## Resumo

Você criou sua primeira alteração com o Copilot CLI, revisou o diff e integrou a primeira pull request.

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
