---
name: project-rule-chain-init-work
description: "为通用工作项目初始化 Agent 规则链路。创建或合并 `.agent-rules/` 四层目录（rules/mechanisms/work-plans/handoffs），生成 Claude、Codex 等桥接入口。不要用它编写业务规则、梳理机制、维护计划、处理交接或编写具体技能内容。"
---

# 通用工作规则链路初始化

本技能面向非研发类工作项目，唯一能力是初始化 `.agent-rules/` 规则链路骨架。

它只负责铺设目录和桥接入口，不负责编写业务规则、机制、计划、交接或技能正文。

## 核心目录

- `rules/`：长期执行规则。
- `mechanisms/`:现状机制说明。
- `work-plans/`:工作计划与推进事项。
- `handoffs/`:跨会话交接摘要。
- `skills/`:项目专用技能。
- `docs/`:参考资料。

## 初始化流程

1. 确认项目根目录。
2. 复制 `templates/agent-rules/` 到根目录 `.agent-rules/`。
3. 生成 `AGENTS.md` 与 `CLAUDE.md` 桥接入口。
4. 替换 `{{PROJECT_NAME}}`、`{{SKILL_VERSION}}`、`{{INIT_DATE}}`。
5. 检查四层目录与 README 是否齐全。

## 边界

- 不编写业务规则。
- 不维护具体工作计划。
- 不创建业务文档正文。
- 不把一次性结论写成技能。
