# 2026 US Contractor Labor Burden, 50-State Wage Index & 16-Trade Gross Margin Benchmark Dataset

**Canonical Dataset Hub & Interactive Calculators:** [TradeMarginCalc.com — 2026 Open Benchmark Dataset](https://trademargincalc.com/benchmarks/us-contractor-labor-burden-and-margin-dataset-2026/)  
**License:** Creative Commons Attribution 4.0 International (**CC BY 4.0**) — free to cite, analyze, and republish with an attribution link to [TradeMarginCalc.com](https://trademargincalc.com/).

## Direct Dataset Downloads (CC BY 4.0)

1. **50-State Contractor Wage Index & Labor Burden CSV:** [us_contractor_labor_burden_50_states_2026.csv](https://trademargincalc.com/downloads/us_contractor_labor_burden_50_states_2026.csv)
2. **Full 16-Trade + 50-State Gross Margin Benchmarks JSON:** [us_contractor_16_trades_margin_benchmarks_2026.json](https://trademargincalc.com/downloads/us_contractor_16_trades_margin_benchmarks_2026.json)

## Core Deterministic Estimating Equations

```text
Loaded Labor      = Crew * Hours * BaseWage * StateWageIndex * (1 + LaborBurdenPct)
Materials Total   = Units * MaterialPerUnit * (1 + WastePct)
Break-Even Cost   = (LoadedLabor + MaterialsTotal + EquipmentPermits) * (1 + ShopOverheadPct)
Margin-Based Bid  = BreakEvenCost / (1 - TargetGrossMarginPct)
Equivalent Markup = TargetGrossMarginPct / (1 - TargetGrossMarginPct)
```

### Margin vs. Markup Quick Reference (per $1,000 Break-Even Cost)

| Target Gross Margin | Cost Divisor | Exact Multiplier | Equivalent Markup % | Correct Bid | Wrong Bid (Markup) | Profit Lost |
| :---: | :---: | :---: | :---: | ---: | ---: | ---: |
| 25% | 0.75 | 1.333x | 33.3% | $1,333.33 | $1,250.00 | -$83.33 |
| 30% | 0.70 | 1.429x | 42.9% | $1,428.57 | $1,300.00 | -$128.57 |
| 35% | 0.65 | 1.538x | 53.8% | $1,538.46 | $1,350.00 | -$188.46 |
| 40% | 0.60 | 1.667x | 66.7% | $1,666.67 | $1,400.00 | -$266.67 |
| 45% | 0.55 | 1.818x | 81.8% | $1,818.18 | $1,450.00 | -$368.18 |
| 50% | 0.50 | 2.000x | 100.0% | $2,000.00 | $1,500.00 | -$500.00 |

## Interactive Web Tools & Free Embeddable Widget

- **All 818 Trade & 50-State Bid Calculators:** https://trademargincalc.com/
- **Markup vs. Gross Margin Calculator:** https://trademargincalc.com/calculators/markup-vs-margin-calculator/
- **True Contractor Hourly Shop Rate Calculator:** https://trademargincalc.com/calculators/contractor-hourly-rate-calculator/
- **All 50 US State Contractor Cost & Licensing Hubs:** https://trademargincalc.com/states/
- **Free 3 KB Embeddable HTML Margin Calculator Widget (for construction blogs & CPA sites):** https://trademargincalc.com/embed/

## Attribution (CC BY 4.0)

```html
Source: <a href="https://trademargincalc.com/benchmarks/us-contractor-labor-burden-and-margin-dataset-2026/">TradeMarginCalc 2026 US Contractor Labor Burden &amp; Margin Benchmark Dataset</a> (CC BY 4.0)
```

*Disclaimer: Planning baselines for 1-10 person US trade crews; verify statutory payroll taxes, workers' compensation class codes, and state licensing thresholds independently with your CPA, broker, and state board.*
