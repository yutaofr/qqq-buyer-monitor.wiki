本手册详细介绍了 `qqq-monitor` v10.0 系统背后的三重决策架构：**周期识别 (Cycle Factor)**、**战略配置 (Strategic/Beta)** 与 **战术部署 (Tactical/Deployment)**。v10.0 的核心进化在于引入了基于第一性原理的“周期因子”，彻底解决了杠杆工具 (QLD) 的使用时机问题，实现“锁定风险，释放暴利”。

---

## 1. 周期识别决策：QLD 准入机制 (Cycle Factor)

參考文檔：
* [驯服钟摆：QQQ 杠杆防御系统 v10.0 与周期第一性原理](https://github.com/yutaofr/qqq-buyer-monitor/wiki/%E9%A9%AF%E6%9C%8D%E9%92%9F%E6%91%86%EF%BC%9AQQQ-%E6%9D%A0%E6%9D%86%E9%98%B2%E5%BE%A1%E7%B3%BB%E7%BB%9F-v10.0-%E4%B8%8E%E5%91%A8%E6%9C%9F%E7%AC%AC%E4%B8%80%E6%80%A7%E5%8E%9F%E7%90%86)
* [以霍华德马克斯的虚拟视角，对v10.0系统模型的评判](https://github.com/yutaofr/qqq-buyer-monitor/wiki/%E4%BB%A5%E9%9C%8D%E5%8D%8E%E5%BE%B7%E9%A9%AC%E5%85%8B%E6%96%AF%E7%9A%84%E8%99%9A%E6%8B%9F%E8%A7%86%E8%A7%92%EF%BC%8C%E5%AF%B9v10.0%E7%B3%BB%E7%BB%9F%E6%A8%A1%E5%9E%8B%E7%9A%84%E8%AF%84%E5%88%A4)

**目标**：判断当前身处宏观周期的哪个阶段，并据此对 QLD（2倍杠杆）施加强制性的“准入否决权”。

### 1.1 核心因子 (v10 新增)
*   **ERP (股权风险溢价)**：衡量股票相对于债券的投资性价比。
*   **市场广度 (Market Breadth)**：站上 200 日均线的股票比例，识别指数上涨是否由少数巨头虚假支撑。
*   **均线偏离 (Price vs MA200)**：识别系统性趋势的长线方向。

### 1.2 五大周期状态 (Cycle Regimes)

1.  **BUST (清算/崩解)**
    *   **判定**：信用利差 >= 650bps 或（信用加速上升 + 流动性枯竭 + 广度/趋势双破位）。
    *   **约束**：**QLD 占比上限 = 0%**。敞口上限强制截断至 0.5x。
2.  **CAPITULATION (投降/血筹底部)**
    *   **判定**：信用利差 >= 600bps 且 ERP >= 4.5%（极度便宜），且伴随严重回撤或广度崩溃，但信用加速度已平稳。
    *   **约束**：**QLD 准入！上限 25%**。这是整个周期中唯一允许重仓杠杆的“黄金左侧”窗口。
3.  **LATE_CYCLE (周期尾声/高估值紧缩)**
    *   **判定**：ERP < 2.5%（极致昂贵）且伴随利差抬升、广度恶化或趋势破位。
    *   **约束**：**QLD 占比上限 = 0%**。无情清零杠杆，防范波动率损耗吞噬收益。
4.  **RECOVERY (复苏期)**
    *   **判定**：ERP >= 3.5%，利差收窄至 500bps 以下，广度与趋势健康。
    *   **约束**：**允许少量 QLD (10%)**。作为底仓 QQQ 的利润增强项。
5.  **MID_CYCLE (中性/常态)**
    *   **判定**：不满足上述极值条件的常态化市场。
    *   **约束**：**QLD 占比上限 = 0%**。默认仅持有 QQQ 现货。

---

## 2. 战略配置决策 (Strategic Decision Tree)

**目标**：在满足周期限制的前提下，综合 Class A 宏观因子确定账户的目标 Beta。

### 2.1 风险降级逻辑 (Risk Controller)
系统根据`信用利差`、`信用加速`、`流动性 ROC` 和`融资压力`进行分类：
*   **RISK_EXIT (退出)**：回撤突破 30% 预算或处于 Tier-0 CRISIS。上限 **0.5x Beta**。
*   **RISK_DEFENSE (防御)**：双重压力（如利差 > 500 且流动性紧）。上限 **0.7x Beta**。
*   **RISK_REDUCED (减仓)**：单一压力或 Class A 数据缺失。上限 **0.85x Beta**。
*   **RISK_ON (进取)**：处于 Euphoric 制度或利差极低且无加速。上限 **1.2x Beta**。

### 2.2 最终截断 (Total Ceiling)
**最终敞口上限 = min(Risk_Ceiling, Cycle_Ceiling)**。
**最终 QLD 比例 = min(Risk_State_Cap, Cycle_Cap)**。

---

## 3. 战术部署决策 (Tactical Decision Tree)

**目标**：优化新增资金（New Cash）的入场节奏，通过分层逻辑捕捉极端机会。

### 3.1 部署上限 (Deployment Ceiling)
v10.0 采用双重锁死机制：`min(风险控制器上限, Tier-0 默认上限)`。在 `BUST` 或 `LATE_CYCLE` 环境下，即使再好的战术信号，入场也会被降级。

### 3.2 抄底奥义：三路血筹 (Blood-Chip Override)
当系统处于 `CRISIS` (危机) 制度时，常规部署是暂停的，但满足以下任一“血筹”条件可强制开启 **FAST (2.0x)** 部署：
1.  **流动性反转 (Liquidity Reversal)**：回撤严重但流动性 ROC 邊際改善且信用加速止步。
2.  **恐慌性投降 (Panic Exhaustion)**：回撤 > 20%，投降分極高，且伴隨 Price-VIX 背離。
3.  **主力資金流支持 (Smart Money Support)**：回撤 > 18%，MFI 資金流背離且價格觸及成交量 POC 關鍵帶。

### 3.3 其他分支
*   **左尾确认 (Left-Tail)**：回撤 >= 12% 且 20 日短期趋势极弱。判定为非危机崩坏，开启 **FAST (2.0x)**。
*   **战术压力暂停 (Tactical Pause)**：`tactical_stress_score >= 70`。市场过热或超买，即使一切安好也强制 **PAUSE**。
*   **浅层回调 (Shallow Pullback)**：回撤 >= 8% 且 5 日收益止跌回升。开启 **FAST (2.0x)**。

---

## 4. 全局决策邏輯圖 (v10 Mermaid)

```mermaid
flowchart TD
    subgraph Input_Layer ["輸入層: 全因子索引"]
        direction LR
        A["Class A: 信用, 利差, 流動性, 壓力"]
        B["Class B: 戰術壓力, 回報, 背離"]
        C["Class C: ERP, 廣度, MA200 週期因子"]
    end

    Input_Layer --> Cycle_Engine

    subgraph Cycle_Engine ["v10 週期引擎 (QLD 准入)"]
        CE{週期狀態分類}
        CE -- "CAPITULATION" --> CYC_CAP["QLD OK (25%) / Ceiling 1.2"]
        CE -- "BUST" --> CYC_BUST["QLD NO / Ceiling 0.5"]
        CE -- "LATE_CYCLE" --> CYC_LATE["QLD NO / Ceiling 0.8"]
        CE -- "RECOVERY" --> CYC_REC["QLD OK (10%) / Ceiling 1.0"]
        CE -- "MID/NEUTRAL" --> CYC_MID["QLD NO / Ceiling 0.9"]
    end

    Cycle_Engine --> Strategic_Pipeline
    
    subgraph Strategic_Pipeline ["戰略決策 (Beta 建議)"]
        RC{風險控制器}
        RC -- "Veto / Stress" --> RC_Final["計算風險上限 Risk_Ceiling"]
        RC_Final --> Beta_Out["最終: Target Beta = min(Risk, Cycle)"]
        Beta_Out --> QLD_Cap["最終: QLD 佔比 = min(RC_State, Cycle_Cap)"]
    end

    Strategic_Pipeline --> Tactical_Pipeline

    subgraph Tactical_Pipeline ["戰術決策 (DCA 節奏)"]
        TC{部署邏輯分支}
        TC -- "Blood-Chip Override" --> FAST["DEPLOY_FAST (2.0x)"]
        TC -- "Tactical Stress >= 70" --> PAUSE["DEPLOY_PAUSE (0.0x)"]
        TC -- "Left-Tail / Pullback" --> FAST
        TC -- "Structural Stress" --> SLOW["DEPLOY_SLOW (0.5x)"]
        TC -- "Normal" --> BASE["DEPLOY_BASE (1.0x)"]
        
        FAST & SLOW & BASE -- "應用週期/風險雙重截斷" --> Final_DCA["輸出: DCA 乘數"]
    end
```

---

## 5. Architectural Regime Framework (Visual)
![Regime Framework (Traditional Chinese)](https://github.com/yutaofr/qqq-buyer-monitor/blob/main/docs/images/regime_framework_tc.png?raw=true)

---
*注：v10.0 核心哲学——将 QLD 视为“限时体验卡”，仅在周期的绝望底部（Capitulation）与初期复苏（Recovery）中使用，周期高位严禁任何杠杆暴露。*
