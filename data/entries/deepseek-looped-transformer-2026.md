---
id: "deepseek-looped-transformer-2026"
type: "event"
title: "DeepSeek V4.1-Flash 被改成循环 Transformer：KV 占用降至 1/36.8"
title_en: "DeepSeek Looped Transformer Research"
date: "2026-12-05"
importance: 6
categories: [model, hardware]
summary: "12 月 5 日，加州大学圣迭戈分校、清华大学、南京大学等机构发布研究：把 DeepSeek V4.1-Flash 编码器的 18 层圈成一个循环块，用同一组权重连续跑 8 轮（Looped Transformer）；配合新的缓存方案，每个 Token 的全局 KV 占用降至传统方案的 1/36.8。实测在 4 张 GB200 上，传统逐层逐轮缓存连 1 个 128K 请求都放不下，新方法可同时装下 38 个。"
significance: "循环 Transformer 从「小模型实验」走向「3T 级生产模型改造」：同一组权重反复计算，等于用时间换深度，同时把 KV 缓存压到 1/36.8，直接提升长上下文并发能力。若能在不损失质量的前提下推广，它会显著降低长上下文推理的显存成本，对国产/全球推理集群都有意义。"
quote: ""
speaker: ""
occasion: ""
my_comment: "「KV 1/36.8」「38 个 128K 请求」是特定模型/硬件/缓存方案的结果；循环 8 轮的质量损失与训练成本未在摘要中体现。"
tags: [国内, DeepSeek, 循环Transformer, KV缓存, 长上下文, 推理]
sources:
  - "https://www.qbitai.com/2026/12/515552.html"
  - "https://arxiv.org/"
relations: []
needs_review: false
node_kind: paper
added_at: "2026-12-06"
---
