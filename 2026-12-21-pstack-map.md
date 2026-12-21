---
title: pstack 技能地图｜按开发阶段选用 Agent Skills
date: 2026-12-21
source: X
url: https://x.com/indie_maker_fox/status/2134815122128527423
type: tweet
tags: [工具, 技术, AI产品]
---

[打开 pstack 交互地图](https://erictechpro.github.io/super-board/pstack/) · [Fox 的推荐帖](https://x.com/indie_maker_fox/status/2134815122128527423)

## 摘要

这张地图按开发阶段组织技能，适合从手头的问题反查该调用什么。每组用 START 标出建议入口，点开节点能看详情。尤其值得注意的是，图中的 Deploy 只覆盖到代码合并，不含上线、回滚和发布后监控。

## 如何用：以修复一个缺陷为例

以下是根据地图组合的示例，并非固定执行顺序。

1. 先用 `how` 弄清代码如何运作，用 `why` 追溯当初这样设计的原因，避免把有意保留的行为改掉。
2. 用 `tdd` 写出能复现故障的失败测试，再改代码让它通过。
3. 用 `blast-radius` 找出还可能受影响的功能，用 `create-verification-skill` 把真实应用里的验证步骤做成可重复运行的检查。
4. 用 `make-pr-easy-to-review` 整理改动供人审查。若用 `babysit` 跟进合并，仍要另外指定谁负责上线和回滚。

## 对 Agent 工作流的启发

给每项技能写清楚三件事：何时调用、完成的证据、下一步交给谁。比如「合并成功」只能证明代码进了目标分支；要说「修复已生效」，还需要在目标环境中复现原操作并核对结果。
