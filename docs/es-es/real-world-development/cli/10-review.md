---
title: "Lección 10 - Resumen y siguientes pasos"
description: "Repasa el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has usado GitHub Copilot CLI a lo largo de un flujo de trabajo continuo en Tailspin Toys. En este recorrido:

- Preparaste un Codespace, instalaste Copilot CLI, exploraste el proyecto y localizaste la incidencia de filtrado.
- Añadiste valoraciones con estrellas, revisaste el resultado en el navegador y combinaste manualmente tu primera solicitud de incorporación de cambios (PR).
- Partiste de la incidencia de filtrado, definiste el enfoque con Plan, lo implementaste con Autopilot y lo revisaste en Interactive.
- Guiaste al agente con instrucciones personalizadas, personalizaste la habilidad `quality-checks` y la usaste para ejecutar pruebas unitarias, lint y comprobaciones de tipos.
- Añadiste el servidor Playwright Model Context Protocol (MCP) y lo usaste para explorar el filtrado en un navegador.
- Creaste y seleccionaste un agente personalizado de control de calidad (QA) que comprobó los requisitos, la cobertura, los resultados de la habilidad y las pruebas en el navegador.
- Revisaste el cambio completo de filtrado y autorizaste Agent Merge para combinar la PR.
- Exploraste comandos de barra para el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Qué entregaste

El taller tiene dos hitos de PR, cada uno en su propia rama basada en `main` actualizado:

1. **Valoraciones con estrellas**: muestra `starRating` y un estado explícito para juegos sin valoración en las tarjetas.
2. **Filtrado y flujo de calidad**: implementa el filtrado, actualiza y aplica las instrucciones, personaliza el informe `quality-checks`, crea un perfil QA e incluye las pruebas correspondientes.

Desde la planificación del filtrado hasta la creación de su PR, usaste la misma conversación y rama para agilizar el taller.

## Distintos tipos de verificación

Revisaste el código con pruebas automáticas, inspección manual en el navegador y exploración del navegador mediante MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos con el nuevo formato de informe. QA reunió esos resultados con la revisión de requisitos y cobertura antes de abrir la PR.

Las pruebas nuevas deben cubrir carencias reales; si QA no necesita añadir pruebas, también puede ser un resultado correcto. Revisa el código y las pruebas y vuelve a recopilar la evidencia afectada después de los cambios.

## Prácticas recomendadas

El contexto y las herramientas que proporcionas influyen en el trabajo de Copilot. En este taller actualizaste instrucciones, personalizaste una habilidad, creaste un perfil QA y configuraste un servidor MCP. Reutiliza y adapta estas personalizaciones según las necesidades del equipo. Las instrucciones establecen estándares; las habilidades describen tareas repetibles; los agentes personalizados definen roles especializados; y los servidores MCP conectan herramientas externas. Revisa los cambios y los resultados de las herramientas, no solo el resumen del agente.

Elige el **modo y el modelo** adecuados para la tarea. Usa **Plan** para pensar el enfoque antes de construir, **Interactive** para mantenerte al tanto de los cambios acotados y **Autopilot** para tareas bien delimitadas. Elige un modelo rápido para cambios rutinarios y otro más capaz para tareas complejas.

El contexto también importa: describir claramente *qué* quieres crear, *por qué* y *cómo* cambia sustancialmente el resultado.

## Más opciones para explorar

- `/review` para pedir al agente de revisión de código que analice los cambios.
- `/rubber-duck` para explicar un problema y recibir otra perspectiva.
- `/fleet` para coordinar subtareas independientes en paralelo.
- `/worktree` para aislar una tarea.
- `/delegate` para enviar una tarea al agente de Copilot en la nube.

## Siguientes pasos

La mejor forma de mejorar con una herramienta es seguir usándola: en código de producción, proyectos personales o esa pequeña aplicación que llevas años queriendo crear. Comparte lo aprendido y explora la documentación.

Para ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Incorporar Foundry][foundry]. También puedes comparar otros entornos: el [taller de VS Code][vscode], el de la [aplicación GitHub Copilot][app] o el del [agente de Copilot en la nube][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
