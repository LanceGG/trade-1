# 双五福-五福opt 策略说明

> 对应代码：`双五福-五福opt`（约 1750 行）  
> 由 `etf双五福` 拆分：**五福opt 单策略独立版**，100% 资金  
> 来源：聚宽 [#75948](https://www.joinquant.com/post/75948)，opt 移植自 **52opt.py**  
> 基准：沪深300 ETF `510300.XSHG`

---

## 1. 策略定位

### 1.1 一句话描述

在 **固定 ETF 大池**（~107 只，无动态行业池）中，用标准动量过滤 + **B 型阶梯主线**、**H72 动态窗口**、**H78a 走弱 R²**、**震荡量价背离** 增强选股，持有 **1 只** ETF；走弱期缩至全球池；含 **日内趋势买入** 与 **主线持仓延续**。

### 1.2 与 etf双五福 / 五福ETF 的差异

| 维度 | 双五福-五福ETF | 本策略（五福opt） |
|------|----------------|-------------------|
| ETF 池 | 固定 + **动态行业** | **仅固定池** |
| 得分上限 | 5 | 5（主线可至 20） |
| B 型主线 | 无 | **有** |
| H72/H78a | 无 | **有** |
| 震荡量价背离 | 无 | **有** |
| 主线持仓延续 | 无 | R²≥0.85 优先保留 |

---

## 2. ETF 池

| 市场状态 | 候选池 |
|----------|--------|
| **正常期** | `fixed_etf_pool`（~107 只，流动性过滤） |
| **走弱期** | `global_etf_pool`（~17 只，流动性过滤） |
| **防御** | `511880.XSHG` 银华日利 |

> **无** `update_sector_pool` 动态行业扩展。

---

## 3. 每日时间表

| 时间 | 函数 | 作用 |
|------|------|------|
| 09:00 | `rebalance_strategy_cash` | 同步资金 |
| 09:31 | `wufopt_morning_routine` | 回撤 → 流动性 → 走弱期 → 池更新 |
| 09:35 | `wufopt_minute_level_stop_loss` | 固定 -5% 止损 |
| 13:10 | `wufopt_afternoon_routine` | 震荡检测 → 动量排序 |
| 13:11 | `wufopt_afternoon_sell_routine` | 卖出 |
| 13:12 | `wufopt_afternoon_buy_routine` | 买入（含趋势择时） |
| 13:40/14:10/14:40 | `check_all_pending_buys_trend` | 待买复检 |
| 14:55 | `force_all_pending_buys` | 强制买入 |
| 15:10 | `reset_daily_flags` | 重置缓存 |
| 15:20 | `print_summary` | 盘后报告 |

---

## 4. 走弱期（独立状态 `g.wufopt_is_a_share_weak`）

与五福ETF 逻辑相同：4 指数 vs MA10，≥3 跌破进入，20 日强制退出。

**H78a**：走弱期 **R² + MA 双过滤**（五福ETF 走弱期仅 MA）。

**H72**：走弱期动量窗口 25 → 23 日动态切换（基于池内 R² 信号质量迟滞）。

---

## 5. 增强模块

### 5.1 B 型阶梯主线

回溯 **5 日**逐日动量，全部满足方可 bypass 5 分上限：

| 条件 | 阈值 |
|------|------|
| 当前得分 | (5, 20] |
| 当前 R² | ≥ 0.85 |
| 5 日 R² 均值 | ≥ 0.90 |
| 5 日量比均值 | ≥ 1.8 |
| 得分递增天数 | ≥ 4 |
| 得分增长倍数 | ≥ 2.0 |

### 5.2 主线持仓延续

已持仓且 R² ≥ 0.85 时，即使未进当日候选池也 **优先保留**。

### 5.3 震荡量价背离

- 近 10 日收益 < 1% → 震荡市
- 震荡市下：价涨 >2% 且量缩 >10% → 排除

---

## 6. 标准过滤链

| 过滤器 | 条件 |
|--------|------|
| 动量得分 | 0 < score < 5（主线例外） |
| R² | > 0.4（正常期；走弱期 H78a 也启用） |
| 均线 | 走弱期 MA10 |
| 成交量 | 投影量比 < 1.8 |
| 短期风控 | 近3日无单日跌 >3% |
| 溢价率 | 默认关 |
| 量价背离 | 震荡市启用 |

---

## 7. 动量公式（与五福ETF 共享）

```
25 日 WLS 加权 ln 回归
得分 = 年化收益 × R²
```

函数：`calculate_momentum_score`（与双轨版相同实现）

---

## 8. 交易与风控

- **虚拟子账户**：`g.strategy_data`，单策略键 `'五福opt'`
- **下单**：`wufopt_smart_order_target_value` + `_order`
- **日内趋势**：与五福ETF 相同（30min 斜率 > 0.1%/min）
- **固定止损**：`wufopt_fixedStopLossThreshold = 0.95`
- **回撤监控**：3% 仅日志

---

## 9. 关键参数

| 参数 | 值 |
|------|-----|
| `wufopt_lookback_days` | 25 |
| `wufopt_holdings_num` | 1 |
| `wufopt_max_score_threshold` | 5 |
| `wufopt_mainline_score_min/max` | 5 / 20 |
| `wufopt_mainline_days` | 5 |
| `wufopt_mainline_min_r2` | 0.85 |
| `wufopt_weak_momentum_lookback_short` | 23 |
| `wufopt_choppy_max_ret` | 1% |
| `wufopt_defensive_etf` | 511880 |
| `wufopt_min_money` | 10000 |

---

## 10. 函数索引

| 模块 | 主要函数 |
|------|----------|
| 初始化 | `initialize`, `wufopt_initialize` |
| 流水线 | `wufopt_morning_routine`, `wufopt_afternoon_routine` |
| 增强 | `wufopt_evaluate_super_mainline`, `wufopt_adjust_weak_momentum_lookback`, `wufopt_check_choppy_market` |
| 选股 | `wufopt_calculate_and_log_ranked_etfs`, `wufopt_apply_filters` |
| 交易 | `wufopt_execute_sell_trades`, `wufopt_execute_buy_trades` |
| 止损 | `wufopt_minute_level_stop_loss` |

---

## 11. 使用说明

1. 复制 `双五福-五福opt` 至聚宽，独立回测/实盘
2. 与 `双五福-五福ETF` 对比：opt 更追 **强趋势主线**，ETF 更追 **行业轮动广度**
3. 双策略并行版见 `etf双五福` 与 `etf双五福.md`
