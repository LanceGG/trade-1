# 双五福-五福ETF 策略说明

> 对应代码：`双五福-五福ETF`（约 2150 行）  
> 由 `etf双五福` 拆分：**五福ETF 5.2 单策略独立版**，100% 资金  
> 来源：聚宽 [#75948](https://www.joinquant.com/post/75948)（gzh2626）  
> 基准：沪深300 ETF `510300.XSHG`

---

## 1. 策略定位

### 1.1 一句话描述

在 **100+ ETF 大池**（固定池 + **动态行业池**）中，用 **25 日加权动量 × R²** 四步选股，持有 **1 只** ETF；走弱期缩至全球/商品池；无目标时切 **银华日利 511880**；买入含 **日内 30 分钟趋势择时**。

### 1.2 与 etf双五福 的关系

| 项目 | etf双五福 | 本策略 |
|------|-----------|--------|
| 子策略 | 五福ETF 50% + 五福opt 50% | **仅五福ETF，100%** |
| 五福opt | 有 | **已移除** |
| 逻辑 | 相同 | 与双轨版五福ETF 子策略一致 |

---

## 2. ETF 池

| 池 | 规模 | 用途 |
|----|------|------|
| `global_etf_pool` | ~17 | 黄金、原油、海外指数等 |
| `china_etf_pool` | ~90 | 港股、宽基、行业主题 |
| `fixed_etf_pool` | 全球+国内 | 正常期基础池 |
| `dynamic_etf_pool` | 每日更新 | **正常期**行业动态池（`update_sector_pool`） |

| 市场状态 | 候选池 |
|----------|--------|
| **正常期** | 固定池（流动性过滤）+ 动态行业池 |
| **走弱期** | 全球池（流动性过滤） |
| **防御** | `511880.XSHG` 银华日利 |

流动性门槛：`全市场近3日ETF日均成交额 / 20000`

---

## 3. 每日时间表

| 时间 | 函数 | 作用 |
|------|------|------|
| 09:00 | `rebalance_strategy_cash` | 同步资金变动 |
| 09:31 | `morning_routine` | 回撤监控 → 流动性 → 走弱期 → 池更新 |
| 09:35 | `minute_level_stop_loss` | 固定 -5% 止损 |
| 13:10 | `afternoon_routine` | 动量计算排序 |
| 13:11 | `afternoon_sell_routine` | 卖出 |
| 13:12 | `afternoon_buy_routine` | 买入（含趋势择时） |
| 13:40/14:10/14:40 | `check_all_pending_buys_trend` | 待买复检 |
| 14:55 | `force_all_pending_buys` | 强制买入 |
| 15:10 | `reset_daily_flags` | 重置缓存 |
| 15:20 | `print_summary` | 盘后持仓表 |

---

## 4. 走弱期判断

监测 4 指数 vs **MA10**（≥3 跌破进入，20 日强制退出）：

| 名称 | 代码 |
|------|------|
| 大盘 | `000300.XSHG` |
| 小盘 | `399101.XSHE` |
| 创业板 | `399006.XSHE` |
| 中证2000代 | `932000.XSHG` |

---

## 5. 动量与过滤

### 5.1 动量公式

```
25 日加权 ln 回归 → 年化 = exp(slope×250)-1
得分 = 年化 × R²，区间 (0, 5]
```

### 5.2 过滤链

| 过滤器 | 条件 | 时机 |
|--------|------|------|
| 动量得分 | 0 < score < 5 | 始终 |
| R² | > 0.4 | 正常期 |
| 均线 | 现价 > MA10 | 走弱期 |
| 成交量 | 投影量比 < 1.8 | 始终 |
| 短期风控 | 近3日无单日跌 >3% | 始终 |
| 溢价率 | ≤ 20% | 默认关 |

### 5.3 四步选股

```
全池排序 → 过滤取前10 → 得分≥第1名×0.9 建候选池 → 结合持仓补至1只
```

---

## 6. 交易与风控

- **虚拟子账户**：`g.strategy_data`，单策略键 `'五福ETF'`
- **日内趋势买入**：30 分钟斜率 > 0.1%/min 立即买，否则待复检至 14:55
- **固定止损**：成本 × 0.95（09:35 日频）
- **回撤监控**：3% 仅记日志，不自动减仓
- **涨跌停**：涨停不卖；跌停卖不出冻结价值重算

---

## 7. 关键参数

| 参数 | 值 |
|------|-----|
| `lookback_days` | 25 |
| `holdings_num` | 1 |
| `score_threshold_ratio` | 0.9 |
| `r2_threshold` | 0.4 |
| `volume_threshold` | 1.8 |
| `loss` | 0.97 |
| `defensive_etf` | 511880 |
| `min_money` | 10000 |
| `fixedStopLossThreshold` | 0.95 |

---

## 8. 函数索引

| 模块 | 主要函数 |
|------|----------|
| 初始化 | `initialize`, `wufu_initialize`, `init_shared_etf_pools` |
| 池管理 | `update_sector_pool`, `filter_fixed_pool_by_volume`, `daily_merge_etf_pools` |
| 选股 | `calculate_momentum_score`, `get_final_ranked_etfs`, `apply_filters` |
| 交易 | `execute_sell_trades`, `execute_buy_trades`, `smart_order_target_value` |
| 趋势 | `check_intraday_trend`, `execute_pending_buy_with_trend` |
| 走弱 | `check_a_share_weak_period` |
| 止损 | `minute_level_stop_loss` |

---

## 9. 使用说明

1. 复制 `双五福-五福ETF` 至聚宽研究环境，**分钟/日频均可回测**（止损为日频 09:35）
2. 与 `双五福-五福opt` 可分别独立运行，也可对比单轨 vs 双轨表现
3. 完整双策略说明见 `etf双五福.md`
