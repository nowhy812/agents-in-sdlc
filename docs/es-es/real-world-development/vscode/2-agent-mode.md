---
title: "Ejercicio 2 - Añadir funcionalidad con el modo de agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso un cambio sencillo puede afectar a varios archivos y requerir pruebas. El modo de agente de Copilot puede explorar la estructura del proyecto, modificar varios archivos, ejecutar tareas como las pruebas y corregir los errores que encuentre. En este ejercicio lo usarás para añadir funcionalidad al sitio.

> [!NOTE]
> Aunque los nombres se parecen, el modo de agente y el agente en la nube ofrecen experiencias distintas. El modo de agente trabaja en el IDE y permite ciclos de respuesta rápidos. El agente en la nube trabaja de forma asíncrona con incidencias y PR, como otra persona del equipo.

Aprenderás cómo el modo de agente puede explorar el proyecto, identificar archivos relevantes, realizar cambios coordinados en la interfaz y la capa de datos, y ayudarte a revisar cambios y pruebas antes de combinarlos.

## Escenario

Al crecer la lista de juegos, quieres que se puedan filtrar por categoría y editorial. En el ejercicio anterior añadiste un ayudante de editoriales; ahora completarás la capa de datos, la interfaz y las pruebas con el modo de agente.

## Ejecuta el sitio de Tailspin Toys

Antes de cambiar código, explora el sitio. Tailspin Toys es una plataforma de financiación colectiva de juegos de mesa con temática de desarrollo. Permite mostrar juegos y sus detalles. Es una única aplicación Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan directamente una base de datos SQLite local mediante Drizzle ORM; no hay una API de backend independiente ni un framework de interfaz en el cliente. Los ayudantes reutilizables de acceso a datos están en `src/lib/` y la interactividad usa scripts Astro pequeños con las API DOM estándar.

### Inicia el sitio

1. Vuelve al Codespace, que debería estar en `main`.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Actualiza `main` y crea una rama:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el servidor:

   ```bash
   npm run dev
   ```

   Cuando Astro esté listo, mostrará una URL parecida a `http://localhost:4321`.
5. Si Codespaces ofrece abrir la URL automáticamente, cierra ese cuadro con **x**. Para abrir el sitio, mantén pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y selecciona `http://localhost:4321` en el terminal.

> [!NOTE]
> En Codespaces, el enlace local se redirige a `https://<your-codespace-name>-4321.app.github.dev/`, un túnel privado al servidor del Codespace.

### Explora el sitio

- **Página principal**: muestra juegos de mesa con títulos, imágenes y descripciones.
- **Página de detalles**: al seleccionar un juego, muestra más información, como título, descripción, editorial y categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Inicia una conversación nueva con **New Chat**. El modo y el modelo se especifican en cada ejercicio.

La plantilla ya creó un backlog. Pide a Copilot que lo muestre:

1. En el selector de agentes de Chat, elige **Agent**.
2. Selecciona **Claude Sonnet 4.5** en la lista de modelos disponibles.

> [!CAUTION]
> La inclusión de Claude Sonnet 4.5 no implica una preferencia de los autores. Se usó al crear el taller para mantener relativamente uniformes las sugerencias; las diferencias son normales porque los modelos son probabilísticos.

> [!NOTE]
> Copilot puede usar un comando MCP diferente y aun así completar la tarea.

3. Envía:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para permitir que liste las incidencias y revisa la priorización.

## Revisa los archivos de instrucciones

Antes de generar código, revisa `.github/instructions/ui.instructions.md`, que da contexto sobre la arquitectura y cómo añadir funcionalidades:

1. Observa los principios de diseño de componentes, pruebas y accesibilidad.
2. Revisa los enlaces a instrucciones específicas de Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden enlazar otros archivos y ejemplos del proyecto mediante rutas relativas a la ubicación del propio archivo. Esto permite reutilizar pautas y dividir instrucciones complejas.

## Implementa el filtrado

Para completar la funcionalidad hay que implementar la lógica de filtrado en `src/lib/`, añadir o actualizar las pruebas y modificar la página de lista de juegos para incluir la interfaz.

1. Continúa la conversación actual o crea una nueva.
2. Selecciona **Add Context**, **Instructions** y **ui**.
3. Confirma que está seleccionado **Agent** y que el modelo es **Claude Sonnet 4.5**.
4. Envía:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Observa cómo Copilot explora el proyecto, encuentra los ayudantes, la interfaz y las pruebas, modifica los archivos y ejecuta las pruebas.
6. Cuando se te solicite, selecciona **Continue** para ejecutar las pruebas. Puede haber errores y pausas mientras Copilot itera.
7. Explora el código y revisa posibles problemas.

> [!CAUTION]
> Revisa siempre el código generado por Copilot o cualquier otra herramienta de IA.

8. Vuelve al navegador, explora el filtrado y, cuando hayas comprobado el resultado, selecciona **Keep** en Copilot Chat.

## Resumen y siguientes pasos

Has usado el modo de agente para explorar el proyecto, implementar la funcionalidad en la interfaz y la capa de datos, y revisar el código y las pruebas antes de conservar los cambios.

Ahora [probarás la funcionalidad con el servidor Playwright MCP][next-lesson] y abrirás una PR.

### Ejercicio adicional: implementar paginación

Cuando la lista de juegos crezca, hará falta paginación. Pide a Copilot que la implemente usando los archivos de instrucciones existentes. Decide si la persona usuaria puede elegir el tamaño de página o si debe ser fijo, proporciona ese contexto y haz iteraciones hasta que el resultado cumpla tus requisitos.

## Recursos

- [Modos Ask, Edit y Agent de Copilot: qué hacen y cuándo usarlos][choose-mode]
- [Modo de agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
