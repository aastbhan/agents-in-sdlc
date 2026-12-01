---
title: "Ejercicio 5: Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando GitHub Copilot trabaja en modo de agente, explora el código base, propone cambios, edita archivos y ejecuta comandos de forma autónoma. Como el trabajo se realiza en tu equipo y en tiempo real, Copilot Chat en VS Code muestra cada llamada a herramienta y cada edición. Puedes revisar las diferencias en línea, aceptar o rechazar cambios y orientar la conversación con prompts de seguimiento.

En este ejercicio:

- supervisarás en tiempo real el trabajo del agente de accesibilidad;
- revisarás y aceptarás las ediciones propuestas;
- pedirás al agente que añada un modo claro, además del modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad del [ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño solicita añadir también un modo claro para quienes encuentran demasiado oscuro el tema predeterminado. En lugar de iniciar otra conversación, orientarás la sesión existente para ampliar el trabajo.

## Supervisar el progreso de Copilot

La vista Copilot Chat muestra los pasos del agente: archivos que explora, comandos que ejecuta y cambios que propone. Las ediciones aparecen en línea con las opciones **Keep** y **Undo**.

1. Vuelve a la vista Copilot Chat del ejercicio 4.
2. Mientras trabaja el agente, desplázate por el chat para ver cada llamada a herramienta: lecturas y ediciones de archivos y comandos del terminal.
3. Cuando proponga una edición:
   - selecciona **Keep** para aceptar el cambio;
   - selecciona **Undo** para revertirlo y permitir que el agente vuelva a intentarlo.
4. También puedes abrir el indicador **Files changed** de la parte superior del chat para ver todos los archivos modificados durante la sesión.

> [!NOTE]
> Si una llamada a herramienta pide permiso —por ejemplo, para ejecutar un comando del terminal—, el agente se detendrá y mostrará **Allow**. Aprueba solo los comandos que consideres adecuados.

5. Espera a que el agente termine el modo de alto contraste. Debería mostrar un mensaje final con un resumen de los cambios.

## Pedir al agente que añada el modo claro

Cuando el modo de alto contraste esté implementado, ampliarás la misma conversación para añadir un modo claro. Como continuarás en la misma sesión, el agente conservará el contexto de los componentes, los estilos y el patrón de almacenamiento local utilizados.

1. Envía este prompt de seguimiento desde Copilot Chat:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. El agente revisará sus cambios anteriores y propondrá los cambios necesarios para el modo claro.
3. Revisa cada edición y usa **Keep** o **Undo**, como hiciste con el modo de alto contraste.
4. Si el agente sigue un enfoque que no quieres —por ejemplo, intenta reorganizar los controles—, detenlo con **Stop**, junto al campo de chat, y envía una aclaración.

> [!TIP]
> Orientar una sesión en curso es más rápido que empezar de nuevo. Usa prompts de seguimiento para pedir ajustes, corregir el enfoque o ampliar el alcance; por ejemplo, simplificar el CSS con variables, integrar el modo claro en el panel existente o añadir atajos de teclado.

## Revisar los archivos modificados

Antes de confirmar el trabajo, revisa los archivos que ha cambiado el agente.

1. Abre la vista **Source Control** de VS Code.
2. Revisa la lista completa de archivos. Deberías ver cambios en los componentes Astro, los estilos y las pruebas relacionadas.
3. Abre varios archivos y revisa las diferencias. Confirma que se aplican los patrones de accesibilidad del agente: atributos ARIA, navegación con teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés conforme, prepara y confirma los cambios desde el panel **Source Control**. Los enviarás en [la siguiente lección][next-lesson].

## Resumen y siguientes pasos

Has supervisado y orientado una sesión en curso del modo de agente de Copilot Chat: has revisado cada edición, aceptado o rechazado cambios y enviado prompts de seguimiento para ampliar el trabajo sin perder contexto.

En esta lección:

- has supervisado el trabajo de un agente en tiempo real;
- has aceptado y rechazado ediciones individuales;
- has orientado una sesión con prompts de seguimiento.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como una solicitud de incorporación de cambios y revisarás los cambios generados durante el taller.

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
