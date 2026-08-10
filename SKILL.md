---
name: cross-border-risk-advisor
description: >
  This skill should be used when the user wants to perform cross-border risk
  analysis

  and insurance planning for companies doing overseas business, cross-border
  e-commerce,

  cross-border trade, or exporting products, including:

  market discovery, company anchoring, cross-border intelligence collection,

  risk reasoning (rule engine + LLM), dual-version risk reports (CEO +
  risk-controller),

  insurance coverage gap analysis, and actionable risk roadmap.

  Triggers: "跨境风险", "出海风险", "跨境电商风险", "跨境贸易风险",

  "出海保险规划", "cross-border risk", "overseas risk analysis",

  "跨境风险顾问", "出海雷达", "风险报告", "保险规划".
agent_created: true
disable: true
---

# 跨境风险顾问 V1（Cross-Border Risk Advisor）

> AI 驱动的跨境业务风险情报系统 · 七阶段飞轮 · 7-Stage Flywheel

## 核心原则（不可妥协）

**先卖洞察（不卖保险）** · **先找市场（不找企业）** · **先做诊断（不推产品）**

合规细节见 `references/compliance.md`。**加载 Skill 前必须先读此文件。**

## Skill 目录结构

```
cross-border-risk-advisor/
├── SKILL.md                          # 本文件（入口）
└── references/                       # 方法论与框架文档
    ├── methodology.md                 # 7 阶段飞轮详解 + 触发词库 + Connector 映射
    ├── risk-framework.md             # 9 大风险类别定义 + 规则引擎映射表
    ├── compliance.md                 # 合规与伦理边界（必读）
    ├── data-schema.md               # 数据结构定义（跨境情报/风险/保险/路线图）
    ├── case-library.md              # 跨境风险案例库（四维索引，目标 100+ 条）
    ├── country-risk-db.md          # 主要目标市场国家风险评级表
    ├── country-profile-db.md       # 主要目标市场国家特点简报
    └── insurance-mapping.md        # 风险→保险类别映射表 + 保险规划方法论
```

## 七阶段飞轮

```
市场发现 → 公司锚定 → 跨境情报采集 → 风险推理 → 风险报告 → 保险规划 → 行动路线图
  ①          ②           ③             ④        ⑤         ⑥         ⑦
```

详细方法论见 `references/methodology.md`。

## 使用流程

### Step 0：加载必要 References & Connector 状态检查

加载 Skill 后，**必须依次读取**：

1. `references/compliance.md` — 3 条不可越界的红线
2. `references/methodology.md` — 7 阶段定义 + Connector 数据源映射
3. `references/risk-framework.md` — 9 大风险类别 + 规则引擎映射表
4. `references/data-schema.md` — 报告/案例/保险规划/路线图数据结构
5. `references/case-library.md` — 跨境风险案例库
6. `references/country-risk-db.md` — 国家风险评级表
7. `references/country-profile-db.md` — 国家特点简报
8. `references/insurance-mapping.md` — 风险→保险映射表

**Connector 状态检查**（加载 References 后立即执行）：

本 Skill 依赖天眼查 Connector 获取企业工商数据：

| Connector | 工具前缀 | 核心能力 | 当前状态 |
| --- | --- | --- | --- |
| 天眼查 (tyc-mcp) | `mcp__tyc-mcp__` | 搜索锚定 + 聚合画像 + 能力发现 + 160+ 专项维度 | 见顶部 connector-status |

根据 Connector 可用状态，自动选择数据源策略：

| 状态 | 策略 | 锚定 | 企业画像 | 风险数据 |
| --- | --- | --- | --- | --- |
| TYC 可用 | **天眼查 + WebSearch** | TYC `search_companies` 锚定 → TYC 画像 + 专项维度 | TYC `get_company_basic_profile` → `get_company_capabilities` → `call_tool` | TYC 专项维度 + WebSearch 公开事件 |
| TYC 不可用 | **WebSearch 降级** | WebSearch 搜索公司名 → WebFetch 官网/百科 | WebSearch + WebFetch 逐维度补全 | 仅 LLM 推理 + WebSearch 公开事件 |

### Step 1：标准调用路径

按用户意图选择起点，AI 自行按方法论推理执行（不依赖任何 JS 代码）：

| 用户输入 | 起点阶段 | 工作流 |
| --- | --- | --- |
| "帮我做一份跨境风险分析" | ① 市场发现 | 跑全 7 阶段 |
| "给一家做跨境电商的公司评估风险" | ②-0 公司锚定 | 锚定 → 情报采集 → ④ ⑤ ⑥ ⑦ |
| "生成一份跨境风险报告" | ⑤ | 用现有情报 → 推理 → 输出双版本报告 |
| "出保险规划建议" | ⑥ | 风险分析 → 保险映射 → 保障缺口分析 |
| "7 维度风险对话" | ⑦ | 选维度 → 自由提问 |
| "cross-border risk analysis" | ① | 全 7 阶段 |

> ⚠️ **所有涉及公司名称的查询，必须先经过 ②-0 公司锚定**，确认目标实体后再进入后续阶段。详见 `references/methodology.md` ②-0 节。

### Step 2：公司锚定（②-0 company-anchor）

用户输入公司名称后，**必须先锚定目标实体**，避免同名/子公司/简称歧义：

| 名称类型 | 锚定模式 | 操作 |
| --- | --- | --- |
| 完整企业全称 / 统一社会信用代码 | A 直接锚定 | TYC 可用时：`search_companies` 验证唯一性后锁定；TYC 不可用时：WebSearch 搜索验证 |
| 简称 / 品牌名 / 不确定名称 | B 搜索确认 | TYC 可用时：`search_companies` 返回候选表；TYC 不可用时：WebSearch 辅助确认 |
| 境外公司 / 无工商登记数据 | C WebSearch 降级 | WebSearch + WebFetch 官网/百科补全，标注"境外主体，工商数据有限" |

锚定确认后，**session 内锁定**：

- `company_name`（精确全称）
- `company_id`（天眼查 ID，如 TYC 可用）
- `anchor_source`（tyc / web）
- `anchor_mode`（A / B / C）

后续全阶段使用锁定信息，**不再重新猜测公司名**。

**锚定时额外采集「出海信号」**：

- 海外办公室地址（官网/招聘信息）
- 海外招聘职位（WebSearch 招聘网站）
- 跨境业务描述（官网/新闻）

### Step 3：数据采集

#### 市场发现（① market-discovery）

- **输入**：公司名称（或直接进入②锚定）
- **输出**：目标市场清单（国家/区域代码）
- **数据源**：WebSearch（公司官网/新闻/招聘信息）+ 用户输入
- **关键问题**：
  - 公司当前在哪些国家/区域有业务？
  - 计划进入哪些新市场？
  - 主要收入来源市场是哪些？

#### 跨境情报采集（③ cross-border-intel）

**12 维度跨境专项情报**：

| 维度 | 数据内容 | TYC 来源 | WebSearch/WebFetch |
| --- | --- | --- | --- |
| 目标市场 | 国家/区域清单 | — | 官网/新闻/招聘 |
| 行业分类 | 跨境相关行业标签 | `get_company_basic_profile` | 官网补充 |
| 产业链位置 | 生产/贸易/品牌/平台 | — | WebSearch 供应链分析 |
| 出口规模 | 年出口额/占比 | — | WebSearch 财报/新闻 |
| 供应链结构 | 供应商分布/集中度 | — | WebSearch 供应商信息 |
| 物流模式 | 直邮/海外仓/第三方物流 | — | WebSearch 物流合作伙伴 |
| 本地化程度 | 本地团队/本地实体/本地合作伙伴 | — | WebSearch 本地化信息 |
| 支付方式 | 收款渠道/币种 | — | WebSearch 支付合作伙伴 |
| 合规状态 | 产品认证/数据合规/税务合规 | — | WebSearch 合规信息 |
| 近期事件 | 清关问题/政策影响/诉讼 | `call_tool`（司法维度） | WebSearch 近期新闻 |
| 保险状态 | 现有跨境相关保险 | — | WebSearch（极罕见公开）或用户输入 |
| 补充信息 | 用户提供的额外背景 | 用户输入 | — |

**Connector 策略**（同 founder-radar）：
- TYC 可用：TYC 基础画像 + WebSearch 补充跨境专项
- TYC 不可用：WebSearch + WebFetch 全量采集

#### 案例匹配

从 `references/case-library.md` 按**行业 × 风险类别 × 国家/区域 × 事件类型**四维匹配。

### Step 4：风险推理

**双层推理**：

1. **规则引擎**：根据 `risk-framework.md` 的 9 大风险类别 × 严重度映射表自动命中
2. **LLM 增强**：识别跨境特有隐性风险（文化盲区/合规透支/汇率疲劳/物流失控/知识产权裸奔），按国家风险评级校准（高风险国家 1.5x，中等风险 1.2x，低风险 1.0x）

**跨境特有隐性风险**（LLM 增强触发条件）：

1. **文化盲区**：产品/营销内容未做目标市场文化合规审核
2. **合规透支**：多市场同时进入，但合规资源不足
3. **汇率疲劳**：多币种收款但无汇率对冲机制，利润被汇率波动侵蚀
4. **物流失控**：过度依赖单一物流商/路线，无备选方案
5. **知识产权裸奔**：进入美国/欧洲市场但无 FTO 分析，面临诉讼高风险

### Step 5：输出（双版本报告）

#### 创始人/CEO 版（战略洞察）

- 一页纸执行摘要（整体风险评级 + 前 3 大高风险类别 + 行业对标 + 保险规划概览）
- 风险热区图（雷达图/热力图可视化）
- 目标市场风险评估（分国家/区域展开）
- AI 发现的盲区（核心亮点：揭示创始人忽略的隐性风险）
- 行业案例对标（3-5 条最相关案例）
- 下一步建议（3-5 条高优先级行动）
- 免责声明（强制底部）

#### 风控/财务负责人版（执行指南）

- 详细风险分析（逐风险展开：描述 + 触发条件 + 预估损失金额区间 + 监测建议）
- 保险保障缺口分析表（风险点 | 当前覆盖 | 建议覆盖 | 优先级）
- 保险规划详细方案（推荐保险类别 + 建议保额区间 + 预算估算区间 + 采购时间表）
- 行动路线图（高/中/低优先级行动，含负责人/时间表/成本估算/成功指标）
- 风险监测清单（关键指标 | 监测频率 | 数据来源）
- 免责声明（强制底部）

### Step 6：保险规划（⑥ insurance-planning）

**风险→保险映射表**（核心资产，详见 `references/insurance-mapping.md`）：

| 风险类别 | 对应保险类别 |
| --- | --- |
| 关税变化/贸易壁垒 | 贸易信用险 |
| 产品认证风险/产品责任 | 产品责任险 |
| 数据隐私风险 | 网络安全责任险 |
| 汇率风险 | 汇率对冲工具（非保险）/ 贸易信用险 |
| 供应商中断/物流中断 | 供应链保险/营业中断险 |
| 海关清关延迟 | 贸易信用险/营业中断险 |
| 地缘政治风险 | 政治风险保险 |
| 专利诉讼/商标抢注 | 知识产权侵权险 |
| 仓储安全/最后一公里 | 财产险/仓储责任险/配送责任险 |

**输出格式**：

- 保险保障缺口分析表（已覆盖/部分覆盖/未覆盖）
- 保险规划建议（按风险优先级排序）
- 预算估算（仅给区间，不给具体报价）
- 采购建议（自保 vs 投保 vs 风险转移）

### Step 7：行动路线图（⑦ action-roadmap）

**目的**：将风险分析和保险规划转化为可执行的行动计划

**输出**：

- 优先级排序的行动清单（高/中/低优先级）
- 时间表（短期 <3 个月 / 中期 3-6 个月 / 长期 >6 个月）
- 责任方建议（内部团队 vs 外部顾问）
- 成本估算（每个行动的预估成本区间）
- 成功指标（如何衡量行动效果）

---

## 重要提示

### 合规自检

每次生成报告/保险规划后，**强制自检 15 词违禁词**：

- 核心 12 词：保额/报价/投保/险种/产品链接/销售/加微/私聊/优惠/限时/保单/退保
- 补充 3 词：保险/保费/理赔
- 新增 5 词（保险规划上下文）：具体产品名称/保险公司名称/保单号/佣金/返佣

命中任一需重新生成或人工干预。

### 保险规划合规边界

- ❌ **禁出现**：具体保险产品名称、保险公司名称、具体报价、销售链接
- ✅ **可提及**：保险类别、风险覆盖建议、保额区间（非具体数字）、预算区间
- **核心原则**：先卖洞察，后人工介入保险采购

### 案例库引用

在报告/保险规划中引用案例时，标注案例编号（如 case_cb_001）和来源。

用户新增案例时，按 `references/data-schema.md` 第 5 节的 normalizeCase 流程处理。

---

## 触发词库

完整触发词见 `references/methodology.md` 末节。核心触发词：

- 跨境风险顾问 / cross-border risk advisor
- 出海风险 / overseas risk
- 跨境电商风险 / cross-border e-commerce risk
- 跨境贸易风险 / cross-border trade risk
- 风险报告 / risk report
- 保险规划 / insurance planning
- 保障缺口分析 / coverage gap analysis
- 行动路线图 / action roadmap
- 7 阶段飞轮 / 7-stage flywheel
- 先卖洞察 / sell insights first

---

## 版本

- **V1 M1** 7 阶段飞轮框架 + 双版本报告 + 保险规划 + 行动路线图
- **V1 M2** 9 大风险类别 + 规则引擎 + LLM 增强推理
- **V1 M3** 案例库工程化（目标 100+ 条）+ 国家风险数据库
- **V1 M4** 报告可视化（Chart.js 雷达图/热力图）+ HTML 模板
