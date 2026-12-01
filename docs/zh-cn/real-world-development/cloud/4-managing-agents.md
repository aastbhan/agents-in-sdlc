---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-12-01
---

在前几次练习中，你请 Copilot 云智能体处理了三个不同任务，以改进用户体验并添加功能。云智能体以异步、自主的方式工作，但监控这些任务仍然很重要。

可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制面板中，可以查看所有拥有未关闭拉取请求 (PR) 的智能体任务，查看它执行的操作，甚至引导正在进行的会话。

本课程将介绍如何：

- 使用智能体页面监控云智能体任务。
- 引导正在进行的会话，请求添加其他功能。

## 场景

将任务分配给智能体创建高对比度模式后，团队意识到也可以同时添加浅色模式。既然已经开始更新网站样式并添加切换功能，就适合一并实现浅色模式。现在需要引导智能体，确保它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。你应该能看到分配给 Copilot 的任务，包括：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的各项步骤。

> [!NOTE]
> 具体步骤会根据 Copilot 当前的工作状态和采用的方法而变化。

4. 留意右侧显示的拉取请求 (PR) 面板，其中可以查看 PR 和更改的文件，以便进一步监控。

## 引导云智能体

你已查看正在进行的任务。现在请 Copilot 在实现高对比度模式时，也添加浅色模式切换功能。

1. 选择与添加高对比度模式相关的会话。确切标题会因 Copilot 采用的名称和当前工作状态而异。

    ![控制面板中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始执行任务。看到类似下面的消息时，就说明已开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面上的云智能体任务截图，突出显示 Steer active session while copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认提示并将它纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务！收到消息时，它会先完成当前步骤，然后将新请求加入工作流程。

与之前一样，这需要几分钟。这段时间可以稍作停顿，回顾目前学到和探索的内容。

## 总结和后续步骤

本课程介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心控制面板。通过此页面，可以跟踪所有正在进行和已完成的任务、审查智能体正在执行的工作，也可以重定向正在运行的任务以调整范围或提供更多指导。

本课程介绍了以下概念：

- 使用控制面板和智能体页面监控云智能体任务。
- 重定向正在进行的会话，请求添加其他功能。

Copilot 正在完成无障碍功能。接下来将[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
