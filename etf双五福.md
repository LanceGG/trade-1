# etf双五福 策略说明

> 对应代码：`etf双五福`（约 3200 行）  
> 来源：聚宽文章 [五福ETF5.2 + 五福opt 双策略ETF轮动](https://www.joinquant.com/post/75948)（作者 gzh2626）  
> 基准：沪深300 ETF `510300.XSHG`  
> 架构：**双策略并行**，各 50% 资金，共享 ETF 池定义与部分流水线

---

## 1. 策略定位

### 1.1 一句话描述

**五福双轨 ETF 轮动**：在同一账户内并行运行 **五福ETF**（标准五福 5.2 逻辑）与 **五福opt**（opt2 增强版），各持 **1 只** ETF、日频午盘调仓；共享 100+ ETF 大池与走弱期判断框架，opt 子策略额外叠加 **B 型阶梯主线**、**动态动量窗口**、**震荡量价背离** 等增强模块。

### 1.2 双策略分工

| 子策略 | 资金占比 | 定位 |
|--------|----------|------|
| **五福ETF** | 50%（可调） | 标准五福：动态行业池 + 四步选股 + 日内趋势买入 |
| **五福opt** | 50%（可调） | 增强版：B 型主线 + H72/H78a + 震荡量价背离，无动态行业池 |

```python
g.subportfolio_proportion = {'五福ETF': 0.5, '五福opt': 0.5}
```

资金比例为 0 时，对应子策略跳过初始化与交易。

### 1.3 策略类型

| 维度 | 描述 |
|------|------|
| 方向 | 仅做多 |
| 子策略持仓 | 各 **1 只** ETF |
| 调仓 | 日频 13:10 算分 → 13:11 卖 → 13:12 买 |
| 空仓 | 允许；无目标时切 **银华日利 `511880`** |
| 账户模型 | 内存虚拟子账户（`g.strategy_data`），非聚宽原生 subportfolio |

---

## 2. 核心架构

```mermaid
flowchart TB
    subgraph 共享层
        POOL[init_shared_etf_pools<br/>全球17+国内90≈107只]
        MR[morning_routine 09:31]
        AR[afternoon_routine 13:10]
    end
    subgraph 五福ETF 50%
        E1[动态行业池+固定池合并]
        E2[四步动量选股]
        E3[13:11卖 13:12买]
        E4[日内趋势择时买入]
    end
    subgraph 五福opt 50%
        O1[固定池流动性过滤]
        O2[B型主线+H72+H78a+量价背离]
        O3[13:11卖 13:12买]
        O4[独立走弱期状态]
    end
    POOL --> MR
    MR --> E1 & O1
    AR --> E2 & O2
    E2 --> E3 --> E4
    O2 --> O3
```

---

## 3. ETF 池结构

### 3.1 共享池（`init_shared_etf_pools`）

| 池 | 规模 | 内容 |
|----|------|------|
| `global_etf_pool` | ~17 只 | 黄金、原油、白银、豆粕、有色 + 纳指/标普/日经/道琼斯/德国等海外 |
| `china_etf_pool` | ~90 只 | 港股、宽基指数、行业主题（芯片、光伏、医药、军工、红利等） |
| `fixed_etf_pool` | 全球+国内 | **正常期** 五福ETF / 五福opt 的基础池 |

### 3.2 各子策略使用的池

| 市场状态 | 五福ETF | 五福opt |
|----------|---------|---------|
| **正常期** | 固定池（流动性过滤）+ **动态行业池**（`update_sector_pool`） | 固定池（流动性过滤），**无动态池** |
| **走弱期** | 全球池（流动性过滤，`divisor=20000`） | 全球池（流动性过滤），独立判断 |

### 3.3 流动性门槛

```
门槛 = 全市场近3日ETF日均总成交额 / global_threshold_divisor
```

默认 `divisor = 20000`；低于门槛的 ETF 从当日候选池剔除。

### 3.4 防御资产

| 子策略 | 防御 ETF |
|--------|----------|
| 五福ETF | `511880.XSHG` 银华日利 |
| 五福opt | `511880.XSHG` 银华日利 |

无合格动量标的且防御可交易时切入；否则空仓。

---

## 4. 每日运行时间表

| 时间 | 函数 | 作用 |
|------|------|------|
| 09:00 | `rebalance_strategy_cash` | 同步账户资金变动 |
| 09:31 | `morning_routine` | 回撤监控 → 流动性阈值 → 走弱期 → 池更新 |
| 09:35 | `minute_level_stop_loss` ×2 | 五福ETF 固定/当日跌幅止损（日频触发） |
| 13:10 | `afternoon_routine` | 设合并池 → 动量计算排序 |
| 13:11 | `afternoon_sell_routine` + `wufopt_afternoon_sell` | **双策略卖出** |
| 13:12 | `afternoon_buy_routine` + `wufopt_afternoon_buy` | **双策略买入** |
| 13:40/14:10/14:40 | `check_all_pending_buys_trend` | 待买 ETF 趋势复检 |
| 14:55 | `force_all_pending_buys` | 强制买入剩余待买 |
| 15:10 | `reset_daily_flags` | 清缓存、重置待买列表 |
| 15:15 | `update_enable_amount` | 更新可卖数量 |
| 15:20 | `print_summary` | 盘后持仓表 |

---

## 5. 大 A 走弱期判断

两子策略 **独立维护** 走弱状态（`g.is_a_share_weak` / `g.wufopt_is_a_share_weak`），逻辑相同：

### 5.1 监测指数（4 个）

| 名称 | 代码 |
|------|------|
| 大盘 | `000300.XSHG` |
| 小盘 | `399101.XSHE` |
| 创业板 | `399006.XSHE` |
| 中证2000代 | `932000.XSHG` |

### 5.2 状态机

| 转换 | 条件 |
|------|------|
| 正常 → 走弱 | ≥3 个指数收盘 < MA10 |
| 走弱 → 正常 | ≥3 个指数收盘 > MA10，或走弱满 **20** 交易日强制退出 |

走弱期：仅使用 **全球/海外 ETF 池**（回避 A 股与行业 ETF）。

---

## 6. 动量计算（共享核心）

函数：`calculate_momentum_score(price_series, lookback_days)`

### 6.1 公式

```
输入: 最近 26 个点 = 25 日收盘 + 当日现价

y = ln(price)
x = 0, 1, ..., 25
weights = linspace(1, 2, 26)    # 近期权重更高

# 对齐 np.polyfit：回归权重 = weights²
WLS 线性回归 → slope, intercept

年化收益 = exp(slope × 250) - 1

R² = 1 - Σw(y-ŷ)² / Σw(y-ȳ)²   # w=weights（非平方）

动量得分 = 年化收益 × R²
```

### 6.2 得分区间

| 参数 | 五福ETF | 五福opt |
|------|---------|---------|
| 下限 | 0 | 0 |
| 上限 | **5** | **5** |
| 调仓系数 | `score_threshold_ratio=0.9` | 同左 |

正常期候选：得分 ≥ 第 N 名得分 × 0.9；走弱期系数为 1.0。

### 6.3 与 etf2-1 的差异

| 项目 | etf双五福 | etf2-1 |
|------|-----------|--------|
| 得分上限 | **5** | 100 |
| 回归权重 | `weights²` 闭式解（对齐 polyfit） | 直接 `polyfit(w=weights)` |
| 成交量 | 投影到全日 240 分钟 | 当日累计分钟量 |

---

## 7. 过滤链

### 7.1 五福ETF（`apply_filters`）

| 过滤器 | 条件 | 启用时机 |
|--------|------|----------|
| 动量得分 | 0 < score < 5 | 始终 |
| R² | > 0.4 | **正常期** |
| 均线 | 现价 > MA10 × 1.0 | **走弱期** |
| 成交量 | 投影量比 < 1.8 | 始终 |
| 短期风控 | 近3日无单日跌 >3% | 始终 |
| 溢价率 | ≤ 20% | 默认 **关** |

### 7.2 五福opt 额外过滤

| 模块 | 说明 |
|------|------|
| **H78a** | 走弱期同时启用 R² + MA 双过滤 |
| **H72** | 走弱期动量窗口 25→23 日动态切换（基于 R² 信号质量迟滞） |
| **震荡检测** | 近 10 日收益 <1% 判定震荡市 |
| **量价背离** | 震荡市下：价涨 >2% 且量缩 >10% 排除 |
| **B 型阶梯主线** | 见下文 |

### 7.3 B 型阶梯主线（五福opt 特色）

`wufopt_evaluate_super_mainline`：回溯 **5 日** 逐日动量得分，要求：

| 条件 | 阈值 |
|------|------|
| 当前得分 | (5, 20] |
| 当前 R² | ≥ 0.85 |
| 5 日 R² 均值 | ≥ 0.90 |
| 5 日量比均值 | ≥ 1.8 |
| 得分递增天数 | ≥ 4 天 |
| 得分增长倍数 | ≥ 2.0 |

通过者享有 **主线持仓延续**（`wufopt_enable_mainline_retain`）：R²≥0.85 时优先保留不换仓。

---

## 8. 五福ETF 选股四步法

`get_final_ranked_etfs` 输出 `g.ranked_etfs_result`：

```
第一步: 合并池全部 ETF 按动量得分排序
第二步: apply_filters 过滤 → 取前10名
第三步: 构建候选池
        - 取得分 ≥ 第1名×0.9 的 ETF（走弱期×1.0）
第四步: 结合持仓
        - 已在候选池的持仓优先保留
        - 不足 holdings_num=1 只时从候选池补充
```

---

## 9. 交易执行

### 9.1 卖出（`execute_sell_trades` / `wufopt_execute_sell_trades`）

1. 目标 = 排名结果；无目标 → 防御 `511880`；防御不可用 → 空仓  
2. 不在目标集 → **清仓**  
3. 在目标集但超仓 → **减仓**至目标市值  
4. **涨停持仓不卖**；**跌停卖出失败**记入 `failed_sell_positions`  
5. 目标市值 = 子策略资金 / 目标只数（扣除涨停冻结价值）

### 9.2 买入（五福ETF 含趋势择时）

```
13:12 买入阶段:
  1. 等待卖单成交（超时 1 秒则强制继续）
  2. 计算每只目标 ETF 缺口
  3. check_intraday_trend: 近30分钟斜率 > 0.1%/min → 立即买
  4. 下跌趋势 → 放入 pending_buy_dict，13:40/14:10/14:40 复检
  5. 14:55 force_all_pending_buys 强制买入
```

五福opt 买入流程类似，但 **无日内趋势复检**（直接 `wufopt_execute_buy_trades`）。

### 9.3 虚拟子账户

策略用 `g.strategy_data` 在内存中维护两套持仓：

```python
g.strategy_data.portfolio['五福ETF'].positions
g.strategy_data.portfolio['五福opt'].positions
g.strategy_data.cash  # 共享现金池
```

`_order()` 手动更新持仓与现金；与 `context.portfolio` 需通过 `update_strategy_portfolio` 同步。

---

## 10. 止损与风控

### 10.1 分钟级止损（五福ETF）

| 类型 | 开关 | 阈值 | 触发 |
|------|------|------|------|
| 固定比例 | `use_fixed_stop_loss=True` | 成本 × **0.95**（-5%） | 09:35 日频 |
| 当日跌幅 | `use_pct_stop_loss=False` | 默认关 | — |

五福opt 有独立参数 `wufopt_fixedStopLossThreshold=0.95`。

### 10.2 回撤监控

| 子策略 | 阈值 | 动作 |
|--------|------|------|
| 五福ETF | 3% | **仅记录日志**（`drawdown_records`），无自动减仓 |
| 五福opt | 3% | 同左 |

> 与 etf3 不同：本策略回撤监控 **不触发自动清仓**，仅预警。

---

## 11. 关键参数速查

### 11.1 五福ETF

| 参数 | 值 |
|------|-----|
| `lookback_days` | 25 |
| `holdings_num` | 1 |
| `score_threshold_ratio` | 0.9 |
| `r2_threshold` | 0.4 |
| `volume_threshold` | 1.8 |
| `loss` | 0.97（-3%） |
| `defensive_etf` | 511880 |
| `min_money` | 10000 |
| `trend_lookback_minutes` | 30 |
| `trend_slope_threshold` | 0.001（0.1%/min） |

### 11.2 五福opt 专有

| 参数 | 值 |
|------|-----|
| `wufopt_mainline_score_min/max` | 5 / 20 |
| `wufopt_mainline_days` | 5 |
| `wufopt_weak_momentum_lookback_short` | 23 |
| `wufopt_enable_weak_r2_filter` | True |
| `wufopt_choppy_max_ret` | 1% |
| `wufopt_vd_price_up_threshold` | 2% |

---

## 12. 与 etf3 / etf2-1 对比

| 维度 | etf双五福 | etf3 | etf2-1 |
|------|-----------|------|---------|
| 策略数 | **2 子策略并行** | 1 | 1 |
| 代码量 | ~3200 行 | ~5500 行 | ~980 行 |
| ETF 池 | ~107 + 动态行业 | 100+ | 37 |
| 市场状态 | 二态（正常/走弱） | **三态** | 二态 |
| 相关性守卫 | 无 | P_adj 守卫 | 无 |
| 回撤动作 | 仅日志 | 分级清仓 | 盈利保护+分钟回撤 |
| 得分上限 | **5** | 5 | 100 |
| 日内趋势买入 | 五福ETF 有 | 无 | 4 日均过滤 |
| B 型主线 | 五福opt 有 | 无 | 无 |
| 防御 | 511880 | 511880 | 511010 国债 |
| 子账户 | 内存虚拟 | 单策略 | 单策略 |

---

## 13. 函数索引

### 13.1 全局 / 共享

| 模块 | 函数 |
|------|------|
| 初始化 | `initialize`, `init_shared_etf_pools`, `load_strategy_data` |
| 流水线 | `morning_routine`, `afternoon_routine`, `reset_daily_flags` |
| 动量 | `calculate_momentum_score`, `get_final_ranked_etfs` |
| 趋势 | `check_intraday_trend`, `execute_pending_buy_with_trend`, `force_all_pending_buys` |
| 账户 | `update_strategy_portfolio`, `rebalance_strategy_cash`, `_order` |
| 报告 | `print_summary`, `monitor_drawdown` |

### 13.2 五福ETF

| 模块 | 函数 |
|------|------|
| 初始化 | `wufu_initialize` |
| 走弱期 | `check_a_share_weak_period` |
| 池 | `update_sector_pool`, `filter_fixed_pool_by_volume`, `daily_merge_etf_pools` |
| 交易 | `execute_sell_trades`, `execute_buy_trades`, `smart_order_target_value` |
| 止损 | `minute_level_stop_loss`, `minute_level_pct_stop_loss` |

### 13.3 五福opt

| 模块 | 函数 |
|------|------|
| 初始化 | `wufopt_initialize` |
| 流水线 | `wufopt_morning_routine`, `wufopt_afternoon_routine` |
| 增强 | `wufopt_evaluate_super_mainline`, `wufopt_check_choppy_market`, `wufopt_adjust_weak_momentum_lookback` |
| 交易 | `wufopt_execute_sell_trades`, `wufopt_execute_buy_trades` |
| 止损 | `wufopt_minute_level_stop_loss` |

---

## 14. 优点与风险

### 优点

1. **双策略互补**：标准五福守稳健，opt 追主线增强收益
2. **池广覆盖全**：100+ ETF + 动态行业池，正常期捕捉 A 股行业轮动
3. **走弱期回避 A 股**：双策略独立判断，缩至全球+商品
4. **买卖精细**：涨跌停感知、超仓减仓、跌停卖不出冻结价值传递
5. **五福ETF 日内趋势**：下跌时不追高，14:55 前复检
6. **五福opt B 型主线**：5 日得分阶梯验证，降低假突破

### 风险与注意点

1. **虚拟子账户**：`g.strategy_data` 与实盘 `context.portfolio` 可能漂移，需关注同步逻辑  
2. **回撤仅日志**：3% 回撤不自动减仓，大跌靠止损和轮动  
3. **双策略同标的**：两子策略可能各持 1 只，合计 2 只 ETF，存在风格重叠  
4. **代码体量大**：opt 模块参数多（主线/H72/H78a/量价背离），过拟合风险  
5. **止损日频 09:35**：非真正分钟 `every_bar`（`if False` 关闭了 every_bar 模式）  
6. **日志量极大**：动量排名四步日志默认注释，调试时需手动打开  
7. **等待卖单超时 1 秒**：`timeout_seconds=1`，可能卖未成交即买入  

---

## 15. 优化建议

| 优先级 | 建议 |
|--------|------|
| P0 | 开启 `every_bar` 分钟止损或改为 09:35~14:57 多时点检查 |
| P0 | 增加近3日暴涨过滤（etf2-1 已实现 `gain=1.05`） |
| P1 | 回撤监控从「仅日志」升级为 etf3 式分级减仓 |
| P1 | 两子策略持仓去重：禁止同时持有同一 ETF |
| P2 | 五福opt 与五福ETF 走弱期状态合并或交叉验证 |
| P2 | `timeout_seconds` 从 1 秒调至 60~300 秒 |
| P3 | 子策略资金比例支持动态（走强期 opt 60%，走弱期 ETF 60%） |

---

## 16. 决策流程图（五福ETF）

```
09:31 晨间流水线
 └─ 走弱? → 全球池 : 固定池+动态行业池
13:10 动量计算
 └─ 25日加权动量×R² → 过滤链 → 四步选股 → ranked_etfs_result
13:11 卖出
 └─ 非目标清仓 / 超仓减仓 / 涨停保留
13:12 买入
 └─ 趋势上涨立即买 / 下跌待复检 / 14:55 强制买
09:35 止损
 └─ 跌破成本5%卖出
```

---

## 17. 来源与版本

- 文章：五福ETF5.2 + 五福opt 双策略ETF轮动（聚宽 #75948）
- 五福opt 移植自 52opt.py（opt2_v4 + H72 + H78a + B 型主线）
- 日内趋势择时移植自 52 日内趋势
- 聚宽适配：内存子账户、简化追价下单、日频止损
