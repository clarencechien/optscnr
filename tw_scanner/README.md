# 🇹🇼 台股雷達站（週報 + tw_scanner + delta_radar + tsmc_radar + DCA 影子帳本 + 賭場 sector）

_README 由 build_readme.py 於 2026-12-08 03:13 UTC 重組；兩區塊各為該雷達最近一次排程的輸出，時間戳以區塊內為準。_

> 維護文件：[MANUAL_tw_scanner.md](MANUAL_tw_scanner.md)｜[MANUAL_delta_radar.md](MANUAL_delta_radar.md)｜[MANUAL_dca_ledger.md](MANUAL_dca_ledger.md)（含賭場 sector）｜改進判準與覆核紀錄：[REVIEW_2026-07.md](REVIEW_2026-07.md)

---

# 📬 台股週報 — 2026-12-08

> 給定期定額買 0050 的人，一週看一次。規則影子帳本＋籌碼溫度計＋2308／2330 論點監控＋賭場 sector。**沒有任何一行是買賣建議；曝險與部位由人管。**

## TL;DR

- 週檢查（2026-12-11）：本月預算已於 2026-12-07 動用（月末例行），本月不再行動。
- 鋒面 ⛅ NEUTRAL（本週由 DE_RISK 轉入）。
- 2308 前提 🟡 YELLOW；無背離（前提 YELLOW、價格 20 日 -6.9%）；PER 32.4，3 年分位 57 → 54
- 2330 前提 🟢 GREEN；無背離（前提 GREEN、價格 20 日 -4.2%）；PER 21.8，3 年分位 46 → 22
- 投降窗加碼歷史 10 次：比等到例行日買平均便宜 +0.08%、勝率 60%；平均成本 vs 純 DCA +1.77%。

## 1. 本期機械指示（DCA 規則影子帳本）

- **週檢查・月預算**（決策日 2026-12-11）：本月預算已於 2026-12-07 動用（月末例行），本月不再行動
- 例行（對照）：**2026-12-07** 買 10,000 元
- 投降窗加碼：無
- 鋒面調節（假說）：NEUTRAL ×1 = 10,000 元

自 2019-01-02 起 96 期（等額假設）：

| 規則 | 買次 | 平均成本 | vs 純 DCA | 報酬 | XIRR |
|---|---|---|---|---|---|
| 純定期定額 | 96 | 33.31 | +0.00% | +175.18% | +24.97% |
| 週檢查・月預算・投降窗即刻投入 | 96 | 33.94 | +1.89% | +170.05% | +25.25% |
| 定期定額＋投降窗加碼 | 106 | 33.9 | +1.77% | +170.32% | +25.06% |
| 定期定額＋鋒面調節 | 96 | 33.63 | +0.96% | +172.51% | +24.90% |
| 對照：一次投入 | 1 | 18.5 | -44.46% | +395.32% | +22.39% |

投降窗加碼 10 次：edge +0.08%、勝率 60%。 明細見 `dca_ledger.md`。

## 2. 天氣（籌碼溫度計）

- 鋒面 ⛅ **NEUTRAL**（score +0.17，2026-12-07）；本週轉移：2026-12-02 DE_RISK→NEUTRAL
- 分位數：外資現貨 28.6、大台Δ 98.8、散戶小台 2.4、融資Δ 9.9
- 本週投降警報：無
- 警報戰績（月更回測）：10 簇，20 日中位 +8.72% vs 基線 +2.12%、命中 75%

## 3. 論點監控（2308 delta_radar／2330 tsmc_radar）

### 2308
- 前提（最近全模組 2026-12-07）：🟡 YELLOW
- 無背離（前提 YELLOW、價格 20 日 -6.9%）；PER 32.4，3 年分位 57 → 54
  - 🟢 M1 revenue_acceleration：2026-10 YoY +30.1%, slope -5.88pp/月, 連續減速 0 個月
  - 🟢 M2 bullwhip_health：合約負債 QoQ +35.3% / 存貨 QoQ +20.7% / FCF/淨利 1.74
  - 🟢 M3 thai_shadow：DELTA.BK 2026-09-30 營收 YoY +42.4%, GM 27.3%
  - 🟡 M4 customs_flow：US 進口 HS850440 (TH+TW) 近3月 $1376.6M, YoY +19.9%
  - 🟢 M5 narrative_triggers：capex_cut:6e(8m) / vr300_delay:16e(23m) / debt_financed_capex:13e(14m) / lc_psu_competition:0e
  - 🟡 M6 peer_divergence：cooling:3324領先+20pp
  - ⚪ M8 revision_velocity：下修 0/上修 0（樣本不足 <3，NO_DATA）
  - 🟢 M9 valuation：PER 32.4（3 年第 54 百分位；20 日前第 57）；觀察
- 回填樣本 157 筆（T+20 超額）；退役判準見 `delta_radar_report.md`

### 2330
- 前提（最近全模組 2026-12-07）：🟢 GREEN
- 無背離（前提 GREEN、價格 20 日 -4.2%）；PER 21.8，3 年分位 46 → 22
  - 🟢 M1 revenue_acceleration：2026-10 YoY +59.7%, slope +5.01pp/月, 連續減速 0 個月
  - 🟢 M2 bullwhip_health：合約負債 QoQ n/a / 存貨 QoQ +11.0% / FCF/淨利 1.46
  - 🟢 M3 adr_premium：ADR 溢價 +6.0%（1 年第 2 百分位；觀察）
  - 🟢 M4 customs_flow：US 進口 HS854231 (TH+TW) 近3月 $3666.0M, YoY +65.1%
  - 🟢 M5 narrative_triggers：export_controls_tariffs:9e(14m) / n2_arizona_ramp:12e(13m) / cowos_capacity:3e / geopolitics:4e / hyperscaler_capex:6e(8m)
  - 🟢 M6 peer_divergence：cohort 內 2330 未被對手顯著反超（離散在容忍帶內）
  - ⚪ M8 revision_velocity：下修 0/上修 0（樣本不足 <3，NO_DATA）
  - 🟢 M9 valuation：PER 21.8（3 年第 22 百分位；20 日前第 46）；觀察
- 回填樣本 60 筆（T+20 超額）；退役判準見 `tsmc_radar_report.md`


## 4. 賭場 sector（AI 個股，只收資料）

| 代號 | 名稱 | 桶 | 20 日 vs 0050 | 月營收 YoY | 3 月均 | 斜率 |
|---|---|---|---|---|---|---|
| 3661 | 世芯-KY | ASIC | +37.30% | +515.80% | +428.50% | +121.10 |
| 2383 | 台光電 | CCL | +4.84% | +226.10% | +199.40% | +28.63 |
| 3231 | 緯創 | 機櫃 | -0.87% | +117.60% | +123.70% | -24.46 |
| 2382 | 廣達 | 機櫃 | -5.69% | +104.00% | +119.40% | -36.75 |
| 3443 | 創意 | ASIC | +2.30% | +118.50% | +114.40% | +10.37 |
| 2345 | 智邦 | 網通 | +9.51% | +106.60% | +88.00% | +20.24 |
| 6669 | 緯穎 | 機櫃 | -6.51% | +80.90% | +77.10% | +15.29 |
| 3037 | 欣興 | 載板 | -0.26% | +67.60% | +62.80% | +5.68 |
| 2330 | 台積電 | 製造 | +1.70% | +59.70% | +55.90% | +3.19 |
| 3324 | 雙鴻 | 散熱 | -18.92% | +71.30% | +46.40% | +24.05 |
| 3711 | 日月光投控 | 封測 | +2.56% | +47.10% | +46.10% | +0.73 |
| 2317 | 鴻海 | 機櫃 | -4.51% | +49.30% | +44.50% | +5.46 |
| 3017 | 奇鋐 | 散熱 | +7.13% | +38.80% | +39.40% | -3.05 |
| 2308 | 台達電 | 電力 | -0.95% | +30.10% | +26.60% | -2.42 |
| 2301 | 光寶科 | 電源 | +0.66% | +32.00% | +26.50% | +3.40 |
| 2454 | 聯發科 | IC設計 | +5.95% | +5.80% | +17.30% | -19.16 |

影子 DCA（每月等權買整籃 vs 同筆錢買 0050）：36 個月，籃子 +121.71% vs 0050 +67.65%，差 +54.06 pp；判準 可讀
月營收加速三分位 vs T+20 超額：可讀（n 達門檻）（回填 592 筆）。明細 `casino_report.md`。
*賭場 sector：小部位、預算固定、名單是人挑的、沒有訊號、期望值未證明。只收資料。*

## 5. 下週日曆

- 2026-12-10（2 天後）台股月營收公告截止（2330／2308 通常 10 日前後）
- 2027-01-10（33 天後）台股月營收公告截止（2330／2308 通常 10 日前後）

## 6. 資料健康

- ✅ 天氣台：最新 2026-12-07
- ✅ DCA 帳本：最新 2026-12-07
- ✅ delta_radar：最新 2026-12-07
- ✅ tsmc_radar：最新 2026-12-07
- ✅ 賭場 sector：最新 2026-12-08

---
*tw_brief — 週報：規則影子帳本＋溫度計＋2308／2330 論點監控＋賭場 sector。沒有任何一行是買賣建議；曝險與部位由人管。 產出 2026-12-08T03:13:51+00:00*

---

# 🌤️ 台股 DCA 天氣簡報 — 2026-12-07

## 鋒面：⛅ **NEUTRAL** 　(score +0.17)

## 溫度計（全部為 Δ 與滾動分位數，無絕對閾值）
- 外資現貨 20 日累積：`-489,002,471,537`，落在近一年第 **29** 百分位
- 外資大台淨倉 Δ：`+6,608`，落在近一年第 **99** 百分位（水位 -96,978 口僅供參考，不參與判讀）
- 散戶小台淨倉：`-5,455`，落在近一年第 **2** 百分位
- 融資餘額變化：`-9,340,592,000`，落在近一年第 **10** 百分位

## 警報：無（尾部共現條件未成立）

---
*tw_scanner v2 — 天氣台，不是擇時機。狀態以週為單位翻轉；敘事僅由狀態轉移產生。本輸出為量化測量，非投資建議。*

---

# Delta Radar (2308.TW) — 2026-12-07 14:12 UTC

## 總判定：🟡 YELLOW

## 前提 vs 價格：無背離（前提 YELLOW、價格 20 日 -6.9%）；PER 32.4，3 年分位 57 → 54

GS 4500 劇本前提的機械化監控：營收動能 (M1)、FCF/合約負債 (M2)、實體出貨 (M3/M4)、
敘事風險 (M5)、跨供應商離散 (M6)、目標價修正 velocity (M8)。
M7（後果回填，見報告末）為背景校準任務，不出色燈但每次 run 回填 2308 遠期報酬。觀察模組（M3 ADR／M9 估值）不進總判定。

| 模組 | 狀態 | 摘要 |
|---|---|---|
| M1 revenue_acceleration | 🟢 GREEN | 2026-10 YoY +30.1%, slope -5.88pp/月, 連續減速 0 個月 |
| M2 bullwhip_health | 🟢 GREEN | 合約負債 QoQ +35.3% / 存貨 QoQ +20.7% / FCF/淨利 1.74 |
| M3 thai_shadow | 🟢 GREEN | DELTA.BK 2026-09-30 營收 YoY +42.4%, GM 27.3% |
| M4 customs_flow | 🟡 YELLOW | US 進口 HS850440 (TH+TW) 近3月 $1376.6M, YoY +19.9% |
| M5 narrative_triggers | 🟢 GREEN | capex_cut:6e(8m) / vr300_delay:16e(23m) / debt_financed_capex:13e(14m) / lc_psu_competition:0e |
| M6 peer_divergence | 🟡 YELLOW | cooling:3324領先+20pp |
| M8 revision_velocity | ⚪ NO_DATA | 下修 0/上修 0（樣本不足 <3，NO_DATA） |
| M9 valuation（觀察） | 🟢 GREEN | PER 32.4（3 年第 54 百分位；20 日前第 57）；觀察 |

### M1 revenue_acceleration — 🟢 GREEN
```json
{
  "latest_month": "2026-10",
  "latest_yoy_pct": 30.1,
  "yoy_slope_pp_per_month": -5.88,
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

### M3 thai_shadow — 🟢 GREEN
```json
{
  "latest_q": "2026-09-30",
  "rev_yoy_pct": 42.4,
  "gross_margin_pct": 27.3
}
```

### M4 customs_flow — 🟡 YELLOW
```json
{
  "window": "2026-07..2026-09",
  "rolling_value_usd_m": 1376.6,
  "rolling_yoy_pct": 19.9,
  "by_country": {
    "THAILAND": {
      "rolling_value_usd_m": 881.2,
      "rolling_yoy_pct": 15.2
    },
    "TAIWAN": {
      "rolling_value_usd_m": 495.4,
      "rolling_yoy_pct": 29.3
    }
  }
}
```

### M5 narrative_triggers — 🟢 GREEN
```json
{
  "events": {
    "capex_cut": 6,
    "vr300_delay": 16,
    "debt_financed_capex": 13,
    "lc_psu_competition": 0
  },
  "mentions": {
    "capex_cut": 8,
    "vr300_delay": 23,
    "debt_financed_capex": 14,
    "lc_psu_competition": 0
  },
  "scoring": {
    "capex_cut": {
      "events": 6,
      "mentions": 8,
      "gate": "zscore",
      "z": 1.28,
      "denial": false
    },
    "vr300_delay": {
      "events": 16,
      "mentions": 23,
      "gate": "zscore",
      "z": 0.8,
      "denial": true
    },
    "debt_financed_capex": {
      "events": 13,
      "mentions": 14,
      "gate": "zscore",
      "z": 0.64,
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
- [capex_cut] Tesla Isn’t a Hyperscaler. Why the AI Bears Are Misreading Its $5 Billion Capex Cut. - The Motley Fool
- [capex_cut] The AI trade is at a 'critical' crossroads as rising rates threaten a capex slowdown, AllianceBernstein says - Business 
- [capex_cut] The AI Capex Wall: Why Financing Constraints Will Trigger A Slowdown - Seeking Alpha
- [vr300_delay] Nvidia Kyber Galaxy Orbital AI Rack Swaps Cables for Circuit Board Tied to Reported Kyber Delay - Tech Times
- [vr300_delay] Nvidia's Kyber rack for Rubin Ultra reportedly delayed to 2028, stopgap solution also axed due to customer pushback — An
- [vr300_delay] NVIDIA Quashes Rubin & Kyber Rack Delay Rumors, Says “Chip Roadmap Is Intact” - Wccftech
- [debt_financed_capex] AI debt fears ease ahead of Oracle, Alphabet and Amazon updates. Here's what to watch. - CNBC
- [debt_financed_capex] Will Oracle's Debt-Funded Data Center Buildout Weigh on the Stock Now? - Yahoo Finance
- [debt_financed_capex] AI Debt Nears $500 Billion in 2026: What It Means for Nvidia, Oracle, CoreWeave and AI Stocks - I/O Fund

### M6 peer_divergence — 🟡 YELLOW
```json
{
  "groups": {
    "power": {
      "direction": "peer_lead_risk",
      "delta_3m_yoy": 26.6,
      "best_peer": "6282",
      "best_peer_3m_yoy": 31.5,
      "peer_lead_pp": 4.9,
      "status": "GREEN",
      "peers_3m_yoy": {
        "2301": 26.5,
        "6282": 31.5
      }
    },
    "cooling": {
      "direction": "peer_lead_risk",
      "delta_3m_yoy": 26.6,
      "best_peer": "3324",
      "best_peer_3m_yoy": 46.4,
      "peer_lead_pp": 19.9,
      "status": "YELLOW",
      "peers_3m_yoy": {
        "3324": 46.4,
        "3017": 44.5
      }
    },
    "rack": {
      "direction": "cohort_confirm",
      "delta_3m_yoy": 26.6,
      "best_peer": "2382",
      "best_peer_3m_yoy": 119.4,
      "peer_lead_pp": 92.8,
      "status": "GREEN",
      "peers_3m_yoy": {
        "2317": 44.5,
        "2382": 119.4,
        "6669": 77.1
      }
    }
  }
}
```
- [cooling] 3324 3m YoY 46.4% vs 2308 26.6%（領先 +20pp）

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
  "as_of": "2026-12-07",
  "per": 32.43,
  "per_pct": 53.7,
  "per_then": 34.83,
  "per_pct_then": 57.0,
  "pbr": 8.82,
  "dividend_yield": 1.07,
  "history_years": 3,
  "n": 733
}
```

### M7 outcome_backfill — ⚙️ 背景校準（不出色燈）
- 本次回填 **1** 筆；state 已有 outcomes 的 entry：**184/184**
- 遠期報酬視窗：T+5/10/20（2308 收盤）｜用 `--hit-rate` 看分模組 gate 有效性表

### 退役判準（自動計算，判決是人下的；覆核日 2026-10-31）
| 模組 | GREEN n / T+20 超額 | YELLOW+RED n / 超額 | 狀態翻轉 | 判準 |
|---|---|---|---|---|
| M1 | 47 / -7.38 | 24 / -12.34 | 3 | 通過最低檢驗：GREEN 優於 YELLOW/RED |
| M2 | 36 / -10.15 | 22 / -8.24 | 2 | 無法判定（狀態翻轉 2 次 < 3；cohort 等於兩段日曆時間）；方向反 |
| M3 | 31 / -9.86 | 27 / -8.93 | 2 | 無法判定（狀態翻轉 2 次 < 3；cohort 等於兩段日曆時間）；方向反 |
| M4 | 47 / -9.54 | 2 / +3.11 | 1 | 無法判定（狀態翻轉 1 次 < 3；cohort 等於兩段日曆時間）；方向反 |
| M5 | 71 / -7.43 | 65 / -10.55 | 61 | 通過最低檢驗：GREEN 優於 YELLOW/RED |
| M6 | 1 / -0.95 | 40 / -7.49 | 5 | 累積中（GREEN n=1 < 30）；方向對 |
| M8 | 24 / -2.50 | 0 / — | 0 | 樣本不足（缺一側 cohort） |

_n 是「該狀態的天數」不是獨立樣本：狀態幾乎不翻的模組，cohort 比較等於比兩段日曆時間。翻轉 < 3 次一律「無法判定」。_

---
*delta_radar — optscnr radar family. Shadow-mode instrument: this is a measurement device, not a trade signal.*

---

# TSMC Radar (2330.TW) — 2026-12-07 15:38 UTC

## 總判定：🟢 GREEN

## 前提 vs 價格：無背離（前提 GREEN、價格 20 日 -4.2%）；PER 21.8，3 年分位 46 → 22

GS 4500 劇本前提的機械化監控：營收動能 (M1)、FCF/合約負債 (M2)、實體出貨 (M3/M4)、
敘事風險 (M5)、跨供應商離散 (M6)、目標價修正 velocity (M8)。
M7（後果回填，見報告末）為背景校準任務，不出色燈但每次 run 回填 2330 遠期報酬。觀察模組（M3 ADR／M9 估值）不進總判定。

| 模組 | 狀態 | 摘要 |
|---|---|---|
| M1 revenue_acceleration | 🟢 GREEN | 2026-10 YoY +59.7%, slope +5.01pp/月, 連續減速 0 個月 |
| M2 bullwhip_health | 🟢 GREEN | 合約負債 QoQ n/a / 存貨 QoQ +11.0% / FCF/淨利 1.46 |
| M3 adr_premium（觀察） | 🟢 GREEN | ADR 溢價 +6.0%（1 年第 2 百分位；觀察） |
| M4 customs_flow | 🟢 GREEN | US 進口 HS854231 (TH+TW) 近3月 $3666.0M, YoY +65.1% |
| M5 narrative_triggers | 🟢 GREEN | export_controls_tariffs:9e(14m) / n2_arizona_ramp:12e(13m) / cowos_capacity:3e / geopolitics:4e / hyperscaler_capex:6e(8m) |
| M6 peer_divergence | 🟢 GREEN | cohort 內 2330 未被對手顯著反超（離散在容忍帶內） |
| M8 revision_velocity | ⚪ NO_DATA | 下修 0/上修 0（樣本不足 <3，NO_DATA） |
| M9 valuation（觀察） | 🟢 GREEN | PER 21.8（3 年第 22 百分位；20 日前第 46）；觀察 |

### M1 revenue_acceleration — 🟢 GREEN
```json
{
  "latest_month": "2026-10",
  "latest_yoy_pct": 59.7,
  "yoy_slope_pp_per_month": 5.01,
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
  "as_of": "2026-12-07",
  "premium_pct": 6.01,
  "percentile_1y": 2.2,
  "n": 371
}
```

### M4 customs_flow — 🟢 GREEN
```json
{
  "window": "2026-07..2026-09",
  "rolling_value_usd_m": 3666.0,
  "rolling_yoy_pct": 65.1,
  "by_country": {
    "TAIWAN": {
      "rolling_value_usd_m": 3666.0,
      "rolling_yoy_pct": 65.1
    }
  }
}
```

### M5 narrative_triggers — 🟢 GREEN
```json
{
  "events": {
    "export_controls_tariffs": 9,
    "n2_arizona_ramp": 12,
    "cowos_capacity": 3,
    "geopolitics": 4,
    "hyperscaler_capex": 6
  },
  "mentions": {
    "export_controls_tariffs": 14,
    "n2_arizona_ramp": 13,
    "cowos_capacity": 3,
    "geopolitics": 4,
    "hyperscaler_capex": 8
  },
  "scoring": {
    "export_controls_tariffs": {
      "events": 9,
      "mentions": 14,
      "gate": "zscore",
      "z": -1.37,
      "denial": false
    },
    "n2_arizona_ramp": {
      "events": 12,
      "mentions": 13,
      "gate": "zscore",
      "z": -0.64,
      "denial": false
    },
    "cowos_capacity": {
      "events": 3,
      "mentions": 3,
      "gate": "zscore",
      "z": -1.32,
      "denial": false
    },
    "geopolitics": {
      "events": 4,
      "mentions": 4,
      "gate": "zscore",
      "z": 0.27,
      "denial": false
    },
    "hyperscaler_capex": {
      "events": 6,
      "mentions": 8,
      "gate": "zscore",
      "z": 0.79,
      "denial": false
    }
  }
}
```
- [export_controls_tariffs] Apple supplier TSMC cuts off China chip orders amid tighter export controls - AppleInsider
- [export_controls_tariffs] Nvidia’s China sales complicate US export control efforts with ASML, TSMC - Crypto Briefing
- [export_controls_tariffs] Samsung, TSMC Halt Some Chip Shipments to China After US Tightens Export Controls - bloomingbit
- [n2_arizona_ramp] Samsung's 2nm Yield Approaches 60%, Leveraging Tesla Orders to Challenge TSMC - BigGo Finance
- [n2_arizona_ramp] [News] Samsung 2nm Yields Reportedly at ~55%, Below Mass Production Threshold; Qualcomm May Opt for TSMC - TrendForce
- [n2_arizona_ramp] AMD Zen 6 Olympic Ridge Desktop CPUs Reportedly Slip Past Computex 2027 After A Switch To TSMC’s Performance-Focused N2X
- [cowos_capacity] Report: TSMC to Double CoWoS Capacity by 2028 as AI Chip Shortage Spills Over to Rivals - Wccftech
- [cowos_capacity] Intel vs TSMC: How CoWoS Constraints Could Benefit Intel Foundry - Medium
- [cowos_capacity] TSMC Accelerates CoPoS Packaging to Replace CoWoS, as Glass Core Substrates Cut Costs 30% and Boost Wafer Utilization Pa
- [geopolitics] Could China Blockade Taiwan? Naval Drills Raise Fears of a Wider Indo-Pacific Crisis - Modern Diplomacy
- [geopolitics] China’s Coast Guard Rehearses Blockade Tools as Taiwan Plans Counter-Drills - Tech Times
- [geopolitics] US Lawmakers Led by McCaul Visit Taiwan After Chinese Drills - Bloomberg.com
- [hyperscaler_capex] Tesla Isn’t a Hyperscaler. Why the AI Bears Are Misreading Its $5 Billion Capex Cut. - The Motley Fool
- [hyperscaler_capex] The AI trade is at a 'critical' crossroads as rising rates threaten a capex slowdown, AllianceBernstein says - Business 
- [hyperscaler_capex] The AI Capex Wall: Why Financing Constraints Will Trigger A Slowdown - Seeking Alpha

### M6 peer_divergence — 🟢 GREEN
```json
{
  "groups": {
    "foundry_contrast": {
      "direction": "cohort_confirm",
      "delta_3m_yoy": 55.9,
      "best_peer": "2303",
      "best_peer_3m_yoy": 21.0,
      "peer_lead_pp": -34.9,
      "status": "GREEN",
      "peers_3m_yoy": {
        "2303": 21.0
      }
    },
    "backend": {
      "direction": "cohort_confirm",
      "delta_3m_yoy": 55.9,
      "best_peer": "2383",
      "best_peer_3m_yoy": 199.4,
      "peer_lead_pp": 143.5,
      "status": "GREEN",
      "peers_3m_yoy": {
        "3711": 46.1,
        "3037": 62.8,
        "2383": 199.4
      }
    },
    "asic_lead": {
      "direction": "cohort_confirm",
      "delta_3m_yoy": 55.9,
      "best_peer": "3661",
      "best_peer_3m_yoy": 428.5,
      "peer_lead_pp": 372.6,
      "status": "GREEN",
      "peers_3m_yoy": {
        "3661": 428.5,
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
  "as_of": "2026-12-07",
  "per": 21.78,
  "per_pct": 22.4,
  "per_then": 25.91,
  "per_pct_then": 46.3,
  "pbr": 7.93,
  "dividend_yield": 1.03,
  "history_years": 3,
  "n": 733
}
```

### M7 outcome_backfill — ⚙️ 背景校準（不出色燈）
- 本次回填 **10** 筆；state 已有 outcomes 的 entry：**88/88**
- 遠期報酬視窗：T+5/10/20（2330 收盤）｜用 `--hit-rate` 看分模組 gate 有效性表

### 退役判準（自動計算，判決是人下的；覆核日 2026-12-31）
| 模組 | GREEN n / T+20 超額 | YELLOW+RED n / 超額 | 狀態翻轉 | 判準 |
|---|---|---|---|---|
| M1 | 22 / +2.43 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M2 | 19 / +2.13 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M4 | 18 / +2.21 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M5 | 22 / +2.86 | 34 / +2.17 | 47 | 累積中（GREEN n=22 < 30）；方向對 |
| M6 | 19 / +2.13 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M8 | 0 / — | 0 / — | 0 | 樣本不足（缺一側 cohort） |

_n 是「該狀態的天數」不是獨立樣本：狀態幾乎不翻的模組，cohort 比較等於比兩段日曆時間。翻轉 < 3 次一律「無法判定」。_

---
*delta_radar — optscnr radar family. Shadow-mode instrument: this is a measurement device, not a trade signal.*

---

# 💰 DCA 規則影子帳本（0050）— 至 2026-12-07

每月 6 日後首個交易日買 10,000 元；價格 2019-01-02 起、鋒面/警報序列 2019-01-02 起（1925 日）。等額假設、不記真實部位。

## 本期（機械指示，不是建議）

- 下一個例行買日：**2026-12-07** · 純定期定額 10,000 元
- 投降窗加碼：無（近 5 個交易日無警報）
- 鋒面 NEUTRAL → 調節規則本期 ×1 = 10,000 元（假說，待處決）
- **週檢查・月預算**（決策日 2026-12-11）：本月預算已於 2026-12-07 動用（月末例行），本月不再行動

## 視窗：full（2019-01-02 → 2026-12-07，96 期）

| 規則 | 買次 | 投入 | 單位 | 平均成本 | vs 純 DCA | 期末市值 | 報酬 | XIRR |
|---|---|---|---|---|---|---|---|---|
| 純定期定額 | 96 | 960,000 | 28,823.82 | 33.31 | +0.00% | 2,641,703 | +175.18% | +24.97% |
| 週檢查・月預算・投降窗即刻投入 | 96 | 1,030,000 | 30,349.85 | 33.94 | +1.89% | 2,781,564 | +170.05% | +25.25% |
| 定期定額＋投降窗加碼 | 106 | 1,060,000 | 31,264.55 | 33.90 | +1.77% | 2,865,396 | +170.32% | +25.06% |
| 定期定額＋鋒面調節 | 96 | 1,055,000 | 31,369.13 | 33.63 | +0.96% | 2,874,981 | +172.51% | +24.90% |
| 對照：一次投入 | 1 | 960,000 | 51,882.58 | 18.50 | -44.46% | 4,755,038 | +395.32% | +22.39% |

加碼逐筆（跟「同一筆錢等到下一個例行買日」比；T+60 交易日）：

| 警報日 | 執行日 | 執行價 | 下一例行買日 | 例行價 | edge | T+60 |
|---|---|---|---|---|---|---|
| 2020-03-09 | 2020-03-10 | 21.575 | 2020-04-06 | 19.26 | -10.72% | +2.38% |
| 2020-03-19 | 2020-03-20 | 18.5 | 2020-04-06 | 19.26 | +4.12% | +20.27% |
| 2022-03-08 | 2022-03-09 | 33.125 | 2022-04-06 | 34.06 | +2.83% | -3.85% |
| 2024-04-22 | 2024-04-23 | 37.975 | 2024-05-06 | 39.80 | +4.81% | +25.48% |
| 2024-07-19 | 2024-07-22 | 45.175 | 2024-08-06 | 41.88 | -7.30% | +9.19% |
| 2024-08-05 | 2024-08-06 | 41.875 | 2024-09-06 | 43.69 | +4.33% | +15.61% |
| 2026-07-20 | 2026-07-21 | 102.5 | 2026-08-06 | 103.30 | +0.78% | +6.34% |
| 2026-07-29 | 2026-07-30 | 93.5 | 2026-08-06 | 103.30 | +10.48% | +14.71% |
| 2026-11-06 | 2026-11-09 | 97.45 | 2026-12-07 | 91.65 | -5.95% | — |
| 2026-11-17 | 2026-11-18 | 94.1 | 2026-12-07 | 91.65 | -2.60% | — |

加碼 edge 平均 +0.08%、勝率 60%（n=10）。正 = 警報日買比等到例行日買便宜。

## 視窗：last_12m（2025-12-08 → 2026-12-07，13 期）

| 規則 | 買次 | 投入 | 單位 | 平均成本 | vs 純 DCA | 期末市值 | 報酬 | XIRR |
|---|---|---|---|---|---|---|---|---|
| 純定期定額 | 13 | 130,000 | 1,486.50 | 87.45 | +0.00% | 136,237 | +4.80% | +9.70% |
| 週檢查・月預算・投降窗即刻投入 | 13 | 160,000 | 1,804.31 | 88.68 | +1.41% | 165,365 | +3.35% | +7.49% |
| 定期定額＋投降窗加碼 | 17 | 170,000 | 1,899.54 | 89.50 | +2.34% | 174,093 | +2.41% | +5.59% |
| 定期定額＋鋒面調節 | 13 | 160,000 | 1,815.81 | 88.11 | +0.75% | 166,419 | +4.01% | +8.49% |
| 對照：一次投入 | 1 | 130,000 | 2,039.07 | 63.75 | -27.10% | 186,881 | +43.75% | +43.90% |

加碼逐筆（跟「同一筆錢等到下一個例行買日」比；T+60 交易日）：

| 警報日 | 執行日 | 執行價 | 下一例行買日 | 例行價 | edge | T+60 |
|---|---|---|---|---|---|---|
| 2026-07-20 | 2026-07-21 | 102.5 | 2026-08-06 | 103.30 | +0.78% | +6.34% |
| 2026-07-29 | 2026-07-30 | 93.5 | 2026-08-06 | 103.30 | +10.48% | +14.71% |
| 2026-11-06 | 2026-11-09 | 97.45 | 2026-12-07 | 91.65 | -5.95% | — |
| 2026-11-17 | 2026-11-18 | 94.1 | 2026-12-07 | 91.65 | -2.60% | — |

加碼 edge 平均 +0.68%、勝率 50%（n=4）。正 = 警報日買比等到例行日買便宜。

分割還原：2025-06-18 ×4（override）。

---
*dca_ledger — 規則影子帳本，等額假設。lump_sum 是對照不是策略（沒人一開始就有全部的錢）；regime_scaled 是待資料處決的假說。非投資建議。*

---

# 🎰 賭場 sector — AI 個股影子追蹤（2026-12-08）

> 賭場 sector：小部位、預算固定、名單是人挑的、沒有訊號、期望值未證明。只收資料。 基準 0050。判準：先寫死：籃子 DCA 對 0050 DCA 至少 12 個月；「月營收加速前三分之一 vs 後三分之一」的 T+20 超額各 n≥30 才准下結論。之前一律「累積中」。

| 代號 | 名稱 | 桶 | 0050 | 收盤 | 20 日 | vs 0050 | 月營收 YoY | 3 月均 | 斜率 pp/月 |
|---|---|---|---|---|---|---|---|---|---|
| 3661 | 世芯-KY | ASIC |  | 4085.0 | +31.4% | +37.3% | +515.8% | +428.5% | +121.1 |
| 2383 | 台光電 | CCL | ✓ | 4025.0 | -1.1% | +4.8% | +226.1% | +199.4% | +28.6 |
| 3231 | 緯創 | 機櫃 | ✓ | 157.0 | -6.8% | -0.9% | +117.6% | +123.7% | -24.5 |
| 2382 | 廣達 | 機櫃 | ✓ | 262.0 | -11.6% | -5.7% | +104.0% | +119.4% | -36.8 |
| 3443 | 創意 | ASIC |  | 6460.0 | -3.6% | +2.3% | +118.5% | +114.4% | +10.4 |
| 2345 | 智邦 | 網通 | ✓ | 1455.0 | +3.6% | +9.5% | +106.6% | +88.0% | +20.2 |
| 6669 | 緯穎 | 機櫃 | ✓ | 1440.0 | -12.5% | -6.5% | +80.9% | +77.1% | +15.3 |
| 3037 | 欣興 | 載板 | ✓ | 710.0 | -6.2% | -0.3% | +67.6% | +62.8% | +5.7 |
| 2330 | 台積電 | 製造 | ✓ | 2140.0 | -4.2% | +1.7% | +59.7% | +55.9% | +3.2 |
| 3324 | 雙鴻 | 散熱 |  | 864.0 | -24.9% | -18.9% | +71.3% | +46.4% | +24.1 |
| 3711 | 日月光投控 | 封測 | ✓ | 542.0 | -3.4% | +2.6% | +47.1% | +46.1% | +0.7 |
| 2317 | 鴻海 | 機櫃 | ✓ | 214.0 | -10.5% | -4.5% | +49.3% | +44.5% | +5.5 |
| 3017 | 奇鋐 | 散熱 | ✓ | 2570.0 | +1.2% | +7.1% | +38.8% | +39.4% | -3.0 |
| 2308 | 台達電 | 電力 | ✓ | 1080.0 | -6.9% | -0.9% | +30.1% | +26.6% | -2.4 |
| 2301 | 光寶科 | 電源 | ✓ | 206.0 | -5.3% | +0.7% | +32.0% | +26.5% | +3.4 |
| 2454 | 聯發科 | IC設計 | ✓ | 3725.0 | +0.0% | +6.0% | +5.8% | +17.3% | -19.2 |

## 借券（只收資料，不是訊號）

> 台灣大型股的借券賣出多為避險／套利（ETF 造市、權證、可轉債、ADR 套利），不等於看空。較有意義的組合是「餘額暴增＋費率跳升＋找不到避險理由」。這裡只記，不做規則。

| 代號 | 借券賣出餘額（張） | 20 日變化 | 一年分位 | 回補天數 | 費率中位 | 融券（張） |
|---|---|---|---|---|---|---|
| 3661 | 1,329 | +78.2% | 28 | 0.3 | 1.00%（111 筆） | 27 |
| 2383 | 828 | +4.5% | 48 | 0.1 | 0.37%（77 筆） | 21 |
| 3231 | 30,746 | -11.5% | 5 | 1.1 | 0.50%（72 筆） | 334 |
| 2382 | 72,819 | -1.0% | 18 | 4.7 | 0.75%（137 筆） | 96 |
| 3443 | 1,857 | +17.3% | 94 | 0.7 | 0.75%（71 筆） | 47 |
| 2345 | 781 | -19.3% | 13 | 0.1 | 0.41%（54 筆） | 1 |
| 6669 | 3,641 | -8.1% | 8 | 0.8 | 1.63%（131 筆） | 235 |
| 3037 | 5,408 | +8.7% | 32 | 0.2 | 0.38%（62 筆） | 162 |
| 2330 | 17,648 | -16.5% | 94 | 0.4 | 0.15%（230 筆） | 0 |
| 3324 | 3,383 | -19.8% | 45 | 0.7 | 3.50%（45 筆） | 13 |
| 3711 | 28,558 | +20.6% | 62 | 1.1 | 0.25%（96 筆） | 291 |
| 2317 | 90,140 | -8.4% | 76 | 1.9 | 0.35%（96 筆） | 551 |
| 3017 | 3,485 | +2.1% | 75 | 0.8 | 0.50%（86 筆） | 23 |
| 2308 | 11,463 | -14.9% | 88 | 0.6 | 0.25%（107 筆） | 67 |
| 2301 | 4,893 | -31.2% | 23 | 0.3 | 0.35%（76 筆） | 161 |
| 2454 | 8,587 | +32.0% | 100 | 0.6 | 0.25%（162 筆） | 35 |

## 影子 DCA：每月等權買整籃 vs 同一筆錢買 0050

- 2024-01-08 起 36 個月、投入 180,000 元（16 檔等權）
- 籃子市值 399,074（+121.7%）；0050 市值 301,771（+67.7%）；差 **+54.1 pp**
- 判準狀態：可讀

## 月營收 3 月均 YoY 三分位 vs T+20 對 0050 超額（只印不裁決）

- 前三分之一 n=197 超額 +0.1%；後三分之一 n=197 超額 -5.7%；全部 -3.6%
- 狀態：可讀（n 達門檻）（state 880 筆、已回填 T+20 592 筆）

分割還原：0050 2025-06-18 ×4（override）、6669 2026-09-02 ×3（override）

---
*casino_tracker — 只收資料。名單不是訊號、籃子不是建議；期望值未證明前，這筆錢是娛樂預算。*

---

# tw_scanner 警報回測 — 警報後遠期報酬 vs 無條件基線

## capitulation — 觸發 16 日 / 10 個事件簇
| 水平 | 事件後中位數 | 事件後均值 | 基線中位數 | 命中率(同號) | n |
|---|---|---|---|---|---|
| 20日 | +8.72% | +7.31% | +2.12% | 75% | 8 |
| 60日 | +13.23% | +13.05% | +4.86% | 88% | 8 |

事件日列表: 2020-03-09, 2020-03-19, 2022-03-08, 2024-04-22, 2024-07-19, 2024-08-05, 2026-07-20, 2026-07-29, 2026-11-06, 2026-11-17

> 判讀準則：事件後分佈與基線無法分離 ⇒ 刪除該警報。儀器不留裝飾品。

---

