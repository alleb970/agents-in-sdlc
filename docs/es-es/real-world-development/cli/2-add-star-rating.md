---
title: "Lección 2 - Añadir valoraciones por estrellas: una mejora rápida"
description: "Utiliza Copilot CLI para realizar un pequeño cambio en las tarjetas de juegos, revisarlo en un navegador reenviado y combinarlo como tu primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, puedes realizar el primer cambio en el proyecto. Será pequeño: los juegos ya tienen una valoración por estrellas en sus datos, pero las tarjetas de la página de inicio todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo combinarás como tu primera solicitud de incorporación de cambios.

En esta lección:

- iniciarás una conversación centrada de Copilot en una rama de funcionalidad;
- pedirás al agente que realice un cambio pequeño en el proyecto;
- revisarás el cambio con `/diff`;
- ejecutarás la aplicación para comprobar el cambio en un navegador reenviado;
- abrirás y combinarás tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración por estrellas, que ya aparece en la página de detalles del juego. Las tarjetas de la página de inicio solo muestran el título, la categoría, el editor y la descripción. Como ejercicio inicial, pedirás al agente que muestre la valoración existente en cada tarjeta, un cambio pequeño y autocontenido.

## Anatomía de una conversación

Una **conversación** es el lugar donde trabajas con Copilot CLI en una tarea. A diferencia de la aplicación Copilot, una conversación normal de la CLI utiliza el repositorio y la rama de Git que tienes abiertos en la terminal, sin crear un árbol de trabajo dedicado. Las conversaciones guardadas permiten volver a la misma discusión más tarde, mientras que los archivos y la rama permanecen como estado ordinario de Git en el disco.

Dentro de una conversación verás tres elementos: tus indicaciones y las respuestas del agente, la actividad de las herramientas mientras explora y edita archivos, y los cambios que puedes inspeccionar con `/diff`.

## Inicia una conversación y solicita el cambio

1. Vuelve a tu Codespace.
2. Si la terminal no está abierta, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Inicia Copilot con:

   ```bash
   copilot --yolo
   ```

4. Inicia una sesión nueva con `/new` y pulsa <kbd>Enter</kbd>.
5. Utiliza la siguiente indicación:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## Revisa la diferencia

Todos los cambios generados por IA deben revisarse antes de combinarse. Introduce `/diff` y:

1. confirma que la tarjeta muestra la valoración numérica cuando existe y `No rating yet` cuando `starRating` es `null`;
2. confirma que las pruebas cubren ambos estados;
3. revisa los resultados de las comprobaciones y pide al agente que corrija los fallos;
4. pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.

> [!NOTE]
> Como Copilot, al igual que todas las herramientas de IA generativa, es probabilístico y no determinista. Revisa el comportamiento en lugar de esperar una implementación exacta.

## Comprueba los cambios

Pide a Copilot que inicie la aplicación:

```plaintext
Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
```

Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser** y confirma que las tarjetas muestran la valoración sobre cinco. Después, pide a Copilot que detenga el servidor:

```plaintext
Stop the development server you started.
```

## Abre y combina tu primera solicitud de incorporación de cambios

1. Pide al agente que confirme los cambios revisados con un mensaje adecuado.
2. Introduce `/pr create`. Copilot CLI enviará la confirmación y mostrará la URL de la PR.
3. Abre la PR, revisa los archivos modificados y las comprobaciones.
4. Selecciona **Merge pull request** y confirma la combinación.
5. Vuelve a tu Codespace y sal de Copilot CLI con `/exit`.
6. Actualiza la rama `main`:

   ```bash
   git checkout main
   git pull
   ```

## Resumen y próximos pasos

Has publicado tu primer cambio con GitHub Copilot CLI: has iniciado una conversación centrada, indicado al agente que modificara las tarjetas, revisado la diferencia, comprobado la interfaz y combinado tu primera solicitud de incorporación de cambios.

A continuación, [comenzarás a partir de la incidencia de filtrado y utilizarás los modos Plan y Autopilot][next-lesson] para desarrollar una funcionalidad mayor.

## Recursos

- [Acerca de GitHub Copilot CLI][about-copilot-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
