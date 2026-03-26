# QQQ Monitor 用户决策手册 (v8.2)

本手册详细介绍了 `qqq-monitor` 系统背后的两条核心决策树：**战略配置决策树（Strategic/Beta）**与**战术部署决策树（Tactical/Deployment）**。系统通过线性流水线架构，将宏观约束、风险控制与战术节奏有机结合。

---

## 1. 战略配置决策树 (Strategic Decision Tree)

**目标**：确定账户的目标风险敞口（Target Beta）以及具体的资产比例建议（QQQ/QLD/Cash）。

### 10.1 核心输入因子 (Class A 因子)
*   **信用利差 (Credit Spread)**: ICE BofA 美国高收益债 OAS (BAMLH0A0HYM2)。这是系统的“生命线”。
*   **股票风险溢价 (ERP)**: `(1/Forward PE) - 10年期真实利率`。用于衡量美股相对于无风险资产的性价比。
*   **信用加速 (Credit Acceleration)**: 信用利差在 10 天窗口内的上升速度。
*   **流动性变化率 (Liquidity ROC)**: 美联储净流动性（WALCL - WDTGAL - RRPONTSYD）的 4 周变化率。
*   **融资压力 (Funding Stress)**: 内部计算的短期美元融资市场压力指标。
*   **滚动回撤 (Rolling Drawdown)**: QQQ 从近期最高点的下跌幅度。

### 1.2 决策节点逻辑

#### 步骤 1：Tier-0 宏观制度判定
系统首先根据信用利差和 ERP 将市场划分为五个制度：
1.  **CRISIS (危机)**: 信用利差 >= 650bps 或 ERP < 1.0%。
2.  **TRANSITION_STRESS (转型压力)**: 信用利差 >= 550bps，或信用溢价偏低。
3.  **RICH_TIGHTENING (紧缩/估值过高)**: 信用利差 >= 450bps 或 ERP < 2.5%。
4.  **EUPHORIC (亢奋/极佳)**: 信用利差 < 250bps 且 ERP >= 5.0%。
5.  **NEUTRAL (中性)**: 默认状态。

#### 步骤 2：风险控制器 (Risk Controller) 状态转换
风险控制器依据 Tier-0 结果和 Class A 因子实时状态，决定 **Risk State**：
*   **硬约束 (Veto)**: 
    *   若处于 `CRISIS` 制度，直接进入 `RISK_EXIT`（强制撤退）。
    *   若滚动回撤超过 30%（AC-5 预算），强制进入 `RISK_EXIT`。
*   **压力桶 (Stress Buckets)**:
    *   **三重压力 (Triple Stress)**: 信用加速、流动性枯竭、融资压力同时爆发 -> `RISK_EXIT`。
    *   **双重压力 (Dual Stress)**: 任意两项关键压力达到阈值 -> `RISK_DEFENSE`（防御）。
    *   **单边恶化 (Single Stress)**: 信用利差预警或单一压力 -> `RISK_REDUCED`（减仓）。
*   **环境清洁 (Clean)**: 无压力且处于 `EUPHORIC` 或信用环境极佳 -> `RISK_ON`（进取）。

#### 步骤 3：配置搜索与 Beta 上限
根据 Risk State 确定 **敞口上限 (Exposure Ceiling)**：
*   `RISK_ON` -> Ceiling: 1.2x
*   `RISK_NEUTRAL` -> Ceiling: 1.0x
*   `RISK_DEFENSE` -> Ceiling: 0.7x
*   `RISK_EXIT` -> Ceiling: 0.5x
系统随后在“认证候选配置注册表”中搜索符合上限的最优配置。

---

## 2. 战术部署决策树 (Tactical Decision Tree)

**目标**：针对新增的可投入资金（New Cash），确定入场节奏（DCA 乘数）。

### 2.1 核心输入因子 (Class B 因子)
*   **战术压力得分 (Tactical Stress)**: 综合恐慌贪婪指数、VIX、市场宽度等。
*   **短期收益率**: 5日收益率（判断短期超跌）、20日收益率（判断趋势强弱）。
*   **特异性信号**: 包含期权墙（Put/Call Walls）、Gamma Flip、成交量 POC 等，用于检测极端衰竭（Exhaustion）。

### 2.2 决策节点逻辑

#### 步骤 1：部署上限计算
部署上限取“风险控制器上限”与“Tier-0 默认上限”中的**较严者**。
*   例如：在 `RICH_TIGHTENING` 制度下，默认部署速度上限为 `SLOW` (0.5x)。

#### 步骤 2：路径分支选择
1.  **战术压力/追高暂停 (PAUSE)**: 若战术压力得分 >= 70（市场过于乐观或短期波动过大），则 `DEPLOY_PAUSE`。
2.  **血筹危机抄底 (Blood-Chip Override)**: 在 `CRISIS` 状态下通常暂停，但如果检测到“恐慌性衰竭”（如 20 天跌幅超过 8%，且伴随期权空头头寸平仓），可临时开启 `DEPLOY_FAST` (2.0x)。
3.  **左尾确认 (Left-Tail Confirmation)**: 回撤 >= 12% 且 20日跌幅强力确认趋势中断 -> `DEPLOY_FAST`。
4.  **结构性压力减速 (SLOW)**: 如果信用加速或流动性 ROC 达到压力阈值 -> `DEPLOY_SLOW` (0.5x)。
5.  **浅层回调加速 (Shallow Pullback)**: 回撤 >= 8% 且 5日收益回归中性 -> `DEPLOY_FAST`。

### 2.3 部署等级与倍数
*   **FAST (2.0x)**: 积极入场，捕捉左侧窗口。
*   **BASE (1.0x)**: 常规节奏。
*   **SLOW (0.5x)**: 防御性慢速入场。
*   **PAUSE (0.0x)**: 停止新增资金部署，等待环境改善。

---

## 3. 全局决策逻辑图 (Exhaustive Decision Flow)

下图展示了从原始数据输入到最终信号输出的全过程，包括战略层与战术层的解耦与交互：

```mermaid
flowchart TD
    subgraph Input_Layer [输入层: Class A & B 数据]
        direction LR
        A[Class A: 信用利差, ERP, 流动性, 融资压力]
        B[Class B: 战术压力, 短期回报, 衰竭信号]
    end

    Input_Layer --> T0_Logic

    subgraph Tier0_logic [Tier-0: 宏观底色判定]
        T0_Logic{"信用利差 / ERP 阶梯"}
        T0_Logic --> CRISIS["CRISIS: 极度风险 / 现金避险"]
        T0_Logic --> TS["TRANSITION_STRESS: 动荡期 / 防御建议"]
        T0_Logic --> RT["RICH_TIGHTENING: 高估值 / 审慎建议"]
        T0_Logic --> EU["EUPHORIC: 低风险 / 进取建议"]
        T0_Logic --> NE["NEUTRAL: 常态 / 标准建议"]
    end

    Tier0_logic --> Risk_Controller

    subgraph Strategic_Pipeline [决策树 1: 战略配置 / Beta 建议]
        RC{风险控制器}
        RC -- "Veto (T0 Crisis / DD > 30%)" --> EXIT[RISK_EXIT: 0.5x Beta]
        RC -- "Triple Stress" --> EXIT
        RC -- "Dual Stress" --> DEF[RISK_DEFENSE: 0.7x Beta]
        RC -- "Single Stress" --> RED[RISK_REDUCED: 0.85x Beta]
        RC -- "Clean / Euphoric" --> ON[RISK_ON: 1.2x Beta]
        
        EXIT & DEF & RED & ON --> Search[候选注册表搜索]
        Search --> Best["输出: 目标比例 (QQQ:QLD:Cash) & 目标 Beta"]
    end

    Tier0_logic --> Deployment_Controller
    Risk_Controller --> Deployment_Controller

    subgraph Tactical_Pipeline [决策树 2: 战术部署 / 资金节奏]
        DC_Ceiling["计算上限: min(Risk_Ceiling, T0_Ceiling)"]
        
        DC_Logic{部署逻辑分支}
        DC_Logic -- "Tactical Stress >= 70" --> PAUSE[DEPLOY_PAUSE: 0.0x]
        DC_Logic -- "Blood-Chip (Capitulation)" --> FAST[DEPLOY_FAST: 2.0x]
        DC_Logic -- "Left-Tail confirmation" --> FAST
        DC_Logic -- "Structural Stress" --> SLOW[DEPLOY_SLOW: 0.5x]
        DC_Logic -- "Default / Normal" --> BASE[DEPLOY_BASE: 1.0x]
        
        DC_Ceiling --> DC_Logic
        FAST & BASE & SLOW & PAUSE -- "应用上限截断" --> Final_DCA["输出: DCA 乘数"]
    end
```

### 3.1 核心逻辑总结
1.  **线性流水线**: 决策从左到右流动。宏观 (Tier-0) 决定了最大防御深度，风险 (Risk) 决定了即时安全垫，战术 (Tactical) 决定了入场爆发力。
2.  **解耦设计**: 战略决策决定“你应该持有什么”，战术决策决定“你该如何购买”。两者相互独立但共享宏观约束。
3.  **安全优先**: 系统内置 AC-5 (30% 回撤预算) 硬约束。任何在历史上表现出超过 30% 回撤的配置方案，在极端市场下都会被风险控制器自动降级。

---
*注：本手册为 v8.2 生产版技术参数。详情请参考 `AGENTS.md`。*
