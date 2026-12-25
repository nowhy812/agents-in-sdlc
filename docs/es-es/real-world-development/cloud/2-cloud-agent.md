---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Es probable que casi todas las organizaciones tengan deuda técnica: incidencias de seguridad pendientes, código heredado que necesita actualizarse o solicitudes de funcionalidad relegadas en el backlog por falta de tiempo. El agente de GitHub Copilot en la nube puede actualizar código y añadir funcionalidad de forma autónoma. Al terminar, crea una PR de borrador para que una persona desarrolladora revise el trabajo. Así se pueden delegar tareas tediosas y dedicar tiempo a asuntos de mayor alcance.

Explorarás cómo:

- personalizar el entorno de generación de código.
- asegurar las operaciones.
- crear incidencias con un alcance claro.
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene deuda técnica. Las personas contratistas que crearon la primera versión dejaron la documentación en mal estado: de hecho, no hay documentación. El primer paso es añadir comentarios TSDoc a todas las funciones exportadas.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quiere mostrar juegos relacionados —otros títulos de la misma categoría— en la página de detalles de cada juego para hacer pruebas de aceptación de la experiencia. Aunque no es la tarea de mayor prioridad, puede ser útil delegarla al agente, que trabajará en segundo plano mientras tú te ocupas de otras tareas.

## Presentación del agente de GitHub Copilot en la nube

El [agente de GitHub Copilot en la nube](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede trabajar en segundo plano de forma similar a una persona desarrolladora. Por ejemplo, puedes [asignarle una incidencia de GitHub](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). El agente crea una PR de borrador para registrar su progreso, configura el entorno y empieza a trabajar. Puedes inspeccionar la sesión mientras se ejecuta o después de que termine. Cuando esté lista para revisión, te mencionará en la PR.

## La importancia de unas instrucciones bien delimitadas

GitHub Copilot no hace magia: no elimina la necesidad de pensar. Incluso las tareas aparentemente sencillas pueden ser complejas, así que [define cuidadosamente el alcance de las tareas para el agente][cloud-agent-best-practices]. Trátalo como a un asistente de programación con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian al añadir IA generativa.

## Instrucciones personalizadas de este repositorio

En ejercicios anteriores se han presentado las instrucciones personalizadas. Antes de asignar trabajo al agente, revisa los archivos del repositorio para poder identificar más adelante su efecto:

- `.github/copilot-instructions.md`: consulta **Code standards**, en especial las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: fíjate en `applyTo`, que aplica las instrucciones a archivos `**/*.test.ts`.

Al asignar la incidencia `Code lacks documentation`, busca en la PR comentarios TSDoc, convenciones de TypeScript y encabezados de comentarios. Estas pautas provienen de los archivos de instrucciones.

## Configura el entorno de desarrollo del agente

El agente usa [GitHub Actions][github-actions] para configurar el entorno. Puedes personalizarlo con el flujo de trabajo `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes del trabajo. El flujo ya está configurado para instalar Node.js y las dependencias, los navegadores de Playwright y la base de datos SQLite migrada y sembrada:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña "Actions" del repositorio
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Establece los permisos mínimos necesarios para *tus pasos*. Copilot recibirá su propio token para sus operaciones.
    permissions:
      # Si quieres clonar el repositorio como parte de la configuración, por ejemplo para instalar dependencias, necesitarás el permiso `contents: read`. Si no lo clonas en tus pasos, Copilot lo hará automáticamente cuando terminen.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración del frontend y la aplicación: Node.js (la aplicación completa usa ahora Astro y Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y carga datos iniciales en SQLite local para que la compilación y las pruebas tengan datos.
      - name: Set up the database
        run: npm run db:setup
```

El archivo se parece a cualquier flujo de GitHub. Tiene un único trabajo llamado `copilot-setup-steps`, que se ejecuta en Actions antes de que Copilot trabaje en la PR. El desencadenador `workflow_dispatch` permite ejecutarlo manualmente desde la pestaña **Actions** para comprobar que funciona.

## Añade documentación

La documentación desactualizada o inexistente puede ralentizar el trabajo y dificultar el mantenimiento. Asigna al agente la tarea de documentar el código:

1. Abre tu repositorio en github.com y selecciona **Issues**.
2. Selecciona **New issue** y, después, **Blank issue**.
3. En **Title**, escribe `Code lacks documentation`.
4. En **Description**, escribe:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

5. Crea la incidencia y, en el panel derecho, selecciona **Assign to Copilot** y luego **Assign**.

   ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

   ![Detalles de asignación de Copilot](../../../_images/ex4-assign-copilot-details.png)

6. Abre la pestaña **Pull Requests** y la PR nueva, cuyo título será similar a `[WIP]: Code lacks documentation`. Si aún no aparece, espera un momento y actualiza la página.
7. Cuando Copilot publique una lista de tareas, revísala. Puede tardar unos minutos: el agente está configurando el entorno, analizando el proyecto y planificando el trabajo.
8. En la cronología de la PR, observa cuándo empieza a trabajar. Selecciona **View session** para ver la sesión.

   ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Es posible que tengas que actualizar la página para ver el indicador actualizado.

En la sesión puedes seguir cómo Copilot explora el código, analiza el estado, planifica y genera código. El proceso puede tardar varios minutos; el trabajo asíncrono te permite ocuparte de otra tarea mientras tanto.

## Añade una sección de juegos relacionados

También puedes asignar al agente una mejora que el equipo de diseño quiere probar:

1. En el repositorio de github.com, selecciona **Issues** y **New issue**.
2. Selecciona **Blank issue**.
3. Como título, escribe `Show related games on the game details page`.
4. Como descripción, escribe:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

5. Crea la incidencia, selecciona **Assign to Copilot** y después **Assign**.

   ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

Al poco tiempo verás un emoji 👀 en el primer comentario de la incidencia. El agente ya está trabajando en la segunda tarea. No es necesario supervisarlo continuamente; revisa el resultado cuando termine.

## Resumen y siguientes pasos

Has explorado el agente de [GitHub Copilot en la nube][copilot-agents]. Puedes asignarle incidencias para abordar deuda técnica, crear funcionalidades o migrar código entre frameworks. En este ejercicio:

- personalizaste el entorno para generar código.
- revisaste cómo proteger las operaciones.
- aprendiste la importancia de delimitar las incidencias.
- asignaste incidencias a Copilot.

Mientras el agente trabaja, continúa con [la creación y el uso de agentes personalizados][next-lesson]. El agente en la nube también puede usar [servidores MCP][cloud-agent-mcp] e instrucciones personalizadas.

## Recursos

- [Acerca del agente de Copilot en la nube][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para el flujo de configuración del agente][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
