---
id: "msra-freehand-2026"
type: "event"
title: "MSRA 开源 Freehand Agent Harness：一个 bash 跑赢御三家官方框架"
title_en: "MSRA Freehand Agent Harness"
date: "2026-12-06"
importance: 6
categories: [agent, opensource]
summary: "12 月 6 日，微软亚洲研究院（MSRA）联合西安交大、浙大、复旦发布开源 Agent Harness「Freehand」：去掉几千词系统提示词、几十个预设工具和固定阈值上下文压缩，只保留约 200 词运行说明、一个可自设超时的 bash 工具、一份模型可自行编辑的本地记忆文件，以及每轮一行开销仪表盘。在 5 大领域基准、GPT-6 Astra/Claude Opus 5.5/Gemini 4 Carbon 三大模型上，Freehand 平均得分比 Codex/Claude Code/Gemini CLI 官方 Harness 高 5.1%，单任务平均成本低 49%，同机复测速度最快。"
significance: "Agent Harness 的设计哲学被反过来：不是给模型加更多脚手架，而是把工具压到最少、把控制权交给模型。Freehand 用 bash + 可编辑记忆 + 成本仪表盘，证明「少即是多」在跨模型 Agent 上可同时提升效果、降低成本与延迟；它也会迫使官方 Harness 重新思考系统提示词与工具预设的价值。"
quote: ""
speaker: ""
occasion: ""
my_comment: "5.1%/49% 为论文评测口径；bash-only 方案对安全隔离、权限控制的要求更高，实际生产需额外沙箱。"
tags: [国内, MSRA, Freehand, AgentHarness, bash, 开源]
sources:
  - "https://www.qbitai.com/2026/12/515599.html"
  - "https://github.com/microsoft"
relations:
  - to: "deepseek-super-agent-2026"
    type: "竞争"
    note: "Agent Harness/运行框架的极简路线竞争"
needs_review: false
node_kind: paper
added_at: "2026-12-06"
---
