---
keywords: tag registry, tags, prompt-engineering
---

# 标签注册表

#dashboard #prompt-engineering

## 层级规则

```
顶层           领域            详细信息         技术/方法        笔记类型
#prompt-engineering → #llm-config → #temperature → #sampling → #dashboard
                                  → #top-k
                                  → #top-p
                                  → #output-length
                   → #prompt-technique → #zero-shot → #reasoning → #practice
                                       → #few-shot
                                       → #one-shot
                                       → #system-prompt
                                       → #role-prompt
                                       → #context-prompt
                                       → #step-back
                                       → #chain-of-thought
                                       → #self-consistency
                                       → #tree-of-thoughts
                                       → #react
                                       → #agent
                   → #code-prompting → #code-generation
                                    → #code-debug
                   → #best-practice → #iteration
                   → #ape → #auto-prompt
```

## 注册标签列表

| 标签 | 层级 | 说明 | 父标签 |
|------|------|------|--------|
| `#prompt-engineering` | 顶层 | 提示工程总领域 | — |
| `#llm-config` | 领域 | LLM 参数配置 | `#prompt-engineering` |
| `#temperature` | 详细 | 温度参数 | `#llm-config` |
| `#top-k` | 详细 | Top-K 采样 | `#llm-config` |
| `#top-p` | 详细 | Top-P 采样 (核采样) | `#llm-config` |
| `#output-length` | 详细 | 输出长度控制 | `#llm-config` |
| `#sampling` | 技术 | 采样策略 | `#llm-config` |
| `#prompt-technique` | 领域 | 提示技术 | `#prompt-engineering` |
| `#zero-shot` | 详细 | 零样本提示 | `#prompt-technique` |
| `#one-shot` | 详细 | 单样本提示 | `#prompt-technique` |
| `#few-shot` | 详细 | 少样本提示 | `#prompt-technique` |
| `#system-prompt` | 详细 | 系统提示 | `#prompt-technique` |
| `#role-prompt` | 详细 | 角色提示 | `#prompt-technique` |
| `#context-prompt` | 详细 | 上下文提示 | `#prompt-technique` |
| `#step-back` | 详细 | 后退式提示 | `#prompt-technique` |
| `#chain-of-thought` | 详细 | 思维链 | `#prompt-technique` |
| `#self-consistency` | 详细 | 自一致性 | `#prompt-technique` |
| `#tree-of-thoughts` | 详细 | 思维树 | `#prompt-technique` |
| `#react` | 详细 | 推理与行动 | `#prompt-technique` |
| `#reasoning` | 技术 | 推理增强技术 | `#prompt-technique` |
| `#agent` | 技术 | 智能体模式 | `#prompt-technique` |
| `#code-prompting` | 领域 | 代码提示 | `#prompt-engineering` |
| `#code-generation` | 详细 | 代码生成 | `#code-prompting` |
| `#code-debug` | 详细 | 代码调试/审查 | `#code-prompting` |
| `#ape` | 详细 | 自动提示工程 | `#prompt-engineering` |
| `#auto-prompt` | 技术 | 自动化提示 | `#ape` |
| `#best-practice` | 领域 | 最佳实践 | `#prompt-engineering` |
| `#iteration` | 技术 | 迭代优化 | `#best-practice` |
| `#dashboard` | 笔记类型 | 仪表盘 | — |
| `#exam-traps` | 笔记类型 | 考试陷阱 | — |
| `#practice` | 笔记类型 | 练习题 | — |
| `#quick-ref` | 笔记类型 | 快速参考 | — |

## 使用规则

1. 每个笔记必须至少贴一个领域标签 + 一个详细标签
2. 详细标签必须与父领域标签同时使用（例如：`#prompt-technique #chain-of-thought`）
3. 笔记类型标签为可选项，但仪表盘文件必须使用 `#dashboard`
4. 标签仅使用英文 kebab-case，禁用中文标签
5. 不在此注册表中的标签禁止使用
