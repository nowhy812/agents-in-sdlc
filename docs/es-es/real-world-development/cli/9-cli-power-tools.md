---
title: "Lección 9 - Comandos de barra de GitHub Copilot CLI"
description: "Explora comandos de barra para gestionar el contexto, elegir modelos, compartir sesiones y delegar tareas opcionalmente a la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como cualquier herramienta CLI, GitHub Copilot CLI incluye muchos comandos de barra para acceder a funciones avanzadas, consultar información interna y cambiar la configuración. Ya has usado `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Ahora explorarás otros comandos útiles.

En esta lección:

- usarás `/context` y `/compact` para explorar cómo Copilot gestiona el contexto.
- usarás `/model` para ver los modelos disponibles.
- aprenderás cómo `/share` puede exportar o compartir una sesión.
- explorarás comandos opcionales para trabajar en paralelo, usar árboles de trabajo y delegar en el agente en la nube.

## Escenario

Ya terminaste el flujo principal de CLI. Ahora explorarás otras funciones: gestionar el contexto, cambiar de modelo, compartir sesiones y delegar tareas opcionalmente al [agente de Copilot en la nube][about-cloud-agent].

## Explora el contexto de Copilot CLI

En tareas grandes o complejas puedes alcanzar la ventana máxima de contexto del modelo. Copilot CLI lo compacta automáticamente cuando hace falta, pero también puedes consultarlo o compactarlo manualmente.

1. Vuelve al Codespace e inicia Copilot CLI desde la raíz del repositorio si aún no está abierto.
2. Ejecuta `/context` y revisa el modelo, el uso actual de tokens y la distribución del contexto entre instrucciones del sistema, herramientas, mensajes y espacio libre.
3. Ejecuta `/compact` y vuelve a usar `/context` para comparar. Si la conversación ya es pequeña, puede que no haya una diferencia importante.

> [!NOTE]
> Copilot CLI compacta el contexto automáticamente a medida que se llena la ventana. Usa `/compact` para elegir cuándo. Usa `/clear` o `/new` al cambiar a una tarea no relacionada y querer empezar una conversación nueva.

## Elige el modelo

Los modelos tienen distintas fortalezas y preferencias. Para consultar las opciones:

1. Ejecuta `/model`.
2. Explora los modelos y la información de uso.
3. Mantén el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Comparte una sesión

El comando `/share` puede exportar una sesión a Markdown o HTML, crear un enlace para compartir o publicar un gist de GitHub.

1. Ejecuta `/help` y revisa las opciones de `/share` disponibles en tu versión.
2. Si quieres compartir la sesión, elige un destino adecuado, como `/share file` para exportar un archivo Markdown local.
3. Revisa el contenido exportado antes de enviarlo o publicarlo. Puede incluir prompts, respuestas y detalles del proyecto.

Publicar un enlace o un gist es opcional. No publiques contenido del repositorio o de la conversación que el equipo no tenga previsto compartir.

## Opcional: amplía el trabajo o delégalo

El taller principal ha terminado. Copilot CLI también ofrece comandos para tareas mayores:

- `/fleet` divide subtareas independientes entre subagentes y las ejecuta en paralelo.
- `/worktree` crea un árbol de trabajo aislado para una tarea distinta.
- `/delegate` envía una tarea al agente de Copilot en la nube, que trabaja de forma asíncrona y puede abrir una PR.

Estos comandos son opcionales: pueden crear árboles de trabajo o trabajo remoto. Empieza por una tarea nueva y bien delimitada, y revisa el resultado con tu flujo habitual. Para profundizar en el trabajo asíncrono, continúa con el [taller del agente en la nube][cloud-workshop].

## Resumen y siguientes pasos

Has usado comandos de barra para configurar Copilot, compartir sesiones y consultar lo que ocurre en segundo plano. Exploraste `/context`, `/compact`, `/model`, `/share` y los comandos opcionales para delegar trabajo.

Hay más comandos disponibles. Para terminar el recorrido, [repasa lo aprendido y los siguientes pasos][next-lesson].

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca del agente de Copilot en la nube][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
