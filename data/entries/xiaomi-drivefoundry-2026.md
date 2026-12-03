---
id: "xiaomi-drivefoundry-2026"
type: "event"
title: "小米发布 DriveFoundry 技术报告：五项任务共享一套自驾大模型骨干"
title_en: "Xiaomi DriveFoundry"
date: "2026-12-02"
importance: 5
categories: [model, hardware]
summary: "12 月 2 日，小米汽车自驾团队发布 DriveFoundry 技术报告。报告把一次驾驶决策的损失拆成「模型没提出足够好的走法」与「好走法已在候选里但选错」两部分，并让感知、因果分析、动作规划、世界预测、价值评估五项任务共享同一套大模型骨干参数（Xiaomi-Drive-o1），各任务通过自己的查询/适配器/输出头处理不同输入输出；报告还讨论车上何时该把算力用于补充场景证据、重新规划或核查轨迹后果。"
significance: "自驾大模型的竞争进入「训练目标与算力分配」的细活：小米用共享骨干 + 多任务联合训练，试图让因果分析等慢思考的收益迁移到快速规划；同时把「生成候选 vs 选择候选」的错误拆开，直接指导数据回收与算力调度。它代表中国车企从端到端堆数据，转向更系统的自驾基础模型工程。"
quote: ""
speaker: ""
occasion: ""
my_comment: "技术报告不等于量产效果；共享骨干的实际车上延迟、接管率与安全收益需看后续数据。"
tags: [国内, 小米汽车, DriveFoundry, 自动驾驶, 世界模型, VLA]
sources:
  - "https://www.qbitai.com/2026/12/514239.html"
  - "https://www.xiaomiev.com/"
relations: []
needs_review: false
node_kind: paper
added_at: "2026-12-03"
---
