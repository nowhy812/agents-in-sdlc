---
title: "Ejercicio 3 - Probar la funcionalidad con Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo de agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Ya has creado el filtrado con el modo de agente. Antes de abrir una PR, comprueba que funciona en el navegador. Conectarás el **servidor Playwright MCP** para que Copilot controle un navegador real y pruebe la funcionalidad. Después publicarás la rama y abrirás la PR.

En este ejercicio:

- aprenderás qué es Model Context Protocol (MCP) y cómo amplía las herramientas de Copilot.
- añadirás el servidor Playwright MCP al espacio de trabajo.
- pedirás a Copilot que pruebe manualmente el filtrado en el navegador.
- publicarás la rama y crearás una PR.

## ¿Qué es Model Context Protocol (MCP)?

MCP permite que Copilot se comunique con herramientas y servicios externos mediante un protocolo estándar. Los agentes pueden obtener información actualizada y realizar acciones usando recursos y herramientas.

![Diagrama del modo de agente y su interacción con el contexto, el LLM y las herramientas, incluidas las proporcionadas por servidores MCP y extensiones de VS Code](../../../_images/ex1-mcp-diagram.png)

Un servidor MCP actúa como puente entre el agente y las herramientas externas. Por ejemplo:

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)** ofrece API para gestionar repositorios, incidencias y PR.
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)** automatiza el navegador con Playwright.

GitHub aloja un [registro de MCP](https://github.com/mcp) para facilitar el descubrimiento y las contribuciones.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Antes de usar uno, revisa su código fuente, verifica quién lo publica y valora las implicaciones de seguridad. Usa solo servidores de confianza y ten cuidado al conceder acceso a recursos o acciones sensibles.

## Revisa la configuración MCP

El archivo `.vscode/mcp.json` configura los servidores MCP disponibles en el espacio de trabajo:

1. Ábrelo en el Codespace.
2. Comprueba que ya incluye el servidor `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

La plantilla incluye esta entrada y por eso Copilot pudo leer el backlog. Usa el servidor GitHub MCP remoto; VS Code se conecta por HTTP y solicita autenticarte la primera vez que Copilot usa sus herramientas.

## Añade Playwright MCP

El servidor [Playwright MCP][playwright-mcp-server] permite que Copilot controle un navegador:

1. En `.vscode/mcp.json`, añade `playwright` junto a `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Guarda el archivo.

`playwright` es un servidor local que VS Code inicia con `npx @playwright/mcp@latest`. La opción `--headless` permite ejecutar el navegador sin ventana visible, algo necesario en un Codespace.

> [!NOTE]
> Tailspin Toys ya usa Playwright para sus pruebas de extremo a extremo, así que normalmente el navegador ya está instalado. Si Copilot informa de que falta, pídele que ejecute `npx playwright install chromium`.

## Inicia y confía en el servidor

VS Code inicia los servidores MCP cuando se necesitan y puede solicitarte que confirmes que confías en ellos:

1. En `.vscode/mcp.json`, selecciona **Start** sobre la entrada `playwright` para comprobar la configuración.
2. Si VS Code pregunta si confías en el servidor, revisa la configuración y confirma que confías en él.

Iniciarlo manualmente es opcional: VS Code puede iniciarlo la primera vez que Copilot lo necesite.

## Prueba el filtrado

Con el servidor conectado y la aplicación en marcha, envía este prompt:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot abrirá el navegador, seguirá los pasos y resumirá los resultados. Compara el informe con los criterios de aceptación de la incidencia. Si algo no funciona, pregunta o pide que corrija el código antes de crear la PR.

El servidor Playwright MCP se basa en el [árbol de accesibilidad][playwright-mcp-server], no en capturas de pantalla. El agente analiza elementos etiquetados como botones, enlaces y listas, igual que las tecnologías de asistencia; así, una comprobación funcional también sirve para una revisión básica de accesibilidad.

> [!NOTE]
> La aplicación debe estar en `http://localhost:4321`. Si detuviste el servidor de desarrollo, vuelve a iniciarlo. La primera vez puede ser necesario descargar un navegador; si falta, ejecuta `npx playwright install chromium`.

## Publica la rama y crea una solicitud de incorporación de cambios

1. Abre el panel **Source Control** y revisa los cambios de Copilot.
2. Selecciona el icono **+** para prepararlos.
3. Usa el botón **Sparkle** para generar un mensaje de commit.
4. Selecciona **Publish** para enviar la rama `filtering-vscode`.

   ![Cambios del panel Source Control](../../../_images/ex3-source-control-changes.png)

Después, pide a Copilot que busque la incidencia relacionada y cree una PR para la rama actual:

```plaintext
Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
```

Selecciona **Continue** cuando sea necesario para permitir que Copilot use las herramientas. Si se solicita autenticación con GitHub, sigue las instrucciones. Abre el enlace generado para revisar la PR, pero **no la combines todavía**.

## Resumen y siguientes pasos

Has aprendido qué es MCP, añadido Playwright MCP, probado el filtrado en un navegador y publicado la rama en una PR. A continuación, [crearás un agente personalizado][next-lesson] para agilizar tareas concretas como las revisiones de accesibilidad.

## Recursos

- [¿Qué es MCP y por qué habla todo el mundo de ello?][mcp-blog-post]
- [Servidor Playwright MCP de Microsoft][playwright-mcp-server]
- [Servidor GitHub MCP][github-mcp-server]
- [Registro de GitHub MCP][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
