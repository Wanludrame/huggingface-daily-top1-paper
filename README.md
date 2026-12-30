# HuggingFace Daily Top 1 Paper Reading

每天自动抓取 [HuggingFace Daily Papers](https://huggingface.co/papers) 热门论文 Top 1，并通过 AI 生成中文深度解读。

Daily automatic fetch of the #1 trending paper from [HuggingFace Daily Papers](https://huggingface.co/papers), with AI-generated in-depth analysis in Chinese.

北京时间每天 07:00 检查截至前一天的 30 个 UTC 日期，补齐缺失的每日榜首解读。已有解读和无论文的日期会自动跳过。
At 07:00 Beijing time, the daily job checks the 30 UTC dates ending yesterday and backfills missing top-paper readings. It skips existing readings and days without papers.

---

## Latest / 最新论文解读

| 日期 Date | 论文 Paper |
|-----------|-----------|
| 2026-12-30 | [YiMu: Direct Your Avatar in Real Time with Versatile Control](papers/2026-12-30.md) |
| 2026-12-29 | [LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex](papers/2026-12-29.md) |
| 2026-12-28 | [One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction](papers/2026-12-28.md) |
| 2026-12-25 | [3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements](papers/2026-12-25.md) |
| 2026-12-24 | [WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?](papers/2026-12-24.md) |
| 2026-12-23 | [WorkX: A Privacy-first and Cost-efficient AI Assistant](papers/2026-12-23.md) |
| 2026-12-22 | [Self-Managing Agent Teams Achieve Collective Intelligence](papers/2026-12-22.md) |
| 2026-12-21 | [Demystifying Thinking With Images](papers/2026-12-21.md) |
| 2026-12-18 | [AASIST4: A Large-Scale Study of Speech Deepfake Detection across Foundation Models, Data and Benchmarks](papers/2026-12-18.md) |
| 2026-12-17 | [Embodied-SafeWorld: A Comprehensive Benchmark for Human-Centric Safety in Embodied AI](papers/2026-12-17.md) |

[All Papers / 完整目录 →](CATALOG.md)

---

## How it works / 工作原理

1. Fetch the #1 most upvoted paper from HuggingFace Daily Papers API / 从 HuggingFace API 抓取当日最热论文
2. Retrieve abstract from arXiv / 从 arXiv 获取摘要
3. Generate structured Chinese analysis via Claude API / 通过 Claude API 生成中文结构化解读
4. Auto-commit and push / 自动提交并推送

Each paper analysis includes / 每篇解读包含：
- Core contributions & innovations / 核心贡献与创新点
- Technical method analysis / 技术方法分析
- Potential impact & applications / 潜在影响与应用场景
- Recommendation rationale / 推荐理由
