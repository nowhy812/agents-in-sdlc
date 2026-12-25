---
title: "Lección 4 - Guiar Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es clave al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta, proporciona a Copilot esa orientación. Los [archivos de instrucciones][instruction-files] describen no solo *qué* código quieres, sino también *cómo* debe estructurarse. Ahora que ya has creado el filtrado, explorarás las instrucciones utilizadas por Copilot, añadirás un estándar de documentación y lo aplicarás al código.

En esta lección:

- explorarás cómo llegan al agente las instrucciones del repositorio y las instrucciones específicas de rutas.
- actualizarás las instrucciones para que se sigan los estándares de programación.
- observarás el efecto de los archivos de instrucciones en el código.

## Escenario

Tailspin Toys tiene pautas de desarrollo:

- Los comentarios deben explicar la intención y las decisiones que no sean obvias, no repetir el código.
- Las funciones exportadas en `db/` y `src/lib/` deben documentar su propósito, parámetros y valores devueltos mediante TSDoc/JSDoc; cuando corresponda, deben incluir el argumento `db` inyectable.
- Los componentes Astro reutilizables deben documentar sus contratos `Props`; los comentarios deben mantenerse actualizados al cambiar el código relacionado.
- Hay que conservar las pautas existentes de formato y lint.

## Archivos de instrucciones

Las instrucciones personalizadas dan a Copilot contexto y preferencias para que sus sugerencias se adapten al estilo de programación. Pueden abarcar todo el repositorio o aplicarse a tipos de archivo y tareas concretos:

- `.github/copilot-instructions.md` se envía en **todas** las solicitudes del repositorio y debe contener orientación general.
- `.github/instructions/*.instructions.md` contiene pautas para lenguajes, tipos de archivo o tareas concretos.

> [!NOTE]
> Los formatos y su compatibilidad varían según el entorno. Consulta la [referencia de compatibilidad de instrucciones personalizadas][custom-instructions-support].

## Explora los archivos de instrucciones

El proyecto incluye un archivo `copilot-instructions.md` principal y varios `*.instructions.md`:

1. En el Codespace, abre `.github/copilot-instructions.md` y revisa la descripción del proyecto y las pautas generales.
2. Explora `.github/instructions`, donde encontrarás instrucciones para Astro, Drizzle, pruebas y otros temas.
3. Abre `.github/instructions/unit-tests.instructions.md` y revisa el campo `applyTo`.
4. Consulta `.github/instructions/drizzle.instructions.md` y sus enlaces a otros archivos y ejemplos.

## Actualiza las instrucciones del proyecto

Añadirás una regla que exija comentarios TSDoc para el código TypeScript nuevo:

1. Desde la raíz del repositorio, reanuda la conversación de filtrado en la rama `game-filters-cli`:

   ```bash
   copilot --resume
   ```

2. En `.github/copilot-instructions.md`, busca la sección **Code formatting guidance** (aproximadamente por la línea 35).
3. Añade al final de la lista:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

4. Guarda el archivo.
5. Si la conversación de filtrado está abierta, sal con `/exit`. Reanúdala y confirma que estás en la rama `game-filters-cli`.
6. Pide a Copilot que aplique las instrucciones actualizadas:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

7. Ejecuta `/diff`, revisa los archivos TypeScript y confirma que los comentarios TSDoc describen el código correctamente.

## Resumen y siguientes pasos

Has explorado cómo Copilot carga las instrucciones del repositorio y has aplicado una nueva pauta a la funcionalidad de filtrado. En concreto, revisaste los archivos de instrucciones, añadiste un estándar de documentación y observaste su efecto en el código.

A continuación, [personalizarás y ejecutarás la habilidad reutilizable `quality-checks`][next-lesson] para ejecutar lint y pruebas de forma coherente.

## Recursos

- [Añadir instrucciones personalizadas a Copilot CLI][instruction-files]
- [Compatibilidad con instrucciones personalizadas][custom-instructions-support]
- [Prácticas recomendadas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot: archivos de instrucciones y otros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
