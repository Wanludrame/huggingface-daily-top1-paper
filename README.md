# HuggingFace Daily Top 1 Paper Reading

每天自动抓取 [HuggingFace Daily Papers](https://huggingface.co/papers) 热门论文 Top 1，并通过 AI 生成中文深度解读。

Daily automatic fetch of the #1 trending paper from [HuggingFace Daily Papers](https://huggingface.co/papers), with AI-generated in-depth analysis in Chinese.

北京时间每天 07:00 检查截至前一天的 7 个 UTC 日期，补齐缺失的每日榜首解读。已有解读和无论文的日期会自动跳过。
At 07:00 Beijing time, the daily job checks the seven UTC dates ending yesterday and backfills missing top-paper readings. It skips existing readings and days without papers.

---

## Latest / 最新论文解读

| 日期 Date | 论文 Paper |
|-----------|-----------|
| 2026-12-11 | [3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](papers/2026-12-11.md) |
| 2026-12-10 | [Coding2Anything](papers/2026-12-10.md) |
| 2026-12-09 | [ECOS: Exploration-Calibrated On-Policy Self-Distillation](papers/2026-12-09.md) |
| 2026-12-08 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](papers/2026-12-08.md) |
| 2026-12-07 | [ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments](papers/2026-12-07.md) |
| 2026-12-04 | [Time to Ground: Can GUI Grounding Match Human Efficiency?](papers/2026-12-04.md) |
| 2026-12-03 | [EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments](papers/2026-12-03.md) |
| 2026-12-02 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](papers/2026-12-02.md) |
| 2026-12-01 | [AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?](papers/2026-12-01.md) |
| 2026-11-30 | [EponaX: Recipes for Training and Deploying World-Action Models in the Real World](papers/2026-11-30.md) |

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
