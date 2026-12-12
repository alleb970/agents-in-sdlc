---
title: "Ejercicio 1 - Instrucciones personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Las instrucciones personalizadas permiten definir cómo debe trabajar Copilot dentro de un repositorio o de una carpeta concreta.

## Crea las instrucciones

Pide a Copilot que revise la arquitectura, las convenciones y los comandos de comprobación del proyecto y que prepare un archivo de instrucciones conciso.

```plaintext
Inspect this repository and create custom instructions that document its architecture, coding conventions, test commands, and pull request expectations. Keep them concise and accurate.
```

Revisa el archivo generado. Comprueba que las reglas corresponden al proyecto y no contradicen sus herramientas.

## Aplica las instrucciones

Solicita al agente que utilice las instrucciones para implementar una parte acotada de la funcionalidad de filtrado. Revisa el diff y ejecuta las comprobaciones definidas por el proyecto.

> [!IMPORTANT]
> Las instrucciones guían al agente, pero no eliminan la necesidad de revisar los cambios ni los resultados de las comprobaciones.

## Siguiente paso

Continúa con [Ejercicio 2 - Modo agente][next-lesson].

[next-lesson]: ../2-agent-mode/
