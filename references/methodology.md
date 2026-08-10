# 七阶段飞轮详解 + Connector 数据源映射

> Cross-Border Risk Advisor V1 · 7-Stage Flywheel Methodology

---

## 阶段总览

| 阶段 | 名称 | 输入 | 输出 | 核心工具 |
| --- | --- | --- | --- | --- |
| ① | 市场发现 | 公司名/行业/目标市场 | 目标市场清单 | WebSearch + 用户输入 |
| ② | 公司锚定 | 公司名称 | 锚定实体（锁定 session） | TYC / WebSearch |
| ③ | 跨境情报采集 | 锚定实体 + 目标市场 | 12 维度跨境情报 | TYC + WebSearch + 国家 DB |
| ④ | 风险推理 | 跨境情报 + 案例库 | 9 大风险分析结果 | 规则引擎 + LLM |
| ⑤ | 风险报告 | 风险分析结果 | 双版本报告（CEO + 风控） | HTML 模板 + Chart.js |
| ⑥ | 保险规划 | 风险分析结果 | 保障缺口分析 + 保险规划方案 | insurance-mapping.md |
| ⑦ | 行动路线图 | 保险规划方案 | 优先级行动清单 + 监测清单 | LLM 生成 |

---

## ① 市场发现（market-discovery）

### 目的

识别公司当前/计划进入的目标市场（国家/区域），为后续跨境情报采集和风险推理提供地理维度。

### 输入

- 公司名称（或直接跳过进入 ② 锚定）
- 用户输入的目标市场（如有）
- 公司官网/新闻中提及的市场信息

### 输出

```json
{
  "targetMarkets": ["US", "EU", "JP", "SEA"],
  "marketSource": "company_website",
  "marketDetails": [
    {
      "countryCode": "US",
      "countryName": "美国",
      "discoveryMethod": "官网提及+招聘信息",
      "confidence": "high"
    }
  ]
}
```

### 数据源

| 数据源 | 搜索策略 | 提取信息 |
| --- | --- | --- |
| 公司官网 | WebFetch 官网 "关于我们"/"全球业务" | 市场列表/海外办公室 |
| 招聘网站 | WebSearch "公司名 + 海外招聘 + 美国/欧洲" | 目标市场本地团队 |
| 新闻/PR | WebSearch "公司名 + 出海 + 美国/欧洲" | 市场进入新闻 |
| 用户输入 | 直接询问 | 计划进入的新市场 |

### 关键问题（向用户确认）

1. 公司当前在哪些国家/区域有业务？
2. 计划进入哪些新市场？
3. 主要收入来源市场是哪些？
4. 是否有市场退出计划？

---

## ② 公司锚定（company-anchor）

> **完全复用** `founder-radar-analyst` 的三模式锚定流程。

### 三模式锚定

| 名称类型 | 锚定模式 | 操作 |
| --- | --- | --- |
| 完整企业全称 / 统一社会信用代码 | A 直接锚定 | TYC 可用时：`search_companies` 验证唯一性后锁定；TYC 不可用时：WebSearch 搜索验证 |
| 简称 / 品牌名 / 不确定名称 | B 搜索确认 | TYC 可用时：`search_companies` 返回候选表；TYC 不可用时：WebSearch 辅助确认 |
| 境外公司 / 无工商登记数据 | C WebSearch 降级 | WebSearch + WebFetch 官网/百科补全，标注"境外主体，工商数据有限" |

### 锚定后锁定（session 内）

```json
{
  "anchor": {
    "company_name": "深圳XX科技有限公司",
    "company_id": "tyc_XXXXXX",
    "anchor_source": "tyc",
    "anchor_mode": "B",
    "anchor_time": "2026-07-07T09:00:00+08:00"
  }
}
```

### 锚定时额外采集「出海信号」

| 信号类型 | 采集方法 | 存储位置 |
| --- | --- | --- |
| 海外办公室地址 | WebFetch 官网 "联系我们"/"全球办公室" | `crossBorderIntel.marketDetails[].localEntity` |
| 海外招聘职位 | WebSearch "公司名 + 海外招聘" | `crossBorderIntel.marketDetails[].localTeamSize` |
| 跨境业务描述 | WebFetch 官网 "业务介绍"/"产品" | `crossBorderIntel.industryChainPosition` |
| 物流合作伙伴 | WebSearch "公司名 + 物流合作 + 海外仓" | `crossBorderIntel.logistics.providers` |
| 支付合作伙伴 | WebSearch "公司名 + 支付 + PayPal/Stripe" | `crossBorderIntel.payment.channels` |

---

## ③ 跨境情报采集（cross-border-intel）

### 12 维度跨境专项情报

#### 维度 1：目标市场

- **数据内容**：国家/区域清单（ISO 3166-1 alpha-2 代码）
- **TYC 来源**：—
- **WebSearch/WebFetch**：官网/新闻/招聘
- **存储路径**：`crossBorderIntel.targetMarkets` + `crossBorderIntel.marketDetails[]`

#### 维度 2：行业分类

- **数据内容**：跨境相关行业标签（cross_border_ecom / logistics / consumer_brand / cross_border_payment / 等）
- **TYC 来源**：`get_company_basic_profile`
- **WebSearch/WebFetch**：官网补充
- **存储路径**：`company.industry`

#### 维度 3：产业链位置

- **数据内容**：生产/贸易/品牌/平台/综合
- **TYC 来源**：—
- **WebSearch/WebFetch**：WebSearch 供应链分析
- **存储路径**：`crossBorderIntel.industryChainPosition`

#### 维度 4：出口规模

- **数据内容**：年出口额/占比
- **TYC 来源**：—
- **WebSearch/WebFetch**：WebSearch 财报/新闻
- **存储路径**：`crossBorderIntel.exportScale`

#### 维度 5：供应链结构

- **数据内容**：供应商分布/集中度（单一供应商占比 >50% 为高风险）
- **TYC 来源**：—
- **WebSearch/WebFetch**：WebSearch 供应商信息
- **存储路径**：`crossBorderIntel.supplyChain`

#### 维度 6：物流模式

- **数据内容**：直邮/海外仓/第三方物流/混合
- **TYC 来源**：—
- **WebSearch/WebFetch**：WebSearch 物流合作伙伴
- **存储路径**：`crossBorderIntel.logistics`

#### 维度 7：本地化程度

- **数据内容**：本地团队（人数）/本地实体（是/否）/本地合作伙伴（名称）
- **TYC 来源**：—
- **WebSearch/WebFetch**：WebSearch 本地化信息
- **存储路径**：`crossBorderIntel.marketDetails[].localEntity` + `localTeamSize`

#### 维度 8：支付方式

- **数据内容**：收款渠道（PayPal/Stripe/信用卡/本地支付）/币种（USD/EUR/JPY/等）
- **TYC 来源**：—
- **WebSearch/WebFetch**：WebSearch 支付合作伙伴
- **存储路径**：`crossBorderIntel.payment`

#### 维度 9：合规状态

- **数据内容**：
  - 产品认证（CE/FCC/PSE/等）
  - 数据隐私（GDPR/CCPA/PIPL 合规状态）
  - 税务合规（本地税号/转移定价）
  - 劳动法（本地劳动合同/社保）
- **TYC 来源**：—
- **WebSearch/WebFetch**：WebSearch 合规信息
- **存储路径**：`crossBorderIntel.compliance`

#### 维度 10：近期事件

- **数据内容**：清关问题/政策影响/诉讼/行政处罚
- **TYC 来源**：`call_tool`（司法维度/行政处罚维度）
- **WebSearch/WebFetch**：WebSearch 近期新闻
- **存储路径**：`crossBorderIntel.recentEvents`

#### 维度 11：保险状态

- **数据内容**：现有跨境相关保险（货物运输险/产品责任险/等）
- **TYC 来源**：—
- **WebSearch/WebFetch**：WebSearch（极罕见公开）或用户输入
- **存储路径**：`crossBorderIntel.insuranceStatus`

#### 维度 12：补充信息

- **数据内容**：用户提供的额外背景
- **TYC 来源**：用户输入
- **WebSearch/WebFetch**：—
- **存储路径**：`crossBorderIntel.supplementaryInfo`

### Connector 策略

| 状态 | 策略 | 锚定 | 企业画像 | 风险数据 |
| --- | --- | --- | --- | --- |
| TYC 可用 | **天眼查 + WebSearch** | TYC `search_companies` 锚定 → TYC 画像 + 专项维度 | TYC `get_company_basic_profile` → `get_company_capabilities` → `call_tool` | TYC 专项维度 + WebSearch 公开事件 |
| TYC 不可用 | **WebSearch 降级** | WebSearch 搜索公司名 → WebFetch 官网/百科 | WebSearch + WebFetch 逐维度补全 | 仅 LLM 推理 + WebSearch 公开事件 |

---

## ④ 风险推理（risk-engine + llm-reasoner）

### 9 大风险类别（规则引擎映射表）

详见 `risk-framework.md`。

### 双层推理

#### 第一层：规则引擎

根据 `risk-framework.md` 的 9 大风险类别 × 严重度映射表自动命中。

**命中逻辑**：

```python
for risk in risk_framework:
    if risk.trigger_condition matches crossBorderIntel:
        hit_risks.append(risk)
```

#### 第二层：LLM 增强

识别跨境特有隐性风险，按国家风险评级校准严重度。

**跨境特有隐性风险**（LLM 增强触发条件）：

1. **文化盲区**：产品/营销内容未做目标市场文化合规审核
   - 触发：内容/品牌类公司 + 目标市场有文化/宗教敏感性（中东/印度/东南亚）
   - 推理提示："该公司在中东市场推广时，是否考虑了伊斯兰文化禁忌？"

2. **合规透支**：多市场同时进入，但合规资源不足
   - 触发：目标市场数量 >3 + 团队规模 <200
   - 推理提示："同时进入 4 个市场，但合规团队仅 2 人，可能存在合规资源不足风险。"

3. **汇率疲劳**：多币种收款但无汇率对冲机制，利润被汇率波动侵蚀
   - 触发：支付币种数量 >2 + `crossBorderIntel.payment.fxHedge == false`
   - 推理提示："多币种收款但未做汇率对冲，建议评估汇率波动对利润率的影响。"

4. **物流失控**：过度依赖单一物流商/路线，无备选方案
   - 触发：`crossBorderIntel.logistics.concentrationRisk == "高"`
   - 推理提示："单一物流商占比 >80%，建议建立备选物流方案。"

5. **知识产权裸奔**：进入美国/欧洲市场但无 FTO 分析，面临诉讼高风险
   - 触发：技术类产品 + 目标市场包含 US/EU + 无 FTO 分析记录
   - 推理提示："进入美国市场前未做 FTO（自由实施）分析，面临专利诉讼高风险。"

#### 国家风险校准

根据 `country-risk-db.md` 的风险倍率调整严重度：

| 国家风险评级 | 风险倍率 | 严重度调整 |
| --- | --- | --- |
| 高（东南亚/印度/中东/拉美） | 1.5x | 严重度升一级（中→高，低→中） |
| 中（美国/欧盟/韩国） | 1.2x | 严重度保持不变 |
| 低（日本/澳洲/加拿大） | 1.0x | 严重度保持不变 |

**校准逻辑**：

```python
for risk in hit_risks:
    for market in risk.sourceMarkets:
        risk_multiplier = country_risk_db[market].risk_multiplier
        if risk_multiplier >= 1.5 and risk.severity == "medium":
            risk.severity = "high"
        elif risk_multiplier >= 1.5 and risk.severity == "low":
            risk.severity = "medium"
```

---

## ⑤ 风险报告（risk-report）

### 双版本输出

#### 创始人/CEO 版（战略洞察）

**核心定位**：一页纸执行摘要 + 高风险预警 + 行业对标 + 保险规划概览

**报告结构**：

1. **执行摘要**（1 页）
   - 整体风险评级（高/中/低）
   - 前 3 大高风险类别
   - 行业对标（与同行业已出海公司对比）
   - 保险规划概览（仅方向性建议）

2. **风险热区图**（可视化）
   - Chart.js 雷达图：9 大风险类别评分
   - 颜色编码：🔴 高 / 🟡 中 / 🟢 低

3. **目标市场风险评估**（分国家/区域）
   - 美国：高风险（详情展开）
   - 欧盟：高风险（详情展开）
   - 日本：中风险（详情展开）

4. **AI 发现的盲区**（核心亮点）
   - 您可能忽略的风险点 1
   - 您可能忽略的风险点 2

5. **行业案例对标**
   - 案例 1：XXX 公司因 XX 风险损失 YY 金额
   - 案例 2：...

6. **下一步建议**（3-5 条高优先级行动）

7. **免责声明**（强制底部）

#### 风控/财务负责人版（执行指南）

**核心定位**：详细风险分析 + 量化损失估算 + 可行动建议 + 保险规划详细方案 + 采购时间表

**报告结构**：

1. **详细风险分析**（逐风险展开）
   - 风险描述
   - 触发条件
   - 预估损失金额区间
   - 监测建议

2. **保险保障缺口分析**（表格）
   - 风险点 | 当前覆盖 | 建议覆盖 | 优先级

3. **保险规划详细方案**
   - 推荐的保险类别
   - 建议保额区间
   - 预算估算区间
   - 采购时间表

4. **行动路线图**（详细版）
   - 高优先级行动（3-5 条）
   - 中优先级行动（5-10 条）
   - 低优先级行动（按需）
   - 每条行动含：负责人/时间表/成本估算/成功指标

5. **风险监测清单**
   - 关键指标 | 监测频率 | 数据来源

6. **免责声明**（强制底部）

### 输出格式

- **创始人/CEO 版**：独立 HTML 页（类似 founder-radar 的预警卡）
- **风控/财务负责人版**：独立 HTML 页 + PDF 导出（可选）

---

## ⑥ 保险规划（insurance-planning）

### 风险→保险映射表

详见 `insurance-mapping.md`。

### 输出格式

#### 保险保障缺口分析表

| 风险点 | 当前覆盖 | 建议覆盖 | 优先级 | 预算估算区间 |
| --- | --- | --- | --- | --- |
| 数据隐私风险 | 无 | 网络安全责任险 | 高 | 50 万-100 万人民币/年 |
| 产品责任风险 | 部分（100 万欧元） | 产品责任险（500 万欧元+） | 高 | 30 万-80 万人民币/年 |
| 汇率风险 | 无 | 汇率对冲工具（非保险） | 中 | 待评估 |

#### 保险规划建议

按风险优先级排序：

1. **高优先级**（1 个月内完成）
   - 保险类别：产品责任险
   - 建议保额区间：500 万-1000 万人民币
   - 预算估算区间：30 万-80 万人民币/年
   - 采购建议：投保（通过专业保险经纪人采购）

2. **中优先级**（3 个月内完成）
   - 保险类别：网络安全责任险
   - 建议保额区间：500 万-1000 万人民币
   - 预算估算区间：50 万-100 万人民币/年
   - 采购建议：投保

3. **低优先级**（6 个月内完成）
   - 风险：汇率风险
   - 建议：与银行签订远期外汇合约
   - 预算估算：待评估
   - 采购建议：自保（汇率对冲）

### 合规红线

- ❌ **禁出现**：具体保险产品名称、保险公司名称、具体报价、销售链接
- ✅ **可提及**：保险类别、风险覆盖建议、保额区间（非具体数字）、预算区间
- **核心原则**：先卖洞察，后人工介入保险采购

---

## ⑦ 行动路线图（action-roadmap）

### 目的

将风险分析和保险规划转化为可执行的行动计划。

### 输出格式

#### 高优先级行动（短期 <3 个月）

| 行动 | 负责人 | 时间表 | 成本估算 | 成功指标 |
| --- | --- | --- | --- | --- |
| 完成欧盟 GDPR 合规审计 | 法务/合规团队 | 3 个月内 | 50 万-100 万人民币 | 通过第三方 GDPR 合规认证 |
| 购买产品责任险 | 财务/风控 | 1 个月内 | 30 万-80 万人民币/年 | 保单生效 |

#### 中优先级行动（中期 3-6 个月）

| 行动 | 负责人 | 时间表 | 成本估算 | 成功指标 |
| --- | --- | --- | --- | --- |
| 注册美国市场商标 | 法务团队 | 6 个月内 | 10 万-20 万人民币 | 商标注册完成 |
| 建立汇率对冲机制 | 财务团队 | 6 个月内 | 待评估 | 汇率对冲覆盖率达到 60% 以上 |

#### 低优先级行动（长期 >6 个月）

| 行动 | 负责人 | 时间表 | 成本估算 | 成功指标 |
| --- | --- | --- | --- | --- |
| 建立本地实体（美国） | 财务/法务 | 12 个月内 | 100 万-200 万人民币 | 本地实体注册完成 |

#### 风险监测清单

| 关键指标 | 监测频率 | 数据来源 |
| --- | --- | --- |
| 目标市场关税政策变化 | 月度 | WTO/各国海关官网 |
| 目标市场数据隐私法规更新 | 季度 | 各国数据保护机构官网 |
| 汇率波动（USD/CNY, EUR/CNY） | 周度 | 银行/外汇平台 |
| 物流合作伙伴绩效 | 月度 | 内部物流管理系统 |

---

## Connector 数据源映射表

### 天眼查（TYC）工具映射

| 维度 | 天眼查工具 | 补充说明 |
| --- | --- | --- |
| 行业分类 | `get_company_basic_profile` | 官网补充跨境相关行业标签 |
| 成立年 | `get_company_basic_profile` | — |
| 团队规模 | `get_company_basic_profile` | 招聘网站推断 |
| 总部/注册地址 | `get_company_basic_profile` | — |
| 融资阶段 | — | WebSearch 融资新闻 + IT 桔子 |
| 核心业务 | `get_company_basic_profile` | 官网 |
| 近期事件 | `call_tool`（经营/舆情维度） | WebSearch |
| 司法风险 | `call_tool`（司法维度） | WebSearch 诉讼信息 |
| 行政处罚 | `call_tool`（行政处罚维度） | WebSearch |
| 补充信息 | `call_tool`（按需） | — |
| 保险状态 | — | WebSearch（极罕见公开）或用户输入 |

### WebSearch/WebFetch 降级策略

当 TYC 不可用时，按以下顺序采集：

1. **公司官网**：WebFetch 官网 "关于我们"/"业务介绍"/"全球办公室"
2. **新闻/PR**：WebSearch "公司名 + 出海 + 跨境电商 + 风险"
3. **招聘网站**：WebSearch "公司名 + 海外招聘"
4. **行业研报**：WebSearch "跨境电商 + 风险 + 案例"
5. **用户输入**：直接询问补充信息

---

## 触发词库

### 核心触发词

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
- 双版本报告 / dual-version report
- CEO 版报告 / CEO version report
- 风控版报告 / risk-controller version report

### 扩展触发词

- 出海雷达
- 跨境风险分析
- 出海业务风险
- 跨境电商保险
- 跨境贸易保险
- 出海产品风险
- 海外市场风险评估
- 跨境合规风险
- 跨境供应链风险
- 跨境汇率风险

---

## 案例匹配逻辑

### 四维索引

从 `case-library.md` 按以下四维匹配最相关的案例：

| 维度 | 说明 | 示例 |
| --- | --- | --- |
| **行业** | 跨境电商/跨境物流/出海品牌/跨境支付/等 | cross_border_ecom, logistics, consumer_brand |
| **风险类别** | 9 大风险类别 | policy, compliance, financial, supply_chain, geopolitical, operational, ip, reputation, competitive |
| **国家/区域** | 目标市场 | US, EU, JP, KR, SEA, IN, ME, LATAM |
| **事件类型** | 具体风险事件 | tariff_increase, gdpr_fine, patent_lawsuit, supply_chain_disruption |

### 匹配优先级

1. **行业 + 风险类别 + 国家/区域**（三重匹配）→ 优先级最高
2. **行业 + 风险类别**（双重匹配）→ 优先级中
3. **风险类别 + 国家/区域**（双重匹配）→ 优先级中
4. **仅风险类别**（单重匹配）→ 优先级低

### 引用规范

在报告/保险规划中引用案例时，标注案例编号（如 `case_cb_001`）和来源。

**示例**：

> 参考案例 `case_cb_001`：某跨境电商平台因数据泄露被 GDPR 罚款 1200 万欧元（来源：GDPR Enforcement Tracker）。

---

## 版本历史

- **V1 M1** 7 阶段飞轮框架 + 双版本报告 + 保险规划 + 行动路线图
- **V1 M2** 9 大风险类别 + 规则引擎 + LLM 增强推理
- **V1 M3** 案例库工程化（目标 100+ 条）+ 国家风险数据库
- **V1 M4** 报告可视化（Chart.js 雷达图/热力图）+ HTML 模板
