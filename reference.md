---
title: 參考與術語對照（Reference & Glossary）— Stage Analysis
---

# 📚 參考與術語對照（Reference & Glossary）

[← 返回首頁]({{ '/' | relative_url }}) ・ [📋 覆盤歷史總覽]({{ '/stan-weinstein-review-log.html' | relative_url }}) ・ [🧪 方法與流程]({{ '/method.html' | relative_url }})

> 本頁整理本站每日市況覆盤所用嘅核心框架、名詞中英對照，以及點解 Stan Weinstein 嘅 **Stage Analysis** 同常見嘅**泡沫四階段（Bubble Stages）**唔同。

---

## 一、Stan Weinstein 四階段週期（Stage Analysis）

出自 Stan Weinstein 1988 年經典著作《*Secrets for Profiting in Bull and Bear Markets*》。核心係以**價格相對 30 週均線（日線近似 150–200 日均線，200-Day SMA）嘅位置、均線斜率（Slope），以及成交量（Volume）**，把任何股票或指數劃分為四個循環階段：

| Stage | 中文／英文名稱 | 價量與 200 日線特徵 | 實戰立場 |
|---|---|---|---|
| **Stage 1** | **築底期（Basing Area）** | 經歷下跌後橫行整固；200 日線由跌轉平；價格喺 200 日線附近（約 ±3% 內）上落，成交量萎縮 | **觀察，唔急買**（唔知會橫行幾耐，資金成本高） |
| **Stage 2** | **上升期（Advancing Phase）** | 放量向上突破橫行區；價格企穩 150 及 200 日線之上、50 日線 > 200 日線、200 日線向上；一浪高過一浪 | **唯一適合買入及持有（Long）嘅階段** |
| **Stage 3** | **見頂／派貨期（Top Area）** | 升勢放緩、波動加大；200 日線由升轉平；價格反覆穿插甚至跌穿 200 日線（未確認均線轉向下前屬 3→4 過渡） | **分批減倉、收緊止蝕、唔好追高** |
| **Stage 4** | **下跌期（Declining Phase）** | 跌穿橫行支撐與 150／200 日線，且 200 日線明顯向下；一浪低過一浪，反彈往往止步於均線下方 | **避開／空倉／對沖或做空，唔撈底** |

### 本站機械分類規則（`tools/metrics.py`）

為咗令每次覆盤嘅讀數一致、避免主觀漂移，程式用以下固定條件分類（`slope200` = 200 日線近 20 個交易日變化 %）：

- **Stage 4**：`Close < 150MA` 且 `Close < 200MA` 且 `slope200 < 0`
- **Stage 2**：`Close > 150MA` 且 `Close > 200MA` 且 `50MA > 200MA` 且 `slope200 > 0`
- **Stage 1**：`Close` 喺 200 日線下方 **3% 以內**且 `|slope200| ≤ 0.3%`（均線橫行築底）；或 `Close > 200MA` 且 `slope200 > 0` 但 50 日線未升穿 200 日線（早期修復）
- **Stage 3**：其餘情況（包括價高於 200 日線但 200 日線轉平／向下，或價已跌穿 200 日線超過 3% 但 200 日線未轉負嘅見頂過渡期）

> **注意**：機械分類用嚟保持長期一致，唔係自動買賣訊號；實戰判讀仍要結合形態、成交量、廣度同大市背景。

---

## 二、Stage Analysis vs 泡沫四階段（Bubble Stages）

好多人會問：Weinstein 嘅四個 Stage 同 Jean-Paul Rodrigue 提出嘅 **4 Stages of a Bubble**（參考：[Transport Geography — Main Stages in a Bubble](https://transportgeography.org/contents/chapter3/transportation-and-economic-development/bubble-stages/)）係咪同一樣嘢？

**結論：唔係同一個模型，但心理週期有對應關係。**

| 比較項目 | Stan Weinstein Stage Analysis（本站） | Rodrigue Bubble Stages（泡沫四階段） |
|---|---|---|
| **模型性質** | 技術分析與交易紀律框架（Technical / Rules-based） | 行為金融與經濟史敘事模型（Behavioral / Descriptive） |
| **四個階段** | Stage 1 Basing → Stage 2 Advancing → Stage 3 Top → Stage 4 Declining | **Stealth**（潛伏）→ **Awareness**（覺察）→ **Mania**（狂熱）→ **Blow-off**（爆破） |
| **適用範圍** | 任何股票、板塊、指數嘅**常態牛熊循環**（會不斷 1→2→3→4→1 重複） | 單一次**投機性泡沫**由萌芽到爆破嘅完整生命週期 |
| **判斷依據** | 可量化價量指標（200 日線、斜率、突破、成交量） | 市場參與者結構與群眾情緒（聰明錢 → 機構 → 散戶貪婪 → 恐慌絕望） |

**大致心理對應**：
- **Stealth（潛伏期）** ≈ **Stage 1（築底期）**：低位靜靜吸籌，市場冇人留意。
- **Awareness（覺察期）＋ Mania（狂熱期）** ≈ **Stage 2（上升期）**：資金湧入推動主升浪；去到 Mania 尾聲（媒體鋪天蓋地、波動劇增）通常對應 **Stage 3（見頂派貨期）**。
- **Blow-off（爆破期：Return to "Normal" → Fear → Capitulation → Despair）** ≈ **Stage 4（下跌期）**：跌穿均線、反彈（Bull Trap）後再創新低。

---

## 三、常用技術指標與術語中英對照

| 術語（中文 / 英文） | 定義與本站門檻 | 點樣解讀 |
|---|---|---|
| **Follow-Through Day（FTD／跟進日）** | 由近期低位（第 1 日）起計**第 4 個交易日或之後**，大市單日升 **≥ +1.5%**、成交高於前一日、且收喺當日區間上半部 | William O'Neil（IBD）用來確認「反彈可信」嘅門檻；未出現前，反彈只當熊市反彈（Bear Market Rally） |
| **派貨日（Distribution Day）** | 指數單日跌 **> 0.2%** 且成交量高過前一日；統計最近 **25 個交易日** | 25 日內達 **≥ 5 個**代表機構持續減倉、大市受壓 |
| **市場廣度（Market Breadth）** | 本站 43 隻美股樣本中，收市價高於 20 日線（20-Day SMA）嘅比例，連同創 20 日新高／新低（20-Day Highs / Lows）家數 | **≥ 60%**＝健康牛市推力（Breadth Thrust）；**< 20%**＝極端超賣區（易有技術反彈，但唔等於見底） |
| **收盤位置（Closing Range %）** | `(Close − Low) ÷ (High − Low) × 100%` | 接近 **100%**＝收喺全日最高（買盤主導）；接近 **0%**＝收喺全日最低（尾市沽壓重） |
| **缺口（Gap / Gap Fill）** | 當日開市價（Open）高於上日最高（向上缺口）或低於上日最低（向下缺口） | 即日回補（Filled）＝力度弱；連續幾日**未補（Unfilled）**＝動能強 |
| **RSI(14)** | 14 日相對強弱指標（Relative Strength Index），範圍 0–100 | > 70 偏超買（Overbought）；< 30 偏超賣（Oversold）；趨勢市中可長期維持高位或低位 |
| **等權指數（RSP / Equal-Weight S&P 500）** | 標普 500 隻成分股同等權重，對照市值加權 SPY | RSP 強過 SPY＝大市內部健康、唔只靠幾隻巨頭撐；RSP 轉弱＝跌勢擴散至大多數股票 |
| **高收益債（HYG / High-Yield Credit）** | 追蹤美國垃圾債／高息企業債 ETF，反映信貸風險偏好（Credit Spreads） | 股市升但 HYG 弱（尤其低於 200 日線 > 3.5%）＝債市唔確認 risk-on，警號 |
| **VIX（恐慌指數 / CBOE Volatility Index）** | 標普 500 期權隱含波動率 | 本站常用觀察線：**25**（高於 25 屬恐慌升溫；跌回 25 以下代表波動回落） |
| **UUP（美元指數 ETF）與 10Y（10 年美債息）** | 衡量全球美元流動性同無風險折現率 | 強美元（UUP 創新高）＋高債息（10Y 逼近或升穿 5%）＝估值同流動性逆風 |

---

*Last updated: 2026-12-12 ・ 本頁只供研究參考，**唔構成投資建議**。*
