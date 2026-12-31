# Delta Radar (2308.TW) — 2026-12-31 11:34 UTC

## 總判定：🟡 YELLOW

## 前提 vs 價格：無背離（前提 YELLOW、價格 20 日 -0.9%）；PER 33.5，3 年分位 55 → 55

GS 4500 劇本前提的機械化監控：營收動能 (M1)、FCF/合約負債 (M2)、實體出貨 (M3/M4)、
敘事風險 (M5)、跨供應商離散 (M6)、目標價修正 velocity (M8)。
M7（後果回填，見報告末）為背景校準任務，不出色燈但每次 run 回填 2308 遠期報酬。觀察模組（M3 ADR／M9 估值）不進總判定。

| 模組 | 狀態 | 摘要 |
|---|---|---|
| M1 revenue_acceleration | 🟢 GREEN | 2026-11 YoY +42.4%, slope +2.47pp/月, 連續減速 0 個月 |
| M2 bullwhip_health | 🟢 GREEN | 合約負債 QoQ +35.3% / 存貨 QoQ +20.7% / FCF/淨利 1.74 |
| M3 thai_shadow | 🟡 YELLOW | DELTA.BK 2026-06-30 營收 YoY +46.5%, GM 26.8% |
| M4 customs_flow | 🟢 GREEN | US 進口 HS850440 (TH+TW) 近3月 $1349.1M, YoY +20.4% |
| M5 narrative_triggers | 🔴 RED | capex_cut:10e(11m) / vr300_delay:16e(20m) / debt_financed_capex:8e(9m) / lc_psu_competition:0e |
| M6 peer_divergence | 🟡 YELLOW | cooling:3324領先+17pp |
| M8 revision_velocity | ⚪ NO_DATA | 下修 0/上修 0（樣本不足 <3，NO_DATA） |
| M9 valuation（觀察） | 🟢 GREEN | PER 33.5（3 年第 55 百分位；20 日前第 55）；觀察 |

### M1 revenue_acceleration — 🟢 GREEN
```json
{
  "latest_month": "2026-11",
  "latest_yoy_pct": 42.4,
  "yoy_slope_pp_per_month": 2.47,
  "consecutive_decel_months": 0
}
```

### M2 bullwhip_health — 🟢 GREEN
```json
{
  "as_of": "2026-09-30",
  "contract_liab_qoq_pct": 35.3,
  "inventory_qoq_pct": 20.7,
  "fcf_to_net_income": 1.74,
  "accounts_used": {
    "contract": "CurrentContractLiabilities",
    "inventory": "Inventories",
    "ocf": "CashFlowsFromOperatingActivities",
    "capex": "PropertyAndPlantAndEquipment",
    "net_income": "IncomeAfterTaxes"
  }
}
```

### M3 thai_shadow — 🟡 YELLOW
```json
{
  "latest_q": "2026-06-30",
  "rev_yoy_pct": 46.5,
  "gross_margin_pct": 26.8
}
```
- 手動覆寫生效(SET Q2 filing 2026-07-28: rev THB 65.191B +46.5% YoY +6.2% QoQ; GP 17.469B (GM 26.8%, QoQ -10.3%); NI 6.075B +31.3%; causes: material shortage/cost, mix, inventory provisions; EV weak; two new Bang Poo plants online),yfinance 入庫後可關閉 override.enabled
- ⚠️ 資料落後:最新季度距今 184 天,次季財報應已公布——檢查來源或啟用 override
- 泰子公司毛利率 26.8% 跌破 27.0% 地板

### M4 customs_flow — 🟢 GREEN
```json
{
  "window": "2026-08..2026-10",
  "rolling_value_usd_m": 1349.1,
  "rolling_yoy_pct": 20.4,
  "by_country": {
    "THAILAND": {
      "rolling_value_usd_m": 877.2,
      "rolling_yoy_pct": 21.1
    },
    "TAIWAN": {
      "rolling_value_usd_m": 471.9,
      "rolling_yoy_pct": 19.2
    }
  }
}
```

### M5 narrative_triggers — 🔴 RED
```json
{
  "events": {
    "capex_cut": 10,
    "vr300_delay": 16,
    "debt_financed_capex": 8,
    "lc_psu_competition": 0
  },
  "mentions": {
    "capex_cut": 11,
    "vr300_delay": 20,
    "debt_financed_capex": 9,
    "lc_psu_competition": 0
  },
  "scoring": {
    "capex_cut": {
      "events": 10,
      "mentions": 11,
      "gate": "zscore",
      "z": 2.72,
      "denial": false
    },
    "vr300_delay": {
      "events": 16,
      "mentions": 20,
      "gate": "zscore",
      "z": 0.48,
      "denial": true
    },
    "debt_financed_capex": {
      "events": 8,
      "mentions": 9,
      "gate": "zscore",
      "z": -0.54,
      "denial": false
    },
    "lc_psu_competition": {
      "events": 0,
      "mentions": 0,
      "gate": "absolute",
      "z": null,
      "denial": false
    }
  }
}
```
- [capex_cut] Credit Is Signaling an AI Capex Slowdown | The Daily Spark - Apollo Global Management
- [capex_cut] Opinion: A Capex Slowdown Is “Enough to Send the Stocks Down Another 25%.” Nvidia Holders Need Hyperscalers to Keep Spen
- [capex_cut] Tesla Isn’t a Hyperscaler. Why the AI Bears Are Misreading Its $5 Billion Capex Cut. - The Motley Fool
- [vr300_delay] Nvidia's Kyber rack for Rubin Ultra reportedly delayed to 2028, stopgap solution also axed due to customer pushback — An
- [vr300_delay] NVIDIA Quashes Rubin & Kyber Rack Delay Rumors, Says “Chip Roadmap Is Intact” - Wccftech
- [vr300_delay] Nvidia CEO Jensen Huang Dismisses Vera Rubin Hardware Delay Report, Affirms 'Giant' Production Volumes - Yahoo Finance
- [debt_financed_capex] AI debt fears ease ahead of Oracle, Alphabet and Amazon updates. Here's what to watch. - CNBC
- [debt_financed_capex] Will Oracle's Debt-Funded Data Center Buildout Weigh on the Stock Now? - Yahoo Finance
- [debt_financed_capex] Oracle's Negative Free Cash Flow Exposes the Uncomfortable Truth About AI's Financing Game - 24/7 Wall St.

### M6 peer_divergence — 🟡 YELLOW
```json
{
  "groups": {
    "power": {
      "direction": "peer_lead_risk",
      "delta_3m_yoy": 29.0,
      "best_peer": "2301",
      "best_peer_3m_yoy": 36.2,
      "peer_lead_pp": 7.2,
      "status": "GREEN",
      "peers_3m_yoy": {
        "2301": 36.2,
        "6282": 30.6
      }
    },
    "cooling": {
      "direction": "peer_lead_risk",
      "delta_3m_yoy": 29.0,
      "best_peer": "3324",
      "best_peer_3m_yoy": 46.4,
      "peer_lead_pp": 17.4,
      "status": "YELLOW",
      "peers_3m_yoy": {
        "3324": 46.4,
        "3017": 39.4
      }
    },
    "rack": {
      "direction": "cohort_confirm",
      "delta_3m_yoy": 29.0,
      "best_peer": "2382",
      "best_peer_3m_yoy": 90.8,
      "peer_lead_pp": 61.8,
      "status": "GREEN",
      "peers_3m_yoy": {
        "2317": 44.5,
        "2382": 90.8,
        "6669": 86.0
      }
    }
  }
}
```
- [cooling] 3324 3m YoY 46.4% vs 2308 29.0%（領先 +17pp）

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
  "as_of": "2026-12-31",
  "per": 33.48,
  "per_pct": 54.9,
  "per_then": 33.78,
  "per_pct_then": 54.7,
  "pbr": 9.1,
  "dividend_yield": 1.04,
  "history_years": 3,
  "n": 732
}
```

### M7 outcome_backfill — ⚙️ 背景校準（不出色燈）
- 本次回填 **6** 筆；state 已有 outcomes 的 entry：**210/210**
- 遠期報酬視窗：T+5/10/20（2308 收盤）｜用 `--hit-rate` 看分模組 gate 有效性表

### 退役判準（自動計算，判決是人下的；覆核日 2026-10-31）
| 模組 | GREEN n / T+20 超額 | YELLOW+RED n / 超額 | 狀態翻轉 | 判準 |
|---|---|---|---|---|
| M1 | 56 / -6.67 | 24 / -12.34 | 3 | 通過最低檢驗：GREEN 優於 YELLOW/RED |
| M2 | 42 / -8.86 | 22 / -8.24 | 2 | 無法判定（狀態翻轉 2 次 < 3；cohort 等於兩段日曆時間）；方向反 |
| M3 | 37 / -8.44 | 27 / -8.93 | 3 | 通過最低檢驗：GREEN 優於 YELLOW/RED |
| M4 | 47 / -9.54 | 8 / -0.03 | 2 | 無法判定（狀態翻轉 2 次 < 3；cohort 等於兩段日曆時間）；方向反 |
| M5 | 83 / -6.79 | 72 / -9.47 | 73 | 通過最低檢驗：GREEN 優於 YELLOW/RED |
| M6 | 1 / -0.95 | 46 / -6.66 | 5 | 累積中（GREEN n=1 < 30）；方向對 |
| M8 | 24 / -2.50 | 0 / — | 0 | 樣本不足（缺一側 cohort） |

_n 是「該狀態的天數」不是獨立樣本：狀態幾乎不翻的模組，cohort 比較等於比兩段日曆時間。翻轉 < 3 次一律「無法判定」。_

---
*delta_radar — optscnr radar family. Shadow-mode instrument: this is a measurement device, not a trade signal.*