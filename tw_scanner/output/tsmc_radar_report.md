# TSMC Radar (2330.TW) — 2026-12-08 14:15 UTC

## 總判定：⚪ PARTIAL（僅跑 m5）｜模組色僅供參考 🟢 GREEN

## 前提 vs 價格：無背離（前提 GREEN、價格 20 日 -6.8%）；PER 21.8，3 年分位 46 → 22

GS 4500 劇本前提的機械化監控：營收動能 (M1)、FCF/合約負債 (M2)、實體出貨 (M3/M4)、
敘事風險 (M5)、跨供應商離散 (M6)、目標價修正 velocity (M8)。
M7（後果回填，見報告末）為背景校準任務，不出色燈但每次 run 回填 2330 遠期報酬。觀察模組（M3 ADR／M9 估值）不進總判定。

| 模組 | 狀態 | 摘要 |
|---|---|---|
| M5 narrative_triggers | 🟢 GREEN | export_controls_tariffs:10e(14m) / n2_arizona_ramp:13e(14m) / cowos_capacity:3e / geopolitics:4e / hyperscaler_capex:6e(8m) |

### M5 narrative_triggers — 🟢 GREEN
```json
{
  "events": {
    "export_controls_tariffs": 10,
    "n2_arizona_ramp": 13,
    "cowos_capacity": 3,
    "geopolitics": 4,
    "hyperscaler_capex": 6
  },
  "mentions": {
    "export_controls_tariffs": 14,
    "n2_arizona_ramp": 14,
    "cowos_capacity": 3,
    "geopolitics": 4,
    "hyperscaler_capex": 8
  },
  "scoring": {
    "export_controls_tariffs": {
      "events": 10,
      "mentions": 14,
      "gate": "zscore",
      "z": -0.7,
      "denial": false
    },
    "n2_arizona_ramp": {
      "events": 13,
      "mentions": 14,
      "gate": "zscore",
      "z": -0.44,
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
      "z": 0.48,
      "denial": false
    },
    "hyperscaler_capex": {
      "events": 6,
      "mentions": 8,
      "gate": "zscore",
      "z": 0.66,
      "denial": false
    }
  }
}
```
- [export_controls_tariffs] TSMC, Samsung reportedly halt some Chinese automotive chip projects as US tightens export controls - CnEVPost
- [export_controls_tariffs] TSMC China shipments and export controls: what's paused - NeoTeo
- [export_controls_tariffs] Apple supplier TSMC cuts off China chip orders amid tighter export controls - AppleInsider
- [n2_arizona_ramp] Samsung's 2nm Yield Approaches 60%, Leveraging Tesla Orders to Challenge TSMC - BigGo Finance
- [n2_arizona_ramp] [News] Samsung 2nm Yields Reportedly at ~55%, Below Mass Production Threshold; Qualcomm May Opt for TSMC - TrendForce
- [n2_arizona_ramp] AMD Zen 6 Olympic Ridge Desktop CPUs Reportedly Slip Past Computex 2027 After A Switch To TSMC’s Performance-Focused N2X
- [cowos_capacity] Report: TSMC to Double CoWoS Capacity by 2028 as AI Chip Shortage Spills Over to Rivals - Wccftech
- [cowos_capacity] Intel vs TSMC: How CoWoS Constraints Could Benefit Intel Foundry - Medium
- [cowos_capacity] TSMC Accelerates CoPoS Packaging to Replace CoWoS, as Glass Core Substrates Cut Costs 30% and Boost Wafer Utilization Pa
- [geopolitics] China’s Coast Guard Rehearses Blockade Tools as Taiwan Plans Counter-Drills - Tech Times
- [geopolitics] Could China Blockade Taiwan? Naval Drills Raise Fears of a Wider Indo-Pacific Crisis - Modern Diplomacy
- [geopolitics] US Lawmakers Led by McCaul Visit Taiwan After Chinese Drills - Bloomberg.com
- [hyperscaler_capex] Tesla Isn’t a Hyperscaler. Why the AI Bears Are Misreading Its $5 Billion Capex Cut. - The Motley Fool
- [hyperscaler_capex] The AI Capex Wall: Why Financing Constraints Will Trigger A Slowdown - Seeking Alpha
- [hyperscaler_capex] The AI trade is at a 'critical' crossroads as rising rates threaten a capex slowdown, AllianceBernstein says - Business 

### M7 outcome_backfill — ⚙️ 背景校準（不出色燈）
- 本次回填 **9** 筆；state 已有 outcomes 的 entry：**89/89**
- 遠期報酬視窗：T+5/10/20（2330 收盤）｜用 `--hit-rate` 看分模組 gate 有效性表

### 退役判準（自動計算，判決是人下的；覆核日 2026-12-31）
| 模組 | GREEN n / T+20 超額 | YELLOW+RED n / 超額 | 狀態翻轉 | 判準 |
|---|---|---|---|---|
| M1 | 23 / +2.40 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M2 | 19 / +2.13 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M4 | 18 / +2.21 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M5 | 22 / +2.86 | 35 / +2.15 | 47 | 累積中（GREEN n=22 < 30）；方向對 |
| M6 | 19 / +2.13 | 0 / — | 0 | 樣本不足（缺一側 cohort） |
| M8 | 0 / — | 0 / — | 0 | 樣本不足（缺一側 cohort） |

_n 是「該狀態的天數」不是獨立樣本：狀態幾乎不翻的模組，cohort 比較等於比兩段日曆時間。翻轉 < 3 次一律「無法判定」。_

---
*delta_radar — optscnr radar family. Shadow-mode instrument: this is a measurement device, not a trade signal.*