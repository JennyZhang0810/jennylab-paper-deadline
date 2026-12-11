# JennyLab Paper Deadline Skill

一个面向论文 DDL 冲刺阶段的写作推进 Skill。适用前提是：实验基本完成、核心结果已有，但论文还没有写完。

## 包含内容

- `SKILL.md`：可安装的 Skill 主指令。
- `references/seven_day_workflow.md`：七天写作方法与各阶段避坑。
- `references/evidence_and_consistency.md`：证据追踪、跨章节一致性、引用核验、图表与 venue 检查流程（V1.1 新增）。
- `templates/paper_intake.md`：论文材料盘点表。
- `templates/evidence_table.md`：证据追踪表、图表清单与跨章节映射表（V1.1 新增）。
- `templates/pre_submission_checklist.md`：投稿前检查清单。

## V1.1 更新了什么

- **Evidence Manager**：论文中每个量化 / 对比 / 因果表述登记进证据追踪表，核验五问 + 三态状态流转，`不一致` 只能改表述或降级为局限。
- **Cross-section Consistency**：Introduction gap ↔ Method 模块 ↔ Experiments 验证 ↔ Conclusion 发现的映射检查，揪出孤儿论点和孤儿实验。
- **引用真实性核验**：候选引用逐条确认作者 / 年份 / venue / DOI，未核过的标 `[待核引用]` 不进正文。
- **实验结果分析**：主结果三问解读、异常结果如实入稿、统计表述纪律。
- **图表与 venue 检查**：图表清单、caption 自足性、引用位置、模板 / 页数 / 匿名 / 引用格式核对。

## 安装到 ChatGPT

1. 解压此 ZIP，确认里面有 `jennylab-paper-deadline/SKILL.md`。
2. 在 ChatGPT 的 Skills 页面选择 **Add → Upload from your computer**。
3. 上传本 ZIP（或按界面要求上传打包后的 Skill 文件）。
4. 等待安全扫描完成，再安装 / 启用。
5. 新开对话后可以通过 `@jennylab-paper-deadline` 显式调用；也可以直接描述论文 DDL 写作任务。

不同账户、工作区和客户端的 Skills 入口可能略有差异；如果暂时看不到 Skills 功能，可先使用单独提供的 Markdown 工作流文件。

## 推荐首次使用方式

上传论文草稿、实验记录、结果图表和参考文献后，告诉 Skill：
- 目标会议 / 期刊和截止时间；
- 当前完成了哪些部分；
- 最希望优先解决的问题。

信息不完整也可以先启动，Skill 会标出缺口，不会编造数据或引用。

## 重要边界

本工具不保证七天内完成投稿。七天流程是经验性计划，需要按剩余时间和研究复杂度调整。研究者必须核验所有技术细节、实验数字、引用、署名、伦理与最终提交内容。
