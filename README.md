# engineering-workflow

一个用于 Codex 的中文 Skill。在需求、方案和实施范围确认后，按改动风险组织开发、自审、独立审查、修复和交付。

## 什么时候用

- 局部改动可以由一个 Agent 完成，直接验证用户能观察到的结果。
- 涉及多个入口或异步写入时，从入口查到实际产生业务结果的位置。已有证据足以证明需求得到满足时，可以零代码改动交付。
- 对能稳定复现的缺陷，优先让同一用例在修改前因目标行为错误而失败，在修复后通过，并检查受影响的正常路径。
- 多项需求并行时，按共享文件和依赖分配工作区。交付时给出代码基线、可复核的差异、实际运行结果和待验证项。

## 安装

在终端执行以下命令，将仓库克隆到当前用户的 Codex 技能目录。如果目标已存在，请先核对现有版本。

```sh
git clone https://github.com/iamy1m/engineering-workflow.git "${CODEX_HOME:-$HOME/.codex}/skills/engineering-workflow"
```

打开一个新的 Codex 会话，输入 `$engineering-workflow` 调用。例如：

> $engineering-workflow 已确认把导出文件的标题改为“任务清单”。请从导出入口验证最终文件的标题。允许修改与本地测试，保留差异供我审查。

## 与项目约定配合

项目的 `AGENTS.md` 提供构建方式、业务约定和权限边界。调用此 Skill 后，提交、推送和部署仍以本次授权为准。需要跨会话保存验证证据时，可搭配 [project-progress](https://github.com/iamy1m/project-progress)。

完整流程见 [SKILL.md](SKILL.md)。本项目使用 [MIT License](LICENSE)。
