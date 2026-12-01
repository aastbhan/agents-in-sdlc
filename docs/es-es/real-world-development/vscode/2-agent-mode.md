---
title: "Ejercicio 2: Añadir funcionalidad con el modo de agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso los cambios sencillos suelen requerir modificar varios archivos y ejecutar tareas como las pruebas. Un flujo habitual consiste en localizar los archivos necesarios, aplicar los cambios, ejecutar pruebas, depurar, identificar lo que falta y volver a modificar el código. El modo de agente de Copilot puede coordinar estos pasos.

El modo de agente trabaja de forma más autónoma en el IDE. Explora la estructura del proyecto, realiza cambios en varios archivos, ejecuta tareas como las pruebas y corrige los errores que encuentra. En este ejercicio lo usarás para añadir una funcionalidad.

> [!NOTE]
> Aunque los nombres se parecen, el modo de agente y el agente en la nube ofrecen experiencias distintas. El modo de agente trabaja en el IDE y permite ciclos de respuesta rápidos. El agente en la nube trabaja de forma asíncrona como un compañero del equipo e interactúa contigo mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás a:

- usar el modo de agente para explorar el proyecto, identificar archivos y coordinar cambios;
- implementar funcionalidades en la interfaz y la capa de datos;
- revisar los cambios y las pruebas antes de combinarlos.

## Escenario

A medida que crece la lista de juegos, quieres permitir el filtrado por categoría y editorial. En el ejercicio anterior ya añadiste un helper de editoriales; ahora completarás con el modo de agente el trabajo restante en la capa de datos, la interfaz y las pruebas.

## Ejecutar el sitio web de Tailspin Toys

Antes de cambiar nada, explora el sitio para entender su funcionamiento. Tailspin Toys es una plataforma de financiación colectiva de juegos de mesa con temática de desarrollo. Permite consultar juegos y sus detalles. Es una única aplicación Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan una base de datos SQLite local mediante Drizzle ORM; no hay una API independiente ni un framework de interfaz del lado del cliente. Los helpers de acceso a datos están en `src/lib/`, y la interactividad se añade mediante un `<script>` de Astro pequeño y acotado que usa las API DOM estándar.

### Iniciar el sitio web

El proyecto incluye la tarea `npm run dev`, que inicia el servidor de desarrollo de Astro.

1. Vuelve al codespace. Deberías estar en `main` tras el ejercicio anterior.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea una rama para el filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor de desarrollo de Astro esté listo, aparecerá una dirección parecida a `http://localhost:4321`.

> [!NOTE]
> Si se abre un cuadro de diálogo para iniciar un navegador en `http://localhost:4321`, ciérralo seleccionando **x**.

5. Mantén pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y selecciona la dirección del servidor Astro en el terminal.

> [!NOTE]
> En Codespaces, seleccionar el enlace localhost del terminal redirige a una dirección como `https://<your-codespace-name>-4321.app.github.dev/`, un túnel privado al servidor de tu codespace.

### Explorar el sitio web

La página principal muestra una lista de juegos de mesa con títulos, imágenes y descripciones. Al seleccionar un juego, se abre una página de detalles con más información, como el título, la descripción, la editorial y la categoría.

## Explorar el backlog con Copilot

> [!TIP]
> **Abrir Copilot Chat**
>
> Vuelve al codespace, abre el panel Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo dependen del ejercicio; aquí se indican cuando corresponde.

La aplicación ya funciona, pero quieres añadir nuevas capacidades. Primero consultarás el backlog de incidencias que se creó automáticamente al generar el proyecto desde la plantilla.

1. En el menú de agentes de Chat, selecciona **Agent** para que Copilot pueda planificar y editar varios archivos, ejecutar comandos y usar herramientas.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. En la lista de modelos, selecciona **Claude Sonnet 4.5**.

> [!CAUTION]
> Los autores no recomiendan un modelo concreto. Se usa Claude Sonnet 4.5 porque se utilizó al preparar el taller y se busca ofrecer resultados relativamente coherentes. Los LLM son probabilísticos y las sugerencias pueden variar; es normal.

> [!NOTE]
> Por su naturaleza probabilística, Copilot puede usar un comando MCP distinto, pero debería completar la tarea.

3. Envía este prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para permitir que se enumeren las incidencias.
5. Revisa la lista y la priorización que propone Copilot.

## Revisar los archivos de instrucciones

Antes de pedir al agente que genere código, revisa el archivo de instrucciones de [interfaz de usuario (UI)][ui-instructions]. Proporciona contexto sobre cómo añadir funcionalidades al sitio.

1. En el codespace, abre `.github/instructions/ui.instructions.md`.
2. Revisa las directrices generales, que incluyen:
   - una descripción de la arquitectura;
   - principios de diseño de componentes, capacidad de prueba y accesibilidad;
   - enlaces a instrucciones para Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden incluir enlaces a otros archivos de instrucciones y a archivos del proyecto. Las rutas son relativas al archivo que contiene el enlace. Esto permite reutilizar instrucciones, dividir conjuntos complejos en partes manejables y ofrecer ejemplos y plantillas.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## Implementar el filtrado

Para completar el filtrado, tendrás que:

- añadir o ajustar la lógica restante en la capa de datos (`src/lib/`);
- añadir o actualizar las pruebas del comportamiento del filtrado;
- actualizar la página de la lista de juegos con los controles de filtrado.

Antes de combinar el cambio, las pruebas deben ejecutarse correctamente. El modo de agente puede encargarse de estas tareas.

1. Continúa la conversación actual o selecciona **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui** para añadir el archivo de instrucciones.

   ![Ejemplo de selección del archivo de instrucciones de UI](../../../_images/ex3-select-instructions-file.png)

3. En el menú de agentes, confirma que está seleccionado **Agent**.
4. Confirma que el modelo seleccionado sigue siendo **Claude Sonnet 4.5**.
5. Envía este prompt para implementar la funcionalidad según la incidencia del backlog:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto y localiza los helpers de la capa de datos, la interfaz y las pruebas. Después, modifica archivos y ejecuta las pruebas.

   ![Copilot explora los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot puede tardar varios minutos en explorar, editar y ejecutar pruebas. Mientras trabaja, quizá aparezcan los botones **Keep** y **Undo** en el editor. No tienes que seleccionarlos mientras el agente sigue trabajando.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Copilot Chat solicita permiso para ejecutar pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Es posible que haya pausas o que algunas pruebas fallen durante el proceso. Copilot alterna entre generar código y ejecutar pruebas hasta completar la tarea y dejar de detectar errores.
9. Revisa el código generado para detectar posibles problemas.

   ![Sesión de Copilot Agent Mode con los cambios propuestos](../../../_images/ex3-agent-mode-proposed-changes.png)

> [!CAUTION]
> Revisa siempre el código generado por Copilot o por cualquier otra herramienta de IA.

10. Vuelve al navegador con el sitio en ejecución y explora la nueva funcionalidad.
11. Cuando hayas confirmado que funciona y revisado el código, selecciona **Keep** en Copilot Chat.

## Resumen y siguientes pasos

Has usado el modo de agente de GitHub Copilot para añadir capacidades al sitio de Tailspin Toys. Has aprendido a:

- implementar funcionalidades en la interfaz y la capa de datos;
- explorar el proyecto, identificar archivos y coordinar cambios;
- revisar los cambios y las pruebas antes de combinar el código.

A continuación, [probarás la funcionalidad con el servidor MCP de Playwright][next-lesson] y abrirás una solicitud de incorporación de cambios.

### Ejercicio adicional: implementar paginación

A medida que crezca la lista de juegos, será necesario añadir paginación. Usa las habilidades de este ejercicio para pedir a Copilot que la implemente. Considera las prácticas existentes y los archivos de instrucciones, decide si el tamaño de página debe ser fijo o configurable y proporciona a Copilot el contexto necesario. Es posible que tengas que iterar con prompts de seguimiento; es una parte normal del trabajo con Copilot.

## Recursos

- [Copilot: modos ask, edit y agent; para qué sirven y cuándo usarlos][choose-mode]
- [Modo de agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
