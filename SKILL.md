---
name: project-deep-dive
description: Use when needing to systematically understand a codebase, learn project architecture, map entity state machines, or trace core business flows -- produces interactive HTML diagram files
---

# Project Deep Dive

系统化分析项目代码，生成交互式 HTML 图表文件。解决"接手项目理解停留在表面、开发时重复造轮子"的问题。

## 前提

此 skill 会在项目根目录的 `docs/project-deep-dive/` 下生成 HTML 文件。确认用户同意后开始。

## 产出文件

| 文件 | 内容 |
|------|------|
| `index.html` | 导航首页 |
| `01-architecture-overview.html` | 模块结构、分层依赖 |
| `02-entity-relationship.html` | 核心表 ER 图 |
| `03-state-machines.html` | 核心实体状态转移图（含字段联动） |
| `04-core-flows.html` | 核心业务流程时序图 |
| `05-api-inventory.html` | 关键接口清单（可搜索） |

## 工具策略

- **优先 codegraph**：存在 `.codegraph/` 时，用 `codegraph_explore`（理解流程）、`codegraph_node`（读单个符号/文件）、`codegraph_callers`（追踪调用者）、`codegraph_search`（按名搜索符号）
- **回退**：无 codegraph 时用 grep/find + Read

## 执行流程

按以下五个阶段顺序执行。每个阶段完成后向用户报告进度。

---

### Phase 1 — 业务理解

**目标**：建立"代码→业务"的关联，确定核心场景。

**步骤**：

1. 读项目文档：README、docs/ 目录、CLAUDE.md、项目根目录的 .md 文件
2. 扫描构建文件（pom.xml / build.gradle / package.json），确定项目名称、技术栈、模块列表
3. 扫描 entity/model/domain 类，识别核心业务实体
4. 扫描 API 入口（Controller、JSF Facade、REST 接口），识别对外提供的能力
5. 综合分析：
   - 项目解决什么问题？服务于谁？
   - 核心业务实体有哪些？
   - 最重要的 3-5 个业务场景是什么？
6. 若核心场景不明确，向用户提**一个**确认问题（使用 AskUserQuestion），例如：「我识别到以下核心场景：A、B、C。是否正确？还有遗漏吗？」

**产出**：内部笔记（不生成文件），用于后续阶段。

---

### Phase 2 — 架构扫描

产出一个页面：

#### 📄 01-architecture-overview.html — 架构总览

**分析步骤**：
1. 解析构建文件中的模块依赖关系
2. 识别分层（如 api → service → dao），确定每层的职责
3. 找到所有入口点，分类统计：
   - HTTP Controller / REST 接口
   - RPC Facade（如 JSF、Dubbo）
   - MQ 消费者（Listener）
   - 定时任务（Scheduled Job / Cron）

**页面内容结构**：
```html
<h1>架构总览</h1>

<!-- 图1：分层架构 -->
<h2>1. 分层架构图</h2>
<div class="diagram-wrapper">
  <p class="diagram-desc">项目分为 N 层，从上到下依次为：接入层 → 业务层 → 数据层。</p>
  <pre class="mermaid">
    flowchart TB
      subgraph 接入层["接入层"]
        A["Controller / Facade"]
      end
      subgraph 业务层["业务层"]
        B["BizService"]
      end
      接入层 --> 业务层
  </pre>
</div>

<!-- 图2：入口统计 -->
<h2>2. 入口统计图</h2>
<div class="diagram-wrapper">
  <p class="diagram-desc">系统共有 N 类入口：JSF Facade M 个、MQ 消费者 K 个...</p>
  <pre class="mermaid">
    flowchart LR
      subgraph JSF["JSF Facade 接口（M 个）"]
        ...各 Facade 名称
      end
  </pre>
</div>

<!-- 图3（可选）：模块依赖 -->
<h2>3. 模块依赖拓扑</h2>
<div class="diagram-wrapper">
  <p class="diagram-desc">模块间的 Maven/Gradle 依赖关系。</p>
  <pre class="mermaid">
    flowchart LR
      web --> service --> dao
  </pre>
</div>
```

使用 HTML 模板（见 `references/html-template.html`），Mermaid.js 从 `references/mermaid.min.js` 读取后以 `<script>` 标签内联嵌入 HTML。

---

### Phase 3 — 核心实体与状态机分析

本阶段产出两个页面，职责严格分开：

#### 📄 02-entity-relationship.html — 实体关系图

**只放 ER 图，不放状态机。** 覆盖所有核心业务表（≤15 个，排除配置/日志表），无论是否有状态枚举。

**分析步骤**：
1. 找到所有 entity 类（@TableName / @Entity 注解，或按 entity 目录约定）
2. 筛选核心业务表，排除配置表、日志表、审计表
3. 提取每个实体的**全部字段**（字段名、类型、PK/FK 标记、中文注释）
4. 确定实体间关系（通过外键字段名、代码中的关联查询、或 JOIN 语句）

**页面内容结构**：
```html
<h1>实体关系图</h1>
<p>说明文字：项目共 N 个核心业务表，下图展示其关系和完整字段。</p>

<div class="diagram-wrapper">
  <p class="diagram-desc">核心业务表 ER 图</p>
  <pre class="mermaid">
    erDiagram
      优惠券 {
        bigint id PK
        varchar coupon_code
        int state "状态"
        bigint order_id FK "关联订单"
        varchar user_pin
        datetime create_time
        datetime redeem_time
        ...全部字段
      }
      订单 ||--|{ 优惠券 : "关联"
  </pre>
</div>
```

**ER 图规则**：
- 每个实体列出**全部字段**（字段名用英文原样，类型用数据库类型，注释用中文双引号包裹）
- 实体名用中文（便于理解），但在标题处标注英文类名
- 若实体超过 15 个，按业务领域拆分为多个 ER 图，每个图一个 `diagram-wrapper`

---

#### 📄 03-state-machines.html — 状态机与字段联动

**只放有状态枚举的实体的状态转移分析。** 每个实体包含：一个状态转移图 + 一个状态变更明细表。

**分析步骤**：
1. 找到所有状态/类型枚举类（名称含 State/Status/Type 的枚举）
2. 对每个核心状态枚举：
   a. 用 `codegraph_callers` 追踪该枚举的所有引用点
   b. 在引用点中找到执行状态变更的代码（setter 调用、MyBatis-Plus `.set()` 链、mapper update 调用）
   c. **关键**：在同一个方法/事务中，找出与状态字段**一起被更新**的其他数据库字段
   d. 记录：`旧状态 → 新状态`，触发者（Service/Job 的类名.方法名），伴随变更的字段列表，变更时机说明

**页面内容结构（每个有状态的实体重复此结构）**：
```html
<h2>优惠券状态机（LotteryCouponRecord.state）</h2>
<p>枚举类：LotteryCouponStateEnum，共 N 个状态值。</p>

<!-- 状态转移图 -->
<div class="diagram-wrapper">
  <p class="diagram-desc">优惠券状态转移图</p>
  <pre class="mermaid">
    stateDiagram-v2
      [*] --> 待发放 : 创建券
      待发放 --> 已发放 : CouponService.issue
      已发放 --> 已领取 : TicketBiz.exchange
      已领取 --> 已使用 : 用户核销
      已发放 --> 已过期 : ExpireJob
      已领取 --> 已过期 : ExpireJob
  </pre>
</div>

<!-- 状态变更明细表 -->
<h3>状态变更明细</h3>
<table>
  <thead>
    <tr><th>旧状态</th><th>新状态</th><th>触发者</th><th>伴随变更字段</th><th>说明</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>待发放</td><td>已发放</td>
      <td>CouponService.issue</td>
      <td>issue_time, batch_id</td>
      <td>发券时写入批次号和发放时间</td>
    </tr>
    <tr>
      <td>已发放</td><td>已领取</td>
      <td>TicketBiz.exchange</td>
      <td>redeem_time, user_pin</td>
      <td>用户领券时写入领取时间和用户标识</td>
    </tr>
  </tbody>
</table>
```

**状态机规则**：
- 转移边上标注触发者（`类名.方法名`）
- `note` 不用来标注字段变更（信息太多会挤），改用下方明细表
- 明细表每行对应一条状态转移，列出伴随变更的所有数据库字段
- 若一个实体有多个状态字段（如 state + pay_status），分别画独立的状态机

---

### Phase 4 — 核心流程追踪

产出一个页面：

#### 📄 04-core-flows.html — 核心业务流程时序图

**每个核心场景一个 `diagram-wrapper`**，包含时序图和流程说明。

**分析步骤**：
1. 选择 Phase 1 中确认的最重要的 2-3 个场景
2. 对每个场景：
   a. 用 `codegraph_explore` 追踪从入口到数据库的完整调用链
   b. 识别异步分支（MQ 发送/消费、定时任务触发）
   c. 记录关键数据传递（什么参数、什么返回值）

**页面内容结构**：
```html
<h1>核心业务流程</h1>
<p>以下为项目最核心的 N 个业务场景的端到端调用时序图。</p>

<h2>1. 购买流程</h2>
<p>用户从下单到支付完成的完整链路。涉及 OrderService、PayService、CouponService。</p>
<div class="diagram-wrapper">
  <p class="diagram-desc">购买流程时序图</p>
  <pre class="mermaid">
    sequenceDiagram
      participant 用户
      participant 网关
      participant 订单服务
      participant 支付服务
      用户->>网关: 提交订单
      网关->>订单服务: 创建订单
      订单服务-->>网关: 返回订单号
      网关->>支付服务: 发起支付
      支付服务-)订单服务: 支付回调（异步）
      Note over 支付服务,订单服务: MQ topic: pay_callback
  </pre>
</div>

<h2>2. 开奖流程</h2>
<p>...</p>
<div class="diagram-wrapper">
  ...
</div>
```

**时序图规则**：
- 每个图最多 **8 个参与者**（超过则合并同层级的服务为一个参与者）
- 同步调用用 `->>` 实线，返回用 `-->>` 虚线
- 异步路径（MQ）用 `-)` 虚线箭头，配合 `Note over` 标注 topic 名称
- 关键数据在箭头标签中注明（如 `orderNo`, `couponId`）
- 每个流程的 `<h2>` 标题前加简短中文说明，交代这个流程做什么、涉及哪些服务

---

### Phase 5 — 接口清单与索引

产出两个页面：

#### 📄 05-api-inventory.html — 接口清单

**可搜索的服务接口目录**，防止后续开发重复造轮子。

**分析步骤**：
1. 扫描所有 service 接口（interface），提取方法签名和简要用途
2. 按业务领域分组（用 package 路径或语义聚合）
3. 标注每个接口的层级（Facade / BizService / BaseService / Mapper）

**页面内容结构**：
```html
<h1>接口清单</h1>
<p>项目共 N 个服务接口、M 个方法。输入关键词搜索：</p>
<input class="search-box" type="text" placeholder="搜索接口名、方法名、用途..." oninput="filterTable(this)">

<h2>彩票领域</h2>
<table>
  <thead>
    <tr><th>接口名</th><th>方法名</th><th>层级</th><th>所在文件</th><th>用途说明</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>ILotteryTicketBizService</td>
      <td>queryLotteryCoupon</td>
      <td>BizService</td>
      <td>jr-lottery-service/.../ILotteryTicketBizService.java</td>
      <td>查询用户的彩票券列表</td>
    </tr>
  </tbody>
</table>

<h2>充值领域</h2>
<table>...</table>
```

**表格规则**：
- 按业务领域分组，每组一个 `<h2>` + `<table>`
- 接口名和方法名保持英文原样
- 用途说明用简短中文（一句话）
- 层级标注清晰：Facade（对外暴露）、BizService（业务逻辑）、BaseService（数据访问封装）、Mapper（直接 SQL）

---

#### 📄 index.html — 导航首页

**纯链接页面，不含图表。**

**页面内容结构**：
```html
<h1>项目名称 — Deep Dive 全景图</h1>
<p>生成时间：YYYY-MM-DD。以下是项目的全方位分析报告。</p>

<div class="cards">
  <a class="card" href="01-architecture-overview.html">
    <h3>🏗️ 架构总览</h3>
    <p>模块结构、分层依赖、入口统计</p>
  </a>
  <a class="card" href="02-entity-relationship.html">
    <h3>📊 实体关系</h3>
    <p>N 个核心业务表的 ER 图（含全部字段）</p>
  </a>
  <a class="card" href="03-state-machines.html">
    <h3>🔄 状态机</h3>
    <p>N 个实体的状态转移图 + 字段联动明细</p>
  </a>
  <a class="card" href="04-core-flows.html">
    <h3>🔀 核心流程</h3>
    <p>N 个核心业务场景的时序图</p>
  </a>
  <a class="card" href="05-api-inventory.html">
    <h3>📋 接口清单</h3>
    <p>N 个服务接口、M 个方法（可搜索）</p>
  </a>
</div>
```

---

## HTML 生成规则

### 模板使用

读取 `references/html-template.html` 作为 HTML 骨架。每个页面的生成方式：

1. 读取模板内容
2. 替换 `{{TITLE}}` 为页面标题
3. 替换 `{{CONTENT}}` 为该页面的图表和说明。**每个 Mermaid 图必须用以下结构包裹**：

```html
<div class="diagram-wrapper">
  <p class="diagram-desc">这里写这个图的中文说明</p>
  <pre class="mermaid">
    图表代码
  </pre>
</div>
```

模板会自动为每个 `.diagram-wrapper` 注入缩放工具栏（放大/缩小/适合屏幕/1:1/全屏）和拖拽平移能力。不要在 `.diagram-wrapper` 外直接写 `<pre class="mermaid">`。
4. 替换 `{{NAV_ACTIVE}}` 为当前页面的导航高亮标记
5. 读取 `references/mermaid.min.js` 的内容，替换模板中的 `{{MERMAID_JS}}` 占位符
6. 写入到 `docs/project-deep-dive/` 目录

### Mermaid 图表约束

- 单个图最多 **40 个节点**（超过则按子领域拆分为多个图）
- 时序图最多 **8 个参与者**
- 中文标签必须用**双引号**包裹：`A["购买流程"] --> B["生成订单"]`
- 状态名中文同样需要引号：`state "已发放" as issued`
- ER 图仅包含核心业务表（≤15个）
- 每个图上方加一段中文说明文字，解释这个图在讲什么

### 中文标注规范

- 图表节点、状态名、关系描述全部使用中文
- 代码符号保持英文原样，附中文注释：`LotteryTicketBizService（彩票券业务）`
- 字段名保持英文原样（因为是数据库列名）

## Mermaid 语法参考

生成图表时参考 `references/mermaid-patterns.md` 中的语法示例，避免语法错误。

## 执行要点

1. **增量交付**：每个 Phase 完成后告知用户进度和生成了哪些文件
2. **边分析边输出**：不要等到全部分析完才生成文件，每个阶段的产出立即写入
3. **不要猜测**：如果某个流程追踪不到完整链路，在图表中用虚线框标注「待确认」
4. **适应项目规模**：小项目可以合并阶段，大项目每个阶段都要完整执行
5. **输出目录**：所有文件统一放在项目根目录的 `docs/project-deep-dive/` 下
