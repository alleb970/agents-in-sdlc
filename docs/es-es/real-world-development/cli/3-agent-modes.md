---
title: "Lección 3 - Plan y Autopilot: crea la funcionalidad de filtrado"
description: "Utiliza los modos Plan, Interactive y Autopilot para implementar la función de filtrado de Tailspin Toys y crear una solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora pasarás de un cambio pequeño a una funcionalidad mayor. Comenzarás con una incidencia existente de filtrado, planificarás el enfoque, implementarlo con el modo adecuado y revisarás el resultado antes de crear la solicitud de incorporación de cambios.

En esta lección:

- localizarás la incidencia de filtrado del backlog;
- utilizarás el modo Plan antes de modificar el proyecto;
- implementarás la funcionalidad con el modo Autopilot;
- revisarás el resultado con el modo Interactive;
- ejecutarás las comprobaciones y abrirás una solicitud de incorporación de cambios.

## Escenario

El equipo necesita una forma de filtrar juegos por categoría, editor y otros criterios relevantes. Trabajarás de forma iterativa para transformar la incidencia en una implementación revisable sin perder el control del alcance.

## Planifica el cambio

Selecciona la incidencia de filtrado y pide a Copilot que analice el proyecto y elija una implementación. No permitas que empiece a editar hasta que hayas revisado el plan.

```plaintext
Implement the filtering issue. Before changing any files, inspect the repository and create a concise implementation plan. Explain the affected files, tests, and edge cases. Wait for my review.
```

Revisa los requisitos, el alcance y los riesgos. Solicita ajustes hasta que el plan sea claro y esté alineado con la incidencia.

## Implementa con Autopilot

Cuando estés satisfecho con el plan, cambia a **Autopilot** y autoriza la ejecución de las tareas necesarias dentro del alcance revisado.

```plaintext
Implement the reviewed plan. Add the filtering UI and behavior, update tests, and run the relevant checks. Stop and wait for my review before opening a pull request.
```

Revisa cada cambio, incluidas las modificaciones de archivos, las pruebas y los resultados de las comprobaciones. Corrige cualquier fallo antes de continuar.

## Revisa con Interactive

Cambia a **Interactive** para mantener el control sobre las modificaciones finales. Examina el diff, prueba la funcionalidad en el navegador y pide correcciones específicas si detectas problemas.

> [!NOTE]
> Copilot es probabilístico: la implementación exacta puede variar. Evalúa el comportamiento frente a los requisitos y no solo la apariencia del código.

## Crea la solicitud de incorporación de cambios

Después de completar la revisión:

1. confirma que las pruebas cubren los casos principales y los límites;
2. confirma que las comprobaciones relevantes superan;
3. pide a Copilot que confirme los cambios;
4. crea la solicitud de incorporación de cambios y revisa su contenido antes de combinarla.

## Resumen y próximos pasos

Has llevado una incidencia desde el análisis hasta una implementación revisable. Has utilizado Plan para definir el enfoque, Autopilot para desarrollar dentro de ese plan e Interactive para revisar y ajustar el resultado.

Continúa con [Instrucciones personalizadas][next-lesson] para enseñar a Copilot los estándares del proyecto.

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
