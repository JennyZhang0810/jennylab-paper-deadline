# JennyLab Paper Deadline

A practical AI-assisted academic paper writing workflow for researchers facing a submission deadline.
一个面向论文 DDL 冲刺阶段的 AI 写作推进工作流：实验基本完成、核心结果已有，但论文还没写完的时候用它。

![Version](https://img.shields.io/badge/version-1.1-blue) ![License](https://img.shields.io/badge/license-MIT-yellow) ![ChatGPT Skill](https://img.shields.io/badge/ChatGPT-Skill-green) ![Markdown Workflow](https://img.shields.io/badge/Markdown-Workflow-lightgrey)

## One tool, two ways to use it

| | ChatGPT Skill | Markdown Prompt |
|---|---|---|
| 入口 | 安装后在 ChatGPT 中调用 | 复制全文到任意长上下文模型 |
| 适合 | 持续使用、多轮推进 | 跨模型、免安装 |
| 文件 | `jennylab-paper-deadline/` | `JennyLab_论文DDL写作Prompt与工作流.md` |

## Workflow preview

材料盘点 → DDL 规划 → 章节写作（Method/Experiments 优先）→ 证据核验 → 跨章节一致性检查 → 投稿前检查

## Quick start

1. 从 [Releases](../../releases) 下载 Skill 安装包 ZIP（或直接用仓库内 `downloads/` 目录）。
2. 在 ChatGPT 的 Skills 页面选择 **Add → Upload from your computer**，上传 ZIP，等待安全扫描后启用。
3. 新开对话，上传论文草稿、实验记录、结果图表和参考文献，告诉它目标会议 / 期刊与截止时间。
4. 不想安装？打开 `JennyLab_论文DDL写作Prompt与工作流.md`，复制全文到任意大模型即可。

信息不完整也可以先启动：Skill 会标出缺口（`[待补充]`），不会编造数据或引用。

## What's new in v1.1

- **Evidence Manager**：论文中每个量化 / 对比 / 因果表述登记进证据追踪表，核验五问 + 三态状态流转（已核验 / 待核验 / 不一致）。
- **Cross-section Consistency**：Introduction gap ↔ Method 模块 ↔ Experiments 验证 ↔ Conclusion 发现的映射检查，揪出孤儿论点与孤儿实验。
- **引用真实性核验**：候选引用逐条确认作者 / 年份 / venue / DOI，未核过的标 `[待核引用]` 不进正文。
- **实验结果分析**：主结果三问解读、异常结果如实入稿、统计表述纪律（无多次 run 不写 significantly）。
- **图表与 venue 检查**：图表清单、caption 自足性、引用位置、模板 / 页数 / 匿名 / 引用格式核对。

## Documentation

- [Skill 主指令 SKILL.md](jennylab-paper-deadline/SKILL.md)
- [Skill 说明与安装](jennylab-paper-deadline/README.md)
- [七天写作流程](jennylab-paper-deadline/references/seven_day_workflow.md)
- [证据追踪与一致性核验](jennylab-paper-deadline/references/evidence_and_consistency.md)
- [材料盘点模板](jennylab-paper-deadline/templates/paper_intake.md)
- [证据追踪表模板](jennylab-paper-deadline/templates/evidence_table.md)
- [投稿前检查清单](jennylab-paper-deadline/templates/pre_submission_checklist.md)
- [Standalone Markdown 工作流](JennyLab_论文DDL写作Prompt与工作流.md)

## Academic integrity

- No fabricated experimental results, citations, or research contributions.
- Missing information must be explicitly marked, never filled with plausible-sounding text.
- Every quantitative claim must trace back to a log, a table, or a verified reference.
- Authors remain responsible for scientific accuracy, ethics, and the final submission.

Seven days is an experience-based workflow, not a guarantee of paper completion.

## Author

**JennyLab**（Jiening Zhang）

## License

MIT © 2026 Jiening Zhang. See [LICENSE](LICENSE).
