---
title: "第 5 课 - 自定义并使用 quality-checks 技能"
description: "探索现有的 quality-checks 技能，自定义其报告格式，并用它验证筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

编写代码不只是写出代码。我们已经手动验证代码是否正常运行，并使用指令文件确保代码符合标准。但测试、lint 和持续集成 (CI) 中的其他环节又该如何处理？

这类任务最适合使用**智能体技能**！技能可以帮助 Copilot 正确执行这些操作。

本课将介绍如何：

- 探索现有的 `quality-checks` 技能。
- 自定义其结果格式。
- 运行技能并审查输出。

## 场景

Tailspin Toys 使用 `quality-checks` 技能运行单元测试、lint 和类型检查。团队希望改进报告，让结果更易于阅读。

## 指令、脚本和资源

智能体技能将可复用的任务指令、可执行脚本和辅助资源打包在一起，供智能体按需加载。技能的核心是一个以技能名称命名的文件夹，其中包含名为 `SKILL.md` 的 Markdown 文件。该文件包含说明技能用途的 `name` 和 `description` 前置内容、技能概述，以及调用技能的指导。文件夹还可以包含供技能调用的脚本和其他资源。

> [!NOTE]
> 技能不一定需要额外文件或文件夹！在本例中，技能会运行 `npm` 命令来执行测试和 lint，因此不需要额外的辅助文件。

技能可以放在项目的 `.github/skills` 文件夹中，作为可由团队共享和复用的存储库资源；也可以放在 Copilot 的根目录中，通常是 `~/.copilot/skills`。

## 探索技能

先探索 Tailspin Toys 团队为运行单元测试、lint 和类型检查创建的 `quality-checks` 技能。

1. 如果尚未打开 **Files** 画布，请在审查面板中选择 **+**，然后选择 **File**。
2. 搜索 `.github/skills/quality-checks/SKILL.md`。
3. 阅读顶部的 `name` 和 `description`，并留意其描述如何帮助 Copilot 判断何时调用技能。
4. 阅读指令，了解它如何引导 Copilot 完成测试和 lint 流程。

## 更改前先运行技能

可以直接使用斜杠 (`/`) 命令调用技能，也可以用自然语言调用。先让 Copilot 运行该技能中的三项检查。

1. 在模式下拉菜单中选择 **Interactive**，确保 Copilot 使用该模式。
2. 使用以下提示调用技能：

    ```plaintext
    Run the quality-checks skill for unit tests, lint, and type checks.
    ```

3. 查看最后生成的报告。

## 自定义报告

现在改进报告，让它说明运行了哪些检查、结果如何，以及工具实际报告了什么。更新技能，让它生成这样的报告。

1. 返回 **Files** 画布。
2. 如果尚未打开，请打开 `.github/skills/quality-checks/SKILL.md`。
3. 在文件末尾添加以下部分：

    ```markdown
    ## Results output formatting

    Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
    ```

文件会自动保存。

## 运行更新后的技能

修改完成后，使用与之前完全相同的提示，查看技能的运行效果。

1. 在模式下拉菜单中选择 **Interactive**，确保 Copilot 使用该模式。
2. 使用以下提示调用技能：

    ```plaintext
    Run the quality-checks skill for unit tests, lint, and type checks.
    ```

3. 查看最后生成的报告。

## 总结和后续步骤

你已自定义并使用现有的智能体技能。本课中，你：

- 探索了用于单元测试、lint 和类型检查的 `quality-checks` 技能。
- 自定义了技能的结果格式。
- 运行了技能并审查其输出。

这项更改会与筛选功能一起包含在功能 PR 中。接下来，你将[通过 Playwright MCP 服务器直接检查网站][next-lesson]。

## 更多技能示例

以下社区示例仅供参考，并非额外任务。采用前请检查它们的先决条件和行为：

- [Agent Skills 规范][skill-spec]。
- [贡献工作流：`make-repo-contribution`][contribution-example]。
- [需求文档：`prd`][prd-example]。
- [图表和捆绑的导出脚本：`drawio`][drawio-example]。
- [浏览器测试：`webapp-testing`][browser-example]。

上游的贡献示例名为 `make-repo-contribution`；旧版 Tailspin 模板使用了不同名称 `make-contribution`。本研讨会不依赖这两个贡献技能中的任何一个。

[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
