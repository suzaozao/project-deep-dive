# Mermaid 语法速查（中文标注）

生成图表时参考以下语法示例，避免常见错误。

## 1. stateDiagram-v2 — 状态转移图

```mermaid
stateDiagram-v2
    [*] --> 待发放 : 创建券
    待发放 --> 已发放 : 发券服务.发放
    已发放 --> 已领取 : 用户领取
    note right of 已领取 : 同时更新：redeem_time, user_pin
    已领取 --> 已使用 : 用户使用
    已发放 --> 已过期 : 过期定时任务
    已领取 --> 已过期 : 过期定时任务
    已使用 --> [*]
    已过期 --> [*]
```

**要点**：
- 中文状态名直接使用，不需要引号（stateDiagram-v2 支持 Unicode）
- 转移边上标注触发者：`状态A --> 状态B : 触发服务.方法`
- `note right of 状态名 : 内容` 标注伴随变更的字段
- `[*]` 表示初始/终止状态

## 2. erDiagram — 实体关系图

```mermaid
erDiagram
    用户 ||--o{ 订单 : "下单"
    订单 ||--|{ 订单明细 : "包含"
    订单 }o--|| 优惠券 : "使用"
    优惠券 {
        bigint id PK
        varchar coupon_code
        int state "状态：0待发放/1已发放/2已领取"
        datetime create_time
        datetime redeem_time "领取时间"
    }
```

**要点**：
- 关系标记：`||` 一对一，`o{` 零到多，`|{` 一到多，`}o` 多对零/一
- 字段格式：`type name "注释"`
- 中文实体名和关系描述需要用双引号包裹（关系标签部分）

## 3. sequenceDiagram — 时序图

```mermaid
sequenceDiagram
    participant 用户
    participant 网关
    participant 订单服务
    participant 消息队列
    participant 发券服务

    用户->>网关: 提交订单
    网关->>订单服务: 创建订单
    activate 订单服务
    订单服务->>订单服务: 校验库存
    alt 库存充足
        订单服务-->>网关: 订单创建成功
        订单服务-)消息队列: 发送发券消息
        Note over 消息队列: topic: order_success
        消息队列-)发券服务: 消费消息
        发券服务->>发券服务: 生成券码
    else 库存不足
        订单服务-->>网关: 下单失败
    end
    deactivate 订单服务
    网关-->>用户: 返回结果
```

**要点**：
- `participant` 声明参与者，控制显示顺序
- `->>` 同步实线，`-->>` 同步虚线（返回），`-)` 异步（MQ）
- `activate` / `deactivate` 标注活跃期
- `alt/else/end` 条件分支，`opt/end` 可选，`loop/end` 循环
- `Note over 参与者: 内容` 添加说明

## 4. flowchart + subgraph — 泳道/分层图

```mermaid
flowchart TB
    subgraph 接入层["接入层"]
        A["HTTP 网关"]
        B["JSF Facade"]
    end
    subgraph 业务层["业务层"]
        C["订单服务"]
        D["券服务"]
    end
    subgraph 数据层["数据层"]
        E["MySQL"]
        F["Redis 缓存"]
    end

    A --> C
    B --> C
    C --> D
    C --> E
    D --> E
    C --> F

    style 接入层 fill:#e3f2fd,stroke:#1565c0
    style 业务层 fill:#e8f5e9,stroke:#2e7d32
    style 数据层 fill:#fff3e0,stroke:#e65100
```

**要点**：
- `subgraph id["显示名"]` 定义泳道/分层
- 中文节点名必须用双引号：`A["中文名"]`
- `style 子图id fill:色值,stroke:色值` 设置背景色
- `TB` 从上到下，`LR` 从左到右

## 5. block-beta — 模块拓扑图

```mermaid
block-beta
    columns 3
    接口层["API 接口层"]:3
    block:业务层:3
        columns 3
        订单服务 券服务 活动服务
    end
    block:基础层:3
        columns 2
        数据库访问 缓存服务
    end
    接口层 --> 业务层
    业务层 --> 基础层
```

**要点**：
- `columns N` 定义列数
- `名称:N` 表示占 N 列宽度
- `block:id:N ... end` 定义嵌套块
- 中文名直接使用或用 `id["中文名"]` 形式

## 常见错误

| 错误 | 修复 |
|------|------|
| flowchart 中文节点不加引号 → 渲染失败 | 用 `A["中文"]` 格式 |
| stateDiagram 用 `-->` 而非 `-->` | 确保箭头无多余空格 |
| sequenceDiagram 参与者太多 → 挤压 | 最多 8 个参与者 |
| 单图节点超过 40 个 → 渲染缓慢或失败 | 按领域拆分为多个图 |
| erDiagram 字段注释不加引号 | 用 `type name "注释"` |
