---
title: "Lección 8 - Crear y combinar la PR de la funcionalidad"
description: "Revisa el filtrado, las instrucciones, la habilidad, el perfil QA y las pruebas; después crea una PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones y habilidades, el perfil QA y las pruebas están en una sola rama. Ahora revisarás los cambios en conjunto y abrirás una solicitud de incorporación de cambios. Combinaste manualmente la PR de las valoraciones; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> En condiciones normales, separarías la funcionalidad, las instrucciones, la habilidad y el agente QA en varias PR. Para agilizar el taller, todo el flujo de trabajo de filtrado y calidad se mantiene en una sola conversación y rama, y se incluye en esta PR.

En esta lección:

- aprenderás cómo Agent Merge automatiza el ciclo de vida de una PR.
- inspeccionarás el cambio completo y las pruebas de verificación.
- crearás la PR de filtrado.
- activarás Agent Merge solo después de revisarla y confirmarás que se ha combinado.

## Escenario

Has usado Copilot para planificar, implementar y verificar el filtrado. Tailspin Toys quiere automatizar el trabajo restante de la PR, pero mantener la autorización de combinación bajo el control de la persona desarrolladora.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante para incorporar una PR: puede corregir comprobaciones de integración continua (CI) fallidas, responder a comentarios de revisión y volver a establecer la base cuando sea necesario. Después habilita la combinación automática de GitHub si la configuración del repositorio lo permite.

Hasta ahora seleccionabas **Merge pull request** manualmente. Antes de delegar esa responsabilidad a Agent Merge, revisa el trabajo y decide si está listo.

## Usa Agent Merge para gestionar la PR

1. Vuelve al Codespace.
2. Abre el diálogo de agentes con `/agent`.
3. Selecciona **Default** y pulsa <kbd>Enter</kbd>.
4. Crea una PR con `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará la integración continua de la PR y, cuando todo se supere, la combinará.
7. Confirma que Copilot indique algo parecido a `PR #14 was squash-merged successfully.`

> [!IMPORTANT]
> Agent Merge no omite las aprobaciones obligatorias, la protección de ramas, las colas de combinación, la configuración del repositorio ni los permisos que falten. Si se bloquea, revisa el motivo y, cuando el repositorio lo permita, realiza manualmente la combinación revisada.

## Resumen y siguientes pasos

Has automatizado partes del desarrollo, desde la generación del código y las pruebas hasta el proceso de PR. Aprendiste qué es Agent Merge, inspeccionaste los cambios y las pruebas, creaste la PR de filtrado y confirmaste que se combinó después de revisar el trabajo.

A continuación, [explorarás comandos de barra útiles de Copilot CLI][next-lesson] para gestionar el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
