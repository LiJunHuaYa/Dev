---
name: poteto-mode
description: Use when the user explicitly requests poteto-mode, potato-mode, PStack or 土豆模式 for evidence-based engineering, debugging, refactoring, performance work or PR verification.
---

# Poteto mode · Codex 中文适配

从当前仓库和用户目标确定验收条件。先查看工作区状态、相关实现、项目约定和测试命令。使用已有检出目录。选择下面最具体的流程，复杂任务可组合。各流程的 Codex 步骤见对应链接。

## 执行约定

- 默认在当前会话完成。使用实际可用的文件、终端、测试及界面工具。只有获得授权且工具可用时才委派。自己复查最终差异，区分自查和独立评审。
- 每次变更应有需求或观测支持。优先复用已有实现，删除自己添加且已被证伪的尝试。保留用户修改。
- 只读请求保持只读。技能调用本身不授权提交、推送、创建 PR、合并、部署、删除或对外发消息。遵循用户范围与平台权限。
- 缺少运行条件时，继续可独立完成的检查，记录阻塞和替代证据。不要假设后台任务会跨会话运行。
- 结束前检查差异和新增文件。用用户语言简述结果、关键证据、测试与限制。零测试、跳过和未运行分别注明。

## 工作流

- [只读调查](references/investigation.md)
- [修复缺陷](references/bug-fix.md)
- [功能开发](references/feature.md)
- [重构](references/refactoring.md)
- [性能问题](references/perf-issue.md)
- [指标优化](references/hillclimb.md)
- [运行时诊断](references/runtime-forensics.md)
- [分析采样文件](references/trace-forensics.md)
- [原型](references/prototype.md)
- [界面对齐](references/visual-parity.md)
- [编写技能](references/authoring-a-skill.md)
- [评估提示词](references/eval.md)
- [跟进PR](references/babysit.md)
- [交付](references/shipping.md)
- [自主执行](references/autonomous-run.md)
- [全流程交付](references/autopilot-full.md)
- [验证PR栈](references/autopilot-stack.md)
- [分阶段规划](references/multi-phase-plan.md)
- [创建PR](references/opening-a-pr.md)
- [安全暂停](references/pause-safely.md)
- [恢复任务](references/session-pickup.md)
- [清理工作树](references/worktree-cleanup.md)
