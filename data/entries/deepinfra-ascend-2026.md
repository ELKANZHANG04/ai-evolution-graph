---
id: "deepinfra-ascend-2026"
type: "event"
title: "DeepSeek 开源 DeepInfer 昇腾生产推理代码：V4.1-Flash 跑在昇腾 950"
title_en: "DeepSeek DeepInfer Ascend Production Code"
date: "2026-12-01"
importance: 6
categories: [hardware, opensource, model]
summary: "12 月 1 日，DeepSeek 开源 DeepInfer 在华为昇腾平台上的生产级推理代码：仓库当天提交 259 个文件，系统优化核心算子、通信与内存管理、推理流程与任务调度，并更新依赖/部署文档。需要区分：DeepInfer 框架本身 2026 年 10 月 20 日已以 Apache 2.0 全面开源（兼容 NVIDIA 与昇腾）；本次是昇腾 950 生产路径的集中更新。当前版本只支持 DeepSeek-V4.1-Flash、提供离线推理；分布式 KV Cache、Prefill/Decode 分离编排、跨副本负载均衡等完整线上组件尚未全部公开。官方披露昇腾 950 实测：平均输入 98.44K token 下 P50 首字时延 277ms、P90 459ms、单流输出 137.9 token/s；按闲时价格折算约 118 元/加速器小时（不是利润）。"
significance: "国产算力第一次在前沿模型推理上接受「真实业务服务质量 + 商业经济性」双检验：DeepInfer 的生产代码证明昇腾 950 能承接 V4.1-Flash 的大规模流量，而不只是离线跑分。它也为国产芯片提供了可借鉴的推理栈工程经验；但「离线推理 + 单模型 + 部分组件未开源」说明离完整可复制的线上服务还有距离。"
quote: ""
speaker: ""
occasion: ""
my_comment: "「开源昇腾推理框架」说法不准确：框架 10 月已开源，12/1 是昇腾生产路径更新；118 元是闲时收入折算，不是利润。"
tags: [国内, DeepSeek, DeepInfer, 华为昇腾, 推理框架, 国产算力]
sources:
  - "https://www.ncsti.gov.cn/kjdt/kjrd/rgzn_kjrd/202612/t20261203_267135.html"
  - "https://news.iresearch.cn/content/202612/575490.shtml"
  - "https://news.iheima.com/article-404945.html"
  - "https://pandaily.com/deepseek-deepinfer-ascend-950-inference-runtime-update"
  - "https://github.com/deepseek-ai/DeepInfer"
relations:
  - to: "bis-remote-chip-rule-2026"
    type: "竞争"
    note: "国产算力替代/远程算力管制的产业背景"
needs_review: false
node_kind: concept
added_at: "2026-12-06"
---
