---
id: "deepseek-v4-1-flash-1214-2026"
type: "event"
title: "DeepSeek 发布 V4.1-Flash-1214：英伟达+昇腾 950DT 联合训练，CUA/长程 Agent 升级"
title_en: "DeepSeek-V4.1-Flash-1214"
date: "2026-12-14"
importance: 7
categories: [model, agent, opensource]
summary: "12 月 14 日，DeepSeek 发布 V4.1-Flash-1214：通过英伟达 GPU 与华为昇腾 950DT 联合训练，网页端、App 与 API 同步切换，API 调用方式与价格不变（仍用 deepseek-flash），模型权重在 Hugging Face/ModelScope 开源。官方称相比 1017 版本显著提升：Terminal Bench 4.1 61.1、Terminal Bench Science 0.1 46.5、SWE-sweep 13.1、OSWorld V2.1 83.3、THU-ResearchMath 65.7（65 道研究级数学私有测试集）。重点强化 CUA（自主操作电脑）与长程复杂任务：可在 DeepSeek Harness 0.3.0-rc2、Codex、Claude Code、OpenCode 等框架调用，适配 DSH CUA/Trycua/Codex CUA；借助并行工具调用减少等待、缩短端到端耗时；新增 3D 建模/GLSL 与 RSI 基础设施、昇腾算子编写能力；API 还开放联网搜索、文件输入、链接阅读、语音等能力。"
significance: "DeepSeek 把「前沿 Flash」的迭代与国产算力绑定：V4.1-Flash-1214 由英伟达 + 昇腾 950DT 联合训练，并继续开源权重、维持 API 价格，意味着国产芯片开始参与前沿模型的训练闭环而不只是推理。CUA + 长程 Agent + 并行工具调用的升级，则把竞争焦点从「答题」转向「替用户把电脑上的事做完」。官方也承认整体仍与海外顶尖模型有差距。"
quote: ""
speaker: ""
occasion: ""
my_comment: "基准为 DeepSeek 官方/内部评测，coding agent 分数在 Claude Code 框架下测得，不能直接与不同 harness 的榜单横比；CUA 需要 Agent 框架与权限。"
tags: [国内, DeepSeek, V4.1Flash, "1214", 昇腾950DT, CUA, 开源]
sources:
  - "https://api-docs.deepseek.com/zh-cn/updates/"
  - "https://www.ithome.com/1/041/764.htm"
  - "https://ai.cnmo.com/news/824550.html"
  - "https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214"
relations:
  - to: "deepseek-app-api-2026"
    type: "基于"
    note: "DeepSeek API/App 能力栈接入新 Flash 模型"
needs_review: false
node_kind: model
added_at: "2026-12-14"
---
