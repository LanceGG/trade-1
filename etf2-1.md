# etf2-1 策略说明（优化向）

> 对应代码：`etf2-1`  
> 来源：聚宽 [该相信癌股还是该相信海外？](https://www.joinquant.com/post/74636)（Yanghao123）  
> 基准：沪深300 `000300.XSHG`  
> 回测频率：**必须分钟级**（`handle_data` 日内回撤保护）  
> 本文档侧重 **每个过程的逐步拆解** 与 **可优化点标注**

---

## 1. 策略定位

### 1.1 一句话

在 **37 只** 跨市场 ETF 池中，用 **25 日加权动量 × R²** 日频轮动持有 **1 只**；叠加 **A 股走弱期回避**（国内+行业池）、**7 层入场过滤**、**盈利保护**、**走弱期分钟回撤 2%**；无目标时切入 **10 年国债 `511010`**。

### 1.2 与 `etf2` 的差异（你的改动）

| 项目 | etf2 | etf2-1 |
|------|------|--------|
| ETF 总数 | ~29 | **~37** |
| 海外池 | 20 只全开 | **9 只**（其余注释掉） |
| 行业池 | 无（512400 在商品池） | **独立 17 只行业 ETF** |
| 商品池 | 7 只期货类 | 7 期货 + **2 只红利 ETF** |
| A 股大盘池 | 2 只 | **3 只**（+中证1000） |
| 走弱监测指数 | 深证综指 + 中证A500 | **中小综指 + 中证A1000** |
| 最小交易额 | 5000 元 | **10000 元** |

### 1.3 策略类型

| 维度 | 值 |
|------|-----|
| 持仓 | 1 只，目标 **100% 总资产** |
| 调仓 | 日频 13:11 卖 / 13:12 买 |
| 空仓 | 允许；防御失败则持币 |
| 杠杆 | 无 |

---

## 2. ETF 池结构（优化必读）

### 2.1 四类子池

```mermaid
flowchart TB
    subgraph 海外 overseas_9
        O1[纳指/标普/道指/日经]
        O2[港股互联/恒生科技/中概]
        O3[511010国债 / 511220国债]
    end
    subgraph 商品 commodity_8
        C1[黄金/有色/豆粕/原油/白银/能化]
        C2[510880红利 / 510890红利低波]
    end
    subgraph 行业 industry_17
        I1[有色/煤炭/光伏/新能源/消费/酒]
        I2[医药/芯片/AI/机械/银行/证券/军工/卫星]
    end
    subgraph 国内 domestic_3
        D1[沪深300 / A500 / 中证1000]
    end
    FULL[etf_pool = 四池合并 37只]
    overseas_9 --> FULL
    commodity_8 --> FULL
    industry_17 --> FULL
    domestic_3 --> FULL
```

### 2.2 走弱期活跃池（关键）

```python
# get_active_etf_pool()
走弱期 → overseas_etf_pool + commodity_etf_pool   # 约 17 只
正常期 → etf_pool（全部 37 只）
```

| 子池 | 走弱期可交易 | 说明 |
|------|-------------|------|
| 海外 9 | ✅ | 含 511010/511220 国债，可能与防御标的重复 |
| 商品 8 | ✅ | **含 A 股红利 ETF**，实质是 A 股敞口 |
| 行业 17 | ❌ | 正常期才可参与排名 |
| 国内 3 | ❌ | 设计意图：回避 A 股宽基 |

> **优化提示 ①**：`510880`/`510890` 放在 `commodity_etf_pool`，走弱期仍会交易 A 股红利，与「回避 A 股」语义冲突。  
> **优化提示 ②**：`511010` 同时在海外池与 `g.defensive_etf`，可能被动量排名选中，又与防御逻辑重叠。

---

## 3. 全日流程时间线

```mermaid
sequenceDiagram
    participant M as 每分钟 handle_data
    participant D as 日频调度
    Note over M: 09:46起 走弱期日内回撤2%
    D->>D: 09:10 check_positions 清缓存
    D->>D: 09:40 regime_check 行情状态机
    D->>D: 11:00 profit_protection_check
    D->>D: 13:11 etf_sell_trade 卖+缓存目标
    D->>D: 13:12 etf_buy_trade 买/调仓
    D->>D: 15:05 daily_summary_report
```

| 时间 | 函数 | 输入 | 输出/副作用 |
|------|------|------|-------------|
| 每分钟 | `handle_data` | 持仓、分钟 K 线 | 走弱期触发 2% 日内回撤卖出 |
| 09:10 | `check_positions` | 持仓 | 清空 `drawdown_selled_today`、目标缓存、卖出日志 |
| 09:40 | `regime_check` | 4 指数 vs MA10 | 更新 `is_a_share_weak`、计数器；状态变则清排名缓存 |
| 11:00 | `profit_protection_check` | 持仓 | 距 1 日高点回撤 >5% 卖出 |
| 13:11 | `etf_sell_trade` | 排名+目标选择 | 卖非目标；写 `target_etfs_cache` |
| 13:12 | `etf_buy_trade` | 缓存目标 | 满仓买入/调仓（5% 偏离阈值） |
| 15:05 | `daily_summary_report` | 全日状态 | 盘后日志 |

---

## 4. 过程一：初始化 `initialize`

### 4.1 交易环境

```python
set_slippage(PriceRelatedSlippage(0.001))      # 千一比例滑点
set_order_cost(..., open_commission=0.0002)    # 万二佣金，最低 0.2 元
set_benchmark('000300.XSHG')
avoid_future_data = True
```

### 4.2 核心参数表

| 参数 | 值 | 作用 |
|------|-----|------|
| `lookback_days` | 25 | 长期动量回归窗口 |
| `short_lookback_days` | 10 | 短期动量过滤 |
| `holdings_num` | 1 | 目标持仓数 |
| `defensive_etf` | 511010 | 无目标时防御 |
| `min_money` | **10000** | 低于此金额不下单 |
| `loss` | 0.97 | 近 3 日任一日跌幅 >3% 排除 |
| `premium_threshold` | 20% | 溢价率上限 |
| `profit_protection_threshold` | 5% | 盈利保护回撤 |
| `intraday_drawdown_threshold` | 2% | 日内回撤（走弱期） |
| `weak_period_ma_lookback` | 10 | 指数均线 |
| `weak_period_max_days` | 20 | 走弱期强制退出 |

### 4.3 独立开关

| 开关 | 默认 | 效果 |
|------|------|------|
| `enable_regime_switch` | True | 总行情判断 |
| `enable_avoid_a_share` | True | 走弱期缩池 |
| `enable_intraday_drawdown` | True | 走弱期分钟回撤 |
| `enable_profit_protection` | True | 盈利保护 |
| `enable_premium_filter` | True | 溢价过滤 |
| `enable_volume_check` | True | 放量过滤 |

### 4.4 初始化日志缺陷

```python
# 第 238 行：未统计行业池数量
log.info(f"...海外{len(overseas)}+商品{len(commodity)}+A股{len(domestic)}")
# 缺少 +行业{len(industry)}
```

**优化提示 ③**：日志与真实池规模不一致，排查问题时易误导。

---

## 5. 过程二：开盘检查 `check_positions`（09:10）

### 5.1 做什么

1. 打印当日分隔日志  
2. **`g.drawdown_selled_today = set()`** — 清空「禁止日内买回」名单  
3. **`g.target_etfs_cache` 清空**  
4. **`g.trade_log['sell_records']` 清空**  
5. 打印当前持仓成本/现价  

### 5.2 设计意图

- 每日重置日内交易禁令，次日可重新买入昨日被止损标的  
- 目标缓存每日重建，避免跨日脏数据  

### 5.3 优化注意

- 盈利保护 11:00 写入的 `drawdown_selled_today` 在 09:10 已被清空 — **正确**（新交易日）  
- 若未来增加「跨日冷却 N 天不买回」，需另设 `g.cooldown_until` 且不在此清空  

---

## 6. 过程三：行情判断 `regime_check`（09:40）

### 6.1 监测指数（etf2-1 特有）

| 名称 | 代码 | etf2 原版 |
|------|------|-----------|
| 沪深300 | 000300.XSHG | 同 |
| 中小综指 | 399101.XSHE | 深证综指（同名不同标） |
| 创业板指 | 399006.XSHE | 同 |
| 中证A1000 | **1B0852** | 中证A500 000510 |

> **优化提示 ④**：`1B0852` 为聚宽中证1000指数代码，需确认回测数据完整；若失败会 `continue` 导致投票数不足。

### 6.2 判定算法

```python
for each index:
    current_price = 最近收盘
    ma_val = 过去10日收盘均值
    if current_price < ma_val: below_count += 1
    else: above_count += 1
```

### 6.3 状态机

```mermaid
stateDiagram-v2
    [*] --> 正常期
    正常期 --> 走弱期: below_count >= 3
    走弱期 --> 正常期: above_count >= 3
    走弱期 --> 正常期: weak_period_counter >= 20
```

| 转换 | 条件 |
|------|------|
| 正常 → 走弱 | ≥3 个指数 **跌破** MA10 |
| 走弱 → 正常 | ≥3 个指数 **站上** MA10，或走弱满 **20** 交易日 |

### 6.4 状态变更副作用

```python
if old_state != g.is_a_share_weak:
    g.rankings_cache = {'date': None, 'data': None}
    g.target_etfs_cache = {'date': None, 'data': None}
```

状态切换当日会强制重算排名（但 13:11 才交易，09:40~13:11 之间池已变）。

### 6.5 优化方向

| 问题 | 建议 |
|------|------|
| MA10 滞后 | 增加 20 日跌幅快信号（如 300 指数 20 日跌超 8%） |
| 3/4 投票硬阈值 | 回测 2/4 vs 3/4 敏感性 |
| 指数获取失败 | 失败时 `log.warning` 但不计入，可能永远达不到 3 票 |
| 行业池突断 | 走弱期 17 只行业 ETF 瞬间不可用，换手可能激增 |

---

## 7. 过程四：活跃池选择 `get_active_etf_pool`

### 7.1 逻辑

```python
if not g.enable_avoid_a_share:
    return g.etf_pool                    # 强制全池 37 只

if g.is_a_share_weak:
    return overseas + commodity          # 约 17 只
else:
    return g.etf_pool                    # 37 只
```

### 7.2 走弱期实际可轮动标的（约 17 只）

**海外 9**：513100, 513500, 513400, 513520, 159792, 513130, 513050, 511010, 511220  

**商品 8**：518880, 159980, 159985, 501018, 161226, 159981, **510880, 510890**

### 7.3 优化方向

- 将 `510880`/`510890` 移至 `domestic_etf_pool` 或新 `dividend_etf_pool`  
- 走弱期海外池去掉 511010/511220，仅保留 `defensive_etf` 兜底，避免国债参与动量博弈  
- 行业池可按「海外行业 QDII」与「A 股行业」拆分  

---

## 8. 过程五：动量排名 `get_ranked_etfs` → `calculate_momentum_metrics`

### 8.1 排名流程

```
active_pool
  → 逐只 calculate_momentum_metrics
  → 得分 ∈ (0, 100) 保留
  → 按 score 降序
  → 写入 rankings_cache（当日缓存）
```

### 8.2 单只 ETF 过滤链（顺序固定）

| 步骤 | 函数位置 | 条件 | 失败结果 |
|------|----------|------|----------|
| 0 | 入口 | 停牌 | 跳过 |
| 1 | 数据 | 历史 < 25 天 | return None |
| 2 | 盈利保护 | 距 1 日高点回撤 >5% | **排除排名** |
| 3 | 溢价率 | premium > 20% 或 **净值缺失** | 排除 |
| 4 | 成交量 | 年化>100% 且 当日量/5日均量 >2 | 排除 |
| 5 | 短期动量 | 10 日年化 < 0 | 排除 |
| 6 | 得分计算 | WLS 回归 25 日 | score = 年化 × R² |
| 7 | 近3日暴跌 | 任一日跌幅 >3% | 排除 |
| 8 | 阈值 | score ∉ (0, 100) | 排除 |

### 8.3 动量公式（核心）

```python
recent = price_series[-26:]          # 25日 + 当前价
y = ln(recent)
weights = linspace(1, 2, len(y))     # 近期权重更高
slope, intercept = polyfit(x, y, 1, w=weights)
annualized = exp(slope * 250) - 1
r_squared = 1 - SS_res_w / SS_tot_w
score = annualized_returns * r_squared
```

**价格序列**：`attribute_history` 收盘 + **`get_current_data().last_price`** 追加为最后一笔（盘中用现价）。

### 8.4 各过滤过程详解

#### 8.4.1 盈利保护（排名阶段）

```python
check_profit_protection(etf, context)
# lookback=1 天 high 的最大值
# current_price <= max_high * 0.95 → 排除
```

**影响**：标的当日或昨日冲高后回落 5%，**连候选都进不了**，不仅卖持仓。

#### 8.4.2 溢价率 `get_premium_rate`

```python
premium = (price - net_value) / net_value
# 净值向前最多找 3 个交易日
# 找不到净值 → return None → 该 ETF 被排除（严格）
```

**优化提示 ⑤**：QDII/LOF 净值滞后常见，严格剔除可能漏掉好标的；可改为「无净值时跳过溢价检查」或按类型分级阈值。

#### 8.4.3 成交量 `get_volume_ratio`

```python
# 仅当 25日年化收益 > 100% 时才检查
avg_vol = 过去5日日均成交量
current_vol = 当日1分钟成交量累计
if current_vol / avg_vol > 2: 过滤
```

**优化提示 ⑥**：需分钟数据；日频回测若未跑分钟，此过滤可能行为异常。放量时 **return ratio**（非 None）触发过滤，逻辑正确。

#### 8.4.4 短期动量

```python
short_annualized = (1 + 10日收益) ** (250/10) - 1
if short_annualized < 0: 排除
```

排除「长期动量高但近 10 日走弱」的标的。

#### 8.4.5 近 3 日暴跌

```python
if min(day1, day2, day3) < 0.97: 排除   # 任一日跌超 3%
```

---

## 9. 过程六：目标选择 `select_target_etfs_from_rankings`

在排名基础上 **再次过滤**（与卖出/买入共用，保证一致）：

| 优先级 | 检查 | 说明 |
|--------|------|------|
| 1 | `score >= min_score_threshold` | 默认 >0 |
| 2 | 盈利保护 | 再次检查（防排名后价格变化） |
| 3 | `etf in drawdown_selled_today` | **日内禁止买回** |
| 4 | `check_intraday_drawdown_for_buy` | 日内回撤 ≥2% 暂不买入 |

```python
# 最多取 holdings_num = 1 只
```

### 9.1 防御模式（在 etf_sell_trade 中）

```python
if not target_etfs and check_defensive_etf_available():
    target_etfs = [g.defensive_etf]   # 511010
```

`check_defensive_etf_available`：未停牌、非涨跌停。

---

## 10. 过程七：卖出 `etf_sell_trade`（13:11）

### 10.1 步骤

```
1. ranked = get_cached_rankings(context)
2. target_etfs = select_target_etfs_from_rankings(ranked)
3. 若无目标且国债可用 → target = [511010]
4. g.target_etfs_cache = {date, target_etfs}    # 供 13:12 复用
5. 遍历持仓：不在 target_set → smart_order_target_value(0)
6. 记录 sell_records，删除 buy_date
```

### 10.2 卖出触发类型

| 类型 | 条件 |
|------|------|
| 轮动卖出 | 持仓 ∉ 目标列表（与盈亏无关） |
| 前置止损 | 11:00 盈利保护 / 分钟回撤已卖 |

### 10.3 优化注意

- 卖出 **不区分** 浮盈浮亏，只要排名掉队就清  
- 缓存注释写「13:09」实际为 **13:11**（代码注释过时）  

---

## 11. 过程八：买入 `etf_buy_trade`（13:12）

### 11.1 步骤

```
1. 打印排名前 5
2. 优先复用 g.target_etfs_cache（13:11 写入）
3. 兜底：重新 select + 防御判断
4. 若仍有「待卖出」持仓 → return（等次日）
5. target_per_etf = total_value / len(target_etfs)
6. 偏离 >5% 或 空仓 → smart_order_target_value 调仓
```

### 11.2 买卖解耦设计

| 设计 | 目的 |
|------|------|
| 13:11 缓存目标 | 1 分钟内过滤条件变化不致「卖了又买」 |
| 买入前检查 to_sell | 卖出未成交则不买入 |

### 11.3 仓位

- **单标的 100% 总资产**（`holdings_num=1`）  
- 无波动率缩放  

**优化提示 ⑦**：高波商品/创业板 ETF 排名第一时敞口拉满，可考虑引入 etf1 式 `vol_scale`。

---

## 12. 过程九：分钟级风控 `handle_data` → `intraday_drawdown_check`

### 12.1 启用条件（三重）

```python
g.enable_intraday_drawdown == True
g.enable_regime_switch == True
g.is_a_share_weak == True
```

### 12.2 执行逻辑

- 时间：09:46 后每分钟  
- 标的：`etf_pool` + `defensive_etf` 中的持仓  
- 跳过：**当日买入**（`buy_date == today`）  
- 计算：`(当日分钟最高价 - 现价) / 当日最高价`  
- 触发：回撤 ≥ **2%** → 卖出 + 加入 `drawdown_selled_today`  

### 12.3 与盈利保护对比

| 机制 | 回看 | 阈值 | 适用 |
|------|------|------|------|
| 盈利保护 | 1 日 high | 5% | 始终 |
| 日内回撤 | 当日 high | 2% | 仅走弱期 |

**优化提示 ⑧**：盈利保护回看 1 日过短，震荡市 11:00 易洗出；建议 AB 测试 5/10/20 日。

---

## 13. 过程十：下单 `smart_order_target_value`

| 规则 | 实现 |
|------|------|
| 100 股整数倍 | `target_amount // 100 * 100` |
| 不足 1 手但 target>0 | 买 100 股 |
| 最小金额 | < **10000** 元跳过 |
| 涨停 | 不买 |
| 跌停 | 不卖 |
| 买入成功 | 记录 `g.buy_date[sec] = today` |

---

## 14. 过程十一：盘后报告 `daily_summary_report`（15:05）

输出：市场状态、独立开关、今日卖出明细、最终持仓、总资产/累计收益。

---

## 15. 运行时状态变量

| 变量 | 生命周期 | 用途 |
|------|----------|------|
| `g.is_a_share_weak` | 跨日，09:40 更新 | 控制活跃池 + 分钟回撤 |
| `g.weak_period_counter` | 走弱期累计 | 超 20 日强制恢复 |
| `g.rankings_cache` | 当日缓存 | 避免重复算排名 |
| `g.target_etfs_cache` | 09:10 清，13:11 写 | 买卖一致 |
| `g.drawdown_selled_today` | 09:10 清，卖出时写 | 禁止日内买回 |
| `g.buy_date` | 买入写，卖出删 | 日内回撤豁免 + 持有天数 |

---

## 16. 完整决策流程图

```mermaid
flowchart TD
    START[09:10 新交易日] --> R09[09:40 regime_check]
    R09 --> POOL{走弱期?}
    POOL -->|是| P17[活跃池17只]
    POOL -->|否| P37[全池37只]
    P17 --> RANK[动量排名+7层过滤]
    P37 --> RANK
    RANK --> SEL[select_target 再过滤4层]
    SEL --> DEF{有目标?}
    DEF -->|否| BOND[防御511010]
    DEF -->|是| TGT[目标ETF x1]
    BOND --> SELL[13:11 卖非目标]
    TGT --> SELL
    SELL --> CACHE[写 target_etfs_cache]
    CACHE --> BUY[13:12 满仓调仓]
    M11[11:00 盈利保护5%] -.-> SELL
    MIN[走弱期分钟回撤2%] -.-> SELL
```

---

## 17. 已知问题与代码瑕疵

| # | 问题 | 位置 | 影响 |
|---|------|------|------|
| 1 | 红利 ETF 在走弱期仍可交易 | commodity 池 | 回避 A 股不彻底 |
| 2 | 511010 双重身份 | 海外池 + defensive | 动量选中国债 vs 防御国债逻辑重叠 |
| 3 | 初始化日志漏行业池 | L238 | 运维误导 |
| 4 | 缓存注释时间错误 | L757「13:09」 | 应为 13:11 |
| 5 | 溢价净值缺失即剔除 | L587-588 | QDII 候选过少 |
| 6 | 盈利保护回看 1 日 | L153 | 频繁止损 |
| 7 | `1B0852` 指数可用性 | regime_check | 投票可能不足 |
| 8 | 行业池走弱期瞬间切断 | get_active_etf_pool | 正常↔走弱切换日换手大 |
| 9 | 无 `run_daily` 注册 `handle_data` | 依赖回测频率=分钟 | 日频回测漏分钟止损 |

---

## 18. 优化路线图（建议优先级）

### P0 — 先验证再改参

1. **分钟频回测**确认 `handle_data` 生效  
2. **分状态统计**：正常期 vs 走弱期收益、换手、胜率  
3. **过滤归因**：统计各层过滤淘汰比例（溢价/短期动量/暴跌/盈利保护）  

### P1 — 池结构（你的改动核心）

| 动作 | 预期效果 |
|------|----------|
| `510880`/`510890` 移出 commodity | 走弱期真正回避 A 股 |
| 海外池移除 511010/511220 | 国债仅作防御，不参与动量 |
| 行业池加标签，走弱期按「A股行业」剔除 | 语义清晰 |
| 恢复部分海外 ETF（德法、纳指科技） | 分散海外动量 |

### P2 — 行情判断

| 动作 | 说明 |
|------|------|
| 指数代码回退 | `1B0852` 失败时用 `000852.XSHG` 等替代 |
| 增加切换缓冲 | 状态变后 **延迟 1 日** 再缩池，减换手 |
| 投票阈值敏感性 | 2/4 vs 3/4 回测对比 |

### P3 — 过滤链

| 动作 | 说明 |
|------|------|
| 溢价：无净值时放行或放宽 | 减少 QDII 误杀 |
| 盈利保护回看 5~20 日 | 减噪声 |
| `loss` 0.97 → 0.95 | 暴跌过滤更严或更松（需回测） |
| 得分上限 100 | 极端行情可能误杀，可放宽 |

### P4 — 交易与仓位

| 动作 | 说明 |
|------|------|
| 引入 vol targeting | 高波降仓（借鉴 etf1） |
| `min_money` 10000→5000 | 小资金回测更真实 |
| 调仓时间 13:11→11:00 | 与盈利保护同时点，减逻辑割裂 |
| 状态切换日禁止换股 | 借鉴 etf3 `B4` |

### P5 — 工程

| 动作 | 说明 |
|------|------|
| 修正初始化日志 | 含行业池计数 |
| `time_monitor` 耗时>950ms 告警 | 37 只逐只算，注意性能 |
| 溢价/动量/过滤结果写入 CSV | 方便离线分析 |

---

## 19. 建议的 AB 测试矩阵

| 实验 ID | 变量 | 对照 |
|---------|------|------|
| A1 | 商品池含/不含红利 ETF | 走弱期 A 股敞口 |
| A2 | 海外池含/不含国债 | 防御与动量分离 |
| A3 | regime 指数 A500 vs A1000 | 走弱识别灵敏度 |
| A4 | 盈利保护 1日 vs 5日 vs 关 | 换手与回撤 |
| A5 | 行业池 17 只 vs 精简 8 只 | 过拟合与换手 |
| A6 | min_money 10k vs 5k | 小资金成交率 |
| A7 | 全池 37 vs 海外+商品常态 | 是否值得加行业池 |

---

## 20. 函数索引

| 模块 | 函数 | 过程 |
|------|------|------|
| 装饰器 | `time_monitor` | 物理耗时监控 |
| 初始化 | `initialize` | 参数/池/调度 |
| 日初 | `check_positions` | 清缓存、打持仓 |
| 行情 | `regime_check` | 走弱状态机 |
| 行情 | `get_active_etf_pool` | 动态池 |
| 行情 | `is_intraday_drawdown_enabled` | 分钟回撤开关 |
| 分钟 | `handle_data` | 分钟入口 |
| 分钟 | `intraday_drawdown_check` | 2% 日内止损 |
| 风控 | `profit_protection_check` | 11:00 独立检查 |
| 风控 | `check_profit_protection` | 盈利保护核心 |
| 数据 | `get_premium_rate` | 溢价率 |
| 动量 | `get_cached_rankings` | 排名缓存 |
| 动量 | `get_ranked_etfs` | 全池打分 |
| 动量 | `calculate_momentum_metrics` | 单只 7 层过滤 |
| 动量 | `get_annualized_returns` | 年化收益 |
| 动量 | `get_volume_ratio` | 放量比 |
| 选股 | `select_target_etfs_from_rankings` | 目标 4 层过滤 |
| 选股 | `check_intraday_drawdown_for_buy` | 买入前回撤 |
| 交易 | `etf_sell_trade` | 13:11 卖 |
| 交易 | `etf_buy_trade` | 13:12 买 |
| 交易 | `smart_order_target_value` | 下单 |
| 交易 | `check_defensive_etf_available` | 国债可用 |
| 报告 | `daily_summary_report` | 15:05 日报 |
| 工具 | `get_name` | 证券名称 |

---

## 21. 与 etf2.md / etf3 定位

| 策略 | 关系 |
|------|------|
| etf2 | etf2-1 的母版；池更小、无行业、指数监测不同 |
| etf3 | 更复杂三态+相关性；etf2-1 是「etf2 + 行业扩张」轻量版 |
| etf1 | 可借鉴 vol_scale、RSRS、离散度空仓 |
| etf4 | 低相关月频底仓，可与 etf2-1 卫星仓组合 |

---

## 22. 优化时建议关注的日志关键字

| 日志 | 含义 |
|------|------|
| `🔴 进入走弱期` | 池缩至 17 只 |
| `🟢 恢复正常期` | 池扩至 37 只 |
| `🚫 ... 溢价率` | 溢价过滤 |
| `🚫 ... 触发盈利保护` | 排名或候选排除 |
| `⚠️ 分钟级回撤触发` | 走弱期 2% 止损 |
| `🛡️ 无目标ETF，防御模式` | 切 511010 |
| `🚫 ... 禁止日内买回` | drawdown_selled_today 生效 |
| `🌊 ... 日内回撤状态，暂不买入` | 接飞刀过滤 |

建议回测时按上述关键字统计触发次数，定位主要换手来源后再动参数。
