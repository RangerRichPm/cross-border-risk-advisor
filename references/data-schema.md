# 数据结构定义

> Cross-Border Risk Advisor V1 · Data Schema Definitions

---

## 1. 跨境情报数据 Schema

### 用途

存储公司基本信息和跨境专项情报，为风险推理提供数据输入。

### Schema

```json
{
  "company": {
    "name": "企业名（精确全称）",
    "industry": "cross_border_ecom",
    "industryName": "跨境电商",
    "foundedYear": 2020,
    "teamSize": "51-200",
    "headquarters": "深圳",
    "fundingStage": "b_round",
    "coreBiz": "跨境电商+自营品牌",
    "website": "https://www.example.com",
    "description": "公司业务描述（从官网/新闻提取）"
  },
  "crossBorderIntel": {
    "targetMarkets": ["US", "EU", "JP"],
    "marketDetails": [
      {
        "countryCode": "US",
        "countryName": "美国",
        "revenuePercent": 60,
        "entryMode": "亚马逊FBA+独立站",
        "localEntity": false,
        "localTeamSize": 0,
        "certifications": ["FCC"],
        "complianceStatus": "partial",
        "marketRiskRating": "medium-high"
      }
    ],
    "industryChainPosition": "品牌商+零售商",
    "exportScale": "年出口额约5亿人民币",
    "supplyChain": {
      "supplierConcentration": "单一供应商占比70%",
      "keySuppliers": ["供应商A（中国）", "供应商B（越南）"],
      "riskLevel": "high"
    },
    "logistics": {
      "mode": "海外仓+直邮",
      "providers": ["物流商X", "物流商Y"],
      "concentrationRisk": "高",
      "riskLevel": "high"
    },
    "payment": {
      "channels": ["PayPal", "信用卡", "本地支付"],
      "currencies": ["USD", "EUR", "JPY"],
      "fxHedge": false,
      "riskLevel": "high"
    },
    "compliance": {
      "productCert": ["FCC（美国）"],
      "dataPrivacy": "未做GDPR合规",
      "tax": "未注册本地税号",
      "labor": "无本地员工",
      "riskLevel": "high"
    },
    "recentEvents": [
      {
        "eventType": "customs_delay",
        "description": "2024年3月，一批货物在巴西海关被扣押4个月",
        "impact": "高",
        "date": "2024-03"
      }
    ],
    "insuranceStatus": {
      "currentCoverage": ["货物运输险"],
      "coverageGaps": ["产品责任险", "网络安全险", "知识产权险"],
      "riskLevel": "high"
    },
    "supplementaryInfo": "用户提供的额外背景"
  },
  "anchor": {
    "company_name": "深圳XX科技有限公司",
    "company_id": "tyc_XXXXXX",
    "anchor_source": "tyc",
    "anchor_mode": "B",
    "anchor_time": "2026-07-07T09:00:00+08:00"
  }
}
```

### 字段说明

| 字段路径 | 数据类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `company.name` | string | ✅ | 企业精确全称 |
| `company.industry` | string | ✅ | 跨境相关行业标签（见附录 A） |
| `crossBorderIntel.targetMarkets` | array[string] | ✅ | 目标市场国家代码（ISO 3166-1 alpha-2） |
| `crossBorderIntel.marketDetails[].countryCode` | string | ✅ | 国家代码 |
| `crossBorderIntel.suppyChain.riskLevel` | string | ❌ | 供应链风险等级（high/medium/low） |
| `crossBorderIntel.payment.fxHedge` | boolean | ❌ | 是否做汇率对冲 |
| `anchor.company_name` | string | ✅ | 锚定后的企业精确全称 |

---

## 2. 风险分析结果 Schema

### 用途

存储风险推理阶段的输出，包括 9 大风险类别的分析结果、目标市场风险评估、案例匹配和 AI 洞察。

### Schema

```json
{
  "riskAnalysisId": "RA-2026-07-07-001",
  "companyName": "深圳XX科技有限公司",
  "analysisDate": "2026-07-07",
  "risks": [
    {
      "id": "data_privacy",
      "name": "数据隐私风险",
      "category": "compliance",
      "severity": "high",
      "sourceMarkets": ["EU", "US"],
      "reasoningSource": "rule_hits",
      "description": "公司在欧盟和美国市场有业务，但未做GDPR/CCPA合规审计，存在高额罚款风险。",
      "potentialLoss": "1000万-5000万人民币（GDPR罚款+诉讼+品牌损失）",
      "lossAmountRange": {
        "min": 10000000,
        "max": 50000000
      },
      "watchPoints": ["GDPR执法趋势", "数据跨境传输合规", "用户数据处理协议"],
      "insuranceMapping": "网络安全责任险",
      "mitigationSuggestions": ["前置完成GDPR合规审计", "签署数据处理协议（DPA）", "购买网络安全责任险"]
    }
  ],
  "marketRiskAssessment": [
    {
      "countryCode": "US",
      "countryName": "美国",
      "overallRisk": "high",
      "riskBreakdown": {
        "policy": "medium",
        "compliance": "high",
        "financial": "high",
        "supplyChain": "medium",
        "geopolitical": "medium",
        "operational": "medium",
        "ip": "high",
        "reputation": "low",
        "competitive": "medium"
      },
      "keyConcerns": ["专利诉讼高发", "产品责任险保额不足", "关税政策波动"],
      "countryRiskMultiplier": 1.2
    }
  ],
  "cases": [
    {
      "id": "case_cb_001",
      "title": "某跨境电商因数据泄露被GDPR罚款1200万欧元",
      "relevance": 0.95,
      "matchDimensions": ["cross_border_ecom", "compliance", "EU"]
    }
  ],
  "insights": [
    {
      "text": "公司在欧盟市场的产品责任险保额严重不足（当前仅覆盖100万欧元，建议至少500万欧元），一旦发生集体诉讼，将面临巨大赔偿风险。",
      "type": "insurance_gap",
      "priority": "high"
    },
    {
      "text": "公司同时进入4个市场，但合规团队仅2人，可能存在合规资源不足风险。",
      "type": "compliance_overstretch",
      "priority": "medium"
    }
  ],
  "overallRiskRating": "high",
  "executiveSummary": "贵司在欧盟和美国市场面临高风险，主要集中在数据隐私合规和产品责任风险。建议优先完成GDPR合规审计和购买产品责任险。"
}
```

### 字段说明

| 字段路径 | 数据类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `risks[].id` | string | ✅ | 风险 ID（见 `risk-framework.md`） |
| `risks[].severity` | string | ✅ | 严重度（high/medium/low） |
| `risks[].potentialLoss` | string | ✅ | 预估损失金额区间（文本描述） |
| `risks[].lossAmountRange` | object | ❌ | 预估损失金额区间（数字，用于可视化） |
| `marketRiskAssessment[].overallRisk` | string | ✅ | 目标市场整体风险评级（high/medium/low） |
| `insights[].type` | string | ✅ | 洞察类型（insurance_gap/compliance_overstretch/等） |
| `overallRiskRating` | string | ✅ | 整体风险评级（high/medium/low） |

---

## 3. 保险规划 Schema

### 用途

存储保险规划阶段的输出，包括保障缺口分析、保险规划建议、自保建议和采购时间表。

### Schema

```json
{
  "insurancePlanningId": "IP-2026-07-07-001",
  "companyName": "深圳XX科技有限公司",
  "planningDate": "2026-07-07",
  "coverageGapAnalysis": [
    {
      "riskId": "data_privacy",
      "riskName": "数据隐私风险",
      "currentCoverage": "无",
      "coverageStatus": "未覆盖",
      "recommendedInsurance": "网络安全责任险",
      "suggestedCoverageRange": "500万-1000万人民币",
      "priority": "high",
      "estimatedBudgetRange": "50万-100万人民币/年",
      "insuranceMappingId": "IM-001"
    }
  ],
  "insuranceRoadmap": [
    {
      "insuranceType": "产品责任险",
      "priority": "high",
      "timeline": "1个月内",
      "responsibleParty": "财务/风控",
      "estimatedCostRange": "30万-80万人民币/年",
      "suggestedCoverageRange": "500万-1000万人民币",
      "insuranceMappingId": "IM-002"
    },
    {
      "insuranceType": "网络安全责任险",
      "priority": "medium",
      "timeline": "3个月内",
      "responsibleParty": "IT/合规",
      "estimatedCostRange": "50万-100万人民币/年",
      "suggestedCoverageRange": "500万-1000万人民币",
      "insuranceMappingId": "IM-001"
    }
  ],
  "selfInsuranceSuggestions": [
    {
      "riskId": "fx_risk",
      "riskName": "汇率风险",
      "suggestion": "建议与银行签订远期外汇合约，锁定6个月内的主要币种汇率。",
      "alternativeRiskTransfer": "可考虑使用外汇期权作为补充。"
    }
  ],
  "procurementTimeline": {
    "shortTerm": ["产品责任险", "货物运输险"],
    "mediumTerm": ["网络安全责任险", "知识产权侵权险"],
    "longTerm": ["政治风险保险", "供应链保险"]
  }
}
```

### 字段说明

| 字段路径 | 数据类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `coverageGapAnalysis[].riskId` | string | ✅ | 对应风险 ID |
| `coverageGapAnalysis[].coverageStatus` | string | ✅ | 覆盖状态（已覆盖/部分覆盖/未覆盖） |
| `coverageGapAnalysis[].suggestedCoverageRange` | string | ✅ | 建议保额区间（文本，非具体数字） |
| `coverageGapAnalysis[].estimatedBudgetRange` | string | ✅ | 预算估算区间（文本，非具体报价） |
| `insuranceRoadmap[].insuranceMappingId` | string | ❌ | 对应 `insurance-mapping.md` 中的映射 ID |
| `selfInsuranceSuggestions[].alternativeRiskTransfer` | string | ❌ | 替代风险转移方案 |

---

## 4. 行动路线图 Schema

### 用途

存储行动路线图阶段的输出，包括高/中/低优先级行动清单、风险监测清单和成功指标。

### Schema

```json
{
  "actionRoadmapId": "AR-2026-07-07-001",
  "companyName": "深圳XX科技有限公司",
  "generatedDate": "2026-07-07",
  "actionRoadmap": {
    "highPriority": [
      {
        "action": "完成欧盟GDPR合规审计",
        "owner": "法务/合规团队",
        "timeline": "3个月内",
        "estimatedCostRange": "50万-100万人民币",
        "successMetric": "通过第三方GDPR合规认证",
        "relatedRiskId": "data_privacy",
        "relatedInsurance": "网络安全责任险"
      },
      {
        "action": "购买产品责任险",
        "owner": "财务/风控",
        "timeline": "1个月内",
        "estimatedCostRange": "30万-80万人民币/年",
        "successMetric": "保单生效",
        "relatedRiskId": "compliance_product_cert",
        "relatedInsurance": "产品责任险"
      }
    ],
    "mediumPriority": [
      {
        "action": "注册美国市场商标",
        "owner": "法务团队",
        "timeline": "6个月内",
        "estimatedCostRange": "10万-20万人民币",
        "successMetric": "商标注册完成",
        "relatedRiskId": "ip_trademark_squatting",
        "relatedInsurance": "知识产权侵权险"
      },
      {
        "action": "建立汇率对冲机制",
        "owner": "财务团队",
        "timeline": "6个月内",
        "estimatedCostRange": "待评估",
        "successMetric": "汇率对冲覆盖率达到60%以上",
        "relatedRiskId": "financial_fx_risk",
        "relatedInsurance": null
      }
    ],
    "lowPriority": [
      {
        "action": "建立本地实体（美国）",
        "owner": "财务/法务",
        "timeline": "12个月内",
        "estimatedCostRange": "100万-200万人民币",
        "successMetric": "本地实体注册完成",
        "relatedRiskId": "compliance_labor_law",
        "relatedInsurance": "雇主责任险"
      }
    ],
    "monitoringChecklist": [
      {
        "metric": "目标市场关税政策变化",
        "frequency": "月度",
        "source": "WTO/各国海关官网",
        "relatedRiskId": "policy_tariff_change"
      },
      {
        "metric": "目标市场数据隐私法规更新",
        "frequency": "季度",
        "source": "各国数据保护机构官网",
        "relatedRiskId": "compliance_data_privacy"
      },
      {
        "metric": "汇率波动（USD/CNY, EUR/CNY）",
        "frequency": "周度",
        "source": "银行/外汇平台",
        "relatedRiskId": "financial_fx_risk"
      }
    ]
  }
}
```

### 字段说明

| 字段路径 | 数据类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `actionRoadmap.highPriority[].action` | string | ✅ | 行动描述 |
| `actionRoadmap.highPriority[].owner` | string | ✅ | 责任方 |
| `actionRoadmap.highPriority[].timeline` | string | ✅ | 时间表（短期<3个月/中期3-6个月/长期>6个月） |
| `actionRoadmap.highPriority[].estimatedCostRange` | string | ✅ | 成本估算区间（文本） |
| `actionRoadmap.highPriority[].successMetric` | string | ✅ | 成功指标 |
| `actionRoadmap.highPriority[].relatedRiskId` | string | ❌ | 对应风险 ID |
| `actionRoadmap.monitoringChecklist[].frequency` | string | ✅ | 监测频率（日度/周度/月度/季度/年度） |

---

## 5. 案例库数据 Schema

### 用途

存储跨境风险案例库中的案例，支持按行业×风险类别×国家/区域×事件类型四维索引。

### Schema

```json
{
  "id": "case_cb_001",
  "title": "某跨境电商平台因数据泄露被GDPR罚款1200万欧元",
  "industry": ["cross_border_ecom"],
  "riskCategory": "compliance",
  "riskType": "data_privacy",
  "country": "EU",
  "year": 2023,
  "verified": true,
  "url": "https://gdpr.enforcement.tracker/case/XXX",
  "description": "跨境电商平台进入欧洲市场后因未遵守GDPR，用户数据泄露被罚1200万欧元。",
  "loss": "罚款1200万欧元 + 品牌修复成本约300万欧元",
  "lossAmount": 15000000,
  "lesson": "出海欧洲/东南亚必须前置完成GDPR/PDPA/PIPL合规审计。",
  "insuranceAngle": "网络安全责任险可覆盖部分GDPR罚款+诉讼费用（需确认保单条款）。",
  "source": "GDPR Enforcement Tracker",
  "tags": ["GDPR", "数据泄露", "罚款", "欧洲"]
}
```

### 字段说明

| 字段路径 | 数据类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | string | ✅ | 案例 ID（格式：`case_cb_XXX`） |
| `industry` | array[string] | ✅ | 行业标签（见附录 A） |
| `riskCategory` | string | ✅ | 风险类别（见 `risk-framework.md`） |
| `riskType` | string | ✅ | 风险类型（见 `risk-framework.md`） |
| `country` | string | ✅ | 国家/区域代码（ISO 3166-1 alpha-2） |
| `year` | number | ✅ | 事件发生年份 |
| `verified` | boolean | ✅ | 是否经过验证（来源可靠） |
| `lossAmount` | number | ❌ | 损失金额（人民币，用于量化分析） |
| `insuranceAngle` | string | ❌ | 保险角度的启示 |
| `tags` | array[string] | ❌ | 标签（用于搜索） |

### normalizeCase 流程

当用户新增案例时，按以下流程处理：

1. **采集**：从用户提供的来源（新闻URL/行业研报/公开判决）提取案例信息
2. **验证**：检查来源是否可靠（公开可访问 + 权威机构）
3. **标准化**：按上方 Schema 格式化案例数据
4. **索引**：添加行业×风险类别×国家/区域×事件类型四维索引标签
5. **存储**：追加到 `references/case-library.md`

---

## 附录 A：行业标签字典

| 行业标签 | 说明 | 示例企业 |
| --- | --- | --- |
| `cross_border_ecom` | 跨境电商 | 安克创新/Shein/拼多多Temu |
| `logistics` | 跨境物流 | 顺丰国际/圆通国际 |
| `consumer_brand` | 出海品牌 | 安克创新/华为/小米 |
| `cross_border_payment` | 跨境支付 | PayPal/Stripe/空中云汇 |
| `fintech` | 金融科技（出海） | 蚂蚁国际/腾讯金融 |
| `hardware` | 智能硬件（出海） | 大疆/华为 |
| `software` | 软件/SaaS（出海） | TikTok/快手 |
| `gaming` | 游戏（出海） | 米哈游/莉莉丝 |
| `content` | 内容/社交（出海） | TikTok/快手 |
| `manufacturing` | 制造业（出口） | 比亚迪/宁德时代 |
| `new_energy` | 新能源（出海） | 比亚迪/宁德时代 |
| `medical` | 医疗/医美（出海） | 迈瑞医疗 |
| `all` | 通用 | — |

---

## 附录 B：国家/区域代码字典

| 代码 | 国家/区域 | 风险评级 |
| --- | --- | --- |
| `US` | 美国 | 中高 |
| `EU` | 欧盟 | 中高 |
| `JP` | 日本 | 中 |
| `KR` | 韩国 | 中 |
| `SEA` | 东南亚（整体） | 高 |
| `IN` | 印度 | 高 |
| `ME` | 中东 | 高 |
| `LATAM` | 拉美 | 高 |
| `AU` | 澳洲 | 低 |
| `CA` | 加拿大 | 低 |

---

## 版本历史

- **V1 M1** 跨境情报/风险分析/保险规划/行动路线图 Schema 定义
- **V1 M2** 案例库数据 Schema + normalizeCase 流程
- **V1 M3** 附录 A（行业标签字典）+ 附录 B（国家/区域代码字典）
