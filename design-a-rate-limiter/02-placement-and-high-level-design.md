# 02. 部署位置与高层设计

## 1. 限流器放在哪里

书中由客户端与服务端的区别引出 middleware / API gateway。选择位置时主要看可信边界、业务上下文和运维成本。

| 位置 | 优点 | 代价与边界 |
| --- | --- | --- |
| 客户端 SDK | 可以提前平滑流量、退避重试 | 客户端可被修改，不能独自执行安全限制 |
| API gateway | 入口统一拦截，减少无效流量 | 要保证入口覆盖并处理可信身份 |
| 应用 middleware / 库 | 容易使用业务规则、部署直接 | 多语言维护困难；本地状态不自动全局共享 |
| 独立限流服务 | 规则和算法集中演进 | 增加 RPC 延迟及依赖故障点 |

API gateway 可以自行部署，也可以使用托管产品。“采用网关”和“采用云托管服务”是不同的设计选择。

## 2. 高层架构

```mermaid
flowchart LR
    C["Client"] --> G["Gateway / Middleware"]
    P["规则配置"] --> R["本地规则快照"]
    R --> G
    G --> L["限流逻辑或独立限流服务"]
    L --> S[("Redis 状态分片")]
    L -- "allow" --> G
    G -- "获准" --> A["API Servers"]
    G -- "超限 429" --> C
```

图中 Redis 是逻辑共享状态，可以按 key 分片。它不意味着所有用户都必须共用一台物理服务器。

## 3. 请求处理流程

1. 验证必要的身份信息，并匹配路由与规则。
2. 生成限流 key，例如 `rl:v1:tenant_8:user_123:create_post`。
3. 在状态所属节点执行原子判定与额度更新。
4. 返回允许/拒绝、剩余额度和建议等待时间。
5. 允许后才进入业务处理；拒绝时返回 429。

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant R as Rate Limiter
    participant S as State Store
    participant A as API
    C->>G: Request
    G->>R: Identity + operation + rule version
    R->>S: Atomic check and consume
    S-->>R: Decision + retry hint
    R-->>G: Decision
    alt Allowed
        G->>A: Forward request
        A-->>C: Business response
    else Limited
        G-->>C: 429 + Retry-After
    end
```

不能先转发业务、随后异步扣额度，却仍声称能严格限制准入量。

## 4. 规则与状态为什么分开

规则说明“如何限制”，例如桶容量、补充速率、匹配条件；状态说明“已经用了多少”，例如剩余令牌和上次更新时间。

规则可以从配置中心分发到本地快照，避免每请求读取配置服务。状态需要跟随每次准入变化，分布式部署下必须协调。二者有不同的更新频率和一致性需求。

## 5. 如何选择部署方案

已有网关且规则基于路由和认证用户时，可以从网关集成开始。规则需要深度业务上下文时，可在应用内增加业务级检查。多语言团队共享规则时，可引入独立限流服务。

入口做粗粒度保护、服务内做更细规则也可组合，但应定义额度归属，避免同一规则被重复扣减。

## 6. 面试复习点

- 限流位置是设计决策，不能只背一个答案。
- 身份来源必须可信，API key 等敏感值应避免明文写入 key 或日志。
- 控制面分发规则，数据面执行判断。
- 共享状态解决跨实例协调，原子操作解决并发消费。

[对应面试题与答案](02-placement-and-high-level-design-interview-questions.md)
