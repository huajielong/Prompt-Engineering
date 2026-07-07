---
source_pdf: Google Prompt Engineering 白皮书 (Lee Boonstra, 2024)
part: p37-40
keywords: react, reason and act, agent, tool use
---

# ReAct — 推理与行动 (★★★)

#prompt-engineering #prompt-technique #react #agent #reasoning

## 概述

ReAct（Reason + Act）是一种让 LLM 通过**自然语言推理**结合**外部工具**解决复杂任务的范式，是迈向 **Agent 建模**的第一步。

> ReAct 模仿人类在现实世界中的运作方式：推理 + 采取行动获取信息。

---

## 核心循环

```
推理 (Thought) → 行动 (Action) → 观察 (Observation) → 推理 → 行动 → ... → 最终答案
```

### 流程详解

| 步骤 | 说明 |
|------|------|
| 1. Thought | LLM 分析问题，生成行动计划 |
| 2. Action | 执行外部操作（搜索 API、计算器等） |
| 3. Observation | 获取操作结果 |
| 4. Repeat | 基于观察更新推理，生成新的行动计划 |
| 5. Final Answer | 达到解决方案后返回结果 |

---

## 实际示例

以 LangChain + SerpAPI 搜索为例，任务：**"Metallica 乐队成员一共有多少个孩子？"**

```
Thought: Metallica 有4名成员
Action: Search → "James Hetfield 有几个孩子?"
Observation: 3

Thought: 1/4 成员有3个孩子
Action: Search → "Lars Ulrich 有几个孩子?"
Observation: 3

Thought: 2/4 成员共6个孩子
Action: Search → "Kirk Hammett 有几个孩子?"
Observation: 2

Thought: 3/4 成员共8个孩子
Action: Search → "Robert Trujillo 有几个孩子?"
Observation: 2

Thought: 4/4 成员共10个孩子
Final Answer: 10
```

---

## 实现要点

### 工具需求
| 组件 | 说明 |
|------|------|
| LLM | 推理引擎（如 Gemini / GPT） |
| 外部工具 | 搜索 API（如 SerpAPI）、计算器等 |
| 框架 | LangChain 等 Agent 框架 |

### 关键挑战

> [!warning] 实践要点
> 1. 需要**持续重发**之前的 prompt/response（用 trimming 控制长度）
> 2. **必须控制输出长度**，防止 LLM 在预期答案后继续输出无用 token
> 3. 需要设置合适的示例和指令引导模型行为

### 代码示例（LangChain + VertexAI）

```python
from langchain.agents import load_tools
from langchain.agents import initialize_agent
from langchain.agents import AgentType
from langchain.llms import VertexAI

prompt = "How many kids do the band members of Metallica have?"
llm = VertexAI(temperature=0.1)
tools = load_tools(["serpapi"], llm=llm)
agent = initialize_agent(tools, llm,
    agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION, verbose=True)
agent.run(prompt)
```

---

## 性能对比

| 方法 | 推理能力 | 外部知识访问 | 适用场景 |
|------|---------|-------------|---------|
| CoT | ✅ | ❌ | 纯推理问题 |
| Self-Consistency | ✅✅ | ❌ | 需要高可靠性的推理 |
| ReAct | ✅ | ✅ | 需要实时/外部信息 |

---

## 考试/测试模式

| 场景/关键词 | 答案 |
|-------------|------|
| "Thought → Action → Observation" | ReAct 循环 |
| "LLM + 外部工具" | ReAct / Agent |
| "ReAct 需要控制的参数" | 输出长度（防额外 token） |
| "ReAct 需要什么设置" | 外部 API（SerpAPI 等）+ 框架（LangChain 等） |
| "ReAct 温度推荐" | 0.1 |
| "ReAct 的实践难点" | 重发历史、做 trimming、控制输出长度 |

## 相关笔记

- [[05-推理增强技术/后退式提示与思维链]]
- [[06-高级推理技术/自一致性与思维树]]
- [[00-Dashboard/考试陷阱]]
