# A股估值观测记录 · A-Share Valuation Observation Log

> **本仓库只做记录，不构成任何投资建议。**
> 内容为基于公开数据的机械计算结果记录，不预测股价、不提供买卖意见，也不代表任何买入或卖出建议。

## 这个仓库是什么

- 每日/定期记录按固定模型对公开数据计算出的估值观测结果（达标 / 临界 / 未达标）
- 仅展示结果字段与日期，**不包含**任何模型源码、参数文件或计算脚本
- 用于公开记录与产品入口索引

## 观测结果示例（字段说明）

| 字段 | 说明 |
|---|---|
| 日期 | 计算日期 |
| 代码 / 名称 | A 股代码与简称 |
| 行业 | 标的所属行业标签 |
| 估值口径标签 | 本次结果使用的口径名称 |
| 关键指标 / 当前值 | 公开数据计算结果（仅展示字段，不含公式） |
| 状态 | 达标 / 临界 / 未达标（仅模型判定结果，不是买卖建议；具体门槛数值不公开） |
| 风险旗标 | 公开数据触发的风险提示（如有） |

最新观测记录见 [`observations/`](./observations/)；数据结构说明见 [`observations/README.md`](./observations/README.md)。

## 商品入口

> 商品页面由第三方平台托管并按其规则展示；本仓库仅提供入口索引，不直接分发任何 Skill 文件。

- **支付宝 SkillPay 公开货架（全部商品合集）**：[A股价值重估引擎货架](https://skillpay.alipay.com/public/value-investing)
- **A股价值重估引擎（26 行业参数 + 10 年回测证据）**
  - 支付宝 SkillPay（订阅制 ¥29.9/月）：已上架 · [商品页](https://skillpay.alipay.com/shelf/product?productId=P0806000219803707&merchantId=2088522895244643)
  - WorkBuddy 技能市场（订阅制 ¥39/月）：已上架 · [商品页](https://www.workbuddy.cn/share/asset?shareCode=nyi3GXRjHGeRNUkS025ryP&sig=WWgejYzQIt6ao8T1)
- **A股价值重估引擎 Lite（3 行业体验版）**
  - 支付宝 SkillPay（订阅制 ¥2.99/月）：已上架 · [商品页](https://skillpay.alipay.com/shelf/product?productId=P0806000219802102&merchantId=2088522895244643)
- **A股首席价值官 Expert（WorkBuddy 专家）**
  - WorkBuddy 专家市场（一次性付费 ¥28）：已上架 · [商品页](https://www.workbuddy.cn/share/asset?shareCode=58ElYPkXfclo2DLC9QdMdm&sig=s1LiyBDWsQnMGT9B)

> 说明：以上商品均持续更新——行业参数、风险红旗清单、回测证据与数据口径随财报及参数复核持续迭代。上架与更新进度以平台审核为准。

## 更新计划

- 产品参数、回测证据与商品简介持续随财报和参数复核更新
- 不定期更新估值观测记录（以公开数据生成）
- 本仓库不存放、不提供任何模型源码、参数文件或可执行脚本

## 免责声明

完整声明见 [DISCLAIMER.md](./DISCLAIMER.md)。核心要点：

- 所有内容仅为公开数据的机械计算记录，**不构成证券投资建议、要约或招揽**
- 不预测股价、不提供目标价、不提供买卖意见或仓位建议
- 模型与参数可能失效，历史结果不代表未来表现
- 使用者应独立判断并自行承担全部决策后果；如需投资建议请咨询具备相应资质的持牌机构
