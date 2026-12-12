---
title: "Lección 6 - MCP: Playwright"
description: "Añade el servidor MCP de Playwright y utilízalo para explorar la funcionalidad de filtrado en un navegador real."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Model Context Protocol (MCP) permite conectar herramientas externas a Copilot. En esta lección añadirás el servidor Playwright MCP y lo utilizarás para comprobar la interfaz en un navegador.

## Configura el servidor

Pide a Copilot que configure el servidor MCP de Playwright con la configuración admitida por Copilot CLI.

```plaintext
Configure the Playwright MCP server for this workshop. Use a browser automation setup appropriate for local development. Explain the configuration and wait for my review.
```

Revisa los archivos de configuración y confirma que no se incluyen secretos ni credenciales.

## Comprueba el filtrado

1. Inicia la aplicación.
2. Ejecuta `/mcp` para confirmar que el servidor está disponible.
3. Pide al agente que abra la aplicación en Playwright.
4. Prueba varios filtros y compara el resultado con las pruebas.
5. Captura los resultados y los errores relevantes.
6. Detén el servidor y cierra el navegador al terminar.

> [!WARNING]
> Una interacción correcta en el navegador no sustituye las pruebas automatizadas ni la revisión del código. Utiliza ambas formas de evidencia.

## Resumen y próximos pasos

Has conectado Playwright mediante MCP y has obtenido evidencia visual de la funcionalidad.

Continúa con [Agente personalizado de garantía de calidad][next-lesson].

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
