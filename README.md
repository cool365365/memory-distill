# memory-distill — 长期记忆蒸馏（WorkBuddy 版）

把流水层 / 会话历史里的**稳定事实**蒸馏到长期记忆，像从一整锅会话里蒸馏出几滴精华。用户说「沉淀一下」「把这阶段的东西记下来」「让下次会话能接上」时触发。

它不是 handover，也不是普通总结：distill 写的是**长期记忆**，不只是会话快照。

## 关于本技能家族

本 skill 属于「会话收束与知识沉淀」能力族，共两件，专为 **WorkBuddy** 设计（依赖其 `.workbuddy/memory/` 记忆体系与每日自动流水 daily log）：

| 成员 | 时机 | 分工 |
|---|---|---|
| [session-handover](https://github.com/cool365365/session-handover) | 会话结束前 | 判断是否先沉淀，再生成 `.agent/SESSION_HANDOVER.md` 会话快照 |
| memory-distill（本包） | 阶段性沉淀 | 把稳定事实蒸馏进项目级 / 用户级 MEMORY.md |

典型完整工作流：收束时 session-handover 判断是否需要 distill → 本包按事实类型路由合并写入 MEMORY.md。单独使用也成立（对 agent 说「沉淀一下」即触发）。

> **不使用 WorkBuddy？** 请改用通用版三件套 [opsx-worklog](https://github.com/cool365365/opsx-worklog) + [opsx-tidyup](https://github.com/cool365365/opsx-tidyup) + [opsx-handover](https://github.com/cool365365/opsx-handover)，它们把稳定事实同步到平台无关的项目文档体系。

## 它管理什么

| 层级 | 文件 | 维护方 |
|---|---|---|
| 流水 | `.workbuddy/memory/YYYY-MM-DD.md` | 系统（append-only，本 skill 不清理不改写） |
| 长期（项目） | `.workbuddy/memory/MEMORY.md` | 本 skill |
| 长期（跨项目） | `~/.workbuddy/MEMORY.md` | 本 skill |

## 写入原则

- **合并优于追加**：更新旧条目，不平行制造重复版本；
- **删除优于保留**：过期计划、推翻方向、临时上下文应删或压缩；
- **精确优于冗长**：一句话只说清一件事；
- 绝对时间（`YYYY-MM-DD`），不用「今天」「最近」。

## 安装

把这句话发给你的 Agent（如 workbuddy / codex / claude code / zcode 等等）即可：

```text
请安装这个 skill：https://github.com/cool365365/memory-distill
```

## 建议配套安装

[session-handover](https://github.com/cool365365/session-handover)，与本包构成完整收束工作流：

```text
请安装这个 skill：https://github.com/cool365365/session-handover
```

## 使用

对话中说「整理下长期记忆」「这阶段做完了，沉淀一下」等即可触发；也可由 session-handover 在收束流程中自动调用。

## 目录结构

```text
memory-distill/
├── SKILL.md
└── references/
    ├── routing.md      # 事实类型 → 目标文件的路由规则
    └── checklist.md    # 自检清单
```

## License

MIT
