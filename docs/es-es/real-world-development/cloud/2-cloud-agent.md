---
title: "Ejercicio 2: Agente en la nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Pocas organizaciones se libran de la deuda técnica: incidencias de seguridad pendientes, código heredado que necesita actualizarse o funcionalidades que llevan tiempo en el backlog. El agente en la nube de GitHub Copilot puede actualizar código y añadir funcionalidades de forma autónoma. Cuando termina, crea un borrador de solicitud de incorporación de cambios (PR) para que lo revise una persona. Así puedes delegar tareas repetitivas, acelerar el desarrollo y centrarte en trabajos de mayor alcance.

En este ejercicio explorarás cómo:

- personalizar el entorno de generación de código;
- garantizar que las operaciones se realicen de forma segura;
- delimitar claramente las incidencias;
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene deuda técnica. Quienes crearon inicialmente el sitio apenas dejaron documentación. Como primer paso, el equipo quiere añadir comentarios de documentación TSDoc a todas las funciones exportadas.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quiere mostrar juegos relacionados —otros títulos de la misma categoría— en la página de detalles de cada juego para hacer pruebas de aceptación de la experiencia. Todavía no necesita una implementación refinada, pero la tarea está bloqueada por otras incidencias de mayor prioridad.

Estas tareas pueden quedar relegadas. Asignarlas al agente en la nube de Copilot le permite trabajar en segundo plano mientras el desarrollador se ocupa de otras cosas y revisa el resultado cuando esté listo.

## Presentación del agente en la nube de GitHub Copilot

El [agente en la nube de GitHub Copilot][copilot-agents] puede realizar tareas en segundo plano de forma similar a un desarrollador. Una opción es [asignarle una incidencia de GitHub][assign-issue]. Después de asignarla, Copilot crea una PR en borrador para registrar el progreso, prepara un entorno y empieza a trabajar. Puedes consultar la sesión mientras sigue en curso o una vez terminada. Cuando la solución esté lista para revisarla, Copilot te mencionará en la PR.

## La importancia de delimitar las instrucciones

GitHub Copilot no elimina la necesidad de pensar. Incluso las tareas aparentemente sencillas esconden complejidad, así que delimita bien el trabajo que encargues al agente en la nube y sigue las [recomendaciones para asignar tareas][cloud-agent-best-practices]. Trátalo como a un compañero de programación con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian por usar IA generativa.

## Instrucciones personalizadas de este repositorio

En ejercicios anteriores has conocido las instrucciones personalizadas y cómo orientan a Copilot. Antes de asignar trabajo al agente, revisa los archivos de instrucciones que incluye el repositorio para poder reconocer su efecto en los resultados:

- `.github/copilot-instructions.md`: revisa **Code standards**, en especial las convenciones de TypeScript y los comentarios de documentación TSDoc.
- `.github/instructions/unit-tests.instructions.md`: fíjate en el frontmatter `applyTo`, que aplica estas instrucciones a los archivos `**/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation`, fíjate en los comentarios TSDoc, las convenciones de TypeScript y los encabezados de comentario de la PR. Proceden de estos archivos de instrucciones. Volverás a revisar estos detalles en una lección posterior.

## Configurar el entorno de desarrollo del agente

Para generar código, normalmente hay que preparar herramientas y dependencias. Lo mismo se aplica al agente en la nube, que trabaja de forma parecida a un ingeniero de software.

El agente usa [GitHub Actions][github-actions] para preparar el entorno. Puedes personalizarlo con un flujo de trabajo de configuración en `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de que el agente empiece. El archivo incluido en el taller instala Node.js y las dependencias, los navegadores de Playwright para las pruebas de extremo a extremo y prepara la base de datos SQLite de Astro:

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

El archivo se parece a cualquier otro flujo de trabajo de GitHub Actions, pero incluye dos puntos importantes:

- Tiene un único trabajo, `copilot-setup-steps`, que se ejecuta antes de que Copilot empiece a trabajar en la PR.
- El desencadenador `workflow_dispatch` permite probarlo manualmente desde la pestaña **Actions** del repositorio, sin esperar a que Copilot lo ejecute.

## Añadir documentación

La documentación obsoleta o inexistente es una forma frecuente de deuda técnica. Dificulta el mantenimiento del código y la incorporación de nuevos desarrolladores. Copilot puede ayudar a crear documentación; por eso, esta incidencia es adecuada para el agente en la nube. El agente trabajará en segundo plano y revisarás sus cambios más adelante.

1. En una pestaña nueva del navegador, abre el repositorio en github.com.
2. Selecciona la pestaña **Issues** y, después, **New issue**.
3. Selecciona **Blank issue**.
4. En **Title**, escribe `Code lacks documentation`.
5. En **Description**, escribe:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Selecciona **Create**.
7. En el lado derecho, selecciona **Assign to Copilot** y, en el cuadro de asignación, selecciona **Assign**.

   ![Asignar una incidencia a Copilot](../../../_images/shared-assign-copilot.png)

8. Selecciona la pestaña **Pull Requests** y abre la PR que se acaba de crear; su título será parecido a `[WIP]: Code lacks documentation`. Si aún no aparece, espera un momento y actualiza la página.
9. Al cabo de unos minutos, Copilot debería crear una lista de tareas.

> [!NOTE]
> La lista puede tardar varios minutos en aparecer mientras Copilot prepara el entorno, ejecuta el flujo de trabajo indicado anteriormente, analiza el proyecto y decide cómo abordar la tarea.

10. Revisa las tareas previstas. En la cronología de la PR debería aparecer un aviso de que Copilot ha empezado a trabajar.
11. Selecciona **View session** para consultar la sesión.

   ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

   Es posible que tengas que actualizar la página para ver el indicador. Puedes seguir cómo Copilot explora el código y su estado, elabora un plan y crea código.

La tarea tardará unos minutos. Una ventaja importante del agente en la nube es que puede trabajar de forma asíncrona; aprovecharás esa capacidad para asignarle otra tarea mientras tú te ocupas de otras cosas.

## Añadir una sección de juegos relacionados

El agente en la nube puede ocuparse de una tarea mientras tú trabajas en otra. Asignarás una mejora de descubrimiento de juegos para que el equipo de diseño pueda explorar su experiencia.

1. Vuelve al repositorio en github.com.
2. Abre **Issues** y selecciona **New issue**.
3. Selecciona **Blank issue**.
4. En **Title**, escribe `Show related games on the game details page`.
5. En **Description**, escribe:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

6. Selecciona **Create** y, a la derecha, **Assign to Copilot**. En el cuadro de diálogo, selecciona **Assign**.

   ![Asignar una incidencia a Copilot](../../../_images/shared-assign-copilot.png)

Poco después, aparecerá 👀 en el primer comentario de la incidencia para indicar que Copilot está trabajando en ella. El agente trabaja de forma parecida a un ingeniero de software: no hace falta supervisarlo continuamente, pero sí revisar el resultado cuando termine. A continuación, explorarás cómo crear y usar agentes personalizados.

## Resumen y siguientes pasos

En esta lección has explorado el [agente en la nube de GitHub Copilot][copilot-agents]. Puedes asignarle incidencias para abordar deuda técnica, crear funcionalidades o migrar código entre frameworks. En concreto:

- has personalizado el entorno de generación de código;
- has aprendido cómo mantener las operaciones seguras;
- has visto la importancia de delimitar las incidencias;
- has asignado incidencias a Copilot.

Mientras el agente trabaja, aprenderás a crear y usar agentes personalizados. El agente en la nube también puede usar [servidores MCP][cloud-agent-mcp] e instrucciones personalizadas, que ya has explorado.

## Recursos

- [Acerca del agente en la nube de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas para el flujo de configuración del agente en la nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
