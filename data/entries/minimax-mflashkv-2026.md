---
id: "minimax-mflashkv-2026"
type: "event"
title: "MiniMax 开源 MFlashKV：用国产 SSD 把模型缓存成本降约 99%"
title_en: "MiniMax MFlashKV"
date: "2026-12-08"
importance: 6
categories: [hardware, opensource]
summary: "12 月 8 日，MiniMax 开源 MFlashKV：用国产 SSD 构建分布式 KV 缓存，把模型缓存成本降低约 99%。该方案与其伙伴日公开的异构算力架构（MSA2 稀疏注意力、MFlashKV SSD 分布式缓存、专家拆分部署）相衔接，目标是在 HBM 供应受限时用 SSD 层级扩展上下文缓存、降低长上下文推理成本。"
significance: "KV 缓存是长上下文推理的显存大头：MFlashKV 把缓存下沉到国产 SSD，若能在延迟可接受的前提下把成本降 99%，会显著改变长上下文服务的单位经济性，并降低对 HBM 的依赖。对国产算力生态，这是「用存储换显存」的典型工程路线；但 SSD 带宽/延迟与命中率决定实际收益。"
quote: ""
speaker: ""
occasion: ""
my_comment: "「成本降约 99%」为 MiniMax 口径，需看对比基线（HBM/DRAM/SSD 层级）与延迟指标；开源代码/文档待核。"
tags: [国内, MiniMax, MFlashKV, KV缓存, SSD, 长上下文, 开源]
sources:
  - "https://www.x-techcon.com/article/215888.html"
  - "https://www.minimaxi.com/"
relations:
  - to: "minimax-m4-2026"
    type: "基于"
    note: "M4 异构算力架构中的 SSD KV 缓存组件开源"
needs_review: false
node_kind: concept
added_at: "2026-12-08"
---
