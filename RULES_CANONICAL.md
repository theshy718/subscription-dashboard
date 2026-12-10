# 看板口径 Canonical Rules

> 规则变更时：所有 builder 必须对照本文件重算并同步 `subscription-dashboard-site/`。
> 单一真相源优先：`_build/part1_load.py` 的 `is_weekly_onetime` / `resolve_product`。

## 1. 周价单次 / 收单（剥离出周续订）

**判定（OR）**：`VIP套餐编码` 含 `ONETIME`（忽略大小写）**或** 订单 `摘要` 含「充值」。

- **进**：周价单次 bucket / 存量路径「收单」/ 财务「周价单次」档
- **不进**：周续订 cohort、周订混合、周档单位经济路径、周续订链锚点（周价单次自有路径/档）

实现：`part1_load.is_weekly_onetime` → cohort / payback / finance / stock 共用。

## 2. $99.9 拆分

- 订单「订阅周期」`YEAR` → **单次 99.9**
- 「订阅周期」`MONTH` → **半年包 99.9**（对齐 PayerMax Plan Name `6 MONTH VIP`）
- 周期缺失：UID ∈ 6 MONTH VIP 集合 → 半年包；否则单次
- 单次含平台误标「续费」一律计单次（不进续费成功路径）

## 3. 存量客户（customers）

- 一行 = **UID + VIP 路径**
- 订阅状态 = MMC 订阅计划 ∩ PayerMax `txn_type`
- 订阅状态与 UID/卡号黑名单必须以覆盖**全部日期**的官方 PayerMax/MMC 导出为准（含每日更新）；不得只导近 30 天再与旧表 keep-last 合并而留下陈旧 Active；不得用「漏扣一个计费周期」来推断已过期。看板「已过期」对应官方计划状态 Expired / EXPIRED / 已失效。
- 「真实续订率」与原续费率同一公式（路径成功 n ÷ 够资格成熟首购 d），是否成熟仍用 首购日+7×(N−1)+1≤as_of；另按时间点剔除：周期起点 首购日+7×(N−1) 晚于该路径已过期时间或被拉黑时间（取较早者）的期数，分子和分母都不计入。已过期时间=该路径最后一次发起支付（成功或失败都算；PayerMax PAYMENT/MIP 为主、平台已支付/失败/待支付补缺口），仅当官方计划状态为已过期时使用，不以该时间反推状态。被拉黑时间=官方 UID 黑名单创建时间（effected）。原续费率表和数字不得改动。
  - `PAYMENT` → 收单
  - `MIP` + 有匹配计划 → 订阅（生效中/已过期等）
- 空白订阅路径不乱填；收单路径不得抄 UID 级「生效中」

## 3b. 单位经济 / 回本粒度

| 表 | 粒度 | 说明 |
|----|------|------|
| 财务·分档明细 `by_tier` | **订单笔** | 首购笔/续费笔/GMV；周价单次/99.9单次 first_n=全部已支付笔（续费=0） |
| 财务·首购档单位经济 `unit_econ_full` | **混合路径** | 订阅（周订/99.9半年包）= **UID+VIP套餐编码**（与存量同行）；**周价单次/收单 · 99.9单次 = 一笔一路径**（独立收单，路径数=笔数） |
| 回本·实际路径 | **同上混合路径** | 周价单次路径=97；99.9单次路径=249；分产品分行，末行再合并（周订混合 / 99.9合计 / 全体） |
| 续订·周订 cohort | 已按路径/套餐链 | 周价单次仍剥离，不进周订混合 |

错误口径（已废弃）：
1. 单位经济/回本按「用户最早一笔首购」定档 → 会把周价单次压成 ~40 人。
2. 周价单次/99.9单次按 UID+VIP 合并 → 会把独立收单合成一条（97→96、249→248）。


## 4. 财务 / 回本常数

- CAC = **$160**
- take 推荐：手续费+退款 **0.897** · 全成本 **0.853**（=当前官方账单窗实测取三位小数；后续随实测滚动，漂移即同步重算回本；公式不变）
- 存量净收益公式不变

## 5. 投流日界

- 美西（America/Los_Angeles）切日：2026-10-31及以前=西七区夏令（上海15:00），2026-11-01起=西八区冬令（上海16:00）；订单日报分档等既有规则保留

## 6. 订单源文件

- 一律 **自动选取** `/home/box/Downloads/orders-YYYY-MM-DD.csv` 中日期最新者
- 忽略 `orders-YYYY-MM-DD (1).csv` 这类副本
- Builder：`part1_load`、`rebuild_from_user_pack` / `refresh_overnight`、`build_stock_customers`

## Builders（必须遵守）

| Builder | 产出 |
|---------|------|
| `subscription-cohort/run_rebuild.py` | `index.html`（续订）+ `payback.html` |
| `finance-model/refresh_overnight.py` | `finance.html` + waterfall/summary |
| `finance-model/rebuild_from_user_pack.py` | 同上（对账包增量） |
| `customers/build_stock_customers.py` | `customers.html` + stock_customers.* |

规则或订单变更后：先跑上述 rebuild，再同步 `subscription-dashboard-site/` 打 tarball 推 Pages。
