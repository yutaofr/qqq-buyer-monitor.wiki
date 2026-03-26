# QQQ Monitor 用户决策手册 (v8.2)

本手册详细介绍了 `qqq-monitor` 系统背后的两条核心决策树：**战略配置决策树（Strategic/Beta）**与**战术部署决策树（Tactical/Deployment）**。系统通过线性流水线架构，将宏观约束、风险控制与战术节奏有机结合。

---

## 1. 战略配置决策树 (Strategic Decision Tree)

**目标**：确定账户的目标风险敞口（Target Beta）以及具体的资产比例建议（QQQ/QLD/Cash）。

### 1.1 核心输入因子 (Class A 因子)
*   **信用利差 (Credit Spread)**: ICE BofA 美国高收益债 OAS (BAMLH0A0HYM2)。这是系统的“生命线”，衡量企业部门的融资成本与破产风险。
*   **股票风险溢价 (ERP)**: `(1/Forward PE) - 10年期真实利率`。用于衡量股票相对于债券的投资性价比。
*   **信用加速 (Credit Acceleration)**: 信用利差在 10 天内的环比变化。快速拉升通常预示着流动性收紧或信用崩溃的前兆。
*   **流动性变化率 (Liquidity ROC)**: 美联储净流动性（WALCL - WDTGAL - RRPONTSYD）的 4 周变化速度。负值表示流动性正在从金融系统抽离。
*   **融资压力 (Funding Stress)**: 衡量离岸美元融资成本的波动。
*   **滚动回撤 (Rolling Drawdown)**: 系统当前的实时回撤（AC-5 指标）。系统内置了 30% 的最大回撤容忍预算。

### 1.2 决策节点逻辑

#### 步骤 1：Tier-0 宏观制度判定
系统首先根据信用利差和 ERP 对市场“底色”进行分类：
1.  **CRISIS (危机)**: 利差 > 650 或 ERP < 1.0。极度风险。
2.  **TRANSITION_STRESS (转型压力)**: 利差 > 550。通常发生在货币政策转向或经济下行初期。
3.  **RICH_TIGHTENING (紧缩/枯竭)**: 利差 > 450。虽然资产表现可能暂时稳定，但流动性已不可持续。
4.  **EUPHORIC (亢奋/金发姑娘)**: 利差 < 250 且 ERP > 5.0。属于极佳的低风险高收益窗口。
5.  **NEUTRAL (中性)**: 常态化状态。

#### 步骤 2：阶梯式风险降级 (Risk Controller)
依据压力因子的多寡决定 **Risk State**：
*   **三重压力 (Triple Stress)**: `信用加速` + `流动性枯竭` + `融资压力` 同时亮红灯 -> **RISK_EXIT**（强制避险）。
*   **双重压力 (Dual Stress)**: 满足上述任意两项或利差进入 600bps 警戒线 -> **RISK_DEFENSE**（防御）。
*   **单边恶化 (Single Stress)**: 满足任一一项或利差 > 500bps -> **RISK_REDUCED**（减仓）。

#### 步骤 3：敞口上限与搜索
*   `RISK_ON` -> 上限: **1.2x**
*   `RISK_NEUTRAL` -> 上限: **1.0x**
*   `RISK_DEFENSE` -> 上限: **0.7x**
*   `RISK_EXIT` -> 上限: **0.5x**
系统随后在符合安全边际的候选集（Candidate Registry）中搜索历史上性能最优（CAGR/MDD/Beta 保真度）的配置建议。

---

## 2. 战术部署决策树 (Tactical Decision Tree)

**目标**：针对新增的可投入资金（New Cash），精准优化入场节奏（DCA 乘数）。

### 2.1 核心术语与因子详解

#### 步骤 1：部署上限计算 (Deployment Ceiling)
*   **核心逻辑**：系统在决定部署速度前，会先划定一个“最高限速”。这个限速由两个子系统共同表决：
    *   **风险控制器上限 (Risk Ceiling)**：主要依据 Class A 宏观数据。例如，处于 `RISK_EXIT`（退出）时，上限被强制锁定为 `PAUSE`。
    *   **Tier-0 默认上限 (Tier-0 Ceiling)**：基于顶级宏观制度。例如，在 `RICH_TIGHTENING`（高估值/紧缩）制度下，默认上限为 `SLOW` (0.5x)，以应对潜在的长尾阴跌。
*   **用途**：**取两者的更严格者**（Stricter-of-two）。这意味着即使战术信号极佳，如果宏观安全垫不足，入场节奏依然会被强制截断。

#### 步骤 2：路径分支选择 (Decision Paths)

1.  **战术压力/追高暂停 (Tactical Stress Pause)**
    *   **因子**：`tactical_stress_score` (>= 70)。
    *   **解释**：综合了恐惧贪婪指数、VIX 隐含波动率、上涨/下跌广度（Breadth）等 Class B 特征。
    *   **用途**：识别市场是否处于“情绪过热”或“极短线超买”状态。
    *   **逻辑**：如果得分过高，系统为了防止“倒金字塔型”建仓，会切换至 `DEPLOY_PAUSE` (0.0x)，暂停部署。

2.  **血筹危机抄底 (Blood-Chip Crisis Override)**
    *   **因子**：在 `CRISIS` (危机) 下，额外检测衰竭信号。
    *   **逻辑**：危机制度下通常 `PAUSE`，但满足以下极苛刻条件之一时，允许开启抄底：
        *   **流动性反转 (`liquidity_reversal`)**：回撤剧烈且观察到流动性（ROC）开始边际改善。
        *   **恐慌性投降 (`panic_exhaustion`)**：20日跌幅 > 8% 且 `Capitulation Score`（投降分）显示卖盘枯竭，并伴随 `Price-VIX 背离`（价格跌，VIX 不再创新高）。
        *   **主力资金流 (`smart_money_support`)**：`MFI 资金流背离` 且价格触及 `成交量 POC`（最大换手点）。
    *   **用途**：利用极端恐慌捕捉左侧绝佳机会，将部署节奏瞬间提速至 `FAST` (2.0x)。

3.  **左尾确认 (Left-Tail Confirmation)**
    *   **因子**：`回撤 >= 12%` 且 `20日短期趋势 <= -8%`。
    *   **解释**：捕捉非危机环境下的崩解（崩盘初期）。
    *   **逻辑**：当下跌速度极快且幅度达到左尾阈值时，系统认为已经定价了大部分悲观预期，此时开启 `FAST` (2.0x) 摊薄成本。

4.  **结构性压力减速 (Structural Stress SLOW)**
    *   **因子**：信用利差上升、流动性萎缩或融资压力抬头。
    *   **解释**：即使跌幅很大，但底层的“水”正在干涸。
    *   **逻辑**：此时系统不急于满配入场，而是将节奏手动降为 `SLOW` (0.5x)，以防御可能的“漫长阴跌”。

5.  **浅层回调加速 (Shallow Pullback)**
    *   **因子**：`回撤 >= 8%` 且 `5日收益率回暖 (>= 0%)`。
    *   **解释**：典型的“回调买入” (Buy-the-dip)。
    *   **用途**：捕捉牛市或盘整市中的快速回吐修复。
    *   **逻辑**：如果短期止跌且幅度合适，开启 `FAST` (2.0x) 节奏。

### 2.2 部署等级与倍数
*   **FAST (2.0x)**: 积极，捕捉左侧窗口。
*   **BASE (1.0x)**: 常规节奏，按原定 DCA 计划。
*   **SLOW (0.5x)**: 防御性慢速，保存现金实力。
*   **PAUSE (0.0x)**: 暂停部署，彻底锁定新增资金，规避过热或无下限风险。

---

## 3. 全局决策逻辑图 (Exhaustive Decision Flow)

```mermaid
flowchart TD
    subgraph Input_Layer ["输入层: Class A & B 数据"]
        direction LR
        A["Class A: 信用利差, ERP, 流动性, 融资压力"]
        B["Class B: 战术压力, 短期回报, 衰竭信号"]
    end

    Input_Layer --> T0_Logic

    subgraph Tier0_logic ["Tier-0: 宏观底色判定"]
        T0_Logic{"信用利差 / ERP 阶梯"}
        T0_Logic --> CRISIS["CRISIS: 极度风险 / 现金避险"]
        T0_Logic --> TS["TRANSITION_STRESS: 动荡期 / 防御建议"]
        T0_Logic --> RT["RICH_TIGHTENING: 高估值 / 审慎建议"]
        T0_Logic --> EU["EUPHORIC: 低风险 / 进取建议"]
        T0_Logic --> NE["NEUTRAL: 常态 / 标准建议"]
    end

    Tier0_logic --> Risk_Controller

    subgraph Strategic_Pipeline ["决策树 1: 战略配置 / Beta 建议"]
        RC{风险控制器}
        RC -- "Veto (T0 Crisis / DD > 30%)" --> EXIT["RISK_EXIT: 0.5x Beta"]
        RC -- "Triple Stress" --> EXIT
        RC -- "Dual Stress" --> DEF["RISK_DEFENSE: 0.7x Beta"]
        RC -- "Single Stress" --> RED["RISK_REDUCED: 0.85x Beta"]
        RC -- "Clean / Euphoric" --> ON["RISK_ON: 1.2x Beta"]
        
        EXIT & DEF & RED & ON --> Search["候选注册表搜索"]
        Search --> Best["输出: 目标比例 (QQQ:QLD:Cash) & 目标 Beta"]
    end

    Tier0_logic --> Deployment_Controller
    Risk_Controller --> Deployment_Controller

    subgraph Tactical_Pipeline ["决策树 2: 战术部署 / 资金节奏"]
        DC_Ceiling["计算上限: min(Risk_Ceiling, T0_Ceiling)"]
        
        DC_Logic{部署逻辑分支}
        DC_Logic -- "Tactical Stress >= 70" --> PAUSE["DEPLOY_PAUSE: 0.0x"]
        DC_Logic -- "Blood-Chip (Capitulation)" --> FAST["DEPLOY_FAST: 2.0x"]
        DC_Logic -- "Left-Tail confirmation" --> FAST
        DC_Logic -- "Structural Stress" --> SLOW["DEPLOY_SLOW: 0.5x"]
        DC_Logic -- "Default / Normal" --> BASE["DEPLOY_BASE: 1.0x"]
        
        DC_Ceiling --> DC_Logic
        FAST & BASE & SLOW & PAUSE -- "应用上限截断" --> Final_DCA["输出: DCA 乘数"]
    end
```

---
*注：本手册基于 v8.2 线性流水线架构。全系统确保 30% MDD 硬隔离。*
