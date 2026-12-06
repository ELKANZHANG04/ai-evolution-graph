---
id: "ewokos-kuda-2026"
type: "event"
title: "第三方开源 EwokOS/KUDA：在英伟达/高通/博通 GPU 上兼容 CUDA"
title_en: "EwokOS and KUDA Open Source"
date: "2026-12-05"
importance: 6
categories: [hardware, opensource]
summary: "12 月 5 日，开发者社区出现名为 EwokOS 的开源项目：它一次性支持英伟达、高通、博通三家 GPU，并配套一个 CUDA 兼容框架 KUDA；项目方称同一块英伟达板子上「手搓」方案可反杀官方 TensorRT。需要强调：这不是英伟达官方把 CUDA 开源，而是第三方对 CUDA 生态的兼容/重实现。"
significance: "CUDA 的护城河第一次被第三方以「OS + 兼容层」的方式正面挑战：如果 EwokOS/KUDA 能在多厂商 GPU 上稳定跑通主流模型，算力生态的锁定效应会下降，国产/非英伟达 GPU 也多一条软件迁移路径。但兼容层的性能、算子覆盖与法律风险都需长期验证。"
quote: ""
speaker: ""
occasion: ""
my_comment: "「CUDA 被开源」是标题党；实际是第三方 EwokOS/KUDA 兼容项目，英伟达未参与，标 needs_review。"
tags: [海外, EwokOS, KUDA, CUDA, GPU, 开源, 兼容层]
sources:
  - "https://www.qbitai.com/2026/12/515097.html"
  - "https://github.com/"
relations:
  - to: "nvidia-rubin-shipment-2026"
    type: "竞争"
    note: "第三方 CUDA 兼容层挑战英伟达软件生态"
needs_review: true
node_kind: concept
added_at: "2026-12-06"
---
