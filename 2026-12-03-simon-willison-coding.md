---
title: "编程已经被解决了，接下来我们干什么？｜Simon Willison 访谈笔记"
date: 2026-12-03
source: 微信公众号 / 深思圈
url: https://mp.weixin.qq.com/s/HehNzAB10K-meIgukOMrAQ
type: article
tags: [AI, Agent, 方法论]
---

## 摘要

深思圈转述了 Simon Willison 在 Lenny’s Podcast 的访谈：当 AI 承担大部分代码生成，人的工作没有消失，而是转向选题、拆解、验收和权衡。他自述过去半年约 98% 的代码由 AI 写成；这是个人经验，不是行业生产率指标。开发成本下降也让分发和留存更重要，但不意味着技术护城河归零。安全部分最值得留意的是：写出补丁和让补丁真正部署到设备上，是两个问题。

## 阅读笔记

- **能持续试错，比一次写对更关键。** 文章用定位间歇蜂鸣的案例说明：明确目标、可用工具和可测结果，比要求模型一次交付完整方案更有效。
- **执行更省力，不代表判断更省力。** Willison 用骑车作比：工具让人骑得更快，但一天里连续要做的高负荷判断也更多。并行开工之前，先给每项任务写清验收条件，并给人工审查留时间。
- **软件做出来，不等于有人持续用。** 原型便宜后，尽早验证谁会用、如何触达、为什么会回来，比囤更多原型更有价值。
- **修复要看上线，而不只是补丁。** 对防守团队，发布、更新覆盖率和旧设备淘汰仍是验收的一部分。让 Agent 接触外部内容时，也应把最小权限和人工确认作为独立控制，而不是寄希望于模型自行辨别所有指令。

## 来源

- [微信公众号原文（深思圈）](https://mp.weixin.qq.com/s/HehNzAB10K-meIgukOMrAQ)
- [Lenny’s Podcast 原访谈](https://www.lennysnewsletter.com/p/coding-is-solvednow-what-do-we-do)
- [Simon Willison：过去十二个月的三个模型拐点](https://simonwillison.net/2026/Nov/24/llm-inflection-points/)
