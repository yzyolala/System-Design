# Design a Rate Limiter 复习笔记

沿用第一章的阅读方式：每节先看书本知识点，再做对应的面试题。知识点按 Alex Xu 本章的需求、架构、算法、深入设计路线整理；公式、反例和工程补充用于说明适用边界，均为自主归纳。

## 笔记目录

| 节次 | 根据书整理的知识点 | 面试题与答案 |
| --- | --- | --- |
| 01 | [问题背景、收益与需求](01-problem-scope-and-requirements.md) | [需求澄清与业务规则](01-problem-scope-and-requirements-interview-questions.md) |
| 02 | [部署位置与高层设计](02-placement-and-high-level-design.md) | [限流库、网关与分布式架构](02-placement-and-high-level-design-interview-questions.md) |
| 03 | [限流算法详解](03-rate-limiting-algorithms.md) | [算法选择、实现与边界](03-rate-limiting-algorithms-interview-questions.md) |
| 04 | [规则配置、分布式设计与总结](04-rules-deep-dive-and-summary.md) | [原子性、故障与规模化追问](04-rules-deep-dive-and-summary-interview-questions.md) |

## 面试题补充说明

- “公开面试记录”来自候选人的第一手自述，保留公司、时间及链接。它能说明出现过相关题目，不能证明题目频率或公司的当前官方题库。
- “本节练习题”由章节知识与公开工程资料推导，按基础、实现和深入设计覆盖常见考点；答案为自主编写。
- 来源核对日期：2026-11-27，America/Los_Angeles。当前找到的具体面试记录主要来自 2025 年，未把它们称为 2026 年已证实的高频真题。

## 总体设计路线

```mermaid
flowchart TD
    A["明确主体、操作、额度和时间语义"] --> B["选择部署位置与身份来源"]
    B --> C["按突发、精度、内存选择算法"]
    C --> D["多实例共享状态并原子判定"]
    D --> E["定义 429、重试与故障降级"]
    E --> F["处理热点、多地域、规则更新与监控"]
```

## 复习方式

第一遍理解每节的概念、流程图、算例和取舍。第二遍遮住答案口述面试题，至少说明“选什么、为什么、何时失效、如何验证”。完整设计题按需求 → 架构 → 算法 → 原子性 → 故障与扩展展开。

## 资料入口

- [Alex Xu / ByteByteGo：Design a Rate Limiter](https://bytebytego.com/courses/system-design-interview/design-a-rate-limiter)
- [Redis：INCR 与限流模式](https://redis.io/docs/latest/commands/incr/)
- [Stripe：实际 API 限流与并发限制](https://docs.stripe.com/rate-limits)
- [Envoy：本地与全局限流](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/other_features/global_rate_limiting)
