# TSMC Radar (2330.TW) — 2026-12-28 13:20 UTC

## 總判定：🟢 GREEN

## 前提 vs 價格：無背離（前提 GREEN、價格 20 日 -2.8%）；PER 21.6，3 年分位 23 → 20

GS 4500 劇本前提的機械化監控：營收動能 (M1)、FCF/合約負債 (M2)、實體出貨 (M3/M4)、
敘事風險 (M5)、跨供應商離散 (M6)、目標價修正 velocity (M8)。
M7（後果回填，見報告末）為背景校準任務，不出色燈但每次 run 回填 2330 遠期報酬。觀察模組（M3 ADR／M9 估值）不進總判定。

| 模組 | 狀態 | 摘要 |
|---|---|---|
| M1 revenue_acceleration | 🟢 GREEN | 2026-11 YoY +63.5%, slope +3.40pp/月, 連續減速 0 個月 |
| M2 bullwhip_health | 🟢 GREEN | 合約負債 QoQ n/a / 存貨 QoQ +11.0% / FCF/淨利 1.46 |
| M3 adr_premium（觀察） | 🟢 GREEN | ADR 溢價 +8.5%（1 年第 6 百分位；觀察） |
| M4 customs_flow | 🟢 GREEN | US 進口 HS854231 (TH+TW) 近3月 $3858.3M, YoY +78.0% |
| M5 narrative_triggers | 🟢 GREEN | export_controls_tariffs:7e / n2_arizona_ramp:11e(12m) / cowos_capacity:3e / geopolitics:5e / hyperscaler_capex:8e(9m) |
| M6 peer_divergence | 🟢 GREEN | cohort 內 2330 未被對手顯著反超（離散在容忍帶內） |
| M8 revision_velocity | ⚪ NO_DATA | 下修 0/上修 0（樣本不足 <3，NO_DATA） |
| M9 valuation（觀察） | 🟢 GREEN | PER 21.6（3 年第 20 百分位；20 日前第 23）；觀察 |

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
  "as_of": "2026-12-28",
  "premium_pct": 8.55,
  "percentile_1y": 5.7,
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
    "export_controls_tariffs": 7,
    "n2_arizona_ramp": 11,
    "cowos_capacity": 3,
    "geopolitics": 5,
    "hyperscaler_capex": 8
  },
  "mentions": {
    "export_controls_tariffs": 7,
    "n2_arizona_ramp": 12,
    "cowos_capacity": 3,
    "geopolitics": 5,
    "hyperscaler_capex": 9
  },
  "scoring": {
    "export_controls_tariffs": {
      "events": 7,
      "mentions": 7,
      "gate": "zscore",
      "z": -0.72,
      "denial": false
    },
    "n2_arizona_ramp": {
      "events": 11,
      "mentions": 12,
      "gate": "zscore",
      "z": -0.45,
      "denial": false
    },
    "cowos_capacity": {
      "events": 3,
      "mentions": 3,
      "gate": "absolute",
      "z": null,
      "denial": false
    },
    "geopolitics": {
      "events": 5,
      "mentions": 5,
      "gate": "zscore",
      "z": 0.87,
      "denial": false
    },
    "hyperscaler_capex": {
      "events": 8,
      "mentions": 9,
      "gate": "zscore",
      "z": 0.0,
      "denial": false
    }
  }
}
```
- [export_controls_tariffs] Trump to Sign Chip Export Control Law; Limited Impact on TSMC, New Compliance Challenges for Taiwan Firms - Internationa
- [export_controls_tariffs] US tightens export controls on chip design software tied to TSMC’s A16 node - Cryptonews.net
- [export_controls_tariffs] US Tightens Export Controls on Backside Power Delivery for Intel and TSMC - igor´sLAB
- [n2_arizona_ramp] Samsung's 2nm Yield Recovers to 55%... Qualcomm Return Hinges on Sept. 22 Summit - BigGo Finance
- [n2_arizona_ramp] Qualcomm Weighs TSMC Shift As Samsung 2nm Yield Slips - Businesskorea
- [n2_arizona_ramp] Reality check: Samsung's 2nm yields too low to win top-tier clients from TSMC - PhoneArena
- [cowos_capacity] Report: TSMC to Double CoWoS Capacity by 2028 as AI Chip Shortage Spills Over to Rivals - Wccftech
- [cowos_capacity] Intel vs TSMC: How CoWoS Constraints Could Benefit Intel Foundry - Medium
- [cowos_capacity] TSMC Accelerates CoPoS Packaging to Replace CoWoS, as Glass Core Substrates Cut Costs 30% and Boost Wafer Utilization Pa
- [geopolitics] Could China Blockade Taiwan? Naval Drills Raise Fears of a Wider Indo-Pacific Crisis - Modern Diplomacy
- [geopolitics] China’s Coast Guard Rehearses Blockade Tools as Taiwan Plans Counter-Drills - Tech Times
- [geopolitics] 'Strong punishment': China conducts biggest ‘blockade’ drills around Taiwan - The Times of India
- [hyperscaler_capex] Opinion: A Capex Slowdown Is “Enough to Send the Stocks Down Another 25%.” Nvidia Holders Need Hyperscalers to Keep Spen
- [hyperscaler_capex] Tesla Isn’t a Hyperscaler. Why the AI Bears Are Misreading Its $5 Billion Capex Cut. - The Motley Fool
- [hyperscaler_capex] Why the 2027 AI Spending Slowdown Could Be Bullish for Hyperscaler Stocks - Dr. Robert Castellano's Semiconductor Deep D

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
  "as_of": "2026-12-28",
  "per": 21.58,
  "per_pct": 20.5,
  "per_then": 22.19,
  "per_pct_then": 22.8,
  "pbr": 7.86,
  "dividend_yield": 1.04,
  "history_years": 3,
  "n": 732
}
```

### M7 outcome_backfill — ⚙️ 背景校準（不出色燈）
- 本次回填 **1** 筆；state 已有 outcomes 的 entry：**111/111**
- 遠期報酬視窗：T+5/10/20（2330 收盤）｜用 `--hit-rate` 看分模組 gate 有效性表

### 退役判準（自動計算，判決是人下的；覆核日 2026-12-31）
| 模組 | GREEN n / T+20 超額 | YELLOW+RED n / 超額 | 狀態翻轉 | 判準 |
|---|---|---|---|---|
| M1 | 30 / +2.06 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M2 | 24 / +1.92 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M4 | 23 / +1.98 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M5 | 29 / +2.55 | 44 / +1.87 | 57 | 累積中（GREEN n=29 < 30）；方向對 |
| M6 | 24 / +1.92 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M8 | 0 / — | 0 / — | 0 | 樣本不足（缺一側 cohort） |

_n 是「該狀態的天數」不是獨立樣本：狀態幾乎不翻的模組，cohort 比較等於比兩段日曆時間。翻轉 < 3 次一律「無法判定」。_

---
*delta_radar — optscnr radar family. Shadow-mode instrument: this is a measurement device, not a trade signal.*