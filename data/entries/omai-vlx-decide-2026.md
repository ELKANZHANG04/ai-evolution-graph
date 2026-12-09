---
id: "omai-vlx-decide-2026"
type: "event"
title: "OmAI 发布 VLX-Decide：端侧决策延迟 97ms，MADI 85.9 登顶"
title_en: "OmAI VLX-Decide"
date: "2026-12-08"
importance: 6
categories: [model, agent, hardware]
summary: "12 月 8 日，OmAI 联汇发布端侧原生多模态决策模型 VLX-Decide（27B）：采用「直接打分」机制，单次计算输出最优解，把端侧决策延迟从 2000ms 以上压到 97ms；用 MoR（混合决策）做全局指令与局部细节双重校验，克服相似选项的顺序干扰，并依托 RSI 闭环持续进化。官方称在跨数字/物理环境的 MADI 基准以 85.9 分登顶，领先 Gemini 3.8 Flash（70.4）与 Jev 1.14（64.8）；在 Decision Index 文本公开指数以 75.1 超过 Karpo Decision 31B（75.0）。"
significance: "物理 AI 的瓶颈从「看懂」转向「几百毫秒内做对决策」：VLX-Decide 用直接打分替代逐字生成，把端侧延迟压到 97ms，补齐了 VLX 从感知/定位到决策/行动的闭环。若 27B 模型能在无人机/机器人端侧稳定运行，物理 AI 的实时性会大幅提升；但基准分数与真实端侧功耗/算力需实测。"
quote: ""
speaker: ""
occasion: ""
my_comment: "MADI 85.9、97ms 为公司口径；27B 在端侧的功耗/内存与长尾场景可靠性未披露。"
tags: [国内, OmAI, VLX-Decide, 端侧AI, 物理AI, 决策模型]
sources:
  - "https://www.qbitai.com/2026/12/515914.html"
  - "https://www.omai.ai/"
relations:
  - to: "karpo-decision-31b-2026"
    type: "竞争"
    note: "Agent 决策模型的端侧/物理世界竞争"
needs_review: false
node_kind: model
added_at: "2026-12-09"
---
