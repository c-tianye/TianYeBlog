---
title: "科技速览 · 日报 2026-12-09"
description: "本期聚焦前沿模型发布与端侧推理突破：亚马逊开源 1.1T 参数代理推理模型 Ergo，Google 推出毫秒级 Gemini Decisions API 与生物基座模型 CellGemma，开源推理引擎 Magnitude 支持跨显存与固态盘运行。"
publishDate: "2026-12-09T09:00:00+08:00"
tags: ["速览","日报"]
draft: false
---

## 概览

本期 AI 与系统工程领域亮点频出。亚马逊开源了参数量达 1.1T 的代理推理大模型 Ergo，展现强劲的编码基准表现；Google DeepMind 带来毫秒级响应的 Gemini Decisions API 以及面向生物领域的 CellGemma；同时开源推理引擎 Magnitude 展示了在普通消费级硬件上跨设备切分运行大模型的潜力。

## 重点

### [Amazon Releases Ergo, a 1.1T-Parameter Open-Weight Agentic Model](https://www.infoq.com/news/2026/12/amazon-ergo/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

亚马逊最新开源了参数量达 1.1 万亿的 MoE 代理推理模型 Ergo。它在 7 项编码基准测试中超越了其他美国开源模型，展现了顶级的开源推理与编程能力。

### [Gemini Decisions API Answers Questions on Multimodal Inputs in Milliseconds without Generating Text](https://www.infoq.com/news/2026/12/gemini-decisions-api/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

Google DeepMind 推出全新的 Gemini Decisions API，无需生成冗长文本即可在 150–250 毫秒内对共享多模态输入返回多达 1,000 个带校准概率的是非、选择与打分决策。这为超低延迟的智能决策系统提供了新的解决方案。

### [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

这是一个用 Rust 编写的开源推理引擎，能够将模型负载智能切分并分布在 GPU、内存甚至 SSD 上。它让日常使用的 Mac 与 PC（支持 Apple Silicon、NVIDIA、AMD、Intel 或纯 CPU）也能运行超大尺寸模型。

### [Google DeepMind Open-Sources CellGemma for Predicting Cell Responses](https://www.infoq.com/news/2026/12/cellgemma-google-deepmind/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

Google DeepMind 遵循 Apache 2.0 协议开源了生物基础模型 CellGemma。该模型用于预测细胞在药物干预、基因编辑或临床治疗后基因表达的变化，推动了 AI 在生物医学研究中的落地应用。

## 其他

- [vitejs/vite v8.4.2](https://github.com/vitejs/vite/releases/tag/v8.4.2) —— 支持 @vitejs/devtools 0.9 并改进 CLI 启动报错时的插件名称提示。
- [Python 3.15.3 and 3.14.11 are out](https://blog.python.org/2026/12/python-3153-31411/) —— Python 官方发布包含常规缺陷修复的双版本更新。
- [Google Extends AI Studio to Support Full-Stack, Firebase-Powered Android Apps](https://www.infoq.com/news/2026/12/google-ai-studio-full-stack-apps/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global) —— Google AI Studio 增强浏览器端生成具备认证与持久化能力的高可用 Kotlin Android 应用。
- [Making sites using Cloudflare easier to find](https://blog.cloudflare.com/ai-discovery/) —— Cloudflare 探索利用网络洞察帮助 AI 爬虫发现并索引长尾公开网页内容。
- [Anneal : Formal verification for Rust programs in Lean 4](https://anneal.rs/) —— 使用 Lean 4 交互式定理证明器对 Rust 程序进行形式化验证的项目。
- [Who compiled the compiler? Verifying the OCaml bootstrap](https://www.lexifi.com/blog/ocaml/ocaml-bootstrap-check/) —— 深入探索与验证 OCaml 自举过程安全性的技术分享。
- [Anthropic blocks Claude from cybersecurity research that could crack encryption](https://www.theverge.com/ai-artificial-intelligence/1052360/anthropic-claude-cryptography-encryption-research) —— Anthropic 更新使用政策，限制 Claude 用于可能破解网络加密体系的安全研究。
- [Outlook classic users will dodge a 2027 forced migration bullet](https://arstechnica.com/gadgets/2026/12/classic-outlook-lives-on-as-microsoft-scraps-automatic-2027-migration/) —— 微软取消原定于 2027 年强制将传统 Windows Outlook 用户迁移到新版的计划。
- [Robotics startup Mecka raises $126M at $1.4B valuation just 2 months after last round](https://techcrunch.com/2026/12/08/robotics-startup-mecka-raises-126m-at-1-4b-valuation-just-2-months-after-last-round/) —— 机器人数据基础设施初创公司 Mecka 在上一轮融资仅两月后完成 1.26 亿美元融资。

## 小结

从 1.1T 的开源模型 Ergo 到面向生物垂直场景的 CellGemma，再到端侧切分推理引擎 Magnitude，大模型正在向超大规模与极端轻量两端持续分化演进。

---

**本期来源**（共 30 条）：[Vite / React 技术栈](https://vite.dev/blog)（1） · [GitHub 热榜](https://github.com/trending)（5） · [Python 官方技术文档](https://docs.python.org/3/whatsnew/)（1） · [工程与技术社区](https://lobste.rs/)（11） · [科技商业动态](https://techcrunch.com/)（12）

抓取时间：2026-12-09 09:00（CST），由 Cloudflare Worker 定时抓取、Gemini 汇总生成。
英文版见 [English version](https://blog.luxstarspace.com/en/posts/digest-daily-20261209/)。
