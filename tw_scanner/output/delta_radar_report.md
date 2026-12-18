# Delta Radar (2308.TW) — 2026-12-18 08:45 UTC

## 總判定：⚪ PARTIAL（僅跑 m5）｜模組色僅供參考 🟢 GREEN

## 前提 vs 價格：無背離（前提 YELLOW、價格 20 日 +16.7%）；PER 31.1，3 年分位 44 → 50

GS 4500 劇本前提的機械化監控：營收動能 (M1)、FCF/合約負債 (M2)、實體出貨 (M3/M4)、
敘事風險 (M5)、跨供應商離散 (M6)、目標價修正 velocity (M8)。
M7（後果回填，見報告末）為背景校準任務，不出色燈但每次 run 回填 2308 遠期報酬。觀察模組（M3 ADR／M9 估值）不進總判定。

| 模組 | 狀態 | 摘要 |
|---|---|---|
| M5 narrative_triggers | 🟢 GREEN | capex_cut:7e(8m) / vr300_delay:16e(19m) / debt_financed_capex:12e(13m) / lc_psu_competition:0e |

### M5 narrative_triggers — 🟢 GREEN
```json
{
  "events": {
    "capex_cut": 7,
    "vr300_delay": 16,
    "debt_financed_capex": 12,
    "lc_psu_competition": 0
  },
  "mentions": {
    "capex_cut": 8,
    "vr300_delay": 19,
    "debt_financed_capex": 13,
    "lc_psu_competition": 0
  },
  "scoring": {
    "capex_cut": {
      "events": 7,
      "mentions": 8,
      "gate": "zscore",
      "z": 0.73,
      "denial": false
    },
    "vr300_delay": {
      "events": 16,
      "mentions": 19,
      "gate": "zscore",
      "z": 0.41,
      "denial": true
    },
    "debt_financed_capex": {
      "events": 12,
      "mentions": 13,
      "gate": "zscore",
      "z": -2.9,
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
- [capex_cut] AI bubble, hyperscaler credit risks top market concerns; 56% expect capex cuts: BofA - ANI News
- [capex_cut] Why Tesla's $5 billion capex cut isn't the warning sign AI stock bears think it is - Yahoo Finance
- [capex_cut] Why the 2027 AI Spending Slowdown Could Be Bullish for Hyperscaler Stocks - Dr. Robert Castellano's Semiconductor Deep D
- [vr300_delay] Nvidia's Kyber rack for Rubin Ultra reportedly delayed to 2028, stopgap solution also axed due to customer pushback — An
- [vr300_delay] NVIDIA Quashes Rubin & Kyber Rack Delay Rumors, Says “Chip Roadmap Is Intact” - Wccftech
- [vr300_delay] SemiAnalysis reports again: NVIDIA's Kyber NVL144 rack has been delayed by over 12 months due to 'difficulties in manufa
- [debt_financed_capex] NVIDIA $25B, Oracle $45B-$50B: AI Debt Wave [2026] - shattered.io
- [debt_financed_capex] ORCL Pares Some After-Hours Gains On Heavy Capex, Rising Debt: CFO Warns Margins Will Face Near-Term Pressure Despite St
- [debt_financed_capex] AI debt fears ease ahead of Oracle, Alphabet and Amazon updates. Here's what to watch. - CNBC

### M7 outcome_backfill — ⚙️ 背景校準（不出色燈）
- 本次回填 **5** 筆；state 已有 outcomes 的 entry：**197/197**
- 遠期報酬視窗：T+5/10/20（2308 收盤）｜用 `--hit-rate` 看分模組 gate 有效性表

### 退役判準（自動計算，判決是人下的；覆核日 2026-10-31）
| 模組 | GREEN n / T+20 超額 | YELLOW+RED n / 超額 | 狀態翻轉 | 判準 |
|---|---|---|---|---|
| M1 | 53 / -7.09 | 24 / -12.34 | 3 | 通過最低檢驗：GREEN 優於 YELLOW/RED |
| M2 | 39 / -9.59 | 22 / -8.24 | 2 | 無法判定（狀態翻轉 2 次 < 3；cohort 等於兩段日曆時間）；方向反 |
| M3 | 34 / -9.24 | 27 / -8.93 | 3 | ⚠️ 處決候選：GREEN 劣於 YELLOW/RED |
| M4 | 47 / -9.54 | 5 / -0.46 | 2 | 無法判定（狀態翻轉 2 次 < 3；cohort 等於兩段日曆時間）；方向反 |
| M5 | 77 / -7.36 | 69 / -9.89 | 65 | 通過最低檢驗：GREEN 優於 YELLOW/RED |
| M6 | 1 / -0.95 | 43 / -7.17 | 5 | 累積中（GREEN n=1 < 30）；方向對 |
| M8 | 24 / -2.50 | 0 / — | 0 | 樣本不足（缺一側 cohort） |

_n 是「該狀態的天數」不是獨立樣本：狀態幾乎不翻的模組，cohort 比較等於比兩段日曆時間。翻轉 < 3 次一律「無法判定」。_

---
*delta_radar — optscnr radar family. Shadow-mode instrument: this is a measurement device, not a trade signal.*