# TSMC Radar (2330.TW) — 2026-12-29 10:49 UTC

## 總判定：⚪ PARTIAL（僅跑 m5）｜模組色僅供參考 🟢 GREEN

## 前提 vs 價格：無背離（前提 GREEN、價格 20 日 -6.1%）；PER 21.6，3 年分位 23 → 20

GS 4500 劇本前提的機械化監控：營收動能 (M1)、FCF/合約負債 (M2)、實體出貨 (M3/M4)、
敘事風險 (M5)、跨供應商離散 (M6)、目標價修正 velocity (M8)。
M7（後果回填，見報告末）為背景校準任務，不出色燈但每次 run 回填 2330 遠期報酬。觀察模組（M3 ADR／M9 估值）不進總判定。

| 模組 | 狀態 | 摘要 |
|---|---|---|
| M5 narrative_triggers | 🟢 GREEN | export_controls_tariffs:7e(8m) / n2_arizona_ramp:9e(10m) / cowos_capacity:3e / geopolitics:5e / hyperscaler_capex:8e(9m) |

### M5 narrative_triggers — 🟢 GREEN
```json
{
  "events": {
    "export_controls_tariffs": 7,
    "n2_arizona_ramp": 9,
    "cowos_capacity": 3,
    "geopolitics": 5,
    "hyperscaler_capex": 8
  },
  "mentions": {
    "export_controls_tariffs": 8,
    "n2_arizona_ramp": 10,
    "cowos_capacity": 3,
    "geopolitics": 5,
    "hyperscaler_capex": 9
  },
  "scoring": {
    "export_controls_tariffs": {
      "events": 7,
      "mentions": 8,
      "gate": "zscore",
      "z": -0.72,
      "denial": false
    },
    "n2_arizona_ramp": {
      "events": 9,
      "mentions": 10,
      "gate": "zscore",
      "z": -5.39,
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
      "z": -0.09,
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
- [hyperscaler_capex] Credit Is Signaling an AI Capex Slowdown | The Daily Spark - Apollo Global Management
- [hyperscaler_capex] Tesla Isn’t a Hyperscaler. Why the AI Bears Are Misreading Its $5 Billion Capex Cut. - The Motley Fool

### M7 outcome_backfill — ⚙️ 背景校準（不出色燈）
- 本次回填 **14** 筆；state 已有 outcomes 的 entry：**112/112**
- 遠期報酬視窗：T+5/10/20（2330 收盤）｜用 `--hit-rate` 看分模組 gate 有效性表

### 退役判準（自動計算，判決是人下的；覆核日 2026-12-31）
| 模組 | GREEN n / T+20 超額 | YELLOW+RED n / 超額 | 狀態翻轉 | 判準 |
|---|---|---|---|---|
| M1 | 31 / +2.00 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M2 | 25 / +1.85 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M4 | 24 / +1.90 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M5 | 31 / +2.40 | 44 / +1.87 | 57 | 通過最低檢驗：GREEN 優於 YELLOW/RED |
| M6 | 25 / +1.85 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M8 | 0 / — | 0 / — | 0 | 樣本不足（缺一側 cohort） |

_n 是「該狀態的天數」不是獨立樣本：狀態幾乎不翻的模組，cohort 比較等於比兩段日曆時間。翻轉 < 3 次一律「無法判定」。_

---
*delta_radar — optscnr radar family. Shadow-mode instrument: this is a measurement device, not a trade signal.*