---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** 可以让 GitHub Copilot 在云端异步工作。你在 GitHub 上分配工作，cloud agent 会在后台接收并执行，包括浏览存储库、修改文件和创建拉取请求，而你可以继续处理其他事务。

在这些练习中，你将添加 cloud agent 会遵循的自定义说明、分配 GitHub议题并让它实现工作。你将审查并使用自定义智能体来调整其方法，在智能体仪表板中监控和引导会话，最后审查其拉取请求并迭代改进结果。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 Codespace |
| [1. 自定义说明][ex1] | 上下文 | 添加 cloud agent 会遵循的自定义说明 |
| [2. Cloud Agent][ex2] | 异步智能体 | 将议题分配给 Copilot cloud agent |
| [3. 自定义智能体][ex3] | 专门智能体 | 审查并使用自定义智能体 |
| [4. 管理智能体][ex4] | 监控 | 监控并引导智能体会话 |
| [5. 迭代][ex5] | 审查 | 审查 PR、迭代 Copilot 的工作并选择后续步骤 |

## 先决条件

参加本工作坊前，请确保具备以下条件：

- [ ] 已拥有 GitHub 账户，并使用有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 已为账户或组织启用 Copilot cloud agent

> [!TIP]
> 没有付费计划？已验证学生可通过 [GitHub Education][callout-student-plan-education] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本工作坊所用的智能体、MCP、代码审查和 Copilot CLI 功能，因此你可以完成所有练习。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Cloud agent 可用于 **Copilot Student、Pro、Pro+、Business 和 Enterprise**；Copilot Free 除外。如果使用 Copilot Business 或 Enterprise，管理员必须为组织启用它。

> [!NOTE]
> 本工作坊不涉及 MCP。要了解如何在 Copilot 中使用 MCP 服务器，请参阅 [CLI 工作坊](../cli/)或 [VS Code 工作坊](../vscode/)。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
