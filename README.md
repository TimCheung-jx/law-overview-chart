# 法律法规概览图生成 · Law Overview Chart Skill

[中文](#中文说明) · [English](#english)

---

## 中文说明

将一部法律法规转化为结构清晰、视觉美观的可视化概览图（HTML 页面），方便浏览、截图保存或打印。

### 输入方式

1. **只给法律名称**：例如「帮我做张《广告法》概览图」
2. **粘贴全文**：例如「这是《XX法》全文，帮我做概览图」+ 法律文本

### 工作流

1. **获取法律全文**：用户未提供全文时，优先通过国家法律法规数据库（`flk.npc.gov.cn`）或北大法宝等权威来源检索全文。
2. **解析法律结构**：识别章节（`第X章`）与条文（`第X条`），提取核心主题词（2–6 字），并标记禁止性规定、法律责任/处罚与核心义务等重点条文。
3. **生成概览图 HTML**：调用 `scripts/` 中的生成脚本输出结构化 HTML 概览图。

### 目录结构

- `SKILL.md`：技能定义、触发规则与工作流说明
- `scripts/`：HTML 概览图生成脚本
- `evals/`：评估用例

---

## English

An Agent Skill that turns Chinese laws and regulations into clean, visual **HTML overview charts** — ideal for quick reading, screenshots, and printing.

### Input Modes

1. **Law name only**: e.g., *"Create an overview chart for the Advertising Law (`《广告法》`)."*
2. **Full text pasted**: Paste the full statutory text and ask for a structural visualization.

### Workflow

1. **Retrieve full text**: If full text is not provided, search authoritative sources (such as China's National Laws and Regulations Database, `flk.npc.gov.cn`, or PKULaw).
2. **Parse structure**: Extract chapters and articles into structured JSON with concise topic labels (2–6 characters) and highlight flags for prohibitions, penalties/liability, and mandatory obligations.
3. **Generate HTML chart**: Render the structured JSON into a printable visual HTML overview chart using `scripts/`.

### Structure

- `SKILL.md`: Skill definition, trigger conditions, and workflow
- `scripts/`: Overview chart generator scripts
- `evals/`: Evaluation test cases
