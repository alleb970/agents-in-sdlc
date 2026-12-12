---
title: "Lección 4 - Instrucciones personalizadas"
description: "Crea instrucciones del repositorio para definir estándares persistentes y aplica un conjunto de instrucciones a la funcionalidad de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Las instrucciones personalizadas permiten conservar las convenciones del proyecto entre sesiones y reducir la necesidad de repetir reglas en cada indicación.

En esta lección crearás instrucciones de repositorio, las revisarás y las aplicarás a los cambios de filtrado.

## Crea las instrucciones

Pide a Copilot que examine el proyecto y prepare instrucciones basadas en sus archivos de configuración, pruebas y patrones existentes.

```plaintext
Inspect this repository and create repository-wide custom instructions that describe the project architecture, coding conventions, test commands, and pull request expectations. Keep them concise and don't add unrelated rules.
```

Revisa el archivo generado. Comprueba que las instrucciones sean específicas, precisas y compatibles con el proyecto.

## Aplica las instrucciones

Indica al agente que utilice las instrucciones para revisar o modificar un conjunto concreto de archivos. Si trabajas con instrucciones específicas por aplicación o ruta, confirma que coinciden con los archivos afectados.

> [!IMPORTANT]
> Las instrucciones son recomendaciones persistentes para el agente. El agente y tú seguís siendo responsables de revisar el código y las comprobaciones finales.

## Valida el resultado

1. Ejecuta las comprobaciones indicadas por las instrucciones.
2. Confirma que las instrucciones no contradicen las herramientas ni los scripts del repositorio.
3. Pide correcciones si una regla produce cambios innecesarios.
4. Conserva solo las reglas que aporten valor repetible.

## Resumen y próximos pasos

Has creado estándares persistentes para Copilot y comprobado cómo se aplican a una tarea real.

Continúa con [Habilidades para agentes][next-lesson].

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
