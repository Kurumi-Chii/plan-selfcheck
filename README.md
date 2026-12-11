# plan-selfcheck · 方案自检

[中文](#中文) · [English](#english)

## 中文

一个 Codex Skill，用于在交付具体建议之前核查方案。它也适用于讨论中的理论设计。

- 检查决定方案成败的事实、前提和步骤，确认它们适用于当前环境。
- 从可能的失败点反查方案，修正有问题的结论或步骤，再复查受影响的部分。
- 按后果决定验证深度。关键条件仍未知时，提供可撤回的验证步骤，或询问足以改变决策的信息。

### 安装与使用

将文件保存到名为 `plan-selfcheck` 的目录，再把该目录放到 `~/.agents/skills/` 下供当前用户使用，或放到代码仓库的 `.agents/skills/` 下供该项目使用。安装后，`plan-selfcheck` 目录应直接包含 `SKILL.md`。 [Codex 技能官方文档](https://learn.chatgpt.com/zh-Hans/docs/build-skills)

在 Codex 中输入 `$plan-selfcheck`，再附上要讨论的问题。例如：

```text
$plan-selfcheck 我想定期整理一个由同步工具维护的目录。先给出一套方案，说明如何验证结果以及如何撤回。
```

### 许可证

本项目使用 [MIT 许可证](LICENSE)。

## English

A Codex skill that reviews concrete proposals before delivering them, including design proposals under discussion.

- Check whether the facts, assumptions, and steps that determine the outcome apply to the current environment.
- Look for likely failure points, revise flawed conclusions or steps, and recheck the affected parts of the plan.
- Decide how much to verify based on the consequences of getting it wrong. When a critical condition is unknown, propose a reversible way to check it or ask for the information that would change the decision.

### Install and use

Save the files in a directory named `plan-selfcheck`. Place it under `~/.agents/skills/` for your user account or under `.agents/skills/` in a repository for project use. `SKILL.md` should be directly inside the `plan-selfcheck` directory. [Codex skills documentation](https://developers.openai.com/codex/skills)

In Codex, enter `$plan-selfcheck` followed by your request. For example:

```text
$plan-selfcheck I want to organize a directory that a sync tool maintains. Propose a plan and explain how to verify and undo the changes.
```

### License

This project is released under the [MIT License](LICENSE).
