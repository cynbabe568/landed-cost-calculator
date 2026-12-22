# Landed Cost Calculator — Cross-Border B2B

**Live demo:** https://cynbabe568.github.io/landed-cost-calculator/

A free, open-source, single-file web calculator for cross-border B2B trade. Enter goods value, quantity, weight/volume, freight, duty rate, import VAT rate, exchange rate and selling price — get CIF value, customs duty, import VAT, total landed cost, gross profit, gross margin and break-even price. No backend, no sign-up, no tracking; everything runs in your browser.

一个免费开源的单文件网页计算器，面向跨境 B2B 贸易：输入货值、数量、重量体积、运费、关税率、进口增值税率、汇率与售价，即得 CIF 价值、关税、进口增值税、到岸总成本、毛利、毛利率与保本价。无后端、无注册、无追踪，全部在浏览器本地计算。中英双语界面。

## Features / 功能

- CIF / customs value / duty / import VAT / landed cost breakdown — CIF、完税价格、关税、进口增值税、到岸成本逐项拆解
- CIF-basis vs FOB-basis duty valuation switch — 关税计税基础切换（CIF / FOB）
- Recoverable-VAT toggle (VAT-registered buyers) — 进口增值税可抵扣开关
- Gross profit, gross margin, markup, break-even unit price — 毛利、毛利率、成本加成率、保本价
- Air chargeable weight (max of gross vs volumetric at 167 kg/CBM) — 空运计费重量
- USD → CNY conversion at your own rate — 按自填汇率换算人民币
- English / 中文 UI toggle — 中英双语切换
- Destination presets (US / EU / UK / Japan) with example duty & VAT rates — 多国税率预设（示例税率，需按 HS 编码核实）
- Cost-composition donut chart (pure SVG, no libraries) — 成本构成环形图
- Sensitivity analysis: freight ±20% and FX ±20% — 敏感性分析（运费/汇率 ±20%）
- Multi-SKU comparison table with best-margin highlight — 多 SKU 对比
- One-click quotation image export (PNG via canvas, no watermark) — 一键导出报价单图片（无水印）

## Formulas / 公式

| Item | Formula |
|---|---|
| Goods value (FOB) | unit cost × quantity |
| Insurance premium | (goods + freight) × insurance rate |
| **CIF value** | goods + freight + insurance |
| Customs value | CIF (CIF-basis countries) or goods value (FOB-basis countries) |
| **Customs duty** | customs value × duty rate |
| **Import VAT** | (customs value + duty) × VAT rate |
| **Landed cost** | CIF + duty + other fees (+ import VAT if not recoverable) |
| Gross profit | revenue − landed cost |
| Gross margin | gross profit ÷ revenue |
| Break-even price | landed cost ÷ quantity |

### Worked example / 示例验算

Generic consumer goods, 1,000 units × $5, freight $800, insurance 0.3%, duty 5%, VAT 20% (recoverable), other fees $150, selling price $10/unit:

- Goods $5,000.00 · Insurance $17.40 · **CIF $5,817.40**
- Duty 5% × $5,817.40 = **$290.87** · Import VAT 20% × ($5,817.40 + $290.87) = **$1,221.65**
- Landed cost = $5,817.40 + $290.87 + $150 = **$6,258.27** ($6.26/unit)
- Revenue $10,000 · Gross profit **$3,741.73** · Margin **37.42%** · Break-even **$6.26/unit**

## Basis & references / 依据

- **CIF** = Cost, Insurance and Freight, an Incoterms® 2020 rule (ICC): seller pays freight and minimum cargo insurance (Institute Cargo Clauses (C), ≥110% of contract price) to the named destination port; risk passes on board at origin. CIF value = goods + insurance + freight.
- **Customs value**: under the WTO Customs Valuation Agreement the primary basis is transaction value. The EU (Union Customs Code Art. 71), UK, Japan and China add transport/insurance up to the border — a CIF basis; the US, Canada and Australia exclude international freight/insurance — an FOB basis.
- **Duty** is ad valorem: customs value × duty rate (rate set by HS code, origin, trade agreements — check e.g. EU TARIC).
- **Import VAT** taxable amount = customs value + duties and other import charges (EU VAT Directive Art. 86). VAT-registered businesses can generally recover it as input VAT, so it is a cash-flow item, not a cost; duty is never recoverable.
- Air volumetric weight commonly uses 167 kg per CBM (÷6000 divisor); carriers vary.

> ⚠️ **Estimate only.** This tool is for quotation and margin planning. It is **not** a customs declaration basis and not tax advice. Actual duty/VAT depend on HS classification, origin, valuation adjustments, exemptions and current law. Verify with your customs broker and official tariff sources before shipping.
>
> ⚠️ **仅为估算。** 本工具用于报价与毛利测算，**不能作为报关依据**，也不构成税务建议。实际关税/增值税取决于 HS 归类、原产地、完税价格调整、减免政策与现行法规，出货前请向报关行及官方税则核实。

## Run locally / 本地运行

Just open `index.html` in any browser. No build step, no dependencies.

直接用浏览器打开 `index.html` 即可，无需构建、无任何依赖。

## License

[MIT](LICENSE)
