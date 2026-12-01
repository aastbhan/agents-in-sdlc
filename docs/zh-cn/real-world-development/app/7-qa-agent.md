---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建一个以需求为先的 QA 配置，结合测试覆盖范围、quality-checks 技能和直接的浏览器证据。"
authors:
  - geektrainer
lastUpdated: 2026-09-17
---

你已使用 `quality-checks` 技能运行自动化检查，并通过 Playwright MCP 在浏览器中查看筛选体验。现在，将这些能力整合到一个自定义智能体中，并为它明确定义 QA 流程。

本课将介绍如何：

- 探索自定义智能体如何与指令、技能和 MCP 工具协作。
- 创建并检查可复用的质量保证 (QA) 配置。
- 选择 QA 智能体，并对照筛选议题审查其发现。

## 场景

在创建拉取请求 (PR) 前，Tailspin Toys 希望统一审查需求、代码质量、自动化检查、测试覆盖范围和浏览器行为。自定义智能体可以协调 QA 流程并提供可复用的报告。

## 什么是自定义智能体？

自定义智能体是在 Markdown 配置文件中定义的 Copilot 专用版本。配置文件说明智能体的用途、指令和可用工具。在本研讨会中，你将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 app 中选择它。

之前使用的自定义项各有不同用途：存储库指令说明团队标准；`quality-checks` 技能打包可重复检查；Playwright MCP 提供浏览器工具；QA 配置则指导 Copilot 如何使用这些能力来评估需求并报告发现。它不会取代这些能力，也不需要另开会话。

## 创建 QA 配置

在创建功能 PR 前，让 Copilot 创建一个可复用的 QA 配置。该配置将定义 QA 执行哪些检查，以及必须遵循哪些边界。

1. 确认会话处于 **Interactive** 模式。
2. 向 Copilot 发送以下提示，以创建新的自定义智能体：

    ```plaintext
    Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

    Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests. Use the current model and available tools. Just create the profile for now so I can review it.
    ```

## 检查配置

使用新智能体前，先检查其配置，确认 Copilot 捕捉到了预期的 QA 流程和权限边界。这样可避免配置不完整或权限过宽，导致你只想验证功能时它却修改了功能。

1. 打开 **Changes** 并选择 `.github/agents/qa.agent.md`。
2. 阅读前置内容。`description` 为必填项；`name` 是可选项，但添加后能明确显示智能体名称。
3. 阅读配置指令，确认 QA 会从需求出发、遵循存储库指令、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持性证据、修改实现代码前会先询问，并且不会提交更改或创建拉取请求。
5. 如果生成的配置遗漏了任何职责或边界，请让通用 Copilot 智能体修改后再继续。

## 根据议题运行 QA

检查完配置后，在当前会话中选择 QA，让它使用已在上下文中的筛选议题和规划决策。开始审查前，确认当前选中的是 QA 智能体。

1. 在当前会话中打开提示框里的智能体选择器。
2. 选择 **QA**，并确认 app 明确显示 **QA** 是当前活动智能体，然后再发送运行提示。
3. 发送以下提示，让 QA 审查功能：

    ```plaintext
    Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
    ```

4. 确认 QA 使用了正确的议题和规划决策。如果它要求补充信息，请提供议题 URL 或所缺的上下文。
5. 它完成工作后，仔细阅读生成的报告。

## 总结和后续步骤

你已为工作流添加可复用的专业角色，并审查了它的工作。本课中，你：

- 探索了自定义智能体如何与指令、技能和 MCP 工具协作。
- 创建并检查了从需求出发的可复用 QA 配置。
- 选择了 QA 智能体，并对照筛选议题审查了它的发现。

现在，功能实现、技能更新、QA 配置、测试和验证报告都已准备好接受审查。接下来，你将[整合这些内容到功能 PR 中，并使用 Agent Merge][next-lesson]。

## 资源

- [自定义 GitHub Copilot app，包括选择自定义智能体][customize-app]

[next-lesson]: ../8-create-pull-request/
[customize-app]: https://docs.github.com/copilot/how-tos/github-copilot-app/customize-github-copilot-app
