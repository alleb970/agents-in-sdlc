---
title: "Lección 10 - Repaso y próximos pasos"
description: "Resume el flujo de trabajo de Copilot CLI, las solicitudes de incorporación de cambios, las personalizaciones reutilizables y los recursos adicionales."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Durante el taller has utilizado GitHub Copilot CLI en un flujo de trabajo continuo con Tailspin Toys:

- has preparado un Codespace e instalado Copilot CLI;
- has añadido valoraciones por estrellas y combinado una primera solicitud de incorporación de cambios;
- has usado los modos Plan, Autopilot e Interactive para la funcionalidad de filtrado;
- has definido instrucciones y personalizado una habilidad de comprobaciones de calidad;
- has añadido Playwright MCP y explorado la aplicación en un navegador real;
- has creado un agente personalizado de QA;
- has revisado los cambios y autorizado su combinación;
- has explorado comandos de barra para contexto, modelos y delegación.

## Diferentes formas de verificar

Has comprobado el código mediante pruebas automatizadas, inspección manual del navegador y exploración del navegador con MCP. La habilidad de calidad ejecutó las pruebas, el lint y las comprobaciones de tipos. QA reunió los resultados con una revisión de requisitos y cobertura antes de la PR.

Las pruebas deben cubrir lagunas reales. Revisa el código y la evidencia antes de autorizar una combinación y actualiza las evidencias afectadas después de realizar cambios.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot influyen en su trabajo. En este taller has actualizado instrucciones, personalizado una habilidad, creado un perfil de QA y configurado MCP. Reutiliza estas personalizaciones y ajústalas a las necesidades del equipo.

Adapta el **modo y el modelo** a la tarea: utiliza **Plan** para pensar el enfoque, **Interactive** para mantener el control de cambios específicos y **Autopilot** para tareas acotadas. Contextualiza claramente qué quieres construir, por qué y cómo.

## Próximos pasos

La mejor forma de mejorar con cualquier herramienta es seguir utilizándola en código real. Comparte tus aprendizajes con el equipo y consulta la documentación.

Si quieres ampliar Tailspin Toys desde la terminal, continúa con la [serie opcional Foundry Backer Concierge][foundry]. Para comparar otros entornos, consulta el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente de GitHub Copilot en la nube][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
