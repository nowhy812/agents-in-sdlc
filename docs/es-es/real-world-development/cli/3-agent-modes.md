---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Usa Plan para acordar un enfoque, Autopilot para crear el filtrado desde una incidencia e Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezaste con una funcionalidad pequeña, pero los cambios mayores requieren un proceso más completo. GitHub Copilot CLI se integra con los flujos de trabajo existentes para que se cree lo correcto de la forma adecuada. En esta lección empezarás un proceso de desarrollo dirigido por agentes: partirás de una incidencia, definirás la funcionalidad, validarás el código y, más adelante, combinarás la PR.

> [!NOTE]
> Durante el flujo de trabajo de esta funcionalidad usarás la misma conversación y rama. En un proyecto real probablemente crearías ramas o PR distintas para los diferentes tipos de archivo, pero aquí simplificaremos el proceso para centrarnos en los conceptos principales.

En esta lección:

- iniciarás una conversación de Copilot desde una incidencia de GitHub.
- definirás requisitos en modo Plan.
- implementarás la funcionalidad en modo Autopilot.
- revisarás el código.
- validarás la funcionalidad manualmente en el navegador reenviado.

Después actualizarás las instrucciones del repositorio, personalizarás la habilidad `quality-checks`, añadirás validación MCP, crearás un agente QA y abrirás la PR.

## Escenario

El catálogo de Tailspin Toys crece y las personas visitantes necesitan filtrar los juegos por categoría y editorial. La incidencia del backlog describe la funcionalidad, pero hay detalles —como la combinación de categorías— que deben acordarse antes de programar. Usarás Plan para resolver esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Contexto

Los agentes de programación con IA no cambian los fundamentos del desarrollo. Un flujo habitual consiste en partir de una incidencia, planificar, escribir y revisar el código, ejecutar pruebas, validar manualmente, crear una PR y combinarla después de la revisión y de superar la integración continua (CI).

> [!NOTE]
> El proceso exacto depende del equipo y de la organización, pero la mayoría de los flujos siguen una secuencia similar.

Seguir este enfoque ayuda a garantizar que el código generado por IA cumple los requisitos y pasa por las mismas revisiones que el código escrito manualmente.

## Modos de conversación

El **modo de conversación** controla la autonomía del agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar:

- **Interactive**: colaboras con el agente. Sugiere cambios y espera tu aprobación antes de continuar.
- **Plan**: el agente crea un plan y no puede editar los archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma, escribe código, ejecuta pruebas e itera hasta completar la tarea.

Empieza en Plan, revisa el plan y, después, usa Autopilot para implementarlo.

## Empieza por la incidencia

1. Vuelve al Codespace; si está detenido, reinícialo.
2. Confirma que la PR de valoraciones con estrellas se ha combinado.
3. Abre el terminal y actualiza `main`; después, crea una rama:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

4. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

5. Pulsa dos veces <kbd>Tab</kbd> para abrir la pestaña **Issues**.
6. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
7. Resalta la incidencia **Allow users to filter games by category and publisher** con las teclas de flecha.
8. Pulsa <kbd>C</kbd> para añadirla al prompt y volver a la pestaña **Session**.

El prompt empezará con `#7` (o un número similar). `#` permite incluir en el contexto una incidencia o PR de GitHub.

## Planifica el filtrado

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar a Plan y confirma que el indicador muestre **Plan**.
2. Después de la referencia a la incidencia, escribe:

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot explorará el proyecto y determinará el enfoque. Si pregunta cómo debe funcionar el filtrado, responde según tus preferencias.

3. Cuando termine el plan, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandirlo.
4. Revísalo y pide cambios si no refleja tus decisiones.

## Aprueba Autopilot

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción equivalente de tu versión.
2. Confirma que el indicador muestre **Autopilot**.
3. Observa cómo Copilot implementa el plan y ejecuta pruebas.

> [!NOTE]
> Al aprobar el plan, la implementación puede empezar inmediatamente. Revísalo primero. Si Copilot informa de dependencias ausentes o conflictos de puertos, resuelve el problema antes de considerar completas las comprobaciones.

## Revisa y verifica la implementación

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en Interactive.
2. Ejecuta `/diff` y revisa la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y las decisiones del plan.
4. Pulsa <kbd>Esc</kbd> para salir de la vista del diff.
5. Revisa los resultados de las comprobaciones y pide que se corrija cualquier fallo.

## Prueba la nueva funcionalidad

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba los filtros de categoría y editorial, y las combinaciones acordadas.
4. Comprueba que el reinicio y los resultados vacíos coincidan con la incidencia y tus decisiones.
5. Vuelve al Codespace y pide a Copilot que detenga el servidor.

## Resumen y siguientes pasos

Has usado varios modos de conversación para crear y revisar una funcionalidad: partiste de una incidencia, definiste los requisitos en Plan, implementaste en Autopilot, revisaste el código y validaste el resultado en el navegador.

A continuación, profundizarás en la generación de código y en cómo aplicar prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
