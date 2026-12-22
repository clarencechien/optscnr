# TSMC Radar (2330.TW) — 2026-12-22 10:03 UTC

## 總判定：⚪ PARTIAL（僅跑 m5）｜模組色僅供參考 🟢 GREEN

## 前提 vs 價格：無背離（前提 GREEN、價格 20 日 -3.8%）；PER 22.3，3 年分位 14 → 25

GS 4500 劇本前提的機械化監控：營收動能 (M1)、FCF/合約負債 (M2)、實體出貨 (M3/M4)、
敘事風險 (M5)、跨供應商離散 (M6)、目標價修正 velocity (M8)。
M7（後果回填，見報告末）為背景校準任務，不出色燈但每次 run 回填 2330 遠期報酬。觀察模組（M3 ADR／M9 估值）不進總判定。

| 模組 | 狀態 | 摘要 |
|---|---|---|
| M5 narrative_triggers | 🟢 GREEN | export_controls_tariffs:7e(8m) / n2_arizona_ramp:11e(12m) / cowos_capacity:3e / geopolitics:4e / hyperscaler_capex:7e(8m) |

### M5 narrative_triggers — 🟢 GREEN
```json
{
  "events": {
    "export_controls_tariffs": 7,
    "n2_arizona_ramp": 11,
    "cowos_capacity": 3,
    "geopolitics": 4,
    "hyperscaler_capex": 7
  },
  "mentions": {
    "export_controls_tariffs": 8,
    "n2_arizona_ramp": 12,
    "cowos_capacity": 3,
    "geopolitics": 4,
    "hyperscaler_capex": 8
  },
  "scoring": {
    "export_controls_tariffs": {
      "events": 7,
      "mentions": 8,
      "gate": "zscore",
      "z": -1.25,
      "denial": false
    },
    "n2_arizona_ramp": {
      "events": 11,
      "mentions": 12,
      "gate": "zscore",
      "z": -0.94,
      "denial": false
    },
    "cowos_capacity": {
      "events": 3,
      "mentions": 3,
      "gate": "zscore",
      "z": -0.76,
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
      "z": 0.5,
      "denial": false
    }
  }
}
```
- [export_controls_tariffs] US tightens export controls on chip design software tied to TSMC’s A16 node - Crypto Briefing
- [export_controls_tariffs] US Tightens Export Controls on Backside Power Delivery for Intel and TSMC - igor´sLAB
- [export_controls_tariffs] Apple supplier TSMC cuts off China chip orders amid tighter export controls - AppleInsider
- [n2_arizona_ramp] Reality check: Samsung's 2nm yields too low to win top-tier clients from TSMC - PhoneArena
- [n2_arizona_ramp] Samsung's 2nm Yield Recovers to 55%... Qualcomm Return Hinges on Sept. 22 Summit - BigGo Finance
- [n2_arizona_ramp] AMD Zen 6 Olympic Ridge Desktop CPUs Reportedly Slip Past Computex 2027 After A Switch To TSMC’s Performance-Focused N2X
- [cowos_capacity] Report: TSMC to Double CoWoS Capacity by 2028 as AI Chip Shortage Spills Over to Rivals - Wccftech
- [cowos_capacity] Intel vs TSMC: How CoWoS Constraints Could Benefit Intel Foundry - Medium
- [cowos_capacity] TSMC Accelerates CoPoS Packaging to Replace CoWoS, as Glass Core Substrates Cut Costs 30% and Boost Wafer Utilization Pa
- [geopolitics] Could China Blockade Taiwan? Naval Drills Raise Fears of a Wider Indo-Pacific Crisis - Modern Diplomacy
- [geopolitics] Rappler. . Taiwan’s Presidential Office conducts its first tabletop exercise simulating a military escalation with China
- [geopolitics] 'Strong punishment': China conducts biggest ‘blockade’ drills around Taiwan - The Times of India
- [hyperscaler_capex] Why the 2027 AI Spending Slowdown Could Be Bullish for Hyperscaler Stocks - Dr. Robert Castellano's Semiconductor Deep D
- [hyperscaler_capex] Tesla Isn’t a Hyperscaler. Why the AI Bears Are Misreading Its $5 Billion Capex Cut. - The Motley Fool
- [hyperscaler_capex] AI bubble, hyperscaler credit risks top market concerns; 56% expect capex cuts: BofA - The Economic Times

### M7 outcome_backfill — ⚙️ 背景校準（不出色燈）
- 本次回填 **12** 筆；state 已有 outcomes 的 entry：**104/104**
- 遠期報酬視窗：T+5/10/20（2330 收盤）｜用 `--hit-rate` 看分模組 gate 有效性表

### 退役判準（自動計算，判決是人下的；覆核日 2026-12-31）
| 模組 | GREEN n / T+20 超額 | YELLOW+RED n / 超額 | 狀態翻轉 | 判準 |
|---|---|---|---|---|
| M1 | 29 / +2.04 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M2 | 23 / +1.89 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M4 | 22 / +1.95 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M5 | 28 / +2.55 | 41 / +1.92 | 52 | 累積中（GREEN n=28 < 30）；方向對 |
| M6 | 23 / +1.89 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M8 | 0 / — | 0 / — | 0 | 樣本不足（缺一側 cohort） |

_n 是「該狀態的天數」不是獨立樣本：狀態幾乎不翻的模組，cohort 比較等於比兩段日曆時間。翻轉 < 3 次一律「無法判定」。_

---
*delta_radar — optscnr radar family. Shadow-mode instrument: this is a measurement device, not a trade signal.*