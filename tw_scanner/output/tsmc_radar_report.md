# TSMC Radar (2330.TW) — 2026-12-10 19:50 UTC

## 總判定：🟢 GREEN

## 前提 vs 價格：無背離（前提 GREEN、價格 20 日 -9.8%）；PER 21.5，3 年分位 57 → 20

GS 4500 劇本前提的機械化監控：營收動能 (M1)、FCF/合約負債 (M2)、實體出貨 (M3/M4)、
敘事風險 (M5)、跨供應商離散 (M6)、目標價修正 velocity (M8)。
M7（後果回填，見報告末）為背景校準任務，不出色燈但每次 run 回填 2330 遠期報酬。觀察模組（M3 ADR／M9 估值）不進總判定。

| 模組 | 狀態 | 摘要 |
|---|---|---|
| M1 revenue_acceleration | 🟢 GREEN | 2026-11 YoY +63.5%, slope +3.40pp/月, 連續減速 0 個月 |
| M2 bullwhip_health | 🟢 GREEN | 合約負債 QoQ n/a / 存貨 QoQ +11.0% / FCF/淨利 1.46 |
| M3 adr_premium（觀察） | 🟢 GREEN | ADR 溢價 +6.5%（1 年第 3 百分位；觀察） |
| M4 customs_flow | 🟢 GREEN | US 進口 HS854231 (TH+TW) 近3月 $3858.3M, YoY +78.0% |
| M5 narrative_triggers | 🟢 GREEN | export_controls_tariffs:10e(15m) / n2_arizona_ramp:12e(15m) / cowos_capacity:5e / geopolitics:3e / hyperscaler_capex:5e |
| M6 peer_divergence | 🟢 GREEN | cohort 內 2330 未被對手顯著反超（離散在容忍帶內） |
| M8 revision_velocity | ⚪ NO_DATA | 下修 0/上修 0（樣本不足 <3，NO_DATA） |
| M9 valuation（觀察） | 🟢 GREEN | PER 21.5（3 年第 20 百分位；20 日前第 57）；觀察 |

### M1 revenue_acceleration — 🟢 GREEN
```json
{
  "latest_month": "2026-11",
  "latest_yoy_pct": 63.5,
  "yoy_slope_pp_per_month": 3.4,
  "consecutive_decel_months": 0
}
```

### M2 bullwhip_health — 🟢 GREEN
```json
{
  "as_of": null,
  "contract_liab_qoq_pct": null,
  "inventory_qoq_pct": 11.0,
  "fcf_to_net_income": 1.46,
  "accounts_used": {
    "contract": "",
    "inventory": "Inventories",
    "ocf": "CashFlowsFromOperatingActivities",
    "capex": "PropertyAndPlantAndEquipment",
    "net_income": "IncomeAfterTaxes"
  }
}
```

### M3 adr_premium — 🟢 GREEN
```json
{
  "as_of": "2026-12-09",
  "premium_pct": 6.52,
  "percentile_1y": 2.7,
  "n": 370
}
```

### M4 customs_flow — 🟢 GREEN
```json
{
  "window": "2026-08..2026-10",
  "rolling_value_usd_m": 3858.3,
  "rolling_yoy_pct": 78.0,
  "by_country": {
    "TAIWAN": {
      "rolling_value_usd_m": 3858.3,
      "rolling_yoy_pct": 78.0
    }
  }
}
```

### M5 narrative_triggers — 🟢 GREEN
```json
{
  "events": {
    "export_controls_tariffs": 10,
    "n2_arizona_ramp": 12,
    "cowos_capacity": 5,
    "geopolitics": 3,
    "hyperscaler_capex": 5
  },
  "mentions": {
    "export_controls_tariffs": 15,
    "n2_arizona_ramp": 15,
    "cowos_capacity": 5,
    "geopolitics": 3,
    "hyperscaler_capex": 5
  },
  "scoring": {
    "export_controls_tariffs": {
      "events": 10,
      "mentions": 15,
      "gate": "zscore",
      "z": -0.7,
      "denial": false
    },
    "n2_arizona_ramp": {
      "events": 12,
      "mentions": 15,
      "gate": "zscore",
      "z": -0.5,
      "denial": false
    },
    "cowos_capacity": {
      "events": 5,
      "mentions": 5,
      "gate": "zscore",
      "z": -0.2,
      "denial": false
    },
    "geopolitics": {
      "events": 3,
      "mentions": 3,
      "gate": "zscore",
      "z": -0.62,
      "denial": false
    },
    "hyperscaler_capex": {
      "events": 5,
      "mentions": 5,
      "gate": "zscore",
      "z": -0.25,
      "denial": false
    }
  }
}
```
- [export_controls_tariffs] TSMC, Samsung reportedly halt some Chinese automotive chip projects as US tightens export controls - CnEVPost
- [export_controls_tariffs] Apple supplier TSMC cuts off China chip orders amid tighter export controls - AppleInsider
- [export_controls_tariffs] Nvidia’s China sales complicate US export control efforts with ASML, TSMC - Crypto Briefing
- [n2_arizona_ramp] Samsung's 2nm Yield Approaches 60%, Leveraging Tesla Orders to Challenge TSMC - BigGo Finance
- [n2_arizona_ramp] [News] Samsung 2nm Yields Reportedly at ~55%, Below Mass Production Threshold; Qualcomm May Opt for TSMC - TrendForce
- [n2_arizona_ramp] Qualcomm Weighs TSMC Shift As Samsung 2nm Yield Slips - Businesskorea
- [cowos_capacity] Report: TSMC to Double CoWoS Capacity by 2028 as AI Chip Shortage Spills Over to Rivals - Wccftech
- [cowos_capacity] Intel vs TSMC: How CoWoS Constraints Could Benefit Intel Foundry - Medium
- [cowos_capacity] TSMC Accelerates CoPoS Packaging to Replace CoWoS, as Glass Core Substrates Cut Costs 30% and Boost Wafer Utilization Pa
- [geopolitics] Could China Blockade Taiwan? Naval Drills Raise Fears of a Wider Indo-Pacific Crisis - Modern Diplomacy
- [geopolitics] Rappler. . Taiwan’s Presidential Office conducts its first tabletop exercise simulating a military escalation with China
- [geopolitics] In the shadow of China’s military, Taiwan’s globally critical suppliers keep working - Automotive News
- [hyperscaler_capex] Tesla Isn’t a Hyperscaler. Why the AI Bears Are Misreading Its $5 Billion Capex Cut. - The Motley Fool
- [hyperscaler_capex] The AI Capex Wall: Why Financing Constraints Will Trigger A Slowdown - Seeking Alpha
- [hyperscaler_capex] The AI trade is at a 'critical' crossroads as rising rates threaten a capex slowdown, AllianceBernstein says - Business 

### M6 peer_divergence — 🟢 GREEN
```json
{
  "groups": {
    "foundry_contrast": {
      "direction": "cohort_confirm",
      "delta_3m_yoy": 59.3,
      "best_peer": "2303",
      "best_peer_3m_yoy": 21.0,
      "peer_lead_pp": -38.3,
      "status": "GREEN",
      "peers_3m_yoy": {
        "2303": 21.0
      }
    },
    "backend": {
      "direction": "cohort_confirm",
      "delta_3m_yoy": 59.3,
      "best_peer": "2383",
      "best_peer_3m_yoy": 199.4,
      "peer_lead_pp": 140.1,
      "status": "GREEN",
      "peers_3m_yoy": {
        "3711": 51.4,
        "3037": 67.8,
        "2383": 199.4
      }
    },
    "asic_lead": {
      "direction": "cohort_confirm",
      "delta_3m_yoy": 59.3,
      "best_peer": "3661",
      "best_peer_3m_yoy": 510.9,
      "peer_lead_pp": 451.6,
      "status": "GREEN",
      "peers_3m_yoy": {
        "3661": 510.9,
        "3443": 114.4
      }
    }
  }
}
```

### M8 revision_velocity — ⚪ NO_DATA
```json
{
  "up_hits": 0,
  "down_hits": 0,
  "total": 0,
  "down_ratio": null
}
```

### M9 valuation — 🟢 GREEN
```json
{
  "as_of": "2026-12-10",
  "per": 21.48,
  "per_pct": 20.5,
  "per_then": 27.12,
  "per_pct_then": 57.3,
  "pbr": 7.82,
  "dividend_yield": 1.04,
  "history_years": 3,
  "n": 733
}
```

### M7 outcome_backfill — ⚙️ 背景校準（不出色燈）
- 本次回填 **18** 筆；state 已有 outcomes 的 entry：**90/90**
- 遠期報酬視窗：T+5/10/20（2330 收盤）｜用 `--hit-rate` 看分模組 gate 有效性表

### 退役判準（自動計算，判決是人下的；覆核日 2026-12-31）
| 模組 | GREEN n / T+20 超額 | YELLOW+RED n / 超額 | 狀態翻轉 | 判準 |
|---|---|---|---|---|
| M1 | 26 / +2.15 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M2 | 20 / +2.02 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M4 | 19 / +2.09 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M5 | 23 / +2.77 | 37 / +2.03 | 47 | 累積中（GREEN n=23 < 30）；方向對 |
| M6 | 20 / +2.02 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M8 | 0 / — | 0 / — | 0 | 樣本不足（缺一側 cohort） |

_n 是「該狀態的天數」不是獨立樣本：狀態幾乎不翻的模組，cohort 比較等於比兩段日曆時間。翻轉 < 3 次一律「無法判定」。_

---
*delta_radar — optscnr radar family. Shadow-mode instrument: this is a measurement device, not a trade signal.*