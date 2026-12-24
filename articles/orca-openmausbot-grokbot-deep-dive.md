# Orca / OpenMausBot / Grok Bot 深度调研报告

> Orca、OpenMausBot、Grok Bot 以及一整条「AI 同事」赛道

[![阅读兆域学堂交互式完整版](https://img.shields.io/badge/交互式全景版-兆域学堂_arch--ai.top-1B4DFF?style=for-the-badge)](https://arch-ai.top/academy/articles/orca-openmausbot-grokbot-deep-dive.html) [![AARCH 兆域智能](https://img.shields.io/badge/AARCH-兆域智能官网-0D1321?style=for-the-badge)](https://arch-ai.top/)

| 元信息维度 | 内容 |
|---|---|
| **在线交互版（含交互图谱/模拟器）** | [https://arch-ai.top/academy/articles/orca-openmausbot-grokbot-deep-dive.html](https://arch-ai.top/academy/articles/orca-openmausbot-grokbot-deep-dive.html) |
| **所属栏目 / 徽章** | 智能体工程 · `深度横评特刊` |
| **发布日期** | 2026.12.10 |
| **规模与预估阅读** | 11 大核心模块 · 约 16 分钟深度阅读 |
| **交互特征** | 12款产品横评 · 14维对比矩阵 · 六维评分卡 · 选型与风控清单 |
| **关键词标签** | `Orca`, `OpenMausBot`, `Grok Bot`, `多Agent工作台`, `AI同事赛道`, `选型风控` |

## 核心摘要

深度拆解 Orca（161k★ 编码并行 ADE）、OpenMausBot（31k★ 本地开源 AI 同事）与 Grok Bot（xAI 8C16G 云电脑订阅）及同赛道 9 款竞品：覆盖架构隔离、权限与凭据模型、真实星数与定价、14 维横向对比、六维评分与避坑选型指南。

## 结构化章节导览

01. 先给结论
02. 认知校准：它们其实不是同一类东西
03. 星数榜：真实快照，不含营销水分
04. Orca：给「一群编码智能体」修的跑道
05. OpenMausBot：把 Grok Bot 那层壳，开源了
06. Grok Bot：把云电脑当基础设施卖
07. 横向对比总表
08. 同类地图：还有 9 个值得知道的名字
09. 六维评分（主观，可反驳）
10. 怎么选：三条互斥的判断
11. 坑与风险清单

## 各章节核心要点摘录

### 01. 先给结论

如果只看一段话：Orca 是给「代码」用的并行工作台，OpenMausBot 是给「杂事」用的开源版 Grok Bot，Grok Bot 是「不想运维就交钱」的完成品。三者不是替代关系，是三种取舍。

把同一个 prompt 丢给 Claude Code、Codex、OpenCode、Pi 等 20+ 个 CLI agent，每个在独立 git worktree 里跑，出来比 diff、挑最好的合。手机能盯，SSH 能连，agent 还能反过来驱动 Orca。

### 02. 认知校准：它们其实不是同一类东西

把这三个放进同一张表之前，得先说清楚一件事——「多 agent + 自带订阅 + 多端」只是外壳，内核是两套完全不同的产品逻辑。

2026 年这波产品可以粗暴劈成两半。 一半是「智能体工作台」 ：人类是导演，agent 是演员，目标是把一件事拆成很多条并行支线，最后收敛成一个可交付物（一个 PR、一份报告、一个网页）。 另一半是「AI 同事通讯录」 ：人类是老板，agent 是员工，目标是让每个员工长期记住自己的职责、有自己的工位和账号，随叫随到。

### 03. 星数榜：真实快照，不含营销水分

全部数字取自 GitHub API 实时快照（2026-12-07 06:30 UTC 前后），不是第三方页面的缓存值。Grok Bot 为闭源商业产品，无仓库、无星数。

这个赛道的 star 严重通胀。 多个项目是「三天写出的原型 + 一份极长的 README」，star 增长与工程质量并不线性相关。三个可交叉验证的健康信号比星数更值得看： open issues 的相对量 （Orca 11,467 个未关，说明迭代快但也说明噪音大）、 最近一次 push 时间 （本报告覆盖的项目全部在 7 天内有提交，说明都在活跃开发）、 许可证边界 （有几个「开源」项目其实不能商用，见第 10 节）。

### 04. Orca：给「一群编码智能体」修的跑道

Agent Development Environment（ADE）· 由 Stably AI 开发 · Y Combinator 背书 · 官网 orca.dev

你可能同时开着三个终端：一个在写新功能，一个在修测试，一个在查线上 bug。前二十分钟一切美好，然后 A 刚改到一半的文件被 B 基于旧版本整个重写， git status 里混着三个来源的改动分不清谁干的，两个人各自 git add 的时候彻底失控。 问题不在模型，在文件系统。

### 05. OpenMausBot：把 Grok Bot 那层壳，开源了

原名 OpenGrokBot，也叫 MausBot · 独立项目，与 xAI / Meta / OpenAI / Manus 均无关联 · 官网 mausbot.com

* 核心为 Apache-2.0； enterprise/ 目录为 source-available，另有企业许可。删掉该目录后剩余部分即开源版。

### 06. Grok Bot：把云电脑当基础设施卖

xAI（现 SpaceXAI）出品 · 闭源商业产品，无开源仓库 · 2026-08-11 开始 beta

登录进去，你看到的不是聊天框，是一本 团队通讯录 ：顶上坐着「主 Bot（幕僚长）」，下面按岗位随时拉起专职 Bot，还能拉群让它们互相交接任务。点开任意一个 Bot 的「电脑」，大约 10 秒，手机屏幕上会拉起一整套完整 Linux XFCE 远程桌面——桌面版 Chrome、文件管理器、终端，右下角一个「接管控制」。

### 07. 横向对比总表

14 个维度，把「感受」压成可勾选的差异。表格可横向滚动。

### 08. 同类地图：还有 9 个值得知道的名字

只列有真实仓库、最近 30 天有提交的项目。每个都标了星数与许可证——后者的重要性被严重低估。

作为坐标系： Meta Muse （免费 / $20 / $100，40 天 1,090 万下载，靠云端 VM 代打电话 + 21 项健康权限破圈，但 11 月因隐私越界被质疑、被亚马逊和摩根大通封堵）、 OpenAI dots （ChatGPT 内的常驻 agent，GPT only，需 Pro / Business Premium）、 Cue by Manus （邀请制，agent 自带手机、邮箱、钱包）、 Claude Cowork / Duet 、 Instinct （邀请制，云端电脑里存你的密码）、字节 小豆 （¥68/月起，单线程语音助手，打穿中文生活场景）。

### 09. 六维评分（主观，可反驳）

评分标准固定为 1–5 分，权重不设——因为不同的人该看不同的行。这一节是判断，不是事实，欢迎按自己的场景重排。

均值只用来做一次粗略排序，不要当成「综合实力」。真实选型里，一个 1.4 分的「国内可用」就足以直接淘汰一个产品——这正是 Grok Bot 对国内用户的处境。

### 10. 怎么选：三条互斥的判断

别问「哪个最好」，先回答「你 80% 的产出是什么形态」。答案会直接把你钉到某一列。

→ 选 Orca 。per-worktree 隔离、20+ agent 任选、Design Mode、手机审批，这条路上没有对手。接受「并行越多、评审越累」这个代价，配套做法是一个 owner 集成、reviewer 只读。

### 11. 坑与风险清单

这一节比功能对比更值钱。多数人踩的都是这些，而不是「功能不够」。

至少三个「开源 Grok Bot 替代」存在边界：nightly-labs/openbot 用 PolyForm 非商业 ，商用直接违规；OpenMausBot 的 enterprise/ 目录是 source-available，另有许可；CopilotKit OpenBot 的 应用层 MIT，但 Intelligence 运行时单独授权 ，生产部署要另外买。看 README 第一行的 badge 不够，要翻 LICENSE 和 LICENSING.md。

---

## 双向联动与完整交互体验

- **交互式全景网页版**（支持蓝图浅色/深炭指挥舱切换、交互架构图谱、决策模拟器与实时检索词典）：[Orca / OpenMausBot / Grok Bot 深度调研报告 ↗](https://arch-ai.top/academy/articles/orca-openmausbot-grokbot-deep-dive.html)
- **兆域学堂官网总馆**：[https://arch-ai.top/academy/](https://arch-ai.top/academy/)
- **返回 GitHub 兆域学堂总目录**：[`README.md`](../README.md) · [`articles/index.md`](./index.md)

*本文档由 `arch-ai-site/scripts/sync_to_github_academy.py` 自动从兆域学堂权威目录同步生成。*
