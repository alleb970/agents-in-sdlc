---
title: "Lección 8 - Crear y revisar una solicitud de incorporación de cambios"
description: "Crea la solicitud de incorporación de cambios del filtrado, revisa su diff y autoriza una combinación asistida por agente."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Después de implementar y comprobar la funcionalidad, prepararás una solicitud de incorporación de cambios que permita a otra persona revisar el resultado.

## Prepara la PR

Revisa el diff completo y confirma que solo contiene los cambios necesarios para la funcionalidad. Ejecuta de nuevo las comprobaciones relevantes si el código ha cambiado desde la última ejecución.

Pide a Copilot que cree una solicitud de incorporación de cambios con un título claro y una descripción que incluya:

- el cambio realizado;
- los requisitos cubiertos;
- las pruebas ejecutadas;
- los resultados de Playwright;
- los riesgos o restricciones pendientes.

## Revisa y combina

1. Abre la solicitud de incorporación de cambios y revisa cada archivo modificado.
2. Confirma que las comprobaciones requeridas superan.
3. Revisa cualquier comentario del agente o del sistema.
4. Si la combinación asistida está disponible y autorizada, utiliza Agent Merge solo después de completar la revisión.
5. No combines si quedan fallos o requisitos sin comprobar.

> [!WARNING]
> Autorizar Agent Merge permite realizar acciones de GitHub. Comprueba la rama, la solicitud de incorporación de cambios y el repositorio antes de aprobarlas.

## Resumen y próximos pasos

Has creado una PR basada en evidencia y has mantenido la decisión de combinación bajo revisión humana.

Continúa con [Herramientas avanzadas de la CLI][next-lesson].

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
