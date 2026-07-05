# lisandu 策略说明

> 对应代码：`lisandu`  
> 来源：聚宽文章 [市场风格轮动：一个回撤可控、长期跑赢的大小盘轮动策略](https://www.joinquant.com/post/70164)（作者 量化学习实战笔记）  
> 基准：沪深300 `000300.XSHG`  
> 本版改动：修复前复权、可用资金、指数历史数据获取等若干实盘/回测兼容问题

---

## 1. 策略定位

### 1.1 一句话描述

在 **大盘价值（沪深300 白马）** 与 **小盘成长（中小板小市值）** 之间按月判断风格强弱并轮动；当 A 股大小盘均走弱时切换至 **跨境 ETF 避险**；辅以止损、涨停保护与「补跌」再平衡，控制回撤。

### 1.2 策略类型

| 维度 | 描述 |
|------|------|
| 方向 | 仅做多 |
| 标的 | A 股（大盘/小盘）+ 跨境 ETF |
| 持仓数 | 大盘模式约 **5 只**；小盘模式经流动性筛选后动态确定；ETF 模式 **5 只** |
| 风格切换 | 每月 1 日 9:00 计算 `g.singal` |
| 调仓频率 | 每周一 14:30 调仓；每日 14:00 风控 |
| 空仓 | 不主动空仓，但可全仓 ETF 或国债 ETF |
| 杠杆 | 无 |

---

## 2. 核心架构

```mermaid
flowchart TD
    A[每月1日 singal 风格信号] --> B{g.singal}
    B -->|big| C[White_Horse 大盘白马选股]
    B -->|small| D[SMALL 小盘成长选股]
    B -->|etf| E[foreign_ETF 跨境池]
    C --> F[每周一 monthly_adjustment 调仓]
    D --> F
    E --> F
    G[每日 9:05 prepare_stock_list] --> H[更新持仓 / 昨日涨停列表]
    I[每日 14:00 stop_loss] --> J[涨停打开卖出 / 8%止损 / 补跌买入]
    K[每周一 14:29 clear] --> L[卖出上周补跌仓位]
```

---

## 3. 每日 / 每周运行时间表

| 时间 | 频率 | 函数 | 作用 |
|------|------|------|------|
| 9:05 | 每日 | `prepare_stock_list` | 刷新 `g.hold_list`；识别昨日涨停持仓 `g.yesterday_HL_list` |
| 9:00 | 每月 1 日 | `singal` | 计算大小盘 10 日强弱 → 设定 `g.singal`（big / small / etf） |
| 14:00 | 每日 | `stop_loss` | 涨停打开卖出；亏损 ≥8% 止损；对剩余持仓「补跌」加仓 |
| 14:29 | 每周一 | `clear` | 清空 `g.bought_stocks` 中记录的补跌仓位 |
| 14:30 | 每周一 | `monthly_adjustment` | 按当前信号选股并调仓 |

---

## 4. 风格信号（`singal`）

### 4.1 样本构建

| 组别 | 指数 | 取样规则 | 数量 |
|------|------|----------|------|
| 大盘代表 B | `000300.XSHG` 沪深300 | 流通市值 **降序** 取前 | 20 只 |
| 小盘代表 S | `399101.XSHE` 中小板指 | 流通市值 **升序** 取前 | 30 只 |

两组均过滤：科创/创业/北交、ST、上市不足 375 天。

### 4.2 强弱计算

- 回溯 **N = 10** 个交易日收盘价（**前复权 `fq='pre'`**）
- 每只计算区间涨跌幅 `(close[-1]/close[0] - 1) × 100`
- 分别对 B、S 组取均值 → `B_mean`、`S_mean`

### 4.3 决策树

```
if B_mean > S_mean and B_mean > 0:
    if B_mean > 5%:
        g.singal = 'small'   # 大盘过热，切小盘
    else:
        g.singal = 'big'     # 大盘温和领先，持大盘
elif B_mean < S_mean and S_mean > 0:
    g.singal = 'small'       # 小盘更强
else:
    g.singal = 'etf'         # 大小盘均弱，切跨境 ETF
```

ETF 模式下从 `g.foreign_ETF` 中剔除上市不足 20 天的标的；若池为空则 fallback 至国债 ETF `511010.XSHG`。

---

## 5. 三种选股模式

### 5.1 大盘模式 — `White_Horse`

**市场温度**（`Market_temperature`）：基于沪深300近 220 日收盘价

```
market_height = (mean(close[-5:]) - min(close)) / (max(close) - min(close))
```

| 温度 | 条件 | 选股逻辑概要 |
|------|------|--------------|
| cold | `market_height < 0.20` | 低 PB(<1)、高现金流/利润比(>2)、ROA/PB 排序；偏深度价值 |
| warm | 中间态或 60 日振幅 >20% | PB<1、现金流/利润>1、盈利正增长；ROA/PB 排序 |
| hot | `market_height > 0.90` | 高 PB(>3)、高 ROA、净利同比>20%；偏质量成长 |

股票池：沪深300成分，排除创业/科创/北交/ST/涨跌停开盘/停牌。  
输出：`g.buy_stock_count + 1 = 6` 只（参数 `g.buy_stock_count=5`）。

### 5.2 小盘模式 — `SMALL`

两条并行选股路径合并：

**路径 1 — `get_stock_list`**

- 指数：`399101.XSHE`
- 总市值 5~30 亿，取最小 100 → 过滤后取 50

**路径 2 — `get_stock_list_2`**

- 同上市值区间
- 额外：归母净利润>0、净利润>0、营收>1 亿
- 股价 ≤ `g.highest`（50 元）或已在持仓

合并去重后取 `g.stock_num × 3 = 9` 只候选，再按市值升序、ROE/ROA 基本面排序。

**流动性过滤**：近 20 日每日成交额均 > 1000 万，才进入最终列表。

### 5.3 ETF 模式 — 跨境避险池

| 代码 | 常见名称 |
|------|----------|
| `518880.XSHG` | 黄金 ETF |
| `513030.XSHG` | 德国 DAX ETF |
| `513100.XSHG` | 纳指 100 ETF |
| `164824.XSHE` | 印度基金 LOF |
| `159866.XSHE` | 日经 ETF |

Fallback：`511010.XSHG` 国债 ETF。

---

## 6. 调仓逻辑（`monthly_adjustment`）

1. 按 `g.singal` 调用对应选股函数得到 `target_list`
2. 过滤：涨停不可买、跌停不可买、停牌
3. **卖出**：不在目标列表且 **非昨日涨停** 的持仓
4. **买入**：等额分配 `available_cash / (目标数 - 当前持仓数)`，直至目标数量

> 昨日涨停股在次日仍涨停时暂不调出，由 `stop_loss` 在 14:00 观察是否打开。

---

## 7. 风控模块

### 7.1 止损（`stop_loss`，每日 14:00）

| 规则 | 条件 | 动作 |
|------|------|------|
| 涨停保护 | 昨日涨停，今日 14:00 未封板 | 卖出 |
| 硬止损 | 现价 < 成本 × **0.92**（亏损 8%） | 卖出 |
| 补跌加仓 | 上述卖出 ≥1 只且仍有盈利持仓 | 对收益率最低的最多 3 只等额加仓 |

补跌买入记录于 `g.bought_stocks`，**每周一 14:29** 由 `clear` 全部卖出。

### 7.2 通用过滤器

| 函数 | 规则 |
|------|------|
| `filter_st_stock` | 排除 ST、*、退市 |
| `filter_kcbj_stock` | 排除创业(3)、科创(68)、北交(4/8) |
| `filter_new_stock` | 上市 ≥ 375 天 |
| `filter_limitup_stock` | 非持仓且已涨停 → 排除 |
| `filter_limitdown_stock` | 非持仓且已跌停 → 排除 |
| `filter_paused_stock` | 排除停牌 |

---

## 8. 全局参数

| 变量 | 默认值 | 含义 |
|------|--------|------|
| `g.stock_num` | 3 | 小盘候选倍数基数 |
| `g.buy_stock_count` | 5 | 大盘模式目标持仓数 |
| `g.highest` | 50 | 小盘路径 2 最高股价 |
| 止损线 | 成本 × 0.92 | 8% 止损 |
| 信号窗口 N | 10 日 | 大小盘强弱比较 |
| 大盘过热阈值 | B_mean > 5% | 触发切小盘 |
| 新股过滤 | 375 天 | 上市时长 |
| ETF 新股过滤 | 20 天 | ETF 上市时长 |

---

## 9. 交易成本与回测设置

```python
set_benchmark('000300.XSHG')
set_option('use_real_price', True)
set_option('avoid_future_data', True)
set_slippage(FixedSlippage(0))
# 佣金万三，卖出印花税千一，最低 5 元
```

---

## 10. 本版相对原文的修复点

| 位置 | 问题 | 修复 |
|------|------|------|
| `singal` | 未前复权，除权除息导致错误信号 | `get_price(..., fq='pre')` |
| `singal` | 停牌导致空列 | `dropna(axis=1)` |
| `monthly_adjustment` / `stop_loss` | 全仓时 `cash` 不足 | 改用 `available_cash` |
| `Market_temperature` | `attribute_history` 不适用于指数 | 改用 `get_price('000300.XSHG', ...)` |
| `stop_loss` | 补跌时持仓不足 3 只可能越界 | `buy_num = min(3, len(SS))` |

---

## 11. 策略特点与风险

### 11.1 优势

- **风格自适应**：大小盘轮动 + ETF 避险，覆盖多种市场环境
- **多层风控**：8% 止损、涨停保护、补跌有 weekly 清理机制
- **基本面约束**：大盘看 PB/现金流/ROA；小盘看盈利与流动性
- **市场温度**：大盘选股随牛熊切换价值/成长偏好

### 11.2 风险与局限

- **信号滞后**：10 日均值 + 月度信号，风格切换可能偏慢
- **小盘暴露**：小盘模式集中微盘股，波动与流动性风险高
- **补跌逻辑**：止损后追跌买入，震荡市可能放大损耗
- **命名混淆**：`monthly_adjustment` 实际 **每周一** 运行，与月度 `singal` 不同步
- **未使用函数**：`filter_roic`、`boll_filter`、`get_recent_limit_up_stock` 等保留但未接入主流程
- **ETF 等权**：ETF 模式下未做动量排序，五只等权持有

---

## 12. 函数索引

| 模块 | 函数 | 说明 |
|------|------|------|
| 初始化 | `initialize` | 参数、定时任务 |
| 信号 | `singal` | 大小盘/ETF 三态信号 |
| 选股 | `White_Horse` | 大盘白马（含温度） |
| 选股 | `SMALL` / `get_stock_list` / `get_stock_list_2` | 小盘成长 |
| 选股 | `Market_temperature` | 冷/温/热市场划分 |
| 调仓 | `monthly_adjustment` | weekly 调仓主逻辑 |
| 风控 | `stop_loss` | 止损 + 补跌 |
| 风控 | `clear` | 清理补跌仓 |
| 辅助 | `prepare_stock_list` | 日初持仓/涨停列表 |
| 辅助 | `fun_delNewShare` | ETF 新股过滤 |
| 交易 | `open_position` / `close_position` | 开平仓封装 |
| 过滤 | `filter_*` 系列 | ST/停牌/涨跌停/板块/新股 |

---

## 13. 与仓库内其他策略对比

| 对比项 | lisandu | etf1 / etf2 等 |
|--------|---------|----------------|
| 资产 | A 股 + 跨境 ETF | 纯 ETF |
| 核心逻辑 | 大小盘风格轮动 | 动量 + RSRS 等 |
| 换仓频率 | 信号月度、调仓周度 | 通常日度 |
| 持仓数 | 5~6 只 | 通常 1 只 |
| 止损 | 8% 硬止损 + 补跌 | 多为择时空仓 |
