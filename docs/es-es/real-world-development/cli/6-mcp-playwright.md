---
title: "Lección 6 - Validar la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y úsalo para explorar en el navegador la funcionalidad de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Programar no consiste únicamente en escribir código. También hay que trabajar con datos y servicios externos y habilitar automatizaciones para Copilot. Los servidores MCP amplían las herramientas y los servicios disponibles en Copilot CLI.

En esta lección:

- aprenderás qué es Model Context Protocol (MCP) y cómo lo usa Copilot CLI.
- añadirás el servidor Playwright MCP si aún no está disponible.
- pedirás al agente que controle un navegador y explore el filtrado.

## ¿Qué es Model Context Protocol (MCP)?

[Model Context Protocol (MCP)][mcp-blog-post] permite que los agentes de IA se comuniquen con herramientas y servicios externos en tiempo real para obtener información actualizada y realizar acciones en tu nombre. Un servidor MCP actúa como puente entre el agente y las herramientas o servicios externos. Cada servidor ofrece un conjunto distinto de herramientas y recursos.

Algunos servidores MCP conocidos:

- **[GitHub MCP Server][github-mcp]**: ofrece acceso a API para gestionar repositorios, incidencias y PR de GitHub.
- **[Playwright MCP Server][playwright-mcp-server]**: ofrece automatización del navegador mediante Playwright.

GitHub aloja un [registro de MCP][mcp-registry] para facilitar el descubrimiento y las contribuciones.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia del proyecto. Antes de usarlos, revisa su código fuente, verifica quién los publica y valora las implicaciones de seguridad.

## Añade el servidor Playwright MCP

Si aún no está configurado, añádelo para que Copilot pueda interactuar con el sitio como una persona usuaria.

> [!NOTE]
> Si Playwright MCP ya está configurado en Copilot CLI, omite la configuración y continúa con la sección siguiente.

1. Vuelve al Codespace y abre el diálogo para añadir un servidor MCP con:

   ```plaintext
   /mcp add
   ```

2. Escribe `playwright` como nombre y pulsa <kbd>Tab</kbd>.
3. Confirma el tipo de servidor **STDIO** con <kbd>Enter</kbd> y pulsa <kbd>Tab</kbd>.
4. En el cuadro **Command**, escribe:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

5. Guarda el nuevo servidor MCP con <kbd>Control</kbd>+<kbd>S</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux).
6. Pulsa <kbd>Esc</kbd> para salir del diálogo.

## Pide a Copilot que explore la funcionalidad con Playwright

Usa este prompt para pedir a Copilot que valide la funcionalidad:

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

> [!NOTE]
> No es imprescindible especificar que use el servidor MCP: Copilot suele detectarlo. Indicarlo puede ayudar a que los resultados sean más coherentes.

Observa las acciones que realiza en el navegador, lee el informe y comprueba que todo funcione como esperas. Copilot iniciará el servidor, usará Playwright, detendrá el servidor y te proporcionará un informe.

## Resumen y siguientes pasos

Has usado Playwright MCP para explorar la funcionalidad en un navegador real desde Copilot CLI. Aprendiste qué es MCP, añadiste el servidor si era necesario y pediste al agente que explorara el filtrado.

A continuación, [crearás un agente QA personalizado][next-lesson] que combinará la habilidad y las herramientas del navegador.

## Recursos

- [¿Qué es MCP y por qué habla todo el mundo de ello?][mcp-blog-post]
- [Servidor Playwright MCP de Microsoft][playwright-mcp-server]
- [Añadir servidores MCP a Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
