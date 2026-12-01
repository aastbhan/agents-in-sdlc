---
title: "Ejercicio 4: Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios has pedido al agente en la nube de Copilot que se encargue de varias tareas para mejorar la experiencia y añadir funcionalidades. Aunque el agente trabaja de forma autónoma y asíncrona, es importante supervisar esas tareas.

Hay varias herramientas para gestionar el trabajo asignado al agente en la nube, incluida la [página de agentes][agents-page] de GitHub.com. Desde este panel puedes ver las tareas de agentes que tienen solicitudes de incorporación de cambios (PR) abiertas, explorar las operaciones realizadas y orientar una sesión que sigue en curso.

En esta lección:

- explorarás la página de agentes para supervisar las tareas del agente en la nube;
- orientarás una sesión en curso para pedir una funcionalidad adicional.

## Escenario

Después de asignar al agente la implementación de un modo de alto contraste, el equipo decide añadir también un modo claro. Como ya se están actualizando los estilos y la funcionalidad de alternancia, conviene incluir esta mejora. Orientarás al agente para que añada el modo claro además del modo de alto contraste.

## Revisar las tareas del agente en la nube

Consulta el estado de las tareas que has asignado al agente en la nube de Copilot.

1. Abre la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Revisa las tareas del panel principal y del panel izquierdo. Deberías ver las tareas que has asignado, entre ellas:
   - actualizar la documentación del código;
   - generar API para modificar juegos;
   - añadir un modo de alto contraste al sitio web.
3. Selecciona una tarea en curso y revisa las acciones que ha realizado Copilot. Pueden incluir:
   - obtener el código del repositorio;
   - preparar el entorno;
   - configurar servidores MCP;
   - realizar los distintos pasos para completar la tarea.

> [!NOTE]
> Los pasos concretos varían según el estado del trabajo de Copilot y el enfoque que haya seguido.

4. Observa también el panel de solicitudes de incorporación de cambios, situado a la derecha. Desde allí puedes consultar la PR y los archivos modificados.

## Orientar al agente en la nube

Ahora que has visto las tareas activas, pedirás a Copilot que incluya el modo claro mientras implementa el modo de alto contraste.

1. Selecciona la sesión relacionada con el modo de alto contraste. El título exacto dependerá del nombre que Copilot haya usado y del estado del trabajo.

   ![Sesión de accesibilidad en el panel de control](../../../_images/ex6-accessibility-session.png)

2. Espera unos minutos hasta que la sesión indique que Copilot ha terminado de preparar el entorno y ha empezado a trabajar.
3. En el cuadro de diálogo **Steer active session while Copilot is working**, escribe este prompt:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Tarea del agente en la nube con el cuadro para orientar la sesión activa resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar el prompt.
5. Observa cómo Copilot lo confirma y lo añade al flujo de trabajo.

## Dejar que Copilot trabaje

Copilot incorporará la nueva solicitud al trabajo cuando termine el paso que estaba realizando al recibir el mensaje. La tarea tardará unos minutos; puedes aprovechar para repasar lo que has aprendido.

## Resumen y siguientes pasos

Has explorado la página de agentes de Copilot, el panel central para supervisar y orientar las tareas del agente en la nube. Permite seguir las tareas activas y completadas, revisar el trabajo y redirigir una sesión en curso para cambiar su alcance o añadir indicaciones.

En esta lección:

- has explorado el panel de control y la página de agentes;
- has redirigido una sesión en curso para pedir una funcionalidad adicional.

Mientras Copilot termina los cambios de accesibilidad, [revisarás e iterarás sobre sus solicitudes de incorporación de cambios][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
