---
title: "Lição 3 - Modos de agente: Plano e Piloto automático"
description: "Use o modo Plano para concordar com uma abordagem, o Piloto automático para construir a funcionalidade de filtros e o modo interativo para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Alterações maiores exigem um processo consistente. O Copilot CLI permite alternar entre modos de conversa que controlam o nível de autonomia do agente.

Nesta lição, você vai:

- iniciar uma conversa a partir de uma issue do GitHub;
- definir requisitos no modo Plano;
- implementar a funcionalidade no modo Piloto automático;
- revisar o código;
- validar a funcionalidade em um navegador encaminhado.

## Modos de conversa

Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre os modos:

- **Interactive**: você e o agente trabalham juntos e aguardam sua confirmação;
- **Plan**: o agente cria um plano antes de editar arquivos;
- **Autopilot**: o agente trabalha de forma autônoma, executa testes e itera até concluir.

## Comece pela issue

1. Atualize `main` e crie uma branch para o trabalho de filtros:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

2. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

3. Abra a guia **Issues** e adicione a issue **Allow users to filter games by category and publisher** ao prompt.

## Planeje a funcionalidade

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Plano.
2. Envie:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Revise o plano e peça ao Copilot que revise qualquer parte que não corresponda às decisões tomadas.

## Aprove o Piloto automático

1. Selecione **Accept plan and build on autopilot (recommended)**.
2. Confirme que o indicador abaixo do prompt mostra **Autopilot**.
3. Revise o resultado, execute `/diff` e inspecione os testes.

> [!NOTE]
> Aprovar o plano pode iniciar a implementação imediatamente. Revise-o antes.

## Próximos passos

Continue para [Instruções personalizadas][next-lesson].

[next-lesson]: ../4-custom-instructions/
