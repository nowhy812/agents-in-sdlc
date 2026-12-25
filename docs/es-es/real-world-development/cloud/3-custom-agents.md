---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot son asistentes de IA especializados en tareas o ámbitos concretos del desarrollo. Puedes definirlos mediante archivos Markdown en `.github/agents` y proporcionarles instrucciones, prácticas recomendadas, patrones de programación y conocimientos específicos. Así, los equipos pueden convertir su experiencia en agentes reutilizables: por ejemplo, un agente de accesibilidad que aplique las pautas [WCAG][wcag], uno de seguridad o uno que mantenga patrones de pruebas coherentes.

Los agentes se definen en archivos Markdown dentro de `.github/agents` o globalmente en `~/.copilot/agents`. Cada archivo tiene metadatos YAML con `name` y `description`, seguidos de un prompt que define su comportamiento, conocimientos e instrucciones.

### Diferencias entre agentes personalizados y habilidades de agente

Los agentes personalizados y las [habilidades de agente][agent-skills-concept] se definen principalmente con archivos Markdown y explican a la IA cómo realizar tareas. Una forma sencilla de distinguirlos: el **agente personalizado** es quien realiza el trabajo; las **habilidades** son herramientas que puede utilizar.

Los agentes personalizados tienen su propia ventana de contexto y pueden coordinar habilidades e incluso otros agentes. En este taller, el agente de accesibilidad revisará y actualizará el sitio según las pautas de accesibilidad y podría utilizar habilidades para gestionar PR o ejecutar pruebas.

> [!NOTE]
> No hay una única forma correcta de crear un agente personalizado. Como con cualquier uso de IA, prueba e itera para encontrar lo que funciona en tu entorno.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

En este ejercicio aprenderás:

- cómo se definen los agentes personalizados.
- cómo asignarles una tarea.

## Escenario

Tailspin Toys quiere que su plataforma de financiación colectiva sea accesible para todo el mundo, independientemente de sus capacidades visuales o preferencias. Algunas personas usuarias indican que el tema oscuro actual tiene poco contraste entre el texto y el fondo. El equipo de diseño solicita un modo de alto contraste que se pueda activar y desactivar. Para agilizar la implementación, usarás un agente personalizado.

## Revisa el agente personalizado de accesibilidad

Ya se ha creado un agente de accesibilidad. Vuelve al Codespace y revisa `.github/agents/accessibility.md`:

1. Comprueba los campos `name` y `description` de los metadatos YAML.
2. Lee las secciones sobre responsabilidades, prácticas recomendadas, ejemplos de HTML, CSS y JavaScript, y errores habituales.

> [!CAUTION]
> Los campos `name` y `description` de los metadatos son obligatorios para los agentes personalizados.

## Crea y asigna una incidencia

Mission Control centraliza la asignación y supervisión de tareas del agente:

1. Abre el repositorio y selecciona **Issues**.
2. Selecciona **New issue** y luego **Blank issue**.
3. En **Title**, escribe `Add high contrast mode to website`.
4. En **Description**, escribe:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. Crea la incidencia y selecciona **Assign to Copilot**.
6. Elige **Accessibility agent** y selecciona **Assign**.

   ![Selección del agente personalizado de accesibilidad](../../../_images/ex5-select-custom-agent.png)

El agente empezará a trabajar en segundo plano.

## Resumen y siguientes pasos

Has explorado los [agentes personalizados][custom-agents] de GitHub Copilot, asistentes especializados que permiten reutilizar los conocimientos y estándares del equipo. En este ejercicio aprendiste cómo se definen y cómo asignarles una tarea.

Ahora [supervisa y dirige la sesión del agente][next-lesson] desde Mission Control.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Preparar la organización para usar agentes personalizados][org-custom-agents]
- [Preparar la empresa para usar agentes personalizados][enterprise-custom-agents]

---

| [← Lección anterior: Agente de GitHub Copilot en la nube][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
