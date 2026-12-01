---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

## Revisar el trabajo

Durante este taller has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia y añadir funcionalidades: documentar el código, crear una sección de juegos relacionados y añadir funciones de accesibilidad con modos de alto contraste y claro. Revisarás los cambios y, si hace falta, darás indicaciones a Copilot para mejorarlos.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian por usar IA generativa. Hay que revisar el código generado y seguir el proceso habitual de desarrollo. Revisarás las propuestas de documentación, juegos relacionados y accesibilidad antes de habilitar la revisión para el resto del equipo.

## Seguridad y agente en la nube de GitHub Copilot

Como el agente en la nube trabaja de forma asíncrona y sin supervisión, se aplican algunas medidas de seguridad:

- Copilot tiene acceso de lectura al repositorio y acceso de escritura **solo** a la rama que usa para sus cambios.
- El agente se ejecuta en GitHub Actions, dentro de un entorno independiente y efímero.
- Los flujos de trabajo de GitHub Actions requieren la aprobación de una persona antes de ejecutarse.
- De forma predeterminada, el acceso a recursos externos está limitado, incluidos los servidores MCP. Consulta la [configuración del firewall del agente][agent-firewall].

## Revisar la documentación generada

Empieza por la primera solicitud de incorporación de cambios (PR) creada por Copilot: la que añade documentación. La revisarás desde la interfaz habitual de PR de GitHub.com.

> [!NOTE]
> Es posible que la PR muestre un aviso de que el firewall bloquea a Copilot. Es normal: por defecto, Copilot tiene acceso limitado a recursos externos, incluidas las llamadas a servidores MCP. Si quieres, puedes [personalizar o deshabilitar el firewall][agent-firewall].

1. Vuelve al repositorio en github.com y selecciona **Pull Requests**.
2. Abre la solicitud cuyo título se parezca a **Add missing documentation**.

> [!NOTE]
> Si Copilot sigue trabajando, la solicitud tendrá la marca **[WIP]**. Espera a que termine; puede tardar unos minutos.

3. Cuando la PR esté lista, selecciona **Files changed** y revisa los cambios.

   ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

4. Explora el código actualizado, que incluirá comentarios de documentación TSDoc y otros cambios. El resultado exacto puede variar. Comprueba los comentarios TSDoc, las convenciones de TypeScript y los encabezados de comentario: proceden de las instrucciones personalizadas que revisaste al principio del ejercicio 2.
5. Si los cambios son correctos, vuelve a **Conversation** y desplázate hacia abajo. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

6. Comprueba que los flujos de trabajo se ponen en cola en la sección de comprobaciones de la PR. Si todo va bien, las comprobaciones del proyecto para la aplicación Astro deberían completarse correctamente. Puede tardar unos minutos.

## Pedir cambios a GitHub Copilot

Puedes mencionar a Copilot en comentarios de la PR o en comentarios en línea del código, igual que harías con otra persona del equipo. Copilot verá el comentario e iniciará otra sesión para resolverlo. Como los resultados son probabilísticos, no hay una única petición correcta. Por ejemplo, puedes pedir que:

- cada archivo de código empiece con un comentario breve sobre su propósito;
- se añadan comentarios TSDoc a archivos TypeScript y Astro;
- se cree un README que describa la estructura de la aplicación Astro.

1. Añade un comentario a la PR solicitando un cambio en la documentación generada y menciona a **@copilot**.
2. Selecciona **View Session** para observar cómo Copilot inicia otra sesión y hace los cambios.
3. Para volver a la solicitud, selecciona **Back to pull request**.

   ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot termine, aparecerá un commit nuevo en la PR.
5. Selecciona **Files changed** y revisa los cambios. Puedes seguir iterando hasta que estés conforme. Después, convierte la PR de borrador en lista para revisión y combínala.

   ![Convertir la PR en lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisar la funcionalidad de juegos relacionados

Ahora revisarás la PR creada por Copilot para mostrar juegos relacionados en la página de detalles.

1. Vuelve al repositorio en GitHub.com y selecciona **Pull Requests**.
2. Abre la PR cuyo título se parezca a **Show related games on the game details page**.
3. Selecciona **Files changed** y revisa el código generado.
4. Si todo parece correcto, vuelve a **Conversation**. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows** y confirma que las comprobaciones de la aplicación Astro terminan correctamente.
5. **Opcional:** cambia a la rama de Copilot en tu Codespace para probar manualmente la funcionalidad. Sustituye `<branch-name>` por el nombre de la rama creada, por ejemplo `copilot/fix-8`:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot ha creado la funcionalidad de juegos relacionados. Puedes pedir cambios adicionales con otro comentario en la pestaña **Conversation**, como ajustar el número de juegos que se muestran o añadir encabezados de comentario y comentarios TSDoc. Recuerda que esta tarea se asignó **antes** de actualizar las instrucciones personalizadas.

## Revisar las funciones de accesibilidad

Por último, revisarás la PR del agente personalizado de accesibilidad. Debe incluir tanto el modo de alto contraste que pediste en el ejercicio 3 como el modo claro que solicitaste desde el panel de agentes en el ejercicio 4.

1. Vuelve al repositorio en GitHub.com y abre la pestaña **Pull Requests**.
2. Selecciona la PR cuyo título se parezca a **Add high contrast mode to website**.

> [!NOTE]
> Si Copilot aún trabaja en la tarea, la PR tendrá la marca **[WIP]**. Espera a que termine.

3. Selecciona **Files changed** y revisa la implementación. Presta atención a:
   - los controles de interfaz para cambiar de modo;
   - el uso del almacenamiento local para conservar las preferencias;
   - los cambios de CSS o estilos para los modos claro y de alto contraste;
   - los atributos de accesibilidad, como las etiquetas ARIA y la navegación con teclado;
   - el código JavaScript o TypeScript que gestiona los modos.

4. Si los cambios son correctos, vuelve a **Conversation**. Si hay flujos de trabajo pendientes, selecciona **Approve and run workflows** y comprueba que las comprobaciones de la aplicación Astro terminan correctamente.
5. **Opcional:** cambia a la rama de Copilot en Codespaces con `git fetch origin` y `git checkout <branch-name>`. Inicia la aplicación y prueba los modos claro y de alto contraste en el navegador; confirma que las preferencias se conservan al volver a cargar la página.

El agente personalizado de accesibilidad ha orientado a Copilot para que aplique buenas prácticas. Si detectas problemas o mejoras posibles, menciona a **@copilot** en un comentario de la PR para pedir una actualización.

## Ejercicio opcional: seguir delegando

El agente en la nube es útil para asignarle tareas reales del backlog mientras tú te ocupas de otras cosas. Prueba a crear más incidencias y asignarlas a Copilot. Por ejemplo:

- crear un formulario de interés de quienes apoyan el juego en la página de detalles;
- añadir paginación a la lista de juegos;
- validar las entradas y gestionar errores en los helpers de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. En estas lecciones:

- has inspeccionado las instrucciones personalizadas para identificar su efecto en el trabajo del agente;
- has asignado incidencias al agente en la nube y observado cómo prepara el entorno, planifica y trabaja de forma asíncrona;
- has creado y usado un agente personalizado de accesibilidad para añadir modos de alto contraste y claro;
- has usado la página de agentes de Copilot como panel de control para supervisar y orientar la sesión de accesibilidad;
- has revisado las PR del agente e iterado sobre ellas mencionando a `@copilot` y aprobando los flujos de trabajo.

## Repaso y pasos siguientes

Has completado el recorrido del agente en la nube. Para seguir aprendiendo, explora los otros recorridos:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: explora el modo de agente de Copilot Chat y la integración MCP desde el IDE.
- 💻 **[Recorrido de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con Plan y Autopilot, habilidades de agente, un agente personalizado de QA, MCP de Playwright, Agent Merge y una conexión opcional con cloud agent mediante `/delegate`.

En tu propio repositorio, también puedes:

- asignar al agente una incidencia de refactorización o de cobertura de pruebas;
- crear un agente personalizado para otro ámbito;
- configurar `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas para configurar el agente en la nube][cloud-agent-best-practices]
- [Configurar el firewall del agente en la nube][agent-firewall]

---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
