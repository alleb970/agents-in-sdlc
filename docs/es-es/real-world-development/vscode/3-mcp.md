---
title: "Ejercicio 3 - Model Context Protocol"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Model Context Protocol (MCP) permite conectar servidores de herramientas externas a Copilot sin incorporar su funcionalidad directamente al modelo.

## Configura un servidor MCP

Pide a Copilot que te ayude a revisar o crear la configuración del servidor MCP necesario para el taller. No incluyas secretos en archivos versionados.

```plaintext
Configure the MCP server for this workshop using the repository's supported configuration format. Explain the configuration and wait for my review.
```

Revisa los archivos modificados y confirma que el servidor solo dispone de los permisos necesarios.

## Comprueba la conexión

Abre las herramientas disponibles en Copilot Chat y verifica que el servidor aparece y que sus herramientas pueden invocarse. Prueba una operación de solo lectura antes de autorizar acciones que cambien el repositorio.

## Siguiente paso

Continúa con [Ejercicio 4 - Agentes personalizados][next-lesson].

[next-lesson]: ../4-custom-agents/
