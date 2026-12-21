# 🇹🇼 台股雷達站（週報 + tw_scanner + delta_radar + tsmc_radar + DCA 影子帳本 + 賭場 sector）

_README 由 build_readme.py 於 2026-12-21 11:58 UTC 重組；兩區塊各為該雷達最近一次排程的輸出，時間戳以區塊內為準。_

> 維護文件：[MANUAL_tw_scanner.md](MANUAL_tw_scanner.md)｜[MANUAL_delta_radar.md](MANUAL_delta_radar.md)｜[MANUAL_dca_ledger.md](MANUAL_dca_ledger.md)（含賭場 sector）｜改進判準與覆核紀錄：[REVIEW_2026-07.md](REVIEW_2026-07.md)

---

# 📬 台股週報 — 2026-12-21

> 給定期定額買 0050 的人，一週看一次。規則影子帳本＋籌碼溫度計＋2308／2330 論點監控＋賭場 sector。**沒有任何一行是買賣建議；曝險與部位由人管。**

## TL;DR

- 週檢查（2026-12-18）：本週無警報、預算未動 → 等（2026-12-25 再看）。
- 鋒面 ⛅ NEUTRAL（本週未變）。
- 2308 前提 🟡 YELLOW；無背離（前提 YELLOW、價格 20 日 +12.1%）；PER 33.3，3 年分位 43 → 55
- 2330 前提 🟢 GREEN；無背離（前提 GREEN、價格 20 日 +8.1%）；PER 22.3，3 年分位 14 → 25
- 投降窗加碼歷史 10 次：比等到例行日買平均便宜 +0.08%、勝率 60%；平均成本 vs 純 DCA +1.77%。

## 1. 本期機械指示（DCA 規則影子帳本）

- **週檢查・月預算**（決策日 2026-12-18）：本週無警報、預算未動 → 等（2026-12-25 再看）
- 例行（對照）：**2027-01-06** 買 10,000 元（本月已買）
- 投降窗加碼：無
- 鋒面調節（假說）：NEUTRAL ×1 = 10,000 元

自 2019-01-02 起 96 期（等額假設）：

| 規則 | 買次 | 平均成本 | vs 純 DCA | 報酬 | XIRR |
|---|---|---|---|---|---|
| 純定期定額 | 96 | 33.31 | +0.00% | +170.22% | +24.36% |
| 週檢查・月預算・投降窗即刻投入 | 95 | 33.73 | +1.26% | +166.83% | +24.63% |
| 定期定額＋投降窗加碼 | 106 | 33.9 | +1.77% | +165.45% | +24.45% |
| 定期定額＋鋒面調節 | 96 | 33.63 | +0.96% | +167.60% | +24.29% |
| 對照：一次投入 | 1 | 18.5 | -44.46% | +386.40% | +22.01% |

投降窗加碼 10 次：edge +0.08%、勝率 60%。 明細見 `dca_ledger.md`。

## 2. 天氣（籌碼溫度計）

- 鋒面 ⛅ **NEUTRAL**（score -0.33，2026-12-18）；本週未變
- 分位數：外資現貨 37.7、大台Δ 17.5、散戶小台 46.4、融資Δ 24.6
- 本週投降警報：無
- 警報戰績（月更回測）：10 簇，20 日中位 +8.72% vs 基線 +2.12%、命中 75%

## 3. 論點監控（2308 delta_radar／2330 tsmc_radar）

### 2308
- 前提（最近全模組 2026-12-21）：🟡 YELLOW
- 無背離（前提 YELLOW、價格 20 日 +12.1%）；PER 33.3，3 年分位 43 → 55
  - 🟢 M1 revenue_acceleration：2026-11 YoY +42.4%, slope +2.47pp/月, 連續減速 0 個月
  - 🟢 M2 bullwhip_health：合約負債 QoQ +35.3% / 存貨 QoQ +20.7% / FCF/淨利 1.74
  - 🟡 M3 thai_shadow：DELTA.BK 2026-06-30 營收 YoY +46.5%, GM 26.8%
  - 🟢 M4 customs_flow：US 進口 HS850440 (TH+TW) 近3月 $1349.1M, YoY +20.4%
  - 🟢 M5 narrative_triggers：capex_cut:7e(8m) / vr300_delay:14e(17m) / debt_financed_capex:13e / lc_psu_competition:0e
  - 🟡 M6 peer_divergence：cooling:3324領先+17pp
  - ⚪ M8 revision_velocity：revision feed failed: HTTP Error 429: Too Many Requests
  - 🟢 M9 valuation：PER 33.3（3 年第 55 百分位；20 日前第 43）；觀察
- 回填樣本 172 筆（T+20 超額）；退役判準見 `delta_radar_report.md`

### 2330
- 前提（最近全模組 2026-12-21）：🟢 GREEN
- 無背離（前提 GREEN、價格 20 日 +8.1%）；PER 22.3，3 年分位 14 → 25
  - 🟢 M1 revenue_acceleration：2026-11 YoY +63.5%, slope +3.40pp/月, 連續減速 0 個月
  - 🟢 M2 bullwhip_health：合約負債 QoQ n/a / 存貨 QoQ +11.0% / FCF/淨利 1.46
  - 🟢 M3 adr_premium：ADR 溢價 +6.9%（1 年第 4 百分位；觀察）
  - 🟢 M4 customs_flow：US 進口 HS854231 (TH+TW) 近3月 $3858.3M, YoY +78.0%
  - 🟢 M5 narrative_triggers：export_controls_tariffs:7e / n2_arizona_ramp:12e(13m) / cowos_capacity:3e / geopolitics:4e / hyperscaler_capex:7e(8m)
  - 🟢 M6 peer_divergence：cohort 內 2330 未被對手顯著反超（離散在容忍帶內）
  - ⚪ M8 revision_velocity：下修 0/上修 0（樣本不足 <3，NO_DATA）
  - 🟢 M9 valuation：PER 22.3（3 年第 25 百分位；20 日前第 14）；觀察
- 回填樣本 75 筆（T+20 超額）；退役判準見 `tsmc_radar_report.md`


## 4. 賭場 sector（AI 個股，只收資料）

| 代號 | 名稱 | 桶 | 20 日 vs 0050 | 月營收 YoY | 3 月均 | 斜率 |
|---|---|---|---|---|---|---|
| 3661 | 世芯-KY | ASIC | +34.94% | +520.90% | +510.90% | +12.45 |
| 2383 | 台光電 | CCL | +27.95% | +226.10% | +199.40% | +28.63 |
| 3443 | 創意 | ASIC | +18.62% | +118.50% | +114.40% | +10.37 |
| 3231 | 緯創 | 機櫃 | -5.55% | +99.90% | +101.50% | +6.34 |
| 2382 | 廣達 | 機櫃 | +4.94% | +91.90% | +90.80% | +7.60 |
| 2345 | 智邦 | 網通 | +43.02% | +106.60% | +88.00% | +20.24 |
| 6669 | 緯穎 | 機櫃 | +14.18% | +77.10% | +86.00% | -11.45 |
| 3037 | 欣興 | 載板 | +11.31% | +71.10% | +67.80% | +3.23 |
| 2330 | 台積電 | 製造 | -0.32% | +63.50% | +59.30% | +4.44 |
| 3711 | 日月光投控 | 封測 | +8.53% | +61.60% | +51.40% | +8.02 |
| 3324 | 雙鴻 | 散熱 | +5.02% | +71.30% | +46.40% | +24.05 |
| 2317 | 鴻海 | 機櫃 | -0.62% | +49.30% | +44.50% | +5.46 |
| 3017 | 奇鋐 | 散熱 | +7.04% | +38.80% | +39.40% | -3.05 |
| 2301 | 光寶科 | 電源 | +13.66% | +54.50% | +36.20% | +16.16 |
| 2308 | 台達電 | 電力 | +10.10% | +42.40% | +29.00% | +13.88 |
| 2454 | 聯發科 | IC設計 | +1.79% | +52.50% | +20.10% | +25.25 |

影子 DCA（每月等權買整籃 vs 同筆錢買 0050）：36 個月，籃子 +122.40% vs 0050 +64.63%，差 +57.77 pp；判準 可讀
月營收加速三分位 vs T+20 超額：可讀（n 達門檻）（回填 720 筆）。明細 `casino_report.md`。
*賭場 sector：小部位、預算固定、名單是人挑的、沒有訊號、期望值未證明。只收資料。*

## 5. 下週日曆

- 2027-01-10（20 天後）台股月營收公告截止（2330／2308 通常 10 日前後）

## 6. 資料健康

- ✅ 天氣台：最新 2026-12-18
- ✅ DCA 帳本：最新 2026-12-18
- ✅ delta_radar：最新 2026-12-21
- ✅ tsmc_radar：最新 2026-12-21
- ✅ 賭場 sector：最新 2026-12-18

---
*tw_brief — 週報：規則影子帳本＋溫度計＋2308／2330 論點監控＋賭場 sector。沒有任何一行是買賣建議；曝險與部位由人管。 產出 2026-12-21T11:58:19+00:00*

---

# 🌤️ 台股 DCA 天氣簡報 — 2026-12-18

## 鋒面：⛅ **NEUTRAL** 　(score -0.33)

## 溫度計（全部為 Δ 與滾動分位數，無絕對閾值）
- 外資現貨 20 日累積：`-355,629,676,039`，落在近一年第 **38** 百分位
- 外資大台淨倉 Δ：`-2,696`，落在近一年第 **17** 百分位（水位 -104,631 口僅供參考，不參與判讀）
- 散戶小台淨倉：`+5,577`，落在近一年第 **46** 百分位
- 融資餘額變化：`-2,562,141,000`，落在近一年第 **25** 百分位

## 警報：無（尾部共現條件未成立）

---
*tw_scanner v2 — 天氣台，不是擇時機。狀態以週為單位翻轉；敘事僅由狀態轉移產生。本輸出為量化測量，非投資建議。*

---

# Delta Radar (2308.TW) — 2026-12-21 11:12 UTC

## 總判定：🟡 YELLOW

## 前提 vs 價格：無背離（前提 YELLOW、價格 20 日 +12.1%）；PER 33.3，3 年分位 43 → 55

GS 4500 劇本前提的機械化監控：營收動能 (M1)、FCF/合約負債 (M2)、實體出貨 (M3/M4)、
敘事風險 (M5)、跨供應商離散 (M6)、目標價修正 velocity (M8)。
M7（後果回填，見報告末）為背景校準任務，不出色燈但每次 run 回填 2308 遠期報酬。觀察模組（M3 ADR／M9 估值）不進總判定。

| 模組 | 狀態 | 摘要 |
|---|---|---|
| M1 revenue_acceleration | 🟢 GREEN | 2026-11 YoY +42.4%, slope +2.47pp/月, 連續減速 0 個月 |
| M2 bullwhip_health | 🟢 GREEN | 合約負債 QoQ +35.3% / 存貨 QoQ +20.7% / FCF/淨利 1.74 |
| M3 thai_shadow | 🟡 YELLOW | DELTA.BK 2026-06-30 營收 YoY +46.5%, GM 26.8% |
| M4 customs_flow | 🟢 GREEN | US 進口 HS850440 (TH+TW) 近3月 $1349.1M, YoY +20.4% |
| M5 narrative_triggers | 🟢 GREEN | capex_cut:7e(8m) / vr300_delay:14e(17m) / debt_financed_capex:13e / lc_psu_competition:0e |
| M6 peer_divergence | 🟡 YELLOW | cooling:3324領先+17pp |
| M8 revision_velocity | ⚪ NO_DATA | revision feed failed: HTTP Error 429: Too Many Requests |
| M9 valuation（觀察） | 🟢 GREEN | PER 33.3（3 年第 55 百分位；20 日前第 43）；觀察 |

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
- ⚠️ 資料落後:最新季度距今 174 天,次季財報應已公布——檢查來源或啟用 override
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

### M5 narrative_triggers — 🟢 GREEN
```json
{
  "events": {
    "capex_cut": 7,
    "vr300_delay": 14,
    "debt_financed_capex": 13,
    "lc_psu_competition": 0
  },
  "mentions": {
    "capex_cut": 8,
    "vr300_delay": 17,
    "debt_financed_capex": 13,
    "lc_psu_competition": 0
  },
  "scoring": {
    "capex_cut": {
      "events": 7,
      "mentions": 8,
      "gate": "zscore",
      "z": 0.38,
      "denial": false
    },
    "vr300_delay": {
      "events": 14,
      "mentions": 17,
      "gate": "zscore",
      "z": -1.41,
      "denial": true
    },
    "debt_financed_capex": {
      "events": 13,
      "mentions": 13,
      "gate": "zscore",
      "z": -0.83,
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
- [capex_cut] Watch Data Center Capex Growth Heads for Big Slowdown - Bloomberg
- [capex_cut] Tesla Isn’t a Hyperscaler. Why the AI Bears Are Misreading Its $5 Billion Capex Cut. - The Motley Fool
- [capex_cut] AI bubble, hyperscaler credit risks top market concerns; 56% expect capex cuts: BofA - ANI News
- [vr300_delay] Nvidia's Kyber rack for Rubin Ultra reportedly delayed to 2028, stopgap solution also axed due to customer pushback — An
- [vr300_delay] NVIDIA Quashes Rubin & Kyber Rack Delay Rumors, Says “Chip Roadmap Is Intact” - Wccftech
- [vr300_delay] Nvidia next-gen 'Kyber' AI rack delayed to 2028 on manufacturing snags: report (NVDA:NASDAQ) - Seeking Alpha
- [debt_financed_capex] NVIDIA $25B, Oracle $45B-$50B: AI Debt Wave [2026] - shattered.io
- [debt_financed_capex] AI debt fears ease ahead of Oracle, Alphabet and Amazon updates. Here's what to watch. - CNBC
- [debt_financed_capex] Goldman Sachs: Hyperscale Data Center CapEx Surpasses 100% of Operating Cash Flow, AI Debt Sparks Market Concerns - KuCo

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
- ⚠️ degraded: revision feed failed: HTTP Error 429: Too Many Requests

### M9 valuation — 🟢 GREEN
```json
{
  "as_of": "2026-12-21",
  "per": 33.33,
  "per_pct": 54.6,
  "per_then": 29.73,
  "per_pct_then": 42.7,
  "pbr": 9.06,
  "dividend_yield": 1.05,
  "history_years": 3,
  "n": 733
}
```

### M7 outcome_backfill — ⚙️ 背景校準（不出色燈）
- 本次回填 **1** 筆；state 已有 outcomes 的 entry：**200/200**
- 遠期報酬視窗：T+5/10/20（2308 收盤）｜用 `--hit-rate` 看分模組 gate 有效性表

### 退役判準（自動計算，判決是人下的；覆核日 2026-10-31）
| 模組 | GREEN n / T+20 超額 | YELLOW+RED n / 超額 | 狀態翻轉 | 判準 |
|---|---|---|---|---|
| M1 | 54 / -6.87 | 24 / -12.34 | 3 | 通過最低檢驗：GREEN 優於 YELLOW/RED |
| M2 | 40 / -9.22 | 22 / -8.24 | 2 | 無法判定（狀態翻轉 2 次 < 3；cohort 等於兩段日曆時間）；方向反 |
| M3 | 35 / -8.83 | 27 / -8.93 | 3 | 通過最低檢驗：GREEN 優於 YELLOW/RED |
| M4 | 47 / -9.54 | 6 / +0.46 | 2 | 無法判定（狀態翻轉 2 次 < 3；cohort 等於兩段日曆時間）；方向反 |
| M5 | 79 / -7.05 | 69 / -9.89 | 65 | 通過最低檢驗：GREEN 優於 YELLOW/RED |
| M6 | 1 / -0.95 | 44 / -6.89 | 5 | 累積中（GREEN n=1 < 30）；方向對 |
| M8 | 24 / -2.50 | 0 / — | 0 | 樣本不足（缺一側 cohort） |

_n 是「該狀態的天數」不是獨立樣本：狀態幾乎不翻的模組，cohort 比較等於比兩段日曆時間。翻轉 < 3 次一律「無法判定」。_

---
*delta_radar — optscnr radar family. Shadow-mode instrument: this is a measurement device, not a trade signal.*

---

# TSMC Radar (2330.TW) — 2026-12-21 11:58 UTC

## 總判定：🟢 GREEN

## 前提 vs 價格：無背離（前提 GREEN、價格 20 日 +8.1%）；PER 22.3，3 年分位 14 → 25

GS 4500 劇本前提的機械化監控：營收動能 (M1)、FCF/合約負債 (M2)、實體出貨 (M3/M4)、
敘事風險 (M5)、跨供應商離散 (M6)、目標價修正 velocity (M8)。
M7（後果回填，見報告末）為背景校準任務，不出色燈但每次 run 回填 2330 遠期報酬。觀察模組（M3 ADR／M9 估值）不進總判定。

| 模組 | 狀態 | 摘要 |
|---|---|---|
| M1 revenue_acceleration | 🟢 GREEN | 2026-11 YoY +63.5%, slope +3.40pp/月, 連續減速 0 個月 |
| M2 bullwhip_health | 🟢 GREEN | 合約負債 QoQ n/a / 存貨 QoQ +11.0% / FCF/淨利 1.46 |
| M3 adr_premium（觀察） | 🟢 GREEN | ADR 溢價 +6.9%（1 年第 4 百分位；觀察） |
| M4 customs_flow | 🟢 GREEN | US 進口 HS854231 (TH+TW) 近3月 $3858.3M, YoY +78.0% |
| M5 narrative_triggers | 🟢 GREEN | export_controls_tariffs:7e / n2_arizona_ramp:12e(13m) / cowos_capacity:3e / geopolitics:4e / hyperscaler_capex:7e(8m) |
| M6 peer_divergence | 🟢 GREEN | cohort 內 2330 未被對手顯著反超（離散在容忍帶內） |
| M8 revision_velocity | ⚪ NO_DATA | 下修 0/上修 0（樣本不足 <3，NO_DATA） |
| M9 valuation（觀察） | 🟢 GREEN | PER 22.3（3 年第 25 百分位；20 日前第 14）；觀察 |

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
  "as_of": "2026-12-21",
  "premium_pct": 6.86,
  "percentile_1y": 4.1,
  "n": 371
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
    "n2_arizona_ramp": 12,
    "cowos_capacity": 3,
    "geopolitics": 4,
    "hyperscaler_capex": 7
  },
  "mentions": {
    "export_controls_tariffs": 7,
    "n2_arizona_ramp": 13,
    "cowos_capacity": 3,
    "geopolitics": 4,
    "hyperscaler_capex": 8
  },
  "scoring": {
    "export_controls_tariffs": {
      "events": 7,
      "mentions": 7,
      "gate": "zscore",
      "z": -1.61,
      "denial": false
    },
    "n2_arizona_ramp": {
      "events": 12,
      "mentions": 13,
      "gate": "zscore",
      "z": 0.27,
      "denial": false
    },
    "cowos_capacity": {
      "events": 3,
      "mentions": 3,
      "gate": "zscore",
      "z": -0.93,
      "denial": false
    },
    "geopolitics": {
      "events": 4,
      "mentions": 4,
      "gate": "zscore",
      "z": -1.05,
      "denial": false
    },
    "hyperscaler_capex": {
      "events": 7,
      "mentions": 8,
      "gate": "zscore",
      "z": 0.67,
      "denial": false
    }
  }
}
```
- [export_controls_tariffs] US tightens export controls on chip design software tied to TSMC’s A16 node - Crypto Briefing
- [export_controls_tariffs] US Tightens Export Controls on Backside Power Delivery for Intel and TSMC - igor´sLAB
- [export_controls_tariffs] Apple supplier TSMC cuts off China chip orders amid tighter export controls - AppleInsider
- [n2_arizona_ramp] TSMC 2nm yield: Apple’s reported capacity easing - NeoTeo
- [n2_arizona_ramp] Reality check: Samsung's 2nm yields too low to win top-tier clients from TSMC - PhoneArena
- [n2_arizona_ramp] Samsung's 2nm Yield Recovers to 55%... Qualcomm Return Hinges on Sept. 22 Summit - BigGo Finance
- [cowos_capacity] Report: TSMC to Double CoWoS Capacity by 2028 as AI Chip Shortage Spills Over to Rivals - Wccftech
- [cowos_capacity] Intel vs TSMC: How CoWoS Constraints Could Benefit Intel Foundry - Medium
- [cowos_capacity] TSMC Accelerates CoPoS Packaging to Replace CoWoS, as Glass Core Substrates Cut Costs 30% and Boost Wafer Utilization Pa
- [geopolitics] Could China Blockade Taiwan? Naval Drills Raise Fears of a Wider Indo-Pacific Crisis - Modern Diplomacy
- [geopolitics] Rappler. . Taiwan’s Presidential Office conducts its first tabletop exercise simulating a military escalation with China
- [geopolitics] 'Strong punishment': China conducts biggest ‘blockade’ drills around Taiwan - The Times of India
- [hyperscaler_capex] Watch Data Center Capex Growth Heads for Big Slowdown - Bloomberg
- [hyperscaler_capex] Tesla Isn’t a Hyperscaler. Why the AI Bears Are Misreading Its $5 Billion Capex Cut. - The Motley Fool
- [hyperscaler_capex] AI bubble, hyperscaler credit risks top market concerns; 56% expect capex cuts: BofA - ANI News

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
  "as_of": "2026-12-21",
  "per": 22.34,
  "per_pct": 24.9,
  "per_then": 20.66,
  "per_pct_then": 14.0,
  "pbr": 8.13,
  "dividend_yield": 1.0,
  "history_years": 3,
  "n": 733
}
```

### M7 outcome_backfill — ⚙️ 背景校準（不出色燈）
- 本次回填 **14** 筆；state 已有 outcomes 的 entry：**103/103**
- 遠期報酬視窗：T+5/10/20（2330 收盤）｜用 `--hit-rate` 看分模組 gate 有效性表

### 退役判準（自動計算，判決是人下的；覆核日 2026-12-31）
| 模組 | GREEN n / T+20 超額 | YELLOW+RED n / 超額 | 狀態翻轉 | 判準 |
|---|---|---|---|---|
| M1 | 29 / +2.04 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M2 | 23 / +1.89 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M4 | 22 / +1.95 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M5 | 27 / +2.58 | 41 / +1.92 | 52 | 累積中（GREEN n=27 < 30）；方向對 |
| M6 | 23 / +1.89 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M8 | 0 / — | 0 / — | 0 | 樣本不足（缺一側 cohort） |

_n 是「該狀態的天數」不是獨立樣本：狀態幾乎不翻的模組，cohort 比較等於比兩段日曆時間。翻轉 < 3 次一律「無法判定」。_

---
*delta_radar — optscnr radar family. Shadow-mode instrument: this is a measurement device, not a trade signal.*

---

# 💰 DCA 規則影子帳本（0050）— 至 2026-12-18

每月 6 日後首個交易日買 10,000 元；價格 2019-01-02 起、鋒面/警報序列 2019-01-02 起（1934 日）。等額假設、不記真實部位。

## 本期（機械指示，不是建議）

- 下一個例行買日：**2027-01-06**（本月已買） · 純定期定額 10,000 元
- 投降窗加碼：無（近 5 個交易日無警報）
- 鋒面 NEUTRAL → 調節規則本期 ×1 = 10,000 元（假說，待處決）
- **週檢查・月預算**（決策日 2026-12-18）：本週無警報、預算未動 → 等（2026-12-25 再看）

## 視窗：full（2019-01-02 → 2026-12-18，96 期）

| 規則 | 買次 | 投入 | 單位 | 平均成本 | vs 純 DCA | 期末市值 | 報酬 | XIRR |
|---|---|---|---|---|---|---|---|---|
| 純定期定額 | 96 | 960,000 | 28,823.82 | 33.31 | +0.00% | 2,594,143 | +170.22% | +24.36% |
| 週檢查・月預算・投降窗即刻投入 | 95 | 1,020,000 | 30,240.83 | 33.73 | +1.26% | 2,721,675 | +166.83% | +24.63% |
| 定期定額＋投降窗加碼 | 106 | 1,060,000 | 31,264.55 | 33.90 | +1.77% | 2,813,810 | +165.45% | +24.45% |
| 定期定額＋鋒面調節 | 96 | 1,055,000 | 31,369.13 | 33.63 | +0.96% | 2,823,222 | +167.60% | +24.29% |
| 對照：一次投入 | 1 | 960,000 | 51,882.58 | 18.50 | -44.46% | 4,669,432 | +386.40% | +22.01% |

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

## 視窗：last_12m（2025-12-18 → 2026-12-18，12 期）

| 規則 | 買次 | 投入 | 單位 | 平均成本 | vs 純 DCA | 期末市值 | 報酬 | XIRR |
|---|---|---|---|---|---|---|---|---|
| 純定期定額 | 12 | 120,000 | 1,329.64 | 90.25 | +0.00% | 119,668 | -0.28% | -0.56% |
| 週檢查・月預算・投降窗即刻投入 | 12 | 150,000 | 1,692.28 | 88.64 | -1.78% | 152,305 | +1.54% | +3.02% |
| 定期定額＋投降窗加碼 | 16 | 160,000 | 1,742.69 | 91.81 | +1.73% | 156,842 | -1.97% | -4.55% |
| 定期定額＋鋒面調節 | 12 | 145,000 | 1,580.53 | 91.74 | +1.65% | 142,248 | -1.90% | -4.14% |
| 對照：一次投入 | 1 | 120,000 | 1,703.09 | 70.46 | -21.93% | 153,278 | +27.73% | +29.46% |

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

# 🎰 賭場 sector — AI 個股影子追蹤（2026-12-18）

> 賭場 sector：小部位、預算固定、名單是人挑的、沒有訊號、期望值未證明。只收資料。 基準 0050。判準：先寫死：籃子 DCA 對 0050 DCA 至少 12 個月；「月營收加速前三分之一 vs 後三分之一」的 T+20 超額各 n≥30 才准下結論。之前一律「累積中」。

| 代號 | 名稱 | 桶 | 0050 | 收盤 | 20 日 | vs 0050 | 月營收 YoY | 3 月均 | 斜率 pp/月 |
|---|---|---|---|---|---|---|---|---|---|
| 3661 | 世芯-KY | ASIC |  | 4585.0 | +41.5% | +34.9% | +520.9% | +510.9% | +12.4 |
| 2383 | 台光電 | CCL | ✓ | 3780.0 | +34.5% | +27.9% | +226.1% | +199.4% | +28.6 |
| 3443 | 創意 | ASIC |  | 6760.0 | +25.2% | +18.6% | +118.5% | +114.4% | +10.4 |
| 3231 | 緯創 | 機櫃 | ✓ | 148.5 | +1.0% | -5.5% | +99.9% | +101.5% | +6.3 |
| 2382 | 廣達 | 機櫃 | ✓ | 281.0 | +11.5% | +4.9% | +91.9% | +90.8% | +7.6 |
| 2345 | 智邦 | 網通 | ✓ | 1840.0 | +49.6% | +43.0% | +106.6% | +88.0% | +20.2 |
| 6669 | 緯穎 | 機櫃 | ✓ | 1600.0 | +20.8% | +14.2% | +77.1% | +86.0% | -11.4 |
| 3037 | 欣興 | 載板 | ✓ | 633.0 | +17.9% | +11.3% | +71.1% | +67.8% | +3.2 |
| 2330 | 台積電 | 製造 | ✓ | 2125.0 | +6.2% | -0.3% | +63.5% | +59.3% | +4.4 |
| 3711 | 日月光投控 | 封測 | ✓ | 526.0 | +15.1% | +8.5% | +61.6% | +51.4% | +8.0 |
| 3324 | 雙鴻 | 散熱 |  | 886.0 | +11.6% | +5.0% | +71.3% | +46.4% | +24.1 |
| 2317 | 鴻海 | 機櫃 | ✓ | 222.5 | +6.0% | -0.6% | +49.3% | +44.5% | +5.5 |
| 3017 | 奇鋐 | 散熱 | ✓ | 2505.0 | +13.6% | +7.0% | +38.8% | +39.4% | -3.0 |
| 2301 | 光寶科 | 電源 | ✓ | 211.0 | +20.2% | +13.7% | +54.5% | +36.2% | +16.2 |
| 2308 | 台達電 | 電力 | ✓ | 1050.0 | +16.7% | +10.1% | +42.4% | +29.0% | +13.9 |
| 2454 | 聯發科 | IC設計 | ✓ | 3630.0 | +8.4% | +1.8% | +52.5% | +20.1% | +25.2 |

## 借券（只收資料，不是訊號）

> 台灣大型股的借券賣出多為避險／套利（ETF 造市、權證、可轉債、ADR 套利），不等於看空。較有意義的組合是「餘額暴增＋費率跳升＋找不到避險理由」。這裡只記，不做規則。

| 代號 | 借券賣出餘額（張） | 20 日變化 | 一年分位 | 回補天數 | 費率中位 | 融券（張） |
|---|---|---|---|---|---|---|
| 3661 | 1,523 | +24.4% | 36 | 0.4 | 0.95%（111 筆） | 98 |
| 2383 | 874 | +4.1% | 56 | 0.2 | 0.37%（77 筆） | 8 |
| 3443 | 2,019 | +3.2% | 100 | 0.8 | 0.75%（59 筆） | 76 |
| 3231 | 31,811 | -0.2% | 10 | 1.1 | 0.41%（80 筆） | 512 |
| 2382 | 73,784 | -0.7% | 23 | 5.5 | 0.75%（147 筆） | 207 |
| 2345 | 1,003 | +3.2% | 31 | 0.2 | 0.25%（66 筆） | 74 |
| 6669 | 3,945 | +15.2% | 13 | 0.8 | 1.00%（130 筆） | 205 |
| 3037 | 6,135 | +6.7% | 49 | 0.2 | 0.25%（93 筆） | 378 |
| 2330 | 12,664 | -47.6% | 57 | 0.3 | 0.20%（225 筆） | 18 |
| 3711 | 29,417 | +10.4% | 70 | 1.3 | 0.25%（96 筆） | 236 |
| 3324 | 3,306 | -2.2% | 39 | 0.7 | 4.74%（60 筆） | 91 |
| 2317 | 83,525 | -20.2% | 71 | 2.1 | 0.25%（87 筆） | 628 |
| 3017 | 3,602 | +10.3% | 77 | 0.9 | 0.39%（80 筆） | 27 |
| 2301 | 4,436 | -37.6% | 22 | 0.3 | 0.30%（71 筆） | 55 |
| 2308 | 10,653 | -12.6% | 82 | 0.6 | 0.25%（91 筆） | 127 |
| 2454 | 8,998 | +12.5% | 100 | 0.8 | 0.25%（170 筆） | 27 |

## 影子 DCA：每月等權買整籃 vs 同一筆錢買 0050

- 2024-01-08 起 36 個月、投入 180,000 元（16 檔等權）
- 籃子市值 400,325（+122.4%）；0050 市值 296,338（+64.6%）；差 **+57.8 pp**
- 判準狀態：可讀

## 月營收 3 月均 YoY 三分位 vs T+20 對 0050 超額（只印不裁決）

- 前三分之一 n=240 超額 +1.5%；後三分之一 n=240 超額 -5.2%；全部 -2.2%
- 狀態：可讀（n 達門檻）（state 1008 筆、已回填 T+20 720 筆）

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

