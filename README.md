# AI 模板骨架（Cursor / vibe coding）

轻量仓库约定：`src` 源码、`data` 数据、`test` 测试、`doc` 文档与沉淀、`chat` 对话归档。具体语言栈按项目再选；Agent 说明见根目录 `AGENTS.md`。

## 快速浏览

| 路径 | 用途 |
|------|------|
| `AGENTS.md` | 给 AI / 协作者的统一入口 |
| `.cursor/rules/` | Cursor 规则（提交、对话归档、动作确认） |
| `doc/` | 长期记忆：教训、决策等 |
| `chat/` | 按次对话的 Markdown 归档 |

## 新建项目时

1. 用本仓库作为 [GitHub Template](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template) 或克隆后改项目名。  
2. 在 `AGENTS.md` 中补全运行命令与栈（C++ / Python / TS / JS 等）。  
3. 对话归档命名见 `chat/README.md`。
