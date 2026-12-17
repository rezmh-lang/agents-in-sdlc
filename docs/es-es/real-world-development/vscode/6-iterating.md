---
title: "Ejercicio 6 - Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
| :-- |

## Revisa el trabajo

Durante este laboratorio has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia de usuario. Has utilizado el modo agente para añadir filtrado en el cliente y el servidor, el servidor MCP de Playwright para probarlo manualmente en un navegador y, después, un agente personalizado para implementar funciones de accesibilidad: modos de alto contraste y claro. También has dirigido la sesión mientras estaba en curso para ampliar el trabajo. Ahora toca publicar esos cambios locales y revisarlos como lo haría el equipo.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian al añadir IA generativa. Todo el trabajo generado por Copilot debe revisarse. Vamos a subir los cambios de accesibilidad del codespace, abrir una solicitud de incorporación de cambios y revisar las diferencias antes de incorporarlos al flujo de trabajo del equipo.

## Publica las funciones de accesibilidad

Los controles de alto contraste y modo claro que has implementado con el agente personalizado de accesibilidad en los [ejercicios 4][exercise-4] y [5][exercise-5] están confirmados en el codespace. Vamos a subirlos en una rama y abrir una solicitud de incorporación de cambios para que el equipo los revise.

1. Vuelve al codespace.
2. Abre la vista **Source Control** en VS Code.
3. Confirma que los cambios de accesibilidad están confirmados. Si tienes cambios sin confirmar del ejercicio 5, prepáralos y confírmalos ahora con un mensaje descriptivo, como `Add high-contrast and light-mode toggles`.
4. Publica la rama seleccionando **Publish Branch** o utiliza el menú **...** → **Push**.
5. VS Code ofrecerá abrir la rama nueva en github.com. Acepta el aviso o ve al repositorio y selecciona **Compare & pull request** en el banner de la rama.
6. Escribe un título claro, como `Add high-contrast and light-mode toggles`, y una descripción breve que resuma qué has hecho y por qué.
7. Selecciona **Create pull request**.
8. Cuando se abra la PR, selecciona **Files changed** para revisar todos los cambios. Presta especial atención a:
   - los componentes de interfaz que permiten cambiar de modo.
   - el uso del almacenamiento local para guardar las preferencias del usuario.
   - los cambios de CSS o de estilos para los modos de alto contraste y claro.
   - los atributos de accesibilidad (etiquetas ARIA, navegación con el teclado, etc.).
   - el código JavaScript o TypeScript que gestiona el cambio de modo.

9. Vuelve a la pestaña **Conversation**.
10. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

    ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

11. Espera a que terminen los flujos de trabajo. Si todo va bien, deberían superarse.

> [!TIP]
> ¿Quieres una segunda opinión sobre la accesibilidad? Menciona a `@copilot` en un comentario de la PR y pídele, por ejemplo, que revise si hay otros problemas de WCAG o que sugiera mejoras para la navegación con el teclado. Copilot iniciará una nueva sesión para responder al comentario.

## Ejercicio opcional: sigue explorando en local

Trabajar con un agente de forma iterativa en el IDE es una habilidad que se desarrolla con la práctica. Puedes probar estas ideas en otras sesiones desde VS Code:

- añade un formulario para que las personas interesadas puedan mostrar su interés en un juego.
- añade paginación a la lista de juegos.
- añade validación de entradas y gestión de errores a las funciones auxiliares de acceso a datos de `src/lib/`.
- amplía el alcance del agente de accesibilidad; por ejemplo, pídele que revise el orden del foco del teclado en todo el sitio.

## Resumen

¡Enhorabuena! Has completado el itinerario de VS Code. En este laboratorio:

- **Has utilizado Playwright MCP para probar manualmente la funcionalidad.** Has añadido el servidor MCP de Playwright y has dejado que Copilot manejara un navegador para comprobar el filtrado antes de abrir una solicitud de incorporación de cambios.
- **Has dirigido el modo agente para realizar cambios coordinados en toda la pila.** Has añadido una función de filtrado que afecta al cliente, al servidor y a las pruebas en una sola sesión.
- **Has utilizado un agente personalizado.** Has seleccionado el agente de accesibilidad en el selector y lo has visto implementar el modo de alto contraste.
- **Has gestionado y dirigido una sesión de agente.** Has revisado los cambios propuestos en línea, aceptado los que necesitabas y ampliado la sesión con una solicitud para añadir el modo claro.
- **Has cerrado el ciclo con una solicitud de incorporación de cambios.** Has publicado el trabajo local y lo has revisado de principio a fin, como lo haría el equipo.

## Repaso y pasos siguientes

Has completado el itinerario obligatorio de VS Code. Puedes detenerte aquí: el taller ha terminado.

Si quieres ampliar tu experiencia con las funciones de agente de Copilot, los demás itinerarios cubren escenarios relacionados en otras interfaces:

- 💻 **[Itinerario de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades, un agente de QA personalizado, Playwright MCP, Agent Merge y traspasos con contexto.
- ☁️ **[Itinerario del agente en la nube](../../cloud/)**: asigna incidencias al agente en la nube, supervisa las sesiones desde la página de agentes e itera de forma asíncrona sobre las solicitudes de incorporación de cambios.

También puedes seguir ampliando el trabajo que has empezado. [Awesome Copilot][awesome-copilot] es una buena fuente de archivos de instrucciones, agentes personalizados y habilidades que puedes adaptar a tus proyectos.

Como extensión opcional, [Incorporar Foundry][exercise-7] utiliza VS Code y Microsoft Foundry Toolkit para preparar un modelo, desplegar Backer Concierge y conectarlo al sitio.

## Recursos

- [GitHub Copilot][github-copilot]
- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Utilizar el modo agente][agent-mode]

---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
