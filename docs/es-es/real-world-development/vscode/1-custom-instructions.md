---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo de agente →][next-lesson]

El contexto es clave al trabajar con IA generativa. Si una tarea debe hacerse de una forma concreta o Copilot necesita información de fondo, asegúrate de que tenga acceso a ella. Los [archivos de instrucciones][instruction-files] proporcionan orientación sobre la generación de código.

En este ejercicio:

- explorarás cómo el contexto, las pautas de programación y los estándares de documentación llegan a Copilot mediante instrucciones generales y específicas de rutas.
- generarás la primera parte de la capa de datos para el filtrado: un ayudante de editoriales, con las instrucciones actuales.
- añadirás un estándar general a `.github/copilot-instructions.md`.
- repetirás el prompt para observar cómo cambia el código.
- confirmarás los cambios en `main` para que Copilot use las instrucciones actualizadas en el ejercicio siguiente.

> [!CAUTION]
> El código generado puede no seguir todos los estándares: Copilot no es determinista. El objetivo es observar la tendencia del cambio después de actualizar las instrucciones, no obtener siempre el mismo código.

## Archivos de instrucciones

### Escenario

Tailspin Toys tiene estándares de desarrollo:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe usar el modo oscuro y tener un aspecto moderno.
- El código debe incluir comentarios TSDoc.
- Cada archivo debe empezar con un bloque de comentarios que explique su propósito.

Usarás archivos de instrucciones para proporcionar a Copilot el contexto necesario.

### Instrucciones personalizadas

Las instrucciones personalizadas ayudan a Copilot a entender el estilo y los requisitos de programación. Pueden abarcar todo el repositorio o aplicarse a tipos de archivo y tareas concretos:

- `.github/copilot-instructions.md` se envía en **todas** las solicitudes del repositorio y contiene información general del proyecto.
- `.github/instructions/*.instructions.md` contiene pautas para lenguajes, tipos de archivo o tareas concretos, como TypeScript, Astro, componentes de interfaz o pruebas.

> [!NOTE]
> En el IDE, las instrucciones se usan para generar código en Copilot Chat, pero no para las finalizaciones ni las sugerencias de siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente en la nube usan las instrucciones del repositorio y los archivos `*.instructions.md` que tienen metadatos `applyTo`.
>
> Copilot [admite otros formatos de instrucciones][custom-instructions-support], como AGENTS.md y CLAUDE.md.

### Prácticas recomendadas para gestionar archivos de instrucciones

- Mantén `copilot-instructions.md` centrado en el proyecto, su estructura y estándares globales.
- Usa `*.instructions.md` para tipos de archivo o tareas concretos.
- Escribe instrucciones claras en lenguaje natural e incluye ejemplos.

No hay una única forma correcta de crear instrucciones o usar IA: experimenta para encontrar lo que funciona.

> [!TIP]
> El proyecto incluye instrucciones para [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions]. Copilot también puede generar instrucciones; por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI. Para consultar plantillas, explora [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explora los archivos de instrucciones del proyecto

1. En el Codespace o en GitHub, abre `.github/copilot-instructions.md`. Revisa la descripción y secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**, incluida la orientación anidada de **GitHub Actions Workflows**.
2. Explora `.github/instructions`; encontrarás archivos para Astro, Drizzle, pruebas y otros temas.
3. Abre `.github/instructions/unit-tests.instructions.md` y fíjate en `applyTo`, que determina los archivos aplicables, como `**/*.test.ts`.
4. Revisa las instrucciones de pruebas unitarias.
5. Abre `.github/instructions/drizzle.instructions.md` y consulta sus enlaces a otros archivos y ejemplos. Las rutas son relativas al archivo de instrucciones.

> [!NOTE]
> **Code formatting requirements** documenta los estándares existentes, pero todavía no exige documentación dentro del código. Añadirás esa regla más adelante.

## Crea una rama

1. Vuelve al Codespace y abre un terminal con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
2. Crea una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Usa Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abre Copilot Chat**
>
> Inicia una conversación nueva con **New Chat**. El modo y el modelo dependen del ejercicio; cada paso los indicará cuando sea necesario.

Primero enviarás un prompt con las instrucciones actuales; después actualizarás las instrucciones y enviarás el mismo prompt para comparar.

1. Cierra las pestañas de ejercicios anteriores para limitar el contexto.
2. Abre `src/lib/publishers.ts` para indicar dónde debe estar el ayudante.
3. En el selector de agentes de Chat, selecciona **Agent**.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explorará el proyecto y editará el ayudante y, a menudo, sus pruebas.
6. Observa que el ayudante tipado recibe un cliente `db` como primer argumento y devuelve una lista tipada de editoriales, según las convenciones de `.github/instructions/drizzle.instructions.md`.
7. Observa que el código propuesto no incluye comentarios TSDoc ni un encabezado de archivo.

> [!CAUTION]
> Copilot puede añadir comentarios aunque no se los hayas pedido; lo importante es observar la mejora de coherencia después de actualizar las instrucciones.

## Añade un estándar para todo el repositorio

1. Abre `.github/copilot-instructions.md`.
2. Busca **Code formatting requirements**, cerca de la línea 27.
3. Añade estas líneas debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda el archivo.

## Repite el prompt y observa el cambio

1. En Copilot Chat, selecciona **New Chat** y vuelve a abrir `src/lib/publishers.ts`.
2. Envía el mismo prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

3. Comprueba que el archivo empieza con un bloque de comentarios parecido a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

4. Comprueba que la función incluye un comentario TSDoc parecido a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Has guiado a Copilot para que siga un estándar nuevo y lo aplique al código que usarás en el ejercicio siguiente.

## Confirma las instrucciones y envía la rama

1. Abre un terminal y ejecuta `git status` para comprobar los cambios.
2. Prepara y confirma las instrucciones y todos los archivos del ayudante:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Si git status muestra otros cambios relacionados (por ejemplo, pruebas), añade también esos archivos.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. Envía la rama:

   ```bash
   git push -u origin custom-instructions
   ```

## Crea y combina una solicitud de incorporación de cambios

Pide a Copilot que encuentre la incidencia relacionada con las instrucciones, cree una PR desde la rama actual y la asocie con la incidencia:

```plaintext
Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
```

Cuando Copilot solicite permiso para usar las herramientas de GitHub, revisa la acción y selecciona **Allow** si corresponde. Después de crear la PR, pídele que la combine en `main`, vuelva localmente a `main` y obtenga los cambios recientes. Revisa y aprueba las acciones de GitHub y los comandos del terminal antes de permitirlos.

## Resumen y siguientes pasos

Has observado la generación de código con las instrucciones existentes, añadido un estándar general y repetido el prompt para aplicar la nueva pauta. También confirmaste los cambios en `main` para que el siguiente ejercicio pueda aprovecharlos.

A continuación, usarás el [modo de agente][next-lesson] para añadir una funcionalidad en varias partes del código.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Prácticas recomendadas para instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Instrucciones personalizadas personales de GitHub Copilot][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
