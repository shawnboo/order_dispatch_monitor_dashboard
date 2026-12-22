# 统计口径

- 订单数：ordno 去重。
- 订单行数：ordno 与 shortl62 拼接的 order_line_key 去重，不是 SQL 原始行数。
- OrderProfile：唯一订单行数 / 唯一订单数，保留两位小数，空数据为 0。
- Single OLS：订单仅一个唯一订单行；Multi OLS：多个唯一订单行。
- FlatPack：Python 对 mha 做大写及 24PF/26PF 提取，再按订单行聚合；同一行任一记录匹配即为 FlatPack 行。
- 纯 FlatPack：所有订单行均为 FlatPack；混合：部分为 FlatPack；非 FlatPack：没有 FlatPack 行。
- 同一订单跨多个货物属性时可能进入多个货物分类，分类订单数不可直接相加解释为唯一总订单数。
- 状态映射：0 Cancelled、1 Received、2 Released、4 Being Picked、6 Reported Back、7 Packed、9 Delivered、22 Planned。
- 订单类型：11 Truck 顾客订单、12 Parcel 顾客订单；其他值保留原始编号。
- 来源：idvalue 前缀 549/DTC、618/TMALL、1228/JD、1365/DY；其余 STO。

## 日期范围
SQL 用数据库 sysdate + 8/24 的日期，包含前 13 天、当日、次日，共最多 15 个日期；仅返回有数据日期。
界面虽写“历史14天”，趋势接口实际没有排除次日。不要将其解释为严格的过去14个自然日。
Python 今日/次日标签基于 UTC+8；数据库 sysdate 的服务器时区需核对。
总趋势在分类筛选前计算；分类趋势支持四个维度，同维度多值为或，跨维度为且。
趋势筛选独立于指定日期看板筛选，不支持状态维度筛选。
SQL 排除 ordstat=0；WHERE 的 c.roletype 条件会排除关联方缺失的记录。
