---
source_pdf: Google Prompt Engineering 白皮书 (Lee Boonstra, 2024)
part: LLM output configuration, p8-12
keywords: temperature, top-k, top-p, sampling, token limit
---

# LLM 输出配置 — Temperature 与采样参数 (★★★)

#prompt-engineering #llm-config #temperature #top-k #top-p #sampling #output-length

## 参数概览

| 参数 | 作用 | 低值 → 高值 | 典型值 |
|------|------|-------------|--------|
| Output Length | 限制生成 token 数 | 短 → 长 | 任务相关 |
| Temperature | 随机性控制 | 确定 → 多样 | 0.2 / 0.9 |
| Top-K | 候选 token 数 | 保守 → 创意 | 30 / 40 |
| Top-P | 累积概率阈值 | 精确 → 包容 | 0.95 / 0.99 |

---

## Output Length（输出长度）

- 生成更多 token = 更多计算、更高能耗、更慢响应、更高成本
- 缩短输出长度 ≠ 让回复更简洁 — 仅仅是达到 limit 就截断
- **ReAct 技术特别需要**控制输出长度，防止模型生成无用的额外 token

---

## Temperature（温度）

控制 token 选择的随机程度：

```
Temperature = 0 → 贪心解码，始终选概率最高的 token
               （若两个 token 概率相同，tie-breaking 可能不同）
Temperature 低 → 确定性回复
Temperature 高 → 多样化、意外结果
Temperature 极高 → 所有 token 等概率
```

> [!tip] Temperature 类比
> 类似 Softmax 函数中的 T 参数：低温度强调单一高概率选项；高温度使更多 token 可接受。

---

## Top-K 与 Top-P（采样控制）

### Top-K 采样
- 从概率最高的 **K 个** token 中采样
- K=1 → 等价贪心解码；K 越高 → 越创意多样

### Top-P 采样（Nucleus Sampling）
- 从累积概率不超过 **P** 的 token 集中采样
- P=0 → 贪心解码；P=1 → 不过滤任何 token

> [!tip] 选择建议
> 两种方法都试试（或同时使用），看哪个产生你想要的結果。

---

## 参数组合策略

### 同时设置时的执行顺序

```
Top-K ∩ Top-P 筛选候选 token → Temperature 采样 → 输出
```

### 极端值相互抵消

| 条件 | 效果 |
|------|------|
| Temperature=0 | Top-K/Top-P 无效（选最可能 token） |
| Temperature > 10 | Temperature 无效（随机从候选采样） |
| Top-K=1 | Temperature/Top-P 无效 |
| Top-K=词表大小 | 全部 token 通过 |
| Top-P=0 | Temperature/Top-K 无效 |
| Top-P=1 | 全部 token 通过 |

### 推荐起始值

| 目标 | Temperature | Top-P | Top-K |
|------|-------------|-------|-------|
| 精确/事实性 | **0** | — | — |
| 平衡/连贯 | 0.2 | 0.95 | 30 |
| 创意性 | 0.9 | 0.99 | 40 |
| 低创意 | 0.1 | 0.9 | 20 |

> [!warning] 更大自由度（高 Temperature / Top-K / Top-P / 输出长度）可能导致生成文本相关性降低。

## 考试/测试模式

| 场景/关键词 | 答案 |
|-------------|------|
| "贪心解码" | Temperature=0 / Top-K=1 / Top-P=0 |
| "希望输出更加创意" | ↑ Temperature, ↑ Top-K, ↑ Top-P |
| "推理任务(Cot)的温度" | **必须设为 0** |
| "参数组合优先级" | Top-K ∩ Top-P → Temperature |
| "Top-P 别名" | Nucleus Sampling |

## 相关笔记

- [[01-提示工程基础/提示工程概述]]
- [[05-推理增强技术/后退式提示与思维链]]（CoT 温度规则）
- [[00-Dashboard/考试陷阱]]
- [[00-Dashboard/快速参考]]
