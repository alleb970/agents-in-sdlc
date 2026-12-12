---
title: "Lección 7 - Agente personalizado de garantía de calidad"
description: "Crea y selecciona un agente personalizado para evaluar requisitos, cobertura de pruebas, resultados de habilidades y evidencia del navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Un agente personalizado puede aplicar una revisión especializada a los cambios de una funcionalidad. En esta lección crearás un perfil de garantía de calidad (QA) y lo utilizarás para evaluar la implementación del filtrado.

## Crea el agente

Pide a Copilot que cree un agente que revise requisitos, cobertura, comprobaciones y evidencia del navegador sin modificar archivos.

```plaintext
Create a QA review agent for this repository. It should assess the implementation against the filtering requirements, review test coverage, evaluate the quality-checks report, and inspect browser evidence. It must not change source files.
```

Revisa el perfil del agente y asegúrate de que las expectativas sean verificables.

## Ejecuta la revisión

Selecciona el agente y solicita una revisión del cambio completo. Pide que cite los requisitos comprobados, indique las lagunas y recomiende nuevas pruebas solo cuando cierren un riesgo real.

## Resumen y próximos pasos

Has utilizado un agente especializado para reunir distintas formas de evidencia y separar los resultados demostrados de las suposiciones.

Continúa con [Crear una solicitud de incorporación de cambios][next-lesson].

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
