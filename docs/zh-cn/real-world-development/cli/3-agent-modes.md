---
title: "课程 3 - 智能体模式：计划和自动驾驶"
description: "使用计划模式确定方案，使用自动驾驶模式根据议题构建筛选功能，再通过交互模式审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-12-01
---

我们先为项目添加了一项小功能。更大的更改则需要更完善的流程。GitHub Copilot CLI 可以融入组织现有的工作流，帮助我们用正确的方式构建正确的内容。本课程将开启一系列课程，带你体验典型的智能体驱动开发流程：从议题开始构建功能，确保代码有效、功能符合预期，最终成功合并到项目中。

> [!NOTE]
> 后续课程会继续使用同一对话和分支。通常，不同文件类型的工作会使用不同分支或拉取请求；这里为聚焦核心概念，采用了简化流程。

本课程将介绍如何：

- 从 GitHub 议题启动新的 Copilot 对话。
- 在计划模式中定义需求。
- 使用自动驾驶模式实现新功能。
- 审查代码。
- 通过转发的浏览器手动验证功能。

继续完成此功能时，你还会更新存储库说明、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体，并打开功能拉取请求。

## 场景

Tailspin Toys 的目录不断扩大，访客需要按类别和发行商筛选游戏。待办议题描述了这项功能，但在开始编码前，需要先商定类别组合等细节。你将使用计划模式确定这些决策，再授权自动驾驶模式在明确范围内实现功能。

## 背景

将 AI 编码智能体引入开发流程，并不会改变基本原则。事实上，这些原则变得更加重要！大多数开发者遵循的流程大致如下：

1. 从描述需求的已提交议题开始。
2. 制定构建方案。
3. 构建并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求 (PR)。
7. 代码通过审查且持续集成流程成功后，合并代码。

> [!NOTE]
> 具体流程因团队和组织而异，但大多数流程都与上述做法类似。

遵循这种标准方法，可以确保 AI 生成的代码满足需求，并像手写代码一样经过审查。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在不同模式间切换：

- **交互模式**：你与智能体协作。智能体提出更改建议，并等待你的输入后再继续。
- **计划模式**：智能体先制定计划，在此模式下不能编辑项目文件。
- **自动驾驶模式**：智能体自主工作——编写代码、运行测试并反复迭代，直至任务完成。

先使用计划模式，审查计划，然后使用自动驾驶模式实现计划。

## 从议题开始

开始筛选功能前，返回 Codespace 并确认存储库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请重新启动。
2. 确认星级评分拉取请求已合并。
3. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选功能创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd> 打开 **Issues** 选项卡。
7. 按 <kbd>A</kbd> 显示所有议题。
8. 使用方向键选中标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd> 将议题添加到提示中，然后返回 **Session** 选项卡。

请注意，提示现在以 `#7`（或类似编号）开头。`#` 可将 GitHub 议题或拉取请求 (PR) 加入上下文。

## 规划筛选功能

规划能让你在交给 Copilot 实施前，先确定功能或任务的实现方法。处理复杂任务时，花时间规划总是值得的。现在切换到计划模式，请 Copilot 制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到计划模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的议题引用后输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会开始制定计划：先探索项目，再确定最佳方案。

3. Copilot 可能会询问筛选功能应如何工作。根据自己的偏好回答，没有唯一正确答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 浏览计划内容。
6. 如果计划中的任何部分不符合你的决定，请让 Copilot 修改。

## 批准自动驾驶模式

计划已经制定并审查完毕，现在开始实现。让 Copilot 使用自动驾驶模式执行工作。

自动驾驶模式允许 Copilot 反复处理问题，直至认为任务已完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或你所用版本中类似的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 查看 Copilot 如何按照计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准后可能会立即开始实现，因此请先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为已完成。

## 审查并验证实现

代码生成后，和其他代码一样，必须在合并前审查。现在检查代码并运行网站，确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 进入交互模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`，检查筛选功能的实现和测试。
3. 根据议题和规划时做出的决定检查结果。
4. 审查代码后，按 <kbd>Esc</kbd> 退出差异视图。
5. 检查项目检查结果，并要求 Copilot 解决任何失败项。

## 体验新功能

代码看起来没问题——它真的能运行吗？像之前一样启动应用，然后通过 Codespaces 转发的端口打开网站。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试按类别筛选、按发行商筛选，以及计划中商定的组合。
4. 确认重置和无结果时的行为符合议题要求和你的决定。
5. 返回 Codespace，并请 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

你已使用不同的对话模式构建并审查功能。本课程中，你：

- 从 GitHub 议题启动了新的 Copilot 对话。
- 在计划模式中定义了需求。
- 使用自动驾驶模式实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来将进一步了解代码生成，确保代码符合文档化的实践要求：[使用自定义说明][next-lesson]。

## 资源

- [GitHub Copilot CLI 中的自动驾驶模式][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
