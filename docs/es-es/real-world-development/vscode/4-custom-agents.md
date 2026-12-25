---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot son asistentes especializados en tareas o ámbitos concretos del desarrollo. Puedes definirlos en archivos Markdown del directorio `.github/agents` y proporcionarles instrucciones, prácticas recomendadas, patrones de programación y conocimientos específicos. Por ejemplo, un agente de accesibilidad puede aplicar [WCAG][wcag], uno de seguridad puede seguir prácticas de programación segura y uno de pruebas puede mantener patrones coherentes.

Los agentes se definen en archivos Markdown de `.github/agents` o globalmente en `~/.copilot/agents`. Cada perfil incluye metadatos YAML con al menos `name` y `description`, seguidos de un prompt que define su comportamiento, conocimientos e instrucciones.

### Diferencias entre agentes personalizados y habilidades de agente

Los agentes personalizados y las [habilidades de agente][agent-skills-concept] se definen principalmente con Markdown y describen cómo debe actuar la IA. La diferencia principal: un **agente personalizado** es quien realiza el trabajo; las **habilidades** son herramientas. Un agente tiene su propia ventana de contexto y puede coordinar habilidades y otros agentes. En este taller, el agente de accesibilidad revisará el sitio según las pautas y podría utilizar habilidades para gestionar PR o pruebas.

> [!NOTE]
> No hay una única forma correcta de crear agentes personalizados. Prueba e itera para encontrar lo que funciona en tu entorno.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Escenario

Tailspin Toys quiere que su plataforma sea accesible para todo el mundo, independientemente de sus capacidades visuales o preferencias. Algunas personas usuarias indican que el tema oscuro tiene poco contraste entre texto y fondo. El equipo de diseño solicita un modo de alto contraste que se pueda activar y desactivar. Usarás un agente personalizado para implementarlo.

En este ejercicio revisarás un agente personalizado existente y usarás el agente de accesibilidad en Copilot Chat para implementar el modo de alto contraste.

## Revisa el agente personalizado de accesibilidad

El agente ya está creado:

1. Vuelve al Codespace y crea una rama nueva a partir de `main`:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abre `.github/agents/accessibility.md` y revisa sus metadatos `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` de los metadatos son obligatorios para los agentes personalizados.

3. Revisa sus responsabilidades, prácticas de accesibilidad, ejemplos de HTML, CSS y JavaScript, y errores habituales.

## Usa el agente personalizado en Copilot Chat

VS Code muestra en el selector de agentes los perfiles de `.github/agents`. Puedes seleccionar uno para aplicar sus instrucciones y herramientas a la sesión.

> [!TIP]
> **Abre Copilot Chat**
>
> Inicia una conversación nueva con **New Chat**; cada ejercicio indicará el modo y el modelo adecuados.

1. En el selector de agentes de Chat, elige **Agent**.
2. Abre el selector de agentes y elige **Accessibility agent**.
3. Envía:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

Copilot explorará el código, propondrá cambios y editará los archivos del proyecto. Revisa los diffs en línea y el indicador **Files changed**.

> [!NOTE]
> El proceso puede tardar varios minutos. Copilot puede editar componentes Astro, CSS y pruebas relacionadas.

Revisarás y dirigirás el trabajo en curso en el siguiente ejercicio.

## Resumen y siguientes pasos

Has explorado los agentes personalizados de GitHub Copilot y has usado uno en el modo de agente de Copilot Chat. A continuación, [supervisarás y dirigirás el trabajo del agente][next-lesson], revisarás los cambios y pedirás que añada un modo claro en la misma sesión.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en el IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]
- [Agentes personalizados de awesome-copilot][awesome-copilot-agents]

---

| [← Lección anterior: Probar la funcionalidad con Playwright MCP][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
