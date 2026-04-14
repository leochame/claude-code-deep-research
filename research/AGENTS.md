# 研究工作区说明

## 总体概述

这个工作区只研究 Claude Code agent 的具体功能特性是怎么实现的。

这里的“研究”不是源码阅读，也不是泛泛的架构综述，而是基于仓库证据给出技术实现方案说明。

源码在这里是证据来源，不是文章结构本身。研究输出应当回答“这个机制在当前仓库里是如何实现的”，并让开发者把它理解为可复用的设计方案。

## 工作共识

- 这里的正式产物应当是技术方案类型的文章，而不是源码阅读文章。
- 研究的核心问题始终是“当前仓库里这件事到底是怎么实现的”，而不是“作者是怎么一路读代码的”。
- 正式文章、证据文档和评审结论应当分别沉淀在各自的位置，不要混写。
- 旧文会被持续重跑、重写和收紧；这个工作区不是一次性产出后就结束。

## 使用说明

如果要理解这个工作区怎么运作、文章怎么写、评审怎么做，请优先查看下面三份规范文档。

## 当前轮次守则

1. `runs/current/` 是唯一合法的当前轮次通信区。
2. 当前轮次状态与全局状态必须分开：
- `research/runs/current/state.md` 只表示当前轮次
- `research/STATE.md` 负责记录整个工作区的全局进展
3. 当没有新 topic 时，coordinator 不应让槽位长期停在 `pending/blocked`，而应从既有正式文章中挑选一个 topic 重新进入重跑。
4. 旧文重跑的目标不是“改几句措辞”，而是重新判断它是否仍然切题、是否仍然像技术方案说明、是否需要重写、合并、拆分或降级。
5. 稿件进入评审结论后，review 状态只允许写成 `通过` 或 `不通过`；不要再引入额外的收敛态或过渡态。

## 工作区索引


- [WORKFLOW.md](/Users/leocham/Documents/code/claude-code/research/WORKFLOW.md)
  - 说明工作区的核心定位、工作方式和工作流守则

- [WRITING.md](/Users/leocham/Documents/code/claude-code/research/WRITING.md)
  - 说明正式文章的写作守则、证据要求，以及常见错误与禁止行为

- [REVIEW.md](/Users/leocham/Documents/code/claude-code/research/REVIEW.md)
  - 说明评审重点和失败稿的守门规则

- [STATE.md](research/STATE.md)
  - 全局研究状态与阶段记录
  - 用来查看当前阶段、重点 review 方向、topic 协调状态和最近更新

- `research/articles/`
  - 正式文章区
  - 每个正式 topic 只保留一篇正式文章
  - 正式文章必须与同名 `research/evidence/<topic>.md` 配对出现
  - 既有正式文章不是只读成品，而是重度 review 阶段会被反复重跑、收紧、重写的对象

- `research/runs/current/`
  - 当前轮次唯一通信槽位
  - coordinator / writer / critic 的当前中间态都只应落在这里

- `research/runs/current/topic.md`
  - 当前轮次主题说明
  - 只解释这一轮的标题在研究什么，不预设子问题、回答范围或写作展开顺序

- `research/runs/current/draft.md`
  - writer 当前稿
  - 存放本轮正在写或正在重写的正文

- `research/runs/current/review.md`
  - critic 当前评审
  - 存放 critic 对当前稿件的结构化反馈与状态判断

- `research/runs/current/state.md`
  - 当前轮次局部状态
  - 记录当前 owner、round、coordinator 决策以及 writer / critic 的本轮记录

- `research/topics/`
  - 正式主题定义
  - 每个 topic 文件只保留主题定义，用来解释标题本身在研究什么

- `research/evidence/`
  - 正式证据沉淀
  - 存放代码依据、日志依据、证据缺口，以及哪些判断只能写成高可信推断

- `research/notes/`
  - 临时观察与研究笔记
  - 用来放源码结构观察、临时拆解和原始分析材料，不直接当正式文章
