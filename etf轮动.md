# etf轮动 策略说明

> 对应代码：`etf轮动`  
> 来源：聚宽文章 [简单清晰的5只ETF低频轮动策略，6年半回测年化35.8%](https://www.joinquant.com/post/74475)（作者 Yanghao123）  
> 融合参考：[质疑etf轮动，理解etf轮动，投资etf轮动](https://www.joinquant.com/post/60833)（作者 量化XXx，Yanghao123 微调品种与参数）  
> 基准：沪深300 `000300.XSHG`  
> 调仓频率：**日频**（07:00 更新行情缓存，09:30 交易）

---

## 1. 策略定位

### 1.1 一句话描述

在 **5 只跨资产 ETF** 固定池中，用 **25 日对数回归动量 × R²** 每日打分，持有得分最高 **1 只**；叠加 **4 日均价买入过滤** 与 **单日 4% 止损**，实现低频但日频检查的多资产轮动。

### 1.2 策略类型


| 维度   | 描述                     |
| ---- | ---------------------- |
| 方向   | 仅做多                    |
| 标的   | ETF（`type='fund'` 费率）  |
| 持仓数  | **1 只**（满仓单标）          |
| 换仓频率 | 每日 09:30 评估，动量切换或止损时换仓 |
| 空仓   | 允许（止损后若买入条件不满足可持币）     |
| 杠杆   | 无                      |


### 1.3 设计哲学

五类资产 **低相关、互补**：


| 资产角色  | ETF   | 典型强势阶段     |
| ----- | ----- | ---------- |
| 避险/商品 | 黄金    | 通胀、地缘、风险厌恶 |
| 海外成长  | 纳指100 | 全球科技牛、美元资产 |
| A 股成长 | 创业板50 | 中小盘、科技行情   |
| A 股中盘 | 中证500 | 经济复苏、周期反弹  |
| A 股价值 | 国信价值  | 高股息、蓝筹防御   |


动量强者恒强，每日只押注当前趋势最「干净」的一只。

---

## 2. ETF 池


| 代码            | 名称    | 属性               |
| ------------- | ----- | ---------------- |
| `518880.XSHG` | 黄金ETF | 大宗商品 / 避险        |
| `513100.XSHG` | 纳指100 | 海外权益             |
| `159949.XSHE` | 创业板50 | A 股成长 / 科技 / 中小盘 |
| `159922.XSHE` | 中证500 | A 股中大盘           |
| `512040.XSHG` | 国信价值  | 价值 / 股息          |


> 相较原帖可能替换过品种（如创业板100 → 创业板50、上证180 → 国信价值等），以代码中 `g.etf_pool` 为准。

---

## 3. 核心架构

```mermaid
flowchart TD
    A[07:00 update_etf_table] --> B[滚动更新100日收盘价缓存]
    C[09:30 trade] --> D[get_rank 25日动量×R²排序]
    D --> E[sel_etf = 得分第1]
    E --> F[evaluate_etf_worth 买卖过滤]
    F --> G{持有 vs 选中}
    G -->|换标的| H[卖出旧ETF → 买入新ETF]
    G -->|持有标的单日跌>4%| I[止损卖出]
    G -->|继续持有| J[不动]
    G -->|空仓且条件满足| K[恢复买入]
```



---

## 4. 每日运行时间表


| 时间    | 函数                 | 作用                                           |
| ----- | ------------------ | -------------------------------------------- |
| 07:00 | `update_etf_table` | 各 ETF 追加最新收盘价，维护 **100 日** 滚动窗口 `g.etf_info` |
| 09:30 | `trade`            | 动量排名 → 买卖过滤 → 调仓 / 止损                        |


> 动量计算在 `trade` 内通过 `attribute_history` 实时取 25 日数据；`g.etf_info` 仅服务于 `evaluate_etf_worth` 的价量判断。

---

## 5. 动量打分（`get_rank`）

参考聚宽社区经典做法：[基于年化收益和判定系数打分的动量因子轮动](https://www.joinquant.com/post/26142)

### 5.1 计算公式

对每只 ETF 取 `g.m_days = 25` 日收盘价：

```
y = ln(close)
x = 0, 1, ..., 24
slope, intercept = polyfit(x, y, 1)

年化收益 = exp(slope)^250 - 1

R² = 1 - Σ(y - ŷ)² / ((n-1) × Var(y))

得分 = 年化收益 × R²
```

### 5.2 指标含义


| 分量            | 含义                       |
| ------------- | ------------------------ |
| **年化收益（斜率）**  | 对数价格线性趋势强度，越大表示涨越快       |
| **R²（拟合优度）**  | 趋势是否「顺滑」；震荡上涨 R² 低，得分被压低 |
| **得分 = 二者乘积** | 既要涨得多，又要涨得稳，避免噪声假突破      |


### 5.3 排序与输出

- 按 `score` **降序**排列
- 返回 `rank_list`，`**rank_list[0]`** 为当日目标 ETF
- `record()` 记录五只 ETF 得分供回测图表展示

---

## 6. 买卖过滤（`evaluate_etf_worth`）

在动量排名第一的基础上，增加 **价格位置** 过滤，避免追高或接飞刀。

### 6.1 使用的价量指标

基于 `g.etf_info[etf]`（100 日收盘价序列）：


| 变量        | 计算           | 用途    |
| --------- | ------------ | ----- |
| `cur_p`   | 最新收盘价        | 当前价   |
| `cur2yes` | `cur_p / 昨收` | 单日涨跌幅 |
| `max10_p` | 近 10 日最高     | 短期高点  |
| `max_p`   | 100 日最高      | 长期高点  |
| `mean4`   | 近 4 日均价      | 短期均线  |


### 6.2 持有过滤（`is_hold=1`，评估当前持仓）

```python
if cur2yes <= 0.96:
    is_worth = 0   # 不值得持有 → 触发止损
else:
    is_worth = 1   # 继续持有
```

**规则**：相对昨收跌幅 **超过 4%**（`cur2yes ≤ 0.96`）→ 判定不值得持有，执行止损卖出。

> 注：`max10_p`、`max_p`、`cur2max` 等变量已计算并打印，但 **未参与** 持有/买入判定逻辑。

### 6.3 买入过滤（`is_hold=0`，评估目标 ETF）

```python
if cur_p >= mean4:
    is_worth = 1   # 允许买入
else:
    is_worth = 0   # 暂不买入（价格低于4日均）
```

**规则**：当前价 **不低于近 4 日均价** 才允许买入，避免动量第一但短期回调中接盘。

---

## 7. 交易逻辑（`trade`）

### 7.1 变量准备

```python
sel_etf  = get_rank(g.etf_pool)[0]      # 动量第一
hold_etf = hold_list[0] if 有持仓 else None  # 当前唯一持仓
sel_worth  = evaluate_etf_worth(sel_etf, 0)
hold_worth = evaluate_etf_worth(hold_etf, 1)
g.etf_pre = hold_etf   # 记录调仓前持仓，供买入分支判断
```

### 7.2 卖出规则


| 条件                      | 动作                                | 类型              |
| ----------------------- | --------------------------------- | --------------- |
| 有持仓 且 `sel_etf` 不在持仓中   | `order_target_value(hold_etf, 0)` | **动量换仓**        |
| 有持仓 且 `hold_worth == 0` | `order_target_value(hold_etf, 0)` | **止损**（单日跌 >4%） |
| 否则                      | 继续持有                              | —               |


```python
if hold_etf != None:
    g.etf_pre = hold_etf
    if sel_etf not in hold_list:
        order_target_value(hold_etf, 0)      # 换仓卖出
    elif hold_worth == 0:
        order_target_value(hold_etf, 0)      # 止损卖出
```

### 7.3 买入规则

```python
if sel_etf != g.etf_pre:
    order_target_value(sel_etf, available_cash)    # 换仓买入
elif len(hold_list)==0 and sel_etf==g.etf_pre and sel_worth==1:
    order_target_value(sel_etf, available_cash)    # 恢复买入
```


| 场景        | 行为                                     |
| --------- | -------------------------------------- |
| **换仓**    | 卖出旧标的后 `sel_etf ≠ g.etf_pre`，全仓买入新动量第一 |
| **恢复买入**  | 空仓、目标仍是昨持标的、且满足 4 日均线过滤 → 重新建仓         |
| **止损后不买** | 动量仍选原标的但 `sel_worth=0`（低于 4 日均）→ 持币等待  |


### 7.4 典型状态流转

```
场景A：持有黄金，动量切到纳指
  → 卖出黄金，g.etf_pre=黄金，sel=纳指≠黄金 → 买入纳指

场景B：持有纳指，动量仍纳指，单日跌5%
  → hold_worth=0 → 止损卖出，g.etf_pre=纳指，sel=纳指
  → sel==g.etf_pre 且 sel_worth 可能为0 → 不立即买回（持币）

场景C：场景B次日，纳指仍第一且价格回到4日均上
  → 空仓，sel==g.etf_pre，sel_worth=1 → 恢复买入
```

### 7.5 仓位管理

- **单标的满仓**：买入时使用 `available_cash` 全仓
- **无波动率缩放**、无分批建仓
- **无防御资产兜底**（空仓即持币， unlike etf2 的国债兜底）

---

## 8. 行情缓存（`initial_etf_info` / `update_etf_table`）

### 8.1 初始化

```python
g.etf_info = initial_etf_info(g.etf_pool, 100)
# 每只 ETF 存 100 个前复权收盘价
```

### 8.2 每日滚动

```python
g.etf_info[etf].append(今日收盘)
g.etf_info[etf].pop(0)   # 保持长度 100
```

07:00 更新确保 09:30 交易时 `evaluate_etf_worth` 用到较新价格（回测中 07:00 取到的通常是前一日或当日可得的最近收盘，取决于平台数据时点）。

---

## 9. 全局参数


| 变量           | 默认值       | 含义                     |
| ------------ | --------- | ---------------------- |
| `g.etf_pool` | 5 只 ETF   | 固定轮动池                  |
| `g.m_days`   | 25        | 动量回归窗口（日）              |
| `g.etf_info` | 100 日 × 5 | 收盘价滚动缓存                |
| `g.etf_pre`  | `None`    | 调仓前持仓，用于恢复买入判断         |
| 止损阈值         | 4%        | `cur2yes ≤ 0.96`       |
| 买入均线         | 4 日       | `cur_p >= mean4`       |
| 滑点           | 0.001     | `FixedSlippage(0.001)` |
| 佣金           | 万二        | 买卖各 0.02%，最低 5 元       |


---

## 10. 交易成本与回测设置

```python
set_benchmark('000300.XSHG')
set_option('use_real_price', True)
set_option('avoid_future_data', True)
set_slippage(FixedSlippage(0.001))
set_order_cost(
    OrderCost(
        open_tax=0, close_tax=0,
        open_commission=0.0002, close_commission=0.0002,
        close_today_commission=0, min_commission=5,
    ),
    type='fund',
)
```


| 项目   | 配置               |
| ---- | ---------------- |
| 印花税  | 0（ETF 基金账户）      |
| 佣金   | 万二               |
| 滑点   | 0.1% 固定          |
| 回测频率 | **日频即可**（无分钟级逻辑） |


---

## 11. 选股 / 择时决策树

```
5只ETF固定池
 └─ 25日 ln(close) 线性回归
      └─ score = 年化收益 × R²
           └─ 取得分第1 → sel_etf
                ├─ 持有标的：cur2yes > 0.96 ? 继续持有 : 止损
                ├─ sel_etf ≠ 当前持仓 → 换仓
                └─ 买入：cur_p ≥ 4日均 ? 允许 : 持币等待
```

---

## 12. 风险与局限


| 风险                | 说明                                                                    |
| ----------------- | --------------------------------------------------------------------- |
| **动量反转**          | 25 日动量在震荡市频繁切换，日频换仓累积交易成本                                             |
| **无离散度过滤**        | 五只得分接近时仍强行选第一，噪声大（etf1 有 0.1~15 过滤）                                   |
| **无 RSRS / 择时**   | 相比 etf1/etf2 缺少趋势结构确认，熊市也可能持有相对最强但仍下跌的 ETF                            |
| **4% 单日止损**       | 仅看相对昨收，ETF 波动大时可能频繁止损后踏空                                              |
| **4 日均买入过滤**      | 动量切换时若新标的短期回调，可能长期买不到而持币                                              |
| **单仓集中**          | 100% 一只 ETF，无分散、无 vol targeting                                       |
| **无防御资产**         | 空仓持币，无国债等低波替代（etf2 有 `511010` 兜底）                                     |
| **缓存与动量数据源不一致**   | `get_rank` 用 `attribute_history(25)`，`evaluate` 用 100 日自维护缓存，理论上可能不同步 |
| **print 格式**      | `%0f` 打印比例实为整数格式，调试输出精度不足                                             |
| `**record()` 取值** | `df.loc['518880.XSHG']` 返回 Series，`round(..., 2)` 可能不符合预期             |


### 设计亮点

- **逻辑清晰**：动量排名 + 两道价量过滤，代码仅 ~130 行
- **跨资产分散**：商品 / 海外 / A 股成长·价值，低相关轮动
- **R² 加权动量**：过滤「涨但震荡」的假趋势
- **止损 + 低吸过滤**：4% 日跌止损 + 4 日均不买高，控制追涨杀跌
- **成本配置完整**：滑点 + 佣金已设，回测相对可信

---

## 13. 函数索引


| 模块  | 函数                   | 说明               |
| --- | -------------------- | ---------------- |
| 初始化 | `initialize`         | 参数、ETF 池、定时任务、成本 |
| 缓存  | `initial_etf_info`   | 初始化 100 日收盘价列表   |
| 缓存  | `update_etf_table`   | 每日滚动更新收盘价        |
| 过滤  | `evaluate_etf_worth` | 持有/买入价量 Worth 判断 |
| 动量  | `get_rank`           | 25 日动量 × R² 排序   |
| 交易  | `trade`              | 每日调仓主逻辑          |


---

## 14. 与 etf1 / etf2 对比


| 对比项     | etf轮动     | etf1             | etf2         |
| ------- | --------- | ---------------- | ------------ |
| ETF 数量  | 5 只固定     | 5 只固定            | 30+ 只        |
| 动量窗口    | 25 日      | 25 日 + 200 日反转惩罚 | 25 日加权       |
| 持仓数     | 1         | 1                | 1            |
| 离散度过滤   | 无         | 有（0.1~15）        | 有            |
| RSRS 择时 | 无         | 有                | 无（改用 A 股走弱期） |
| 止损      | 4% 单日     | 无                | 盈利保护 + 日内回撤  |
| 买入过滤    | 4 日均      | RSRS 下轨          | 多层过滤         |
| 空仓兜底    | 持币        | 持币               | 10 年国债 ETF   |
| 波动率缩放   | 无         | 有（目标 20%）        | 无            |
| 交易时间    | 09:30     | 11:00~11:11      | 13:11~13:12  |
| 回测频率    | 日频        | 日频               | **分钟频**      |
| 代码复杂度   | 低（~130 行） | 中                | 高（900+ 行）    |


**etf轮动** 定位：**最简版五 ETF 日频动量轮动**，适合作为理解 ETF 轮动的入门模板；etf1/etf2 在其上叠加了更多风控与择时层。

---

## 15. 优化建议（供改造参考）

1. **离散度过滤**：借鉴 etf1，当五只得分极差 `< 0.1` 时空仓，减少无效换仓
2. **统一数据源**：`evaluate_etf_worth` 与 `get_rank` 共用同一套 `attribute_history` 或缓存
3. **长期反转惩罚**：etf1 的「短期得分 - 长期得分/6」降低追高
4. **防御兜底**：空仓时切入国债 ETF（参考 etf2 的 `511010`）
5. **修复 print**：`%0f` → `%.4f`，便于调试 `cur2yes` 等比例
6. **修复 record**：`round(df.loc[code, 'score'], 2)`
7. **换仓频率**：可改为 weekly/monthly 降低 turnover，更贴近原帖「低频」描述

---

## 16. 关键代码片段

### 16.1 动量得分

```python
slope, intercept = np.polyfit(x, y, 1)
annualized_returns = math.pow(math.exp(slope), 250) - 1
r_squared = 1 - (sum((y - (slope * x + intercept))**2) / ((len(y) - 1) * np.var(y, ddof=1)))
score = annualized_returns * r_squared
```

### 16.2 止损与买入过滤

```python
# 持有：单日跌超 4% 止损
if cur2yes <= 0.96:
    is_worth = 0

# 买入：需站在 4 日均线上方
if cur_p >= mean4:
    is_worth = 1
```

### 16.3 换仓与恢复买入

```python
if sel_etf != g.etf_pre:
    order_target_value(sel_etf, context.portfolio.available_cash)
elif len(hold_list)==0 and sel_etf==g.etf_pre and sel_worth==1:
    order_target_value(sel_etf, context.portfolio.available_cash)
```

