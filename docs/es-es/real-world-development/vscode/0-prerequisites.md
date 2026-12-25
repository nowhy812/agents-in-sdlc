---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de empezar los ejercicios de VS Code, prepara el entorno. Crearás una copia propia del repositorio Tailspin Toys, pondrás en marcha un [Codespace][codespaces] y comprobarás que GitHub Copilot Chat funciona en el editor.

## Configura el repositorio del taller

Crearás una instancia a partir de la [plantilla][template-repository], que contiene los archivos necesarios:

1. En una ventana nueva del navegador, abre la [plantilla de Tailspin Toys][tailspin-template].
2. Selecciona **Use this template** y, después, **Create a new repository**.

   ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si participas en un evento organizado por GitHub o Microsoft, sigue las instrucciones de las personas mentoras. De lo contrario, crea el repositorio en una organización donde tengas acceso a GitHub Copilot.

   ![Configuración del repositorio a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta del repositorio (`organization-or-user-name/repository-name`); la necesitarás más adelante.

> [!NOTE]
> **El backlog está preparado**
>
> Al crear el repositorio a partir de la plantilla, se generará automáticamente un backlog de incidencias de GitHub. Trabajarás con ellas durante el taller; no tendrás que crear incidencias.

## Crea un Codespace

[GitHub Codespaces][codespaces] es un entorno de desarrollo en la nube para escribir, ejecutar y depurar código desde el navegador. Incluye un IDE completo con compatibilidad para distintos lenguajes, extensiones y herramientas.

1. Abre el repositorio nuevo.
2. Selecciona el botón verde **Code**.

   ![Botón Code](../../../_images/ex0-code-button.png)

3. Selecciona la pestaña **Codespaces** y, después, el botón **+** para crear un Codespace.

   ![Crear un Codespace](../../../_images/ex0-create-codespace.png)

La creación puede tardar varios minutos. Mientras esperas, puedes explorar otras funciones de GitHub Copilot.

> [!CAUTION]
> Volverás al Codespace en un ejercicio posterior. Por ahora, déjalo abierto en una pestaña del navegador.

> [!NOTE]
> Este taller funciona en Codespaces o en un [contenedor de desarrollo][dev-containers] local. Para trabajar localmente, abre el repositorio clonado en VS Code y selecciona **Reopen in Container** cuando se te solicite. VS Code creará el mismo contenedor de desarrollo que usa Codespaces.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Usa GitHub Copilot Chat y el modo de agente

Necesitas la extensión GitHub Copilot Chat instalada en el IDE. Debería estarlo si utilizas un Codespace.

> [!TIP]
> Si no tienes la extensión, [instálala desde Visual Studio Code Marketplace][copilot-chat-extension] o abre la vista **Extensions**, busca **GitHub Copilot Chat** y selecciona **Install**.

Puede que también tengas que autenticarte con tu cuenta de GitHub:

1. Vuelve al Codespace.
2. Si Copilot Chat no aparece a la derecha del editor, selecciona su icono en la parte superior del Codespace.
3. Escribe `Hello world` y pulsa <kbd>Enter</kbd>.
4. Si se solicita, inicia sesión en GitHub siguiendo las instrucciones.
5. Después de autenticarte, aparecerá el panel de Copilot Chat.

   ![Aviso de autenticación de Copilot Chat](../../../_images/ex1-copilot-authentication.png)

## Resumen

Has creado una copia del repositorio y has empezado a crear el Codespace que usarás para desarrollar.

## Siguiente paso

Continúa con el [ejercicio 1: Instrucciones personalizadas][next-lesson], donde enseñarás a Copilot las convenciones del proyecto.

## Recursos

- [Información general sobre GitHub Codespaces][codespaces]
- [Crear un repositorio a partir de una plantilla][template-repository]
- [Introducción a Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
