---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

## Revisa el trabajo

En este taller has colaborado con GitHub Copilot en varias tareas para mejorar la experiencia y añadir funcionalidad: documentar el código, implementar juegos relacionados para que el equipo de diseño evalúe la experiencia y añadir funciones de accesibilidad, incluidos los modos de alto contraste y claro. Ahora revisarás los cambios y, si hace falta, pedirás mejoras antes de habilitar la revisión para el resto del equipo.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian con la IA generativa. Siempre hay que revisar el código generado y seguir el proceso habitual. Revisarás las PR de documentación, juegos relacionados y accesibilidad.

## Seguridad y el agente de GitHub Copilot en la nube

El agente trabaja de forma asíncrona y sin supervisión directa, por lo que existen medidas de seguridad:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura **únicamente** a la rama que usa para el código.
- El agente se ejecuta en GitHub Actions, en un entorno efímero independiente.
- Una persona debe aprobar los flujos de GitHub Actions antes de ejecutarlos.
- [El acceso a recursos externos está limitado de forma predeterminada](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisa la documentación generada

Empieza por la primera PR del agente, que añade documentación:

1. Abre el repositorio en github.com y selecciona **Pull Requests**.
2. Abre la PR titulada, por ejemplo, **Add missing documentation**. Si aún aparece como **[WIP]**, espera a que Copilot termine.
3. Selecciona **Files changed** y revisa el código y los comentarios TSDoc generados.

   ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

   Busca comentarios TSDoc, convenciones de TypeScript y encabezados de comentarios, según las instrucciones revisadas en el ejercicio 2.
4. Vuelve a **Conversation**. Si los flujos están pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

5. Comprueba en la sección de verificaciones que las comprobaciones del proyecto para la aplicación Astro han terminado correctamente.

> [!NOTE]
> GitHub puede indicar que Copilot está bloqueado por un firewall. Es normal: por defecto, Copilot tiene acceso limitado a recursos externos, incluidos los servidores MCP. Si quieres, puedes [personalizar o desactivar el firewall][agent-firewall].

## Solicita cambios a GitHub Copilot

Puedes mencionar a Copilot en comentarios de la PR o en comentarios en línea para pedir cambios. Como los resultados no son deterministas, no hay un texto único que debas usar. Por ejemplo, puedes pedir encabezados de comentarios, comentarios TSDoc en TypeScript y Astro o un README que describa la estructura de la aplicación Astro.

1. Añade un comentario que mencione a **@copilot** y solicite un cambio.
2. Selecciona **View Session** para observar la nueva sesión y, si quieres, **Back to pull request** para volver a la PR.
3. Cuando Copilot termine, revisa el nuevo commit en **Files changed**.

   ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

Itera hasta que estés conforme. Después, marca la PR como lista para revisión y combínala.

![Marcar la PR como lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisa la funcionalidad de juegos relacionados

1. En **Pull Requests**, abre la PR titulada, por ejemplo, **Show related games on the game details page**.
2. Revisa **Files changed**.
3. En **Conversation**, aprueba los flujos pendientes y comprueba que las verificaciones de la aplicación Astro se superen.
4. **Opcional:** cambia a la rama en tu Codespace para probar la funcionalidad manualmente. Sustituye `<branch-name>` por la rama creada por Copilot:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot ha implementado la funcionalidad. Puedes pedir cambios mediante comentarios en **Conversation**, por ejemplo, modificar el número de juegos relacionados o añadir encabezados y comentarios TSDoc. Ten en cuenta que esta tarea se asignó antes de actualizar las instrucciones personalizadas.

## Revisa las funciones de accesibilidad

Por último, revisa la PR del agente personalizado. Debe incluir el modo de alto contraste del ejercicio 3 y el modo claro solicitado en Mission Control en el ejercicio 4.

1. Abre la PR titulada, por ejemplo, **Add high contrast mode to website**.
2. En **Files changed**, revisa los controles de alternancia, el almacenamiento local de preferencias, los cambios de CSS, los atributos de accesibilidad, la navegación con teclado y el código que gestiona los modos.
3. Vuelve a **Conversation**, aprueba los flujos pendientes y comprueba que las verificaciones se superen.
4. **Opcional:** prueba los cambios en el Codespace:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   Inicia la aplicación y comprueba que los controles de alto contraste y modo claro funcionan y que las preferencias se conservan al recargar la página.

Si detectas problemas de accesibilidad o posibles mejoras, menciona a **@copilot** en un comentario y solicita los cambios.

## Ejercicio opcional: sigue delegando

El agente en la nube es útil para trabajar en tareas reales del backlog mientras te ocupas de otras cosas. Prueba a crear incidencias y asignárselas. Por ejemplo:

- crear un formulario de interés para personas que apoyan los juegos.
- implementar la paginación en la lista de juegos.
- añadir validación de entrada y gestión de errores a los ayudantes de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. A lo largo de estas lecciones:

- **Revisaste los archivos de instrucciones personalizados del repositorio** para reconocer su influencia en el resultado.
- **Asignaste incidencias al agente en la nube** y observaste cómo configura el entorno y trabaja de forma asíncrona.
- **Creaste y usaste un agente personalizado** para implementar modos de alto contraste y claro.
- **Usaste la página de agentes de Copilot como Mission Control** para supervisar y dirigir la sesión.
- **Revisaste e iteraste sobre las PR**, mencionando a `@copilot` y aprobando los flujos.

## Revisión y siguientes pasos

Has completado este recorrido. Para seguir explorando, prueba los demás:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: explora el modo de agente de Copilot Chat y la integración MCP desde el IDE.
- 💻 **[Recorrido de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con Plan y Autopilot, habilidades, un agente QA, Playwright MCP, Agent Merge y la delegación opcional al agente en la nube.

En tu propio repositorio, puedes asignar al agente una refactorización, crear un agente personalizado para otro ámbito o configurar `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para configurar el agente en la nube][cloud-agent-best-practices]
- [Configurar el firewall del agente en la nube][agent-firewall]

---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
