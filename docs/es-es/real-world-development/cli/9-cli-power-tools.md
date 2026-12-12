---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora los comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente a la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI incluye muchos comandos de barra para interactuar con él. Estos comandos permiten acceder a funciones avanzadas, información interna y opciones de configuración. Ya has utilizado `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Ahora explorarás otros útiles.

En esta lección:

- utilizarás `/context` y `/compact` para ver cómo Copilot gestiona el contexto;
- utilizarás `/model` para conocer los modelos disponibles;
- aprenderás cómo `/share` puede exportar o compartir una sesión;
- explorarás opciones para trabajo paralelo, árboles de trabajo y delegación al agente de la nube.

## Gestiona el contexto

Cuando trabajes en tareas grandes o complejas, puedes acercarte al límite de contexto del modelo. Copilot CLI compacta la conversación automáticamente cuando es necesario. Puedes usar `/context` para inspeccionarla y `/compact` para compactarla manualmente.

```plaintext
/context
/compact
```

Cuando cambies a una tarea distinta, usa `/clear` o `/new` para empezar una conversación limpia.

## Elige el modelo

Introduce `/model`, consulta los modelos disponibles y selecciona el que mejor se adapte a la tarea. Conserva el modelo actual si no necesitas cambiarlo.

## Comparte una sesión

El comando `/share` puede exportar una sesión a Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

Revisa el contenido exportado antes de enviarlo. Las exportaciones pueden contener indicaciones, respuestas y detalles del proyecto.

## Opcional: escala o delega

Copilot CLI también proporciona comandos para tareas mayores:

- `/fleet` divide subtareas independientes entre subagentes y las ejecuta en paralelo;
- `/worktree` crea un árbol de trabajo aislado;
- `/delegate` envía una tarea al agente de GitHub Copilot en la nube.

Estos comandos pueden crear trabajo remoto o adicional. Inicia una tarea bien definida y revisa el resultado mediante el flujo de trabajo habitual.

## Resumen y próximos pasos

Has aprendido a configurar Copilot CLI, gestionar el contexto, compartir sesiones y explorar opciones de delegación.

Continúa con [la revisión final][next-lesson].

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
