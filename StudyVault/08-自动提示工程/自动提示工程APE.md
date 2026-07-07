---
source_pdf: Google Prompt Engineering 白皮书 (Lee Boonstra, 2024)
part: p40-41
keywords: automatic prompt engineering, APE, prompt generation
---

# 自动提示工程 — APE (★★☆)

#prompt-engineering #ape #auto-prompt

## 概述

Automatic Prompt Engineering (APE) ——用 LLM 来自动化编写提示的过程。核心思路是"写提示来写提示"。

### APE 工作流程

```
步骤 1: 生成多个提示变体
        让 LLM 基于目标需求生成 N 条不同表述的提示

步骤 2: 评估候选提示
        使用自动评估指标给每条提示打分
        常用指标：BLEU / ROUGE

步骤 3: 选择最优提示
        选取评分最高的提示
        可选：调优后再评估
```

---

## 示例：训练 T恤网店聊天机器人

### 目标
生成用户订购乐队周边 T恤的各种表述方式。

### 输入提示
```
"我们有一个乐队周边T恤网店，需要训练聊天机器人处理订购。
生成10种不同说法来表达：'One Metallica t-shirt size S'，保持语义相同。"
```

### 输出变体（部分）
```
1. I'd like to purchase a Metallica t-shirt in size small.
2. Can I order a small-sized Metallica t-shirt?
3. 我想买一件小号 Metallica T恤。
...
```

### 评估
| 步骤 | 方法 |
|------|------|
| 评分 | 用 BLEU / ROUGE 等指标对候选提示打分 |
| 选择 | 取最高分提示作为最终提示 |
| 调优 | 对选中的提示人工调整后再评估 |

---

## 优势与局限

| 方面 | 说明 |
|------|------|
| ✅ 减少人工 | LLM 自动生成大量提示变体 |
| ✅ 覆盖全 | 能生成人类可能忽略的表述方式 |
| ✅ 可量化 | BLEU/ROUGE 等指标客观评分 |
| ❌ 指标局限性 | BLEU/ROUGE 主要评估 n-gram 重叠，不衡量语义质量 |
| ❌ 需设定目标 | 需要明确定义什么算"好的提示" |

## 考试/测试模式

| 场景/关键词 | 答案 |
|-------------|------|
| "写提示来写提示" | APE (Automatic Prompt Engineering) |
| "APE 三步流程" | 生成变体 → 评分 → 选择最优 |
| "APE 常用评估指标" | BLEU / ROUGE |
| "APE 的适用场景" | 需要大量提示变体覆盖的对话系统 |

## 相关笔记

- [[03-基础提示技术/零样本与少样本提示]]
- [[10-最佳实践/提示工程最佳实践]]
- [[10-最佳实践/提示文档化与迭代]]
