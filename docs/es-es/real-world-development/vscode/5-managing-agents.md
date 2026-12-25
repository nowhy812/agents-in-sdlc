---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

En el modo de agente, Copilot trabaja de forma autónoma: explora el código, propone cambios, edita archivos y ejecuta comandos. Como el trabajo se realiza en tu equipo en tiempo real, Copilot Chat en VS Code muestra las llamadas a herramientas y las ediciones. Puedes revisar cada diff, aceptar o rechazar los cambios y dirigir la conversación con prompts de seguimiento.

En este ejercicio:

- supervisarás en tiempo real el trabajo del agente de accesibilidad.
- revisarás y aceptarás las ediciones propuestas.
- pedirás al agente que añada un control de modo claro junto al de alto contraste.

## Escenario

El agente de accesibilidad del [ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño solicita también un modo claro para quienes prefieren una pantalla menos oscura. En lugar de empezar una conversación nueva, ampliarás la tarea en la sesión existente.

## Supervisa el progreso de Copilot

Copilot Chat muestra cada paso: los archivos que explora, los comandos que ejecuta y las ediciones propuestas. Cada edición aparece en línea con un diff y los controles **Keep** y **Undo**.

1. Vuelve a Copilot Chat desde el ejercicio 4.
2. Desplázate por la conversación para ver las llamadas a herramientas, lecturas, ediciones y comandos del terminal.
3. En cada diff, selecciona **Keep** para aceptar el cambio o **Undo** para revertirlo y permitir otro intento.
4. Abre el indicador **Files changed** para revisar todos los archivos modificados.

> [!NOTE]
> Si una llamada a una herramienta necesita permiso —por ejemplo, para ejecutar un comando—, el agente se detendrá y mostrará **Allow**. Aprueba solo los comandos que te parezcan adecuados.

5. Espera a que termine el modo de alto contraste y lee el resumen de los cambios.

## Pide al agente que añada el modo claro

La misma conversación mantiene el contexto de los componentes, estilos y patrón de almacenamiento local usados para el modo de alto contraste.

1. Envía este prompt:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. El agente revisará sus cambios anteriores y propondrá los del modo claro.
3. Revisa cada edición con **Keep** o **Undo**.
4. Si necesitas corregir el enfoque, selecciona **Stop** junto al cuadro de entrada y envía una aclaración.

> [!TIP]
> Dirigir una sesión en curso es más rápido que empezar de cero. Puedes pedir que simplifique el CSS, integre el modo claro en el panel existente o añada atajos de teclado.

## Revisa los cambios

Antes de confirmar el trabajo:

1. Abre **Source Control** en VS Code.
2. Revisa la lista completa de archivos modificados: componentes Astro, estilos y pruebas relacionadas.
3. Abre algunos archivos y comprueba los atributos ARIA, la navegación con teclado, el HTML semántico y la persistencia mediante almacenamiento local.
4. Cuando estés conforme, prepara y confirma los cambios desde Source Control. Los publicarás en la siguiente lección.

## Resumen y siguientes pasos

Has supervisado y dirigido una sesión de Copilot Chat: revisaste las ediciones a medida que aparecían, aceptaste o rechazaste cambios y enviaste prompts de seguimiento sin perder el contexto.

En la [siguiente lección][next-lesson], publicarás los cambios de accesibilidad en una PR y revisarás el trabajo del agente personalizado.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Usar el modo de agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
