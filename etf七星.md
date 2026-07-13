# etf七星 策略说明

> 对应代码：`etf七星`（约 972 行）  
> 版本：V2.x（行情判断 + 盈利保护 + 分钟级回撤保护）  
> 来源：聚宽 [#74636](https://www.joinquant.com/post/74636)（Yanghao123）  
> 基准：沪深300 `000300.XSHG`

---

## 1. 策略定位

### 1.1 一句话描述

在 **~29 只跨市场固定 ETF 池**（海外 + 商品 + 少量 A 股宽基）中，用 **25 日加权动量 × R²** 排名，**持有得分最高的 1 只**；A 股走弱时 **缩池至海外+商品** 并启用 **分钟级回撤保护**；叠加 **盈利保护、溢价率、短期动量、放量过滤**；无有效目标时切 **10 年国债 ETF** 防御。

### 1.2 设计特点

| 特点 | 说明 |
|------|------|
| 固定精华池 | 不动态扫全市场，覆盖海外/商品/债/A 股宽基 |
| 单只满仓 | `holdings_num = 1`，Top1 全仓 |
| 多层风控 | 盈利保护 + 走弱期分钟回撤 + 日内禁止买回 |
| 走弱期缩池 | 回避 A 股 ETF，只交易海外 + 商品 |
| 买入日志 | 每日打印 **Top5 得分 + 年化 + R²** |

---

## 2. ETF 池

池子按三类划分，初始化时合并为 `g.etf_pool`（**29 只**）：

### 2.1 海外 ETF（20 只，走弱期可交易）

| 代码 | 名称 |
|------|------|
| `513100.XSHG` | 纳指 ETF |
| `159509.XSHE` | 纳指科技 ETF |
| `513290.XSHG` | 纳指生物 ETF |
| `513500.XSHG` | 标普500 ETF |
| `159529.XSHE` | 标普消费 |
| `513400.XSHG` | 道琼斯 ETF |
| `513520.XSHG` | 日经225 ETF |
| `513030.XSHG` | 德国30 ETF |
| `513080.XSHG` | 法国 ETF |
| `513310.XSHG` | 中韩半导体 ETF |
| `501225.XSHG` | 全球芯片 |
| `513730.XSHG` | 东南亚 ETF |
| `159792.XSHE` | 港股互联 ETF |
| `513130.XSHG` | 恒生科技 |
| `513050.XSHG` | 中概互联网 ETF |
| `159920.XSHE` | 恒生 ETF |
| `513690.XSHG` | 港股红利 |
| `511380.XSHG` | 可转债 ETF |
| `511010.XSHG` | 国债 ETF |
| `511220.XSHG` | 城投债 ETF |

### 2.2 商品 ETF（7 只，走弱期可交易）

| 代码 | 名称 |
|------|------|
| `518880.XSHG` | 黄金 ETF |
| `159980.XSHE` | 有色金属 ETF |
| `159985.XSHE` | 豆粕 ETF |
| `501018.XSHG` | 南方原油 |
| `161226.XSHE` | 白银 LOF |
| `159981.XSHE` | 能源化工 ETF |
| `512400.XSHG` | 工业有色 ETF |

### 2.3 A 股 ETF（2 只，走弱期回避）

| 代码 | 名称 |
|------|------|
| `510300.XSHG` | 沪深300 ETF |
| `563360.XSHG` | A500 ETF |

### 2.4 活跃池切换（`get_active_etf_pool`）

| 市场状态 | 可交易池 | 规模 |
|----------|----------|------|
| **正常期** | 海外 + 商品 + A 股 | ~29 只 |
| **走弱期**（且 `enable_avoid_a_share=True`） | 海外 + 商品 | ~27 只 |
| **走弱期**（且 `enable_avoid_a_share=False`） | 完整池（强制） | ~29 只 |

**防御 ETF**：`511010.XSHG`（10 年国债 ETF），无有效动量候选时使用。

**备份池** `g.etf_pool_bak`：7 只经典七星（黄金/豆粕/原油/白银/纳指/创业50/城投债），当前逻辑未直接使用，作历史参考。

---

## 3. 每日时间表

| 时间 | 函数 | 作用 |
|------|------|------|
| 09:10 | `check_positions` | 开盘持仓日志，清空当日缓存 |
| 09:40 | `regime_check` | **A 股行情判断**（正常期/走弱期） |
| 11:00 | `profit_protection_check` | **盈利保护**独立检查，触发则卖出 |
| 13:11 | `etf_sell_trade` | 卖出不在目标列表的持仓，缓存目标 |
| 13:12 | `etf_buy_trade` | 买入 Top1（复用卖出缓存），打印 Top5 |
| 15:05 | `daily_summary_report` | 盘后日报（持仓/卖出/收益） |
| 09:46 起（分钟频） | `handle_data` → `intraday_drawdown_check` | **走弱期**分钟级当日回撤保护 |

> 分钟级回撤仅在 `enable_intraday_drawdown=True` 且处于 **走弱期** 时生效，需回测频率设为 **分钟**。

---

## 4. A 股行情判断（走弱期）

### 4.1 监测指数

| 名称 | 代码 |
|------|------|
| 沪深300 | `000300.XSHG` |
| 深证综指 | `399101.XSHE` |
| 创业板指 | `399006.XSHE` |
| 中证A500 | `000510.XSHG` |

### 4.2 切换规则

| 动作 | 条件 |
|------|------|
| **进入走弱期** | 正常期下 ≥ **3/4** 指数收盘 < **MA10** |
| **退出走弱期** | 走弱期下 ≥ **3/4** 指数收盘 ≥ MA10 |
| **强制退出** | 走弱期持续 ≥ **20** 交易日 |

状态变更时清除 `rankings_cache` 和 `target_etfs_cache`。

### 4.3 独立开关

| 开关 | 默认 | 作用 |
|------|------|------|
| `enable_regime_switch` | True | 行情判断总开关 |
| `enable_avoid_a_share` | True | 走弱期是否回避 A 股 ETF |
| `enable_intraday_drawdown` | True | 走弱期是否启用分钟级回撤保护 |

---

## 5. 动量计算

### 5.1 公式

```
1. 取最近 25+1 日收盘价（含当日现价），y = ln(price)
2. 权重 weights = linspace(1, 2)，np.polyfit 加权回归
3. 年化收益率 = exp(slope × 250) - 1
4. R² = 1 - SS_res / SS_tot
5. 得分 score = 年化收益率 × R²
```

### 5.2 得分阈值

| 参数 | 值 |
|------|-----|
| `min_score_threshold` | 0（得分 ≤ 0 不参与） |
| `max_score_threshold` | 100 |

**无独立 R² 硬过滤**，R² 仅通过乘法影响最终得分。

---

## 6. 过滤链（排除制）

在 `calculate_momentum_metrics` 中，任一条件触发则该 ETF 从排名中移除：

| 顺序 | 过滤器 | 条件 | 开关 |
|------|--------|------|------|
| 0 | 停牌 | 当日停牌 | 始终 |
| 1 | 盈利保护 | 近 1 日最高价回撤 > **5%** | `enable_profit_protection` |
| 2 | 溢价率 | 前一日溢价率 > **20%** | `enable_premium_filter`（**默认开**） |
| 3 | 成交量 | 当日量比 > **2** 且 25 日年化 > **100%** | `enable_volume_check` |
| 4 | 短期动量 | 10 日年化 < **0** | `use_short_momentum_filter` |
| 5 | 长期动量 | 计算 score | — |
| 6 | 短期风控 | 近 3 日任一日跌幅 > **3%** | 始终（`loss=0.97`） |

通过后按 `score` 降序排名。

### 6.1 成交量过滤（与五福不同）

```python
vol_ratio = 当日累计成交量 / 近5日均量
若 vol_ratio > 2.0 且 25日年化 > 100% → 排除
```

仅 **放量 + 高涨幅** 组合才过滤，比五福的「量比 < 1.8 才通过」宽松。

### 6.2 短期动量

```
短期年化 = (1 + 近10日收益) ^ (250/10) - 1
条件：短期年化 ≥ 0
```

---

## 7. 目标选取（`select_target_etfs_from_rankings`）

卖出与买入 **共用同一函数**，避免 13:11 卖、13:12 买回同一标的。

从排名列表依次取 Top1（`holdings_num=1`），额外过滤：

| 顺序 | 条件 |
|------|------|
| 1 | 得分 ≥ `min_score_threshold` |
| 2 | 未触发盈利保护 |
| 3 | 不在 `drawdown_selled_today`（今日已因回撤/盈利保护卖出，**禁止日内买回**） |
| 4 | 买入前未处于日内显著回撤（`check_intraday_drawdown_for_buy`，阈值 2%） |

无目标且防御 ETF 可交易 → 持有 `511010` 国债。

---

## 8. 风控机制

### 8.1 盈利保护

| 参数 | 值 |
|------|-----|
| 回看 | 近 **1** 日最高价 |
| 阈值 | 回撤 > **5%** |
| 检查时间 | **11:00** |

两处生效：
- 11:00 独立检查 → 卖出持仓
- 排名计算时 → 从候选中排除

### 8.2 分钟级当日回撤保护

| 参数 | 值 |
|------|-----|
| 阈值 | 当日高点回撤 ≥ **2%** |
| 启用条件 | 走弱期 + `enable_intraday_drawdown=True` |
| 执行 | `handle_data` 每分钟检查（09:46 后起） |
| 保护 | 当日买入的 ETF 跳过检查；卖出后加入 `drawdown_selled_today` |

### 8.3 日内禁止买回

`drawdown_selled_today` 集合记录当日因 **盈利保护** 或 **分钟回撤** 卖出的标的，13:12 买入阶段不再选入。

---

## 9. 交易逻辑

### 9.1 卖出（13:11）

1. 计算排名 → `select_target_etfs_from_rankings` 得目标（通常 1 只）
2. 无目标 → 防御模式 `511010`
3. 缓存目标至 `target_etfs_cache`
4. 卖出不在目标集中的持仓

### 9.2 买入（13:12）

1. 打印 **Top5** 得分、年化、R²
2. **复用** 13:11 缓存的目标列表
3. 若仍有旧持仓未卖完 → 等待，不买入
4. 目标 1 只 → **100% 总资产** 分配（等权逻辑，`holdings_num=1` 时即满仓）
5. 偏差 > **5%** 或当前为 0 时才调仓

### 9.3 下单约束（`smart_order_target_value`）

- 100 股整数倍
- 最小交易额 **5000** 元
- 涨跌停、停牌、T+1 可卖数量检查
- 买入成功时记录 `g.buy_date`

---

## 10. 关键参数汇总

| 类别 | 参数 | 值 |
|------|------|-----|
| 动量 | `lookback_days` | 25 |
| 持仓 | `holdings_num` | 1 |
| 得分 | `min_score_threshold` / `max_score_threshold` | 0 / 100 |
| 短期动量 | `short_lookback_days` / `short_momentum_threshold` | 10 / 0.0 |
| 短期风控 | `loss` | 0.97 |
| 成交量 | `volume_threshold` / `volume_return_limit` | 2.0 / 1.0 |
| 溢价率 | `premium_threshold` | 0.20（20%） |
| 盈利保护 | lookback / threshold | 1 日 / 5% |
| 分钟回撤 | `intraday_drawdown_threshold` | 2% |
| 走弱期 | MA 周期 / 最长天数 | 10 日 / 20 日 |
| 防御 | `defensive_etf` | 511010 |
| 交易 | `min_money` | 5000 |

---

## 11. 函数索引

| 模块 | 主要函数 |
|------|----------|
| 初始化 | `initialize` |
| 行情判断 | `regime_check`, `get_active_etf_pool`, `is_intraday_drawdown_enabled` |
| 分钟回撤 | `handle_data`, `intraday_drawdown_check`, `check_intraday_drawdown_for_buy` |
| 盈利保护 | `profit_protection_check`, `check_profit_protection` |
| 选股 | `get_cached_rankings`, `get_ranked_etfs`, `calculate_momentum_metrics`, `select_target_etfs_from_rankings` |
| 辅助计算 | `get_annualized_returns`, `get_volume_ratio`, `get_premium_rate` |
| 交易 | `etf_sell_trade`, `etf_buy_trade`, `smart_order_target_value` |
| 防御 | `check_defensive_etf_available` |
| 报告 | `check_positions`, `daily_summary_report` |
| 工具 | `time_monitor`（执行耗时装饰器） |

---

## 12. 与双五福-五福ETF 简要对比

| 维度 | etf七星 | 双五福-五福ETF |
|------|---------|----------------|
| ETF 池 | ~29 只固定 | ~110 固定 + ~100 动态 |
| 持仓 | 1 只 | 1 只 |
| 得分区间 | (0, 100) | (0, 5] |
| R² 硬过滤 | 无 | 正常期 R² > 0.4 |
| 成交量 | 放量+高涨幅才排除 | 投影量比 < 1.8 才通过 |
| 溢价率 | 默认开 | 默认关 |
| 盈利保护 | 有（5%） | 无 |
| 分钟回撤 | 走弱期 2% | 无 |
| 成本止损 | 无 | 09:35 成本×95% |
| 买入择时 | 无 | 30 分钟趋势复检 |
| 防御 | 国债 511010 | 银华日利 511880 |
| 调仓 | 13:11 / 13:12 | 13:11 / 13:12 |

---

## 13. 使用说明

1. 复制 `etf七星` 至聚宽研究环境
2. 若需分钟级回撤保护，回测频率设为 **分钟**；仅日频则盈利保护 + 13:11/13:12 调仓仍可用，分钟回撤不生效
3. 可通过 `enable_avoid_a_share`、`enable_intraday_drawdown` 独立开关做消融测试
4. 买入阶段默认输出 Top5 动量明细，便于分析排名分差

---

*文档生成：2026-07-13 · 基于 `etf七星` 源码 V2.x 梳理*
