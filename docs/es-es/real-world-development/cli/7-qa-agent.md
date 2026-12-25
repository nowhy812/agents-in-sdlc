---
title: "Lección 7 - Crear y usar un agente de QA"
description: "Crea un agente personalizado de QA que combine los requisitos de la incidencia, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has usado la habilidad `quality-checks` para ejecutar comprobaciones automáticas y Playwright MCP para observar el filtrado en un navegador. Ahora reunirás esas capacidades en un agente personalizado con un proceso de control de calidad (QA) definido.

En esta lección:

- explorarás cómo un agente personalizado combina instrucciones, habilidades y herramientas MCP.
- crearás y revisarás un perfil reutilizable de control de calidad.
- seleccionarás el agente QA y revisarás sus conclusiones respecto a la incidencia de filtrado.

## Escenario

Antes de abrir una PR, Tailspin Toys quiere revisar de forma coherente los requisitos, la calidad del código, las comprobaciones automáticas, la cobertura de pruebas y el comportamiento en el navegador. Un agente personalizado puede coordinar el proceso y generar un informe reutilizable.

## ¿Qué es un agente personalizado?

Un agente personalizado es una versión especializada de Copilot definida en un perfil Markdown. El perfil describe su propósito, instrucciones y herramientas disponibles. En este taller, crearás el rol QA en `.github/agents/qa.agent.md` y lo seleccionarás en Copilot CLI.

Cada personalización cumple una función distinta: las instrucciones del repositorio describen los estándares del equipo, la habilidad `quality-checks` agrupa comprobaciones repetibles, Playwright MCP proporciona herramientas de navegador y el perfil QA indica a Copilot cómo combinar esas capacidades. El perfil no las sustituye ni requiere otra conversación.

## Crea el perfil QA

Antes de abrir la PR, pide a Copilot que cree un perfil reutilizable con las comprobaciones y límites del proceso:

1. Vuelve al Codespace y confirma que la conversación de filtrado está en modo Interactive.
2. Pide al agente predeterminado que cree el perfil:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Revisa el perfil

Antes de usar el agente, confirma que Copilot ha captado el flujo QA y sus límites:

1. Ejecuta `/diff` y abre `.github/agents/qa.agent.md`.
2. Revisa los metadatos: `description` es obligatorio; `name` es opcional, pero da un nombre visible al agente.
3. Confirma que el perfil empieza por los requisitos, sigue las instrucciones del repositorio, ejecuta `quality-checks` y usa Playwright MCP.
4. Comprueba que informa de pruebas que lo respalden, pide permiso antes de cambiar código de implementación y no confirma cambios ni abre PR.
5. Si falta alguna responsabilidad o límite, pide al agente predeterminado que revise el perfil.

## Ejecuta QA para la incidencia

Copilot CLI carga los agentes del proyecto al iniciar una conversación. Reanuda la conversación de filtrado y selecciona QA para que tenga presentes la incidencia y las decisiones del plan.

1. Activa el agente con:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Es posible que el agente recién creado no aparezca en la lista. El comando anterior lo activará igualmente.

2. Pídele que revise la funcionalidad:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Lee el informe cuando termine.

## Resumen y siguientes pasos

Has creado un rol especializado reutilizable y has revisado su trabajo. Ya tienes la implementación, la actualización de la habilidad, el perfil QA, las pruebas y el informe de verificación listos para revisión.

A continuación, [reunirás todo en una PR de funcionalidad y usarás Agent Merge][next-lesson].

## Recursos

- [Crear agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
