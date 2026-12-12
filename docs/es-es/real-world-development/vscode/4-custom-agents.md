---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Los agentes personalizados permiten definir roles especializados con instrucciones, herramientas y alcance propios.

## Crea un agente

Pide a Copilot que cree un agente que revise los cambios de Tailspin Toys, evalúe los requisitos y las pruebas y no modifique archivos.

```plaintext
Create a read-only review agent for this repository. It should assess requirements, test coverage, browser evidence, and security implications without changing source files.
```

Revisa su descripción, instrucciones y permisos. Solo conserva las herramientas necesarias para su trabajo.

## Ejecuta el agente

Selecciona el agente desde Copilot Chat y pídele que revise un diff concreto. Solicita hallazgos separados por severidad y basados en evidencia.

## Siguiente paso

Continúa con [Ejercicio 5 - Gestionar agentes][next-lesson].

[next-lesson]: ../5-managing-agents/
