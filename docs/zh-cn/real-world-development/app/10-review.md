---
title: "第 10 课 - 总结和后续步骤"
description: "回顾 app 工作流、两个 PR 里程碑、画布练习和可复用的质量实践，并探索更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-12-01
---

你已在 Tailspin Toys 的连续工作流中使用 GitHub Copilot app。你完成了以下工作：

- 连接存储库、探索应用工作区和模板创建的待办事项，并尝试快速聊天。
- 启动范围明确的星级评分会话，在浏览器画布中审查结果，并手动合并第一个拉取请求 (PR)。
- 从筛选功能议题开始，在 **Plan** 模式中确定方案、使用 **Autopilot** 模式构建，并在 **Interactive** 模式中审查。
- 使用自定义说明指导智能体，然后自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright 模型上下文协议 (MCP) 服务器，并在真实浏览器中检查筛选功能。
- 创建并选择质量保证 (QA) 自定义智能体，以评估需求、覆盖范围、技能结果和浏览器证据。
- 审查完整的筛选更改，并授权 **Agent Merge** 处理第二个 PR。
- 使用现有的 Database Explorer 画布，然后创建并测试由存储库支持的问题分诊画布。

## 交付的内容

本研讨会有两个 PR 里程碑，每个里程碑都从已更新的 `main` 创建独立分支：

1. **星级评分：**在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选功能和质量工作流：**实现筛选功能、更新说明并将其应用于该功能、自定义 `quality-checks` 报告、创建 QA 配置，并加入相关测试。

从规划筛选功能到创建 PR，你一直使用同一会话、工作树和分支。为简化研讨会流程，我们将这些工作合并到一个 PR 中。之后，你使用现有的 Database Explorer，并创建了由存储库支持的问题分诊画布，无需再次运行 PR 工作流。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及通过 MCP 让 Copilot 探索浏览器。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。QA 将这些结果与需求审查和测试覆盖范围结合起来，在创建 PR 前进行检查。

新增的测试应弥补实际缺口；如果 QA 检查后不需要新增测试，也可能是正确结果。缺少工具、跳过的检查和失败项都是明确的阻碍因素，不能视为通过。授权合并前请审查代码和证据；代码更改后，应重新生成受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，你更新了说明、自定义技能、创建 QA 配置、配置 MCP 服务器并创建画布。可以在不同会话中复用这些自定义项，并根据团队需求调整。说明用于设定标准，技能用于描述可重复任务，自定义智能体用于定义专用角色，MCP 服务器用于连接外部工具，画布则提供共享的交互界面。请审查实际更改和工具结果，而不只是智能体的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 先考虑实现方案，使用 **Interactive** 持续参与范围明确的更改，**Autopilot** 仅用于范围明确且相互隔离的任务。常规编辑可选更快的模型；复杂工作可选择能力更强、推理能力更高的模型。

上下文依然与基础设施同样重要。清楚说明希望构建的*内容*、*原因*和*方式*，会显著影响生成结果。快速聊天适合在使用完整会话前先明确想法的范围。

## 继续探索

你已完成核心工作流。还可以了解一些其他功能：

- [**Automations**][using-automations]：用于总结近期工作等定期或按需执行的任务。采用前先审查其计划、权限和范围；创建自动化是后续学习方向，不属于本研讨会的练习。
- **Rubber duck**：在构建前讨论问题并获得有针对性的反馈。
- [`/chronicle`][chronicle]：生成会话过程的叙述。
- [自带密钥 (BYOK)][byok]：使用来自自选提供商的模型，包括通过 Ollama、Foundry Local 或 LM Studio 运行的本地模型。
- [深层链接][deep-links]：直接打开应用中的存储库、会话或提示。

## 后续步骤

提高任何工具使用水平的最佳方法，就是持续使用它！将它用于生产代码、业余项目，或多年来一直想做却没时间动手的小应用。与团队分享经验，也向团队成员学习。最后，别忘了继续探索文档。

如果想继续探索 GitHub Copilot 生态系统，可以查看 [VS Code 练习系列][vscode-harness]、[Copilot CLI 练习系列][cli-harness]或[云智能体练习系列][cloud-harness]。

## 资源

- [关于 GitHub Copilot app][about-copilot-app]
- [GitHub Copilot app 入门][getting-started]
- [自定义 GitHub Copilot app][customize]
- [使用自动化][using-automations]
- [使用画布扩展][canvas-docs]

[vscode-harness]: ../../vscode/
[cli-harness]: ../../cli/
[cloud-harness]: ../../cloud/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[customize]: https://docs.github.com/copilot/how-tos/github-copilot-app/customize-github-copilot-app
[using-automations]: https://docs.github.com/copilot/how-tos/github-copilot-app/using-automations
[canvas-docs]: https://docs.github.com/copilot/how-tos/github-copilot-app/working-with-canvas-extensions
[chronicle]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/chronicle
[byok]: https://docs.github.com/copilot/how-tos/github-copilot-app/use-byok-models
[deep-links]: https://docs.github.com/copilot/how-tos/github-copilot-app/open-with-deep-links
