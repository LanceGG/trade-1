# tb4 策略说明（详细版）

> 对应代码：`tb4`（约 1202 行）  
> 策略标签：`g.strategy_tag = 'tb4'`  
> 来源：聚宽 [#73678](https://www.joinquant.com/post/73678) / [#73643](https://www.joinquant.com/post/73643)  
> 类型：**A 股个股策略**（非 ETF）—— CANSLIM 基本面 + Stage2 价格行为形态 + 大盘仓位管理  
> 基准：沪深300 `000300.XSHG`

---

## 1. 策略一句话

盘前用 **基本面 + 52 周高点/MA200 + Stage2 三种买点形态** 筛出自选股，按  
**形态基础分 + 昨日涨跌幅动量 + EMA10 回踩加分** 排序；  
**10:00** 做卖出（止损 / 盈利回撤止盈 / 通道 / 双死叉）并买入补仓；  
仓位由 **上证指数趋势得分** 决定（20%～100%）；最多持 **5** 只。

---

## 2. 每日时间表

| 时间 | 函数 | 作用 |
|------|------|------|
| **07:30** | `before_trading_start` | 基本面+技术漏斗 → Stage2 形态 → 动量打分 → 输出最多 30 只候选 |
| **10:00** | `market_open_trade` | 刷新今动量 → 卖出检查 → 按空槽买入 |
| **14:30** | `afternoon_stop_check` | 盈利回撤止盈 + 止损复检 |
| **15:00** | `after_market_close` | 更新持仓高点；多空通道跌破计数；净值/回撤日志 |

`handle_data` 为空（不做分钟级逻辑）。

---

## 3. 核心参数一览

### 3.1 仓位

| 参数 | 值 | 含义 |
|------|-----|------|
| `g.max_holdings` | **5** | 最多持仓只数 |
| `g.position_size` | 0.8 | 预留字段（实际仓位由大盘分决定） |

大盘分 → 目标总仓位比例（`calculate_position_ratio`）：

| 大盘分 | 目标仓位 |
|--------|----------|
| ≥70 | **100%** |
| ≥55 | 80% |
| ≥40 | 60% |
| ≥25 | 40% |
| else | **20%** |

单票目标市值：

```
target_total_value = 总资产 × position_ratio
per_stock_target   = target_total_value / max_holdings   # 按 5 等分
实际买入           = min(per_stock_target, 可用现金)
```

另：大盘分 **< 30** → **暂停买入**。

### 3.2 选股池过滤

| 参数 | 值 | 含义 |
|------|-----|------|
| `max_correction_from_high` | 0.30 | 现价相对 **52 周最高** 回撤 ≤ 30% |
| `min_price` | 20.0 | 最低价格（仍生效） |
| `min_avg_money` | 1e8 | 近 20 日日均成交额 ≥ **1 亿元** |
| `max_stock_output` | 30 | 盘前最多输出候选数 |
| `enable_weekly_filter` | False | 周线过滤默认关 |

### 3.3 止损

| 参数 | 值 | 含义 |
|------|-----|------|
| `hard_stop` | **8%** | 正常硬止损 |
| `hard_stop_tight` | **6%** | 熊市加严 |
| `hard_stop_score_threshold` | 40 | 大盘分 <40 视为熊市，用 6% |
| `atr_stop_mult` | 2.0 | 止损阈值 = `max(硬止损, 2×ATR14%)` |

### 3.4 盈利回撤止盈

| 参数 | 值 | 含义 |
|------|-----|------|
| `trail_profit_threshold` | **50%** | 浮盈超过后启用跟踪 |
| `trail_stop_half` | **8%** | 自持仓高点回撤 ≥8% → **减仓一半**（只做一次） |
| `trail_stop_full` | **12%** | 自持仓高点回撤 ≥12% → **清仓** |

### 3.5 动量与 EMA 加分（`_apply_momentum_score`）

| 参数 | 值 | 含义 |
|------|-----|------|
| `momentum_factor_yesterday` | **1** | 昨日涨跌 **1% → +1 分**（跌则负分） |
| `momentum_factor_today` | **0** | 今日涨跌权重（07:30 不算；10:00 刷新时权重仍为 0，实际加 0） |
| `ema_touch_lookback` | 10 | 近 10 日检测是否触及 EMA10 |
| `ema_touch_bonus_above` | **2** | 触及且收盘 ≥ EMA10 → +2 |
| `ema_touch_bonus_below` | **1** | 触及且收盘 < EMA10 → +1（取最高一档） |

总分公式：

```
final_score = base_score + yesterday_ret% × 1 + today_ret% × 0 + ema_bonus
```

其中 `base_score`：楔形突破 100 / EMA 回踩 85 / 基底突破 80。

---

## 4. 选股流程（详细）

### 4.1 漏斗：`get_canslim_pool`

**第一步：基本面（聚宽 fundamentals）**

```
流通市值 ∈ (20亿, 500亿)
净利润同比增速 > 30%
营收同比增速 > 30%
ROE > 8%
EPS > 0
按净利润增速降序，取最多 150 只
```

**第二步：合规排除**

- ST / *ST / 名称含「退」
- 指数代码（399 开头）
- 北交所/新三板（8/9/43/83/87）
- 非 stock 类型
- 上市不足 **120** 天

**第三步：技术面**

需至少约 200 日历史：

1. 现价 ≥ 52 周最高 × (1−30%)  
2. 现价 ≥ MA200 × 0.95  
3. 现价 ≥ `min_price`（20 元）  
4. 近 20 日平均成交额 ≥ 1e8  

输出：股票列表 + 漏斗统计（日志会打印各层剔除数）。

### 4.2 Stage2 形态：`detect_cycle_stage`

前提：现价不能明显低于 MA200（`< MA200×0.95` 直接否决）。

三种 **Stage=2** 买点（满足其一即可进候选）：

| setup | 基础分 | 核心条件（摘要） |
|-------|--------|------------------|
| `wedge_pop` | **100** | 近 15 日局部高点递减；收盘突破近期高点；EMA10>EMA20 且 EMA10 上行；量 > 20 日均量×1.5 |
| `ema_crossback` | **85** | 近 10 日曾触及 EMA10；当前收盘 ≥ EMA10×0.995；EMA10>EMA20 且上行 |
| `base_break` | **80** | 近 20～5 日横盘振幅 ≤8%；收盘突破底座高点；EMA10>EMA20；量 > 均量×1.3 |

周线过滤（`enable_weekly_filter`）默认关闭：周线 EMA10>EMA20 且价在 EMA10 附近。

### 4.3 盘前排序

```
for stock in 技术面池:
    stage, score, setup = detect_cycle_stage(...)
    if stage==2 and setup in {wedge_pop, ema_crossback, base_break}:
        final = base + 昨日动量 + EMA加分
        加入 final_pool
按 score 降序，取前 max_stock_output(30) → g.today_stocks
```

---

## 5. 大盘评分：`get_market_score`

用 **上证指数 `000001.XSHG`** 近 60 日收盘：

| 价格相对均线 | 基础分 |
|--------------|--------|
| close > MA20 > MA60 | 80 |
| close > MA20（未全多头） | 60 |
| close > MA60 | 40 |
| 否则 | 30 |

再按近 20 日涨跌幅微调：

- ret20 > +5% → `min(90, score+10)`
- ret20 < −5% → `max(20, score-10)`

用于：**目标仓位**、**熊市加严止损（分<40）**、**分<30 禁买**。

---

## 6. 卖出逻辑（详细）

在 **10:00** 与 **14:30** 检查持仓（顺序概要如下）。

### 6.1 硬止损 / ATR 止损

```
hard = 8%
若 大盘分 < 40 → hard = min(8%, 6%) = 6%
atr_part = 2 × (ATR14 / 昨收)
threshold = max(hard, atr_part)   # ATR 更大时放宽距离，取较大者作阈值幅度
当 浮亏 ≤ -threshold → 清仓
```

注意：最终阈值是「跌多少才卖」的幅度；ATR 越大阈值越大（波动大时不那么容易被止损打出）。

### 6.2 盈利回撤止盈（跟踪高点）

维护 `g.position_high`（持仓出现过的最高价）：

1. 浮盈 ≤ 50%：只更新高点，不触发跟踪止盈  
2. 浮盈 > 50%：  
   - 现价相对高点回撤 ≥ **12%** → 清仓  
   - 回撤 ≥ **8%** 且未减半过 → 卖到 **50% 市值**，标记 `trail_half_done`  

### 6.3 多空通道连续跌破（盘后计数，盘中卖）

盘后 `calc_dktd_channel` 算「上轨下沿」`trend1`：

```
CTA1 = CLOSE × VOL
WPn  = EMA(CTA1, n) / EMA(VOL, n)   n=3,6,12,24
CTA2 = EMA( (WP3+WP6+WP12+WP24)/4 , 13 )
trend1 = CTA2 × 1.01
```

若当日收盘 **< trend1**，`break_upper_count += 1`；否则清零。  
次日 10:00：若计数 **≥ 3** → 清仓（连续 3 日跌破通道上轨下沿）。

### 6.4 BBI + MACD 双死叉

10:00 对持仓：

- **BBI** = (SMA6+SMA12+SMA24+SMA48)/4；昨日收盘下穿 BBI 记死叉  
- **MACD(5,10,15)**：DIFF 下穿 DEA 记死叉  
- **两者同日满足** → 清仓  

仅触发其一只打日志，不卖。

### 6.5 当日卖出后禁买

卖出后加入 `g.sold_today`，当天不再买回该标的。

---

## 7. 买入逻辑（10:00）

前置条件（任一不满足则不买或跳过）：

1. `g.today_stocks` 非空  
2. 当前持仓数 < `max_holdings`  
3. 大盘分 ≥ 30  
4. 候选未持仓、非今日卖出、非停牌、非 ST、非北交所、非涨停（现价 < 涨停价×0.998）  
5. 分配资金 ≥ **5000** 元  

买入前：`_refresh_today_stocks_momentum`  
（今日动量权重参数为 0，实际主要刷新排序结构；EMA/昨动量在 07:30 已算。）

按得分从高到低填满空槽；记录：

```python
g.buy_info[stock] = {
    'buy_price', 'buy_date', 'setup', 'score'
}
g.position_high[stock] = current_price
```

### 科创板下单保护：`_safe_order_target_value`

- 688：买卖用限价，约 ±2% 笼子  
- 其他：`order_target_value`

---

## 8. 状态变量

| 变量 | 用途 |
|------|------|
| `g.today_stocks` | 当日候选（10:00 交易后清空） |
| `g.sold_today` | 当日已卖代码 |
| `g.buy_info` | 买入价/日期/形态/分数 |
| `g.break_upper_count` | 通道跌破连续天数 |
| `g.position_high` | 持仓峰值价 |
| `g.trail_half_done` | 是否已执行跟踪减半 |
| `g.daily_nav` | 日终净值序列（算最大回撤） |
| `g._daily_buys/_daily_sells` | 当日买卖流水，便于聚合 |

---

## 9. 代码结构索引

| 模块 | 函数 |
|------|------|
| 初始化 | `initialize` |
| 大盘/仓位 | `get_market_score`, `calculate_position_ratio` |
| 选股池 | `get_canslim_pool`, `_is_st_or_delist` |
| 形态 | `detect_cycle_stage`, `_detect_wedge_pop`, `_detect_ema_crossback`, `_detect_base_break`, `_weekly_trend_ok` |
| 动量/EMA | `_apply_momentum_score`, `_get_yesterday_return_pct`, `_get_today_return_pct`, `_get_ema10_touch_bonus`, `_refresh_today_stocks_momentum` |
| 盘前 | `before_trading_start` |
| 交易 | `market_open_trade`, `_safe_order_target_value` |
| 止损/跟踪 | `_explain_stop_threshold`, `_check_stop_loss`, `_check_profit_trailing`, `_apply_profit_trailing`, `afternoon_stop_check` |
| 通道 | `calc_dktd_channel`, `after_market_close`（更新计数） |
| 日志 | `_log_trade`, `_log_position_inspect`, `_log_trail_status`, `_log_momentum_stats` |

---

## 10. 交易流程简图

```mermaid
flowchart TD
    A[07:30 基本面150] --> B[合规+技术过滤]
    B --> C[Stage2: 楔形/回踩/底座]
    C --> D[基础分+昨动量+EMA加分排序 Top30]
    D --> E[10:00]
    E --> F{持仓?}
    F -->|是| G[止损 / 跟踪止盈 / 通道≥3 / 双死叉]
    F -->|否| H[空仓]
    G --> I{空槽且大盘≥30?}
    H --> I
    I -->|是| J[按单票预算买入最高分]
    I -->|否| K[跳过买入]
    J --> L[14:30 复检止盈止损]
    L --> M[15:00 更新通道计数与净值]
```

---

## 11. 与注释/草稿说明的差异（重要）

文件头注释写有：

> `tc1 — 基于 tb4：去掉最低价格过滤，买入价须高于 MA20`

但 **当前 `tb4` 代码仍保留** `g.min_price = 20.0` 过滤，且买入阶段 **未见「现价 > MA20」硬性检查**（MA20 只用于形态中的 EMA 关系）。  
若要以注释为目标改策略，需另开分支（如 `tc1`）显式改代码。

另：`tb4.md` 草稿中「昨天上涨加 2 分」与现行实现不同——现行为：

```
昨日涨跌幅（百分点）× momentum_factor_yesterday(=1)
```

即涨 2% ≈ +2 分，不是固定「上涨一律 +2」。

---

## 12. 使用提示

1. 聚宽环境需支持 `talib`、`get_fundamentals`、日频调度即可（非分钟策略）。  
2. 分析日志开关：`g.analysis_log = True`（巡检、止损阈、跟踪预警、漏斗统计）。  
3. 风控要点：**最多 5 只 + 大盘降仓 + 分层止损 + 大赚后跟踪 + 通道/双死叉**，偏趋势持有而非日频满仓轮动。  
4. 基本面依赖财报字段，节假日/`previous_date` 空表时会尝试再往前一日拉 fundamentals。

---

*文档生成：2026-07-15 · 严格对照仓库文件 `tb4` 源码*
