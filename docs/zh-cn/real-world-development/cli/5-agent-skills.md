---
title: "课程 5 - 自定义并使用 quality-checks 技能"
description: "查看现有 quality-checks 技能、自定义报告格式，并使用它验证筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-12-01
---

编写代码不只是写代码。我们已经手动验证代码能够运行，并使用说明文件确保代码符合标准。但测试、lint 和持续集成 (CI) 中的其他环节又该如何处理？

对于这类任务，**智能体技能**最合适！技能能帮助 Copilot 了解如何正确执行这些操作。

本课程将介绍如何：

- 查看现有 `quality-checks` 技能。
- 自定义其结果格式。
- 重新加载并运行技能。

## 场景

Tailspin Toys 使用 `quality-checks` 技能运行单元测试、lint 和类型检查。团队希望改进报告，让结果更易于阅读。

## 指令、脚本和资源

智能体技能将可复用的任务指令、可执行脚本和支持资源打包在一起，由智能体按需加载。技能本质上是一个以技能名称命名的文件夹，其中包含一个名为 `SKILL.md` 的 Markdown 文件。该文件通过 frontmatter 中的名称和描述定义技能用途，并介绍技能功能和调用时机。文件夹还可以包含供技能运行的脚本和其他资源。

> [!NOTE]
> 技能不一定需要其他文件或文件夹。Tailspin Toys 的 `quality-checks` 技能只包含 `SKILL.md`，因为它使用项目中已有的命令。

技能可以存放在项目的 `.github/skills` 文件夹中，成为团队共享和复用的存储库资源；也可以存放在用户的技能文件夹 `~/.copilot/skills` 中。

## 查看技能

现在查看 Tailspin Toys 团队创建的 `quality-checks` 技能，它用于运行单元测试、lint 和类型检查。

1. 返回 Codespace。在 Codespaces 编辑器中打开 `.github/skills/quality-checks/SKILL.md`。
2. 阅读文件顶部的 `name` 和 `description`。描述可以帮助 Copilot 了解何时调用技能。
3. 阅读指令，留意它们如何引导 Copilot 执行测试和 lint。
4. 注意技能目前还没有 **Results output formatting** 部分。

## 更改技能前运行技能

可以直接在 Copilot CLI 中调用技能，也可以使用自然语言调用。现在请 Copilot 运行技能中的三项检查。

1. 返回筛选功能对话，并切换到交互模式。
2. 使用以下提示：

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 查看最后生成的报告。

## 自定义报告

希望报告能说明运行了什么、是否成功，以及工具实际报告的结果。现在更新技能，生成这种报告。

1. 重新打开 `.github/skills/quality-checks/SKILL.md`。
2. 在文件末尾添加以下部分：

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. 文件会自动保存。

## 运行更新后的技能

完成更改后，来看看实际效果！Copilot CLI 无需重启对话即可重新加载编辑后的技能。

1. 输入：

   ```plaintext
   /skills reload
   ```

2. 使用与之前**完全相同**的提示：

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 查看最后生成的报告，并与第一次的结果比较。

## 总结和后续步骤

你已自定义并使用了现有智能体技能。本课程中，你：

- 查看了用于单元测试、lint 和类型检查的 `quality-checks` 技能。
- 自定义了技能结果格式。
- 重新加载并运行了技能。

此更改会与筛选功能一起包含在功能 PR 中。接下来让 Copilot 直接与网站交互，[使用 Playwright MCP 服务器][next-lesson]。

## 更多技能示例

以下社区示例仅供参考，不是额外的任务：

- [Agent Skills 规范][skill-spec]
- [贡献工作流：`make-repo-contribution`][contribution-example]
- [需求文档：`prd`][prd-example]
- [图表及打包的导出脚本：`drawio`][drawio-example]
- [浏览器测试：`webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
