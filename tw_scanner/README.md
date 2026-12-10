# 🇹🇼 台股雷達站（週報 + tw_scanner + delta_radar + tsmc_radar + DCA 影子帳本 + 賭場 sector）

_README 由 build_readme.py 於 2026-12-10 19:50 UTC 重組；兩區塊各為該雷達最近一次排程的輸出，時間戳以區塊內為準。_

> 維護文件：[MANUAL_tw_scanner.md](MANUAL_tw_scanner.md)｜[MANUAL_delta_radar.md](MANUAL_delta_radar.md)｜[MANUAL_dca_ledger.md](MANUAL_dca_ledger.md)（含賭場 sector）｜改進判準與覆核紀錄：[REVIEW_2026-07.md](REVIEW_2026-07.md)

---

# 📬 台股週報 — 2026-12-10

> 給定期定額買 0050 的人，一週看一次。規則影子帳本＋籌碼溫度計＋2308／2330 論點監控＋賭場 sector。**沒有任何一行是買賣建議；曝險與部位由人管。**

## TL;DR

- 週檢查（2026-12-11）：本月預算已於 2026-12-07 動用（月末例行），本月不再行動。
- 鋒面 ⛅ NEUTRAL（本週未變）。
- 2308 前提 🟡 YELLOW；🔀 背離：前提健在（YELLOW）、價格 20 日 -15.7% —— 跌的是估值不是基本面（或市場知道儀器不知道的事）；PER 31.4，3 年分位 58 → 51
- 2330 前提 🟢 GREEN；無背離（前提 GREEN、價格 20 日 -9.8%）；PER 21.5，3 年分位 57 → 20
- 投降窗加碼歷史 10 次：比等到例行日買平均便宜 +0.08%、勝率 60%；平均成本 vs 純 DCA +1.77%。

## 1. 本期機械指示（DCA 規則影子帳本）

- **週檢查・月預算**（決策日 2026-12-11）：本月預算已於 2026-12-07 動用（月末例行），本月不再行動
- 例行（對照）：**2027-01-06** 買 10,000 元（本月已買）
- 投降窗加碼：無
- 鋒面調節（假說）：NEUTRAL ×1 = 10,000 元

自 2019-01-02 起 96 期（等額假設）：

| 規則 | 買次 | 平均成本 | vs 純 DCA | 報酬 | XIRR |
|---|---|---|---|---|---|
| 純定期定額 | 96 | 33.31 | +0.00% | +171.57% | +24.61% |
| 週檢查・月預算・投降窗即刻投入 | 96 | 33.94 | +1.89% | +166.52% | +24.89% |
| 定期定額＋投降窗加碼 | 106 | 33.9 | +1.77% | +166.78% | +24.71% |
| 定期定額＋鋒面調節 | 96 | 33.63 | +0.96% | +168.94% | +24.54% |
| 對照：一次投入 | 1 | 18.5 | -44.46% | +388.83% | +22.17% |

投降窗加碼 10 次：edge +0.08%、勝率 60%。 明細見 `dca_ledger.md`。

## 2. 天氣（籌碼溫度計）

- 鋒面 ⛅ **NEUTRAL**（score +0.05，2026-12-09）；本週未變
- 分位數：外資現貨 28.6、大台Δ 49.6、散戶小台 2.0、融資Δ 34.1
- 本週投降警報：無
- 警報戰績（月更回測）：10 簇，20 日中位 +8.72% vs 基線 +2.12%、命中 75%

## 3. 論點監控（2308 delta_radar／2330 tsmc_radar）

### 2308
- 前提（最近全模組 2026-12-10）：🟡 YELLOW
- 🔀 背離：前提健在（YELLOW）、價格 20 日 -15.7% —— 跌的是估值不是基本面（或市場知道儀器不知道的事）；PER 31.4，3 年分位 58 → 51
  - 🟢 M1 revenue_acceleration：2026-11 YoY +42.4%, slope +2.47pp/月, 連續減速 0 個月
  - 🟢 M2 bullwhip_health：合約負債 QoQ +35.3% / 存貨 QoQ +20.7% / FCF/淨利 1.74
  - 🟡 M3 thai_shadow：DELTA.BK 2026-06-30 營收 YoY +46.5%, GM 26.8%
  - 🟢 M4 customs_flow：US 進口 HS850440 (TH+TW) 近3月 $1349.1M, YoY +20.4%
  - 🟡 M5 narrative_triggers：capex_cut:5e / vr300_delay:16e(21m) / debt_financed_capex:15e(16m) / lc_psu_competition:0e
  - 🟡 M6 peer_divergence：cooling:3324領先+17pp
  - ⚪ M8 revision_velocity：下修 0/上修 0（樣本不足 <3，NO_DATA）
  - 🟢 M9 valuation：PER 31.4（3 年第 51 百分位；20 日前第 58）；觀察
- 回填樣本 164 筆（T+20 超額）；退役判準見 `delta_radar_report.md`

### 2330
- 前提（最近全模組 2026-12-10）：🟢 GREEN
- 無背離（前提 GREEN、價格 20 日 -9.8%）；PER 21.5，3 年分位 57 → 20
  - 🟢 M1 revenue_acceleration：2026-11 YoY +63.5%, slope +3.40pp/月, 連續減速 0 個月
  - 🟢 M2 bullwhip_health：合約負債 QoQ n/a / 存貨 QoQ +11.0% / FCF/淨利 1.46
  - 🟢 M3 adr_premium：ADR 溢價 +6.5%（1 年第 3 百分位；觀察）
  - 🟢 M4 customs_flow：US 進口 HS854231 (TH+TW) 近3月 $3858.3M, YoY +78.0%
  - 🟢 M5 narrative_triggers：export_controls_tariffs:10e(15m) / n2_arizona_ramp:12e(15m) / cowos_capacity:5e / geopolitics:3e / hyperscaler_capex:5e
  - 🟢 M6 peer_divergence：cohort 內 2330 未被對手顯著反超（離散在容忍帶內）
  - ⚪ M8 revision_velocity：下修 0/上修 0（樣本不足 <3，NO_DATA）
  - 🟢 M9 valuation：PER 21.5（3 年第 20 百分位；20 日前第 57）；觀察
- 回填樣本 67 筆（T+20 超額）；退役判準見 `tsmc_radar_report.md`


## 4. 賭場 sector（AI 個股，只收資料）

| 代號 | 名稱 | 桶 | 20 日 vs 0050 | 月營收 YoY | 3 月均 | 斜率 |
|---|---|---|---|---|---|---|
| 3661 | 世芯-KY | ASIC | +23.31% | +515.80% | +428.50% | +121.10 |
| 2383 | 台光電 | CCL | -0.65% | +226.10% | +199.40% | +28.63 |
| 3443 | 創意 | ASIC | -2.74% | +118.50% | +114.40% | +10.37 |
| 3231 | 緯創 | 機櫃 | +1.46% | +99.90% | +101.50% | +6.34 |
| 2382 | 廣達 | 機櫃 | +2.45% | +91.90% | +90.80% | +7.60 |
| 2345 | 智邦 | 網通 | +17.75% | +106.60% | +88.00% | +20.24 |
| 6669 | 緯穎 | 機櫃 | +0.74% | +77.10% | +86.00% | -11.45 |
| 3037 | 欣興 | 載板 | -10.10% | +71.10% | +67.80% | +3.23 |
| 2330 | 台積電 | 製造 | +0.87% | +59.70% | +55.90% | +3.19 |
| 3711 | 日月光投控 | 封測 | -2.24% | +61.60% | +51.40% | +8.02 |
| 3324 | 雙鴻 | 散熱 | -19.57% | +71.30% | +46.40% | +24.05 |
| 2317 | 鴻海 | 機櫃 | +1.40% | +49.30% | +44.50% | +5.46 |
| 3017 | 奇鋐 | 散熱 | -3.93% | +38.80% | +39.40% | -3.05 |
| 2301 | 光寶科 | 電源 | -0.62% | +54.50% | +36.20% | +16.16 |
| 2308 | 台達電 | 電力 | -7.34% | +42.40% | +29.00% | +13.88 |
| 2454 | 聯發科 | IC設計 | +2.70% | +5.80% | +17.30% | -19.16 |

影子 DCA（每月等權買整籃 vs 同筆錢買 0050）：36 個月，籃子 +120.93% vs 0050 +65.46%，差 +55.48 pp；判準 可讀
月營收加速三分位 vs T+20 超額：可讀（n 達門檻）（回填 608 筆）。明細 `casino_report.md`。
*賭場 sector：小部位、預算固定、名單是人挑的、沒有訊號、期望值未證明。只收資料。*

## 5. 下週日曆

- 2026-12-10（0 天後）台股月營收公告截止（2330／2308 通常 10 日前後）
- 2027-01-10（31 天後）台股月營收公告截止（2330／2308 通常 10 日前後）

## 6. 資料健康

- ✅ 天氣台：最新 2026-12-09
- ✅ DCA 帳本：最新 2026-12-09
- ✅ delta_radar：最新 2026-12-10
- ✅ tsmc_radar：最新 2026-12-10
- ✅ 賭場 sector：最新 2026-12-10

---
*tw_brief — 週報：規則影子帳本＋溫度計＋2308／2330 論點監控＋賭場 sector。沒有任何一行是買賣建議；曝險與部位由人管。 產出 2026-12-10T19:50:29+00:00*

---

# 🌤️ 台股 DCA 天氣簡報 — 2026-12-09

## 鋒面：⛅ **NEUTRAL** 　(score +0.05)

## 溫度計（全部為 Δ 與滾動分位數，無絕對閾值）
- 外資現貨 20 日累積：`-514,795,904,203`，落在近一年第 **29** 百分位
- 外資大台淨倉 Δ：`-378`，落在近一年第 **50** 百分位（水位 -97,463 口僅供參考，不參與判讀）
- 散戶小台淨倉：`-5,620`，落在近一年第 **2** 百分位
- 融資餘額變化：`+105,494,000`，落在近一年第 **34** 百分位

## 警報：無（尾部共現條件未成立）

---
*tw_scanner v2 — 天氣台，不是擇時機。狀態以週為單位翻轉；敘事僅由狀態轉移產生。本輸出為量化測量，非投資建議。*

---

# Delta Radar (2308.TW) — 2026-12-10 18:55 UTC

## 總判定：🟡 YELLOW

## 🔀 前提 vs 價格：🔀 背離：前提健在（YELLOW）、價格 20 日 -15.7% —— 跌的是估值不是基本面（或市場知道儀器不知道的事）；PER 31.4，3 年分位 58 → 51

GS 4500 劇本前提的機械化監控：營收動能 (M1)、FCF/合約負債 (M2)、實體出貨 (M3/M4)、
敘事風險 (M5)、跨供應商離散 (M6)、目標價修正 velocity (M8)。
M7（後果回填，見報告末）為背景校準任務，不出色燈但每次 run 回填 2308 遠期報酬。觀察模組（M3 ADR／M9 估值）不進總判定。

| 模組 | 狀態 | 摘要 |
|---|---|---|
| M1 revenue_acceleration | 🟢 GREEN | 2026-11 YoY +42.4%, slope +2.47pp/月, 連續減速 0 個月 |
| M2 bullwhip_health | 🟢 GREEN | 合約負債 QoQ +35.3% / 存貨 QoQ +20.7% / FCF/淨利 1.74 |
| M3 thai_shadow | 🟡 YELLOW | DELTA.BK 2026-06-30 營收 YoY +46.5%, GM 26.8% |
| M4 customs_flow | 🟢 GREEN | US 進口 HS850440 (TH+TW) 近3月 $1349.1M, YoY +20.4% |
| M5 narrative_triggers | 🟡 YELLOW | capex_cut:5e / vr300_delay:16e(21m) / debt_financed_capex:15e(16m) / lc_psu_competition:0e |
| M6 peer_divergence | 🟡 YELLOW | cooling:3324領先+17pp |
| M8 revision_velocity | ⚪ NO_DATA | 下修 0/上修 0（樣本不足 <3，NO_DATA） |
| M9 valuation（觀察） | 🟢 GREEN | PER 31.4（3 年第 51 百分位；20 日前第 58）；觀察 |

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
- ⚠️ 資料落後:最新季度距今 163 天,次季財報應已公布——檢查來源或啟用 override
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

### M5 narrative_triggers — 🟡 YELLOW
```json
{
  "events": {
    "capex_cut": 5,
    "vr300_delay": 16,
    "debt_financed_capex": 15,
    "lc_psu_competition": 0
  },
  "mentions": {
    "capex_cut": 5,
    "vr300_delay": 21,
    "debt_financed_capex": 16,
    "lc_psu_competition": 0
  },
  "scoring": {
    "capex_cut": {
      "events": 5,
      "mentions": 5,
      "gate": "zscore",
      "z": 0.33,
      "denial": false
    },
    "vr300_delay": {
      "events": 16,
      "mentions": 21,
      "gate": "zscore",
      "z": 0.5,
      "denial": true
    },
    "debt_financed_capex": {
      "events": 15,
      "mentions": 16,
      "gate": "zscore",
      "z": 1.73,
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
- [capex_cut] The AI Capex Wall: Why Financing Constraints Will Trigger A Slowdown - Seeking Alpha
- [capex_cut] The AI trade is at a 'critical' crossroads as rising rates threaten a capex slowdown, AllianceBernstein says - Business 
- [vr300_delay] Nvidia's Kyber rack for Rubin Ultra reportedly delayed to 2028, stopgap solution also axed due to customer pushback — An
- [vr300_delay] NVIDIA Quashes Rubin & Kyber Rack Delay Rumors, Says “Chip Roadmap Is Intact” - Wccftech
- [vr300_delay] Nvidia Kyber Galaxy Orbital AI Rack Swaps Cables for Circuit Board Tied to Reported Kyber Delay - Tech Times
- [debt_financed_capex] Musk flags AI financing hurdles, citing Meta’s debt-raising challenges as Nscale pauses data center work - TradingView
- [debt_financed_capex] AI Boom Shifts Into Deep Debt Waters: Free Cash Flow at All Four Major Cloud Providers Under Strain, Bank of America War
- [debt_financed_capex] AI Debt Risks Mount: Why Borrowing by Meta, Alphabet, Microsoft and Oracle Worries Investors - TradingKey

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
  "as_of": "2026-12-10",
  "per": 31.38,
  "per_pct": 51.2,
  "per_then": 37.24,
  "per_pct_then": 57.7,
  "pbr": 8.53,
  "dividend_yield": 1.11,
  "history_years": 3,
  "n": 733
}
```

### M7 outcome_backfill — ⚙️ 背景校準（不出色燈）
- 本次回填 **8** 筆；state 已有 outcomes 的 entry：**186/186**
- 遠期報酬視窗：T+5/10/20（2308 收盤）｜用 `--hit-rate` 看分模組 gate 有效性表

### 退役判準（自動計算，判決是人下的；覆核日 2026-10-31）
| 模組 | GREEN n / T+20 超額 | YELLOW+RED n / 超額 | 狀態翻轉 | 判準 |
|---|---|---|---|---|
| M1 | 51 / -7.32 | 24 / -12.34 | 3 | 通過最低檢驗：GREEN 優於 YELLOW/RED |
| M2 | 37 / -10.04 | 22 / -8.24 | 2 | 無法判定（狀態翻轉 2 次 < 3；cohort 等於兩段日曆時間）；方向反 |
| M3 | 32 / -9.74 | 27 / -8.93 | 3 | ⚠️ 處決候選：GREEN 劣於 YELLOW/RED |
| M4 | 47 / -9.54 | 3 / +0.09 | 2 | 無法判定（狀態翻轉 2 次 < 3；cohort 等於兩段日曆時間）；方向反 |
| M5 | 75 / -7.39 | 65 / -10.55 | 62 | 通過最低檢驗：GREEN 優於 YELLOW/RED |
| M6 | 1 / -0.95 | 41 / -7.46 | 5 | 累積中（GREEN n=1 < 30）；方向對 |
| M8 | 24 / -2.50 | 0 / — | 0 | 樣本不足（缺一側 cohort） |

_n 是「該狀態的天數」不是獨立樣本：狀態幾乎不翻的模組，cohort 比較等於比兩段日曆時間。翻轉 < 3 次一律「無法判定」。_

---
*delta_radar — optscnr radar family. Shadow-mode instrument: this is a measurement device, not a trade signal.*

---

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

---

# 💰 DCA 規則影子帳本（0050）— 至 2026-12-09

每月 6 日後首個交易日買 10,000 元；價格 2019-01-02 起、鋒面/警報序列 2019-01-02 起（1927 日）。等額假設、不記真實部位。

## 本期（機械指示，不是建議）

- 下一個例行買日：**2027-01-06**（本月已買） · 純定期定額 10,000 元
- 投降窗加碼：無（近 5 個交易日無警報）
- 鋒面 NEUTRAL → 調節規則本期 ×1 = 10,000 元（假說，待處決）
- **週檢查・月預算**（決策日 2026-12-11）：本月預算已於 2026-12-07 動用（月末例行），本月不再行動

## 視窗：full（2019-01-02 → 2026-12-09，96 期）

| 規則 | 買次 | 投入 | 單位 | 平均成本 | vs 純 DCA | 期末市值 | 報酬 | XIRR |
|---|---|---|---|---|---|---|---|---|
| 純定期定額 | 96 | 960,000 | 28,823.82 | 33.31 | +0.00% | 2,607,114 | +171.57% | +24.61% |
| 週檢查・月預算・投降窗即刻投入 | 96 | 1,030,000 | 30,349.85 | 33.94 | +1.89% | 2,745,144 | +166.52% | +24.89% |
| 定期定額＋投降窗加碼 | 106 | 1,060,000 | 31,264.55 | 33.90 | +1.77% | 2,827,879 | +166.78% | +24.71% |
| 定期定額＋鋒面調節 | 96 | 1,055,000 | 31,369.13 | 33.63 | +0.96% | 2,837,338 | +168.94% | +24.54% |
| 對照：一次投入 | 1 | 960,000 | 51,882.58 | 18.50 | -44.46% | 4,692,779 | +388.83% | +22.17% |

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

## 視窗：last_12m（2025-12-09 → 2026-12-09，12 期）

| 規則 | 買次 | 投入 | 單位 | 平均成本 | vs 純 DCA | 期末市值 | 報酬 | XIRR |
|---|---|---|---|---|---|---|---|---|
| 純定期定額 | 12 | 120,000 | 1,329.64 | 90.25 | +0.00% | 120,266 | +0.22% | +0.48% |
| 週檢查・月預算・投降窗即刻投入 | 13 | 160,000 | 1,804.31 | 88.68 | -1.74% | 163,200 | +2.00% | +4.39% |
| 定期定額＋投降窗加碼 | 16 | 160,000 | 1,742.69 | 91.81 | +1.73% | 157,626 | -1.48% | -3.64% |
| 定期定額＋鋒面調節 | 12 | 145,000 | 1,580.53 | 91.74 | +1.65% | 142,959 | -1.41% | -3.25% |
| 對照：一次投入 | 1 | 120,000 | 1,703.09 | 70.46 | -21.93% | 154,044 | +28.37% | +31.06% |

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

# 🎰 賭場 sector — AI 個股影子追蹤（2026-12-10）

> 賭場 sector：小部位、預算固定、名單是人挑的、沒有訊號、期望值未證明。只收資料。 基準 0050。判準：先寫死：籃子 DCA 對 0050 DCA 至少 12 個月；「月營收加速前三分之一 vs 後三分之一」的 T+20 超額各 n≥30 才准下結論。之前一律「累積中」。

| 代號 | 名稱 | 桶 | 0050 | 收盤 | 20 日 | vs 0050 | 月營收 YoY | 3 月均 | 斜率 pp/月 |
|---|---|---|---|---|---|---|---|---|---|
| 3661 | 世芯-KY | ASIC |  | 4050.0 | +11.0% | +23.3% | +515.8% | +428.5% | +121.1 |
| 2383 | 台光電 | CCL | ✓ | 3915.0 | -13.0% | -0.7% | +226.1% | +199.4% | +28.6 |
| 3443 | 創意 | ASIC |  | 6695.0 | -15.1% | -2.7% | +118.5% | +114.4% | +10.4 |
| 3231 | 緯創 | 機櫃 | ✓ | 155.5 | -10.9% | +1.5% | +99.9% | +101.5% | +6.3 |
| 2382 | 廣達 | 機櫃 | ✓ | 268.5 | -9.9% | +2.5% | +91.9% | +90.8% | +7.6 |
| 2345 | 智邦 | 網通 | ✓ | 1660.0 | +5.4% | +17.8% | +106.6% | +88.0% | +20.2 |
| 6669 | 緯穎 | 機櫃 | ✓ | 1485.0 | -11.6% | +0.7% | +77.1% | +86.0% | -11.4 |
| 3037 | 欣興 | 載板 | ✓ | 670.0 | -22.4% | -10.1% | +71.1% | +67.8% | +3.2 |
| 2330 | 台積電 | 製造 | ✓ | 2120.0 | -11.5% | +0.9% | +59.7% | +55.9% | +3.2 |
| 3711 | 日月光投控 | 封測 | ✓ | 527.0 | -14.6% | -2.2% | +61.6% | +51.4% | +8.0 |
| 3324 | 雙鴻 | 散熱 |  | 885.0 | -31.9% | -19.6% | +71.3% | +46.4% | +24.1 |
| 2317 | 鴻海 | 機櫃 | ✓ | 215.5 | -10.9% | +1.4% | +49.3% | +44.5% | +5.5 |
| 3017 | 奇鋐 | 散熱 | ✓ | 2545.0 | -16.3% | -3.9% | +38.8% | +39.4% | -3.0 |
| 2301 | 光寶科 | 電源 | ✓ | 208.0 | -13.0% | -0.6% | +54.5% | +36.2% | +16.2 |
| 2308 | 台達電 | 電力 | ✓ | 1040.0 | -19.7% | -7.3% | +42.4% | +29.0% | +13.9 |
| 2454 | 聯發科 | IC設計 | ✓ | 3605.0 | -9.7% | +2.7% | +5.8% | +17.3% | -19.2 |

## 借券（只收資料，不是訊號）

> 台灣大型股的借券賣出多為避險／套利（ETF 造市、權證、可轉債、ADR 套利），不等於看空。較有意義的組合是「餘額暴增＋費率跳升＋找不到避險理由」。這裡只記，不做規則。

| 代號 | 借券賣出餘額（張） | 20 日變化 | 一年分位 | 回補天數 | 費率中位 | 融券（張） |
|---|---|---|---|---|---|---|
| 3661 | 1,357 | +57.3% | 30 | 0.3 | 1.00%（124 筆） | 22 |
| 2383 | 831 | -0.3% | 48 | 0.1 | 0.37%（77 筆） | 16 |
| 3443 | 1,841 | +8.3% | 93 | 0.7 | 0.75%（73 筆） | 67 |
| 3231 | 30,790 | -7.9% | 6 | 1.1 | 0.50%（78 筆） | 331 |
| 2382 | 73,114 | -0.7% | 18 | 4.8 | 0.75%（147 筆） | 174 |
| 2345 | 820 | -23.9% | 18 | 0.1 | 0.30%（60 筆） | 88 |
| 6669 | 3,727 | +1.0% | 10 | 0.8 | 1.50%（130 筆） | 234 |
| 3037 | 5,701 | +14.4% | 38 | 0.2 | 0.38%（66 筆） | 178 |
| 2330 | 17,722 | -23.3% | 94 | 0.4 | 0.15%（214 筆） | 0 |
| 3711 | 28,558 | +15.2% | 63 | 1.2 | 0.25%（96 筆） | 256 |
| 3324 | 3,395 | -9.8% | 46 | 0.7 | 4.00%（57 筆） | 43 |
| 2317 | 87,123 | -11.9% | 75 | 1.9 | 0.25%（97 筆） | 612 |
| 3017 | 3,525 | +4.9% | 77 | 0.9 | 0.50%（79 筆） | 23 |
| 2301 | 4,957 | -33.6% | 24 | 0.3 | 0.35%（75 筆） | 181 |
| 2308 | 10,972 | -19.1% | 86 | 0.5 | 0.25%（102 筆） | 31 |
| 2454 | 8,498 | +20.0% | 99 | 0.6 | 0.25%（170 筆） | 36 |

## 影子 DCA：每月等權買整籃 vs 同一筆錢買 0050

- 2024-01-08 起 36 個月、投入 180,000 元（16 檔等權）
- 籃子市值 397,676（+120.9%）；0050 市值 297,820（+65.5%）；差 **+55.5 pp**
- 判準狀態：可讀

## 月營收 3 月均 YoY 三分位 vs T+20 對 0050 超額（只印不裁決）

- 前三分之一 n=202 超額 +0.2%；後三分之一 n=202 超額 -5.8%；全部 -3.5%
- 狀態：可讀（n 達門檻）（state 912 筆、已回填 T+20 608 筆）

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

