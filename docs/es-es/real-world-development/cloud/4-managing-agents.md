---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios has asignado al agente de GitHub Copilot en la nube tres tareas para mejorar la experiencia y añadir funcionalidad. Aunque trabaja de forma asíncrona y autónoma, sigue siendo importante supervisar las tareas.

Puedes gestionar las tareas desde la [página de agentes][agents-page] de GitHub.com. Este panel central muestra las tareas que tienen PR abiertas. También puedes consultar las operaciones realizadas y dirigir una sesión en curso.

En esta lección:

- explorarás la página de agentes para supervisar las tareas.
- dirigirás una sesión en curso para pedir una funcionalidad adicional.

## Escenario

Después de asignar el modo de alto contraste, el equipo decide añadir también un modo claro. Como ya se están cambiando los estilos y se está añadiendo un control de alternancia, pedirás al agente que incorpore el modo claro además del de alto contraste.

## Revisa las tareas del agente

1. Abre la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Revisa las tareas de los paneles principal e izquierdo. Deberías ver las incidencias de documentación, API para modificar juegos y modo de alto contraste.
3. Selecciona una tarea activa y revisa las acciones que ha realizado el agente: obtener el código, configurar el entorno, preparar servidores MCP y completar el trabajo.

> [!NOTE]
> Los pasos exactos dependen del estado y del enfoque de la tarea.

4. Consulta también el panel de la derecha, donde puedes supervisar la PR y los archivos modificados.

## Dirige al agente en la nube

Pide que añada el modo claro mientras trabaja en el modo de alto contraste:

1. Selecciona la sesión del modo de alto contraste. El título exacto dependerá del nombre que le haya dado Copilot y del estado de la tarea.

   ![Sesión de accesibilidad en Mission Control](../../../_images/ex6-accessibility-session.png)

2. Espera hasta que haya terminado de configurar el entorno y haya empezado a trabajar.
3. En el cuadro **Steer active session while Copilot is working**, escribe:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Cuadro para dirigir la sesión activa del agente](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar el prompt. Copilot lo incorporará a su flujo de trabajo.

## Deja que Copilot trabaje

Copilot incorporará la nueva solicitud cuando termine el paso que estaba ejecutando. El proceso puede tardar varios minutos; mientras tanto, repasa lo que has aprendido.

## Resumen y siguientes pasos

Has explorado la página de agentes de Copilot, el centro para supervisar y dirigir las tareas del agente en la nube. Puedes realizar el seguimiento de tareas activas y completadas, revisar el trabajo y cambiar el alcance de una tarea en curso.

En esta lección has explorado Mission Control y has dirigido una sesión para pedir más funcionalidad. Ahora [itera sobre las PR de Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
