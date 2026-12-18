---
name: superpowers
description: "写码方法论总入口（obra/superpowers，MIT，GitHub 337k star 的 agentic skills framework）。当任务涉及「想清楚要做什么 / 写计划 / 写测试先行 / 红绿循环 / 系统化排错 / 派并行子代理 / 开工前拉 worktree / 收尾合并分支 / 要代码评审 / 收评审意见 / 交付前验证 / 写新 skill」时，先读本文件，再按路由表读对应子 SKILL.md 原文并照做。纯咨询、纯查数据、纯排版审美（那走 ui-ux-pro-max）不必用。"
license: MIT
---

# Superpowers（写码方法论）

上游：`obra/superpowers`（MIT）。本目录是它的 skills 子树原样入库 + 这一个路由入口：
之所以做成「一个入口 + 子目录原文」，是为了避免在技能目录里平铺 15 个条目，同时保证每条子技能都按上游原文执行、不被摘要。

## 何时用 / 何时不用

- 用：要设计一个改动、要写实现计划、要写测试、要修 bug、要并行派单、要评审别人（或子代理）的代码、要在交付前做验证、要新建 skill。
- 不用：只是问概念、只是查资料、只是做视觉/排版决策（视觉走 `ui-ux-pro-max` 技能）。

## 硬规则

1. 命中即读：先 `Read` 对应 `skills/<name>/SKILL.md` 全文，再动手；不许凭记忆复述其要点。
2. 子代理不看本文件：给子代理派单时，把它要用的那条子技能的**原文关键段**摘进 `subtask`，或把绝对路径给它，让它自己 `Read`。
3. 与本地铁律冲突时以本地铁律为准（本项目：禁本地编译、只走云端 CI、进度只报 HEAD sha + CI 绿红、回复不用表格）。

## 路由表（任务 → 子技能目录）

| 你在做什么 | 读这个 |
|---|---|
| 需求还没成形，先问清「到底要做什么、验收是什么」 | `skills/brainstorming/SKILL.md` |
| 把方案写成可被「没上下文的强工程师」执行的分步计划 | `skills/writing-plans/SKILL.md` |
| 按计划一步步执行、边做边记录 | `skills/executing-plans/SKILL.md` |
| 要写码了（新功能或修 bug），先写测试、看它红、再写最小实现 | `skills/test-driven-development/SKILL.md` |
| 现象说不清、修了两轮还没好：用假设-证据-最小复现的系统化排错 | `skills/systematic-debugging/SKILL.md` |
| 一次要修多个互不相关的失败/子系统：一域一代理并行 | `skills/dispatching-parallel-agents/SKILL.md` |
| 让子代理按任务清单串行推进、每步review再继续 | `skills/subagent-driven-development/SKILL.md` |
| 要在隔离分支/worktree 上开工，避免动到主工作树 | `skills/using-git-worktrees/SKILL.md` |
| 写完了要请人（或验收代理）审一遍代码 | `skills/requesting-code-review/SKILL.md` |
| 收到评审意见，怎么判断、怎么改、怎么不盲从 | `skills/receiving-code-review/SKILL.md` |
| 宣布「做完了」之前，必须做的验证清单 | `skills/verification-before-completion/SKILL.md` |
| 分支收尾：清理、合并、删分支、交接 | `skills/finishing-a-development-branch/SKILL.md` |
| 想把一套流程固化成新技能 | `skills/writing-skills/SKILL.md` |
| 想看这套体系的全局规则与技能优先级 | `skills/using-superpowers/SKILL.md` |
| 上游自检/自诊工具说明 | `skills/diagnosing-superpowers/SKILL.md` |

## 这套体系的核心循环（简述，细节一律回原文）

1. 先问清目标与验收 → 2. 写成计划（含每步的验证方式）→ 3. 测试先行、红→绿→重构 → 4. 独立任务并派 → 5. 每步交付前按验证清单自检 → 6. 请独立方评审、按证据收意见 → 7. 收尾合并。

## 本项目落地约定（覆盖上游默认做法的部分）

- 上游默认「本地跑测试看红绿」；本项目禁本地编译，红绿以云端 CI（编译快车道 `compile-gate.yml` + Verify + Screenshot 三车道）为准，先推 `wip/<单名>` 拿编译结论再进 main。
- 上游默认「一个代理一口气做完」；本项目并发上限 5，超了必须排队或复用 idle 代理。
- 上游的评审者是同会话代理；本项目要求验收由独立代理做，判低则换代理、废代码、重做、再交验收，禁自评代验收。
- 上游 `using-superpowers` 里「每次对话开始都要调用技能」在本项目收敛为「命中路由表才读」，避免无谓加载。
