# AGENTS.md

本文件为 AI 与协作者的项目入口；修改代码前请先阅读 `.cursor/rules/` 与本文。

## 工程布局（文件夹均为单数或非复数形式）

- `src/`：主要源码（语言由具体项目决定：C++、Python、TypeScript、JavaScript 等）。
- `data/`：本地数据、样例输入；默认不提交敏感内容（见 `.gitignore`）。
- `test/`：自动化测试与测试辅助代码。
- `doc/`：设计说明、决策记录、教训沉淀（如 `LEARNINGS.md`）。
- `chat/`：每次**新对话**一篇 Markdown 归档（用户提示与 Agent 结论），文件名须含**序号、主题与时间**，详见 `chat/README.md`。

## 协作原则摘要

1. **Git 提交**：`类型: 简述`，类型使用 `feat`、`fix`、`docs`、`style`、`refactor`、`test`、`chore` 等；冒号后为**简洁中文**。详见规则 `git-commit.mdc`。
2. **对话归档**：新开对话须在 `chat/` 新增一篇记录，格式见 `chat/README.md` 与规则 `conversation-log.mdc`。
3. **动作确认**：在未获用户明确确认前，不执行具体写文件/改代码；先给出观点、思考与计划。详见规则 `action-confirm.mdc`。

## 待项目初始化后补充

- 依赖安装命令（如 `pip install`、`npm install`、`cmake` 等）。
- 构建与运行命令。
- 测试命令（指向 `test/`）。
