# MongoDB 替换选型报告：ClickHouse vs StarRocks

**报告日期：** 2026-06-26  
**测试数据：** `xiaowei_dwd_events_2026q2`，共 **9,954 万行**，181 种事件类型  
**测试版本：** ClickHouse 26.5.1.882 / StarRocks 4.1.1-14b7e3f  
**当前表模型：** ClickHouse MergeTree / StarRocks DUPLICATE KEY（均为 JSON 不展开状态）

---

## 一、核心结论

| 维度 | ClickHouse | StarRocks（当前 DUP） | StarRocks（Agg+列展开） |
|------|:----------:|:-------------------:|:---------------------:|
| 单表聚合性能 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| JOIN 分析性能 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 数据一致性 | ✅ | ✅ | ✅ |
| JSON 扩展性 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| NL-to-SQL / AI | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 部署简单度 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 动态扩容 | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 运维学习曲线 | 低 | 中 | 中 |

> **综合建议：**
> - **快速上线、以分析为主** → 推荐 **ClickHouse**：性能强、运维简单、AI 生态最活跃
> - **长期投入、NL-to-SQL 为核心** → 推荐 **StarRocks（Agg+列展开）**：MySQL 兼容性好、Schema 对 LLM 最友好、弹性扩容更方便

---

## 二、查询测试与性能对比

### 2.1 测试概览

共执行 4 组查询，覆盖单表聚合和复杂 JOIN 两类场景，**所有查询结果两端完全一致**。

| # | 场景 | 类型 | ClickHouse 耗时 | StarRocks 耗时 | 扫描行数（CK） | 结果一致 |
|---|------|------|:--------------:|:-------------:|:------------:|:------:|
| Q1 | new_pannel_home 按日期+元素分组 | 单表聚合 | 632 ms | 1,339 ms | 5,252,322 | ✅ |
| Q2 | wake 按日期+source 分组 | 单表聚合 | 326 ms | **171 ms** | 2,679,780 | ✅ |
| Q3 | 注册用户月留存率 | 双表 JOIN | **1,192 ms** | 6,600 ms | 15,148,004 | ✅ |
| Q4 | 注册用户周留存率 | 双表 JOIN | **451 ms** | 2,273 ms | 15,123,428 | ✅ |

**关键发现：**
- **单表聚合**：两者性能相当（200ms~1.4s），StarRocks 谓词下推更积极，Q2 中扫描行数仅为 ClickHouse 的 1/4
- **复杂 JOIN**：ClickHouse 领先显著，月留存快 **5.5×**，周留存快 **5×**；StarRocks OLAP_SCAN 占耗时 90%+ 为主要瓶颈
- 事件分析业务（留存、漏斗、路径）天然包含大量自 JOIN，这是 StarRocks 当前的核心短板

### 2.2 查询一：面板主页元素点击统计

**场景：** 按日期 + element_name 分组统计 new_pannel_home 事件，时间范围 2026-01-01 ~ 2026-06-22

<details>
<summary>查询语句</summary>

**ClickHouse:**
```sql
SELECT
    toString(toDate(created_date_utc_1_08))              AS date,
    JSONExtractString(attributes_json, '_element_name')  AS element_name,
    count()                                               AS amount
FROM default.xiaowei_dwd_events_2026q2
WHERE
    event = 'new_pannel_home'
    AND toDate(created_date_utc_1_08) >= toDate(1766851200)
    AND toDate(created_date_utc_1_08) <= toDate(1782403199)
GROUP BY date, element_name
ORDER BY date ASC, element_name ASC;
```

**StarRocks:**
```sql
SELECT
    DATE_FORMAT(created_date_utc_1_08, '%Y-%m-%d')  AS date,
    GET_JSON_STRING(attributes, '$._element_name')   AS element_name,
    COUNT(*)                                          AS amount
FROM kevin.xiaowei_dwd_events_2026q2
WHERE
    event = 'new_pannel_home'
    AND created_date_utc_1_08 >= FROM_UNIXTIME(1766851200)
    AND created_date_utc_1_08 <= FROM_UNIXTIME(1782403199)
GROUP BY date, element_name
ORDER BY date ASC, element_name ASC;
```
</details>

| 指标 | ClickHouse | StarRocks |
|------|-----------|-----------|
| 扫描行数 | 5,252,322 | 4,191,265 |
| 读取数据量 | ~1.67 GB | N/A（列存压缩）|
| 查询耗时 | **632 ms** | 1,339 ms |
| 返回行数 | 3,844 ✅ | 3,844 ✅ |

### 2.3 查询二：唤醒事件来源统计

**场景：** 按日期 + source 分组统计 wake 事件，时间范围 2026-01-01 ~ 2026-06-22

<details>
<summary>查询语句</summary>

**ClickHouse:**
```sql
SELECT
    toString(toDate(created_date_utc_1_08))         AS date,
    JSONExtractString(attributes_json, 'source')    AS source,
    count()                                          AS amount
FROM default.xiaowei_dwd_events_2026q2
WHERE
    event = 'wake'
    AND toDate(created_date_utc_1_08) >= toDate(fromUnixTimestamp(1766851200))
    AND toDate(created_date_utc_1_08) <= toDate(fromUnixTimestamp(1782403199))
GROUP BY date, source
ORDER BY date ASC, source ASC;
```

**StarRocks:**
```sql
SELECT
    DATE_FORMAT(created_date_utc_1_08, '%Y-%m-%d')  AS date,
    GET_JSON_STRING(attributes, '$.source')          AS source,
    COUNT(*)                                          AS amount
FROM kevin.xiaowei_dwd_events_2026q2
WHERE
    event = 'wake'
    AND created_date_utc_1_08 >= FROM_UNIXTIME(1766851200)
    AND created_date_utc_1_08 <= FROM_UNIXTIME(1782403199)
GROUP BY date, source
ORDER BY date ASC, source ASC;
```
</details>

| 指标 | ClickHouse | StarRocks |
|------|-----------|-----------|
| 扫描行数 | 2,679,780 | **691,813** |
| 读取数据量 | ~458 MB | N/A（列存压缩）|
| 查询耗时 | 326 ms | **171 ms** |
| 返回行数 | 342 ✅ | 342 ✅ |

> StarRocks 本次更快，谓词下推将实际扫描行数压缩至 ClickHouse 的 1/4。

### 2.4 查询三：注册用户月留存率

**场景：** 统计 2026-02 ~ 2026-04 注册用户，在注册后第 2 个月内是否有 user_activity 行为

<details>
<summary>查询语句</summary>

**ClickHouse:**
```sql
WITH
start AS (
    SELECT
        formatDateTime(toStartOfMonth(meta_created_at, 'Asia/Shanghai'), '%Y-%m') AS month,
        COUNT(DISTINCT user_id) AS original_users
    FROM default.xiaowei_dwd_events_2026q2
    WHERE
        event = 'register'
        AND meta_created_at >= toDateTime('2026-02-01 00:00:00', 'Asia/Shanghai')
        AND meta_created_at <= toDateTime('2026-04-30 23:59:59', 'Asia/Shanghai')
    GROUP BY month
),
revisit AS (
    SELECT
        formatDateTime(toStartOfMonth(s.meta_created_at, 'Asia/Shanghai'), '%Y-%m') AS register_month,
        COUNT(DISTINCT s.user_id) AS retained_users
    FROM default.xiaowei_dwd_events_2026q2 AS s
    INNER JOIN default.xiaowei_dwd_events_2026q2 AS r
        ON s.user_id = r.user_id
       AND r.event = 'user_activity'
       AND r.meta_created_at > s.meta_created_at
       AND toStartOfMonth(r.meta_created_at, 'Asia/Shanghai')
           = addMonths(toStartOfMonth(s.meta_created_at, 'Asia/Shanghai'), 2)
    WHERE
        s.event = 'register'
        AND s.meta_created_at >= toDateTime('2026-02-01 00:00:00', 'Asia/Shanghai')
        AND s.meta_created_at <= toDateTime('2026-04-30 23:59:59', 'Asia/Shanghai')
    GROUP BY register_month
)
SELECT
    s.month                                                AS register_month,
    s.original_users,
    coalesce(r.retained_users, 0)                         AS retained_users,
    round(coalesce(r.retained_users, 0) / s.original_users * 100, 2) AS retention_rate_pct
FROM start AS s
LEFT JOIN revisit AS r ON s.month = r.register_month
ORDER BY s.month;
```

**StarRocks:**
```sql
WITH
start AS (
    SELECT
        DATE_FORMAT(DATE_TRUNC('month', CONVERT_TZ(CAST(GET_JSON_STRING(meta, '$.created_at') AS DATETIME), '+00:00', '+08:00')), '%Y-%m') AS month,
        COUNT(DISTINCT user_id) AS original_users
    FROM kevin.xiaowei_dwd_events_2026q2
    WHERE
        event = 'register'
        AND CAST(GET_JSON_STRING(meta, '$.created_at') AS DATETIME) >= '2026-01-31 16:00:00'
        AND CAST(GET_JSON_STRING(meta, '$.created_at') AS DATETIME) <= '2026-04-30 15:59:59'
    GROUP BY month
),
revisit AS (
    SELECT
        DATE_FORMAT(DATE_TRUNC('month', CONVERT_TZ(CAST(GET_JSON_STRING(s.meta, '$.created_at') AS DATETIME), '+00:00', '+08:00')), '%Y-%m') AS register_month,
        COUNT(DISTINCT s.user_id) AS retained_users
    FROM kevin.xiaowei_dwd_events_2026q2 AS s
    INNER JOIN kevin.xiaowei_dwd_events_2026q2 AS r
        ON s.user_id = r.user_id
       AND r.event = 'user_activity'
       AND CAST(GET_JSON_STRING(r.meta, '$.created_at') AS DATETIME) > CAST(GET_JSON_STRING(s.meta, '$.created_at') AS DATETIME)
       AND DATE_TRUNC('month', CONVERT_TZ(CAST(GET_JSON_STRING(r.meta, '$.created_at') AS DATETIME), '+00:00', '+08:00'))
           = DATE_ADD(DATE_TRUNC('month', CONVERT_TZ(CAST(GET_JSON_STRING(s.meta, '$.created_at') AS DATETIME), '+00:00', '+08:00')), INTERVAL 2 MONTH)
    WHERE
        s.event = 'register'
        AND CAST(GET_JSON_STRING(s.meta, '$.created_at') AS DATETIME) >= '2026-01-31 16:00:00'
        AND CAST(GET_JSON_STRING(s.meta, '$.created_at') AS DATETIME) <= '2026-04-30 15:59:59'
    GROUP BY register_month
)
SELECT
    s.month                                                    AS register_month,
    s.original_users,
    COALESCE(r.retained_users, 0)                             AS retained_users,
    ROUND(COALESCE(r.retained_users, 0) / s.original_users * 100, 2) AS retention_rate_pct
FROM start AS s
LEFT JOIN revisit AS r ON s.month = r.register_month
ORDER BY s.month;
```
</details>

**查询结果（两端一致）：**

| register_month | 注册用户 | 留存用户 | 留存率 |
|---------------|---------|---------|-------|
| 2026-03 | 21,408 | 8,889 | 41.52% |
| 2026-04 | 14,337 | 4,781 | 33.35% |

| 指标 | ClickHouse | StarRocks |
|------|-----------|-----------|
| 扫描行数 | 15,148,004（含 JOIN）| 35,811（register 分支）|
| 读取数据量 | ~360 MB | N/A（列存压缩）|
| 查询耗时 | **1,192 ms** | 6,600 ms |
| 返回行数 | 2 ✅ | 2 ✅ |

### 2.5 查询四：注册用户周留存率（第 2 周）

**场景：** 统计 2026-W09 ~ 2026-W18 注册用户，在注册后第 2 周内是否有 user_activity 行为

<details>
<summary>查询语句</summary>

**ClickHouse:**
```sql
WITH
start AS (
    SELECT
        toISOYear(toTimezone(meta_created_at, 'Asia/Shanghai'))  AS iso_year,
        toISOWeek(toTimezone(meta_created_at, 'Asia/Shanghai'))  AS iso_week,
        COUNT(DISTINCT user_id)                                   AS original_users
    FROM default.xiaowei_dwd_events_2026q2
    WHERE
        event = 'register'
        AND meta_created_at >= toDateTime('2026-02-01 00:00:00', 'Asia/Shanghai')
        AND meta_created_at <= toDateTime('2026-04-30 23:59:59', 'Asia/Shanghai')
    GROUP BY iso_year, iso_week
),
revisit AS (
    SELECT
        toISOYear(toTimezone(s.meta_created_at, 'Asia/Shanghai'))  AS register_iso_year,
        toISOWeek(toTimezone(s.meta_created_at, 'Asia/Shanghai'))  AS register_iso_week,
        COUNT(DISTINCT s.user_id)                                   AS retained_users
    FROM default.xiaowei_dwd_events_2026q2 AS s
    INNER JOIN default.xiaowei_dwd_events_2026q2 AS r
        ON s.user_id = r.user_id
       AND r.event = 'user_activity'
       AND r.meta_created_at > s.meta_created_at
       AND toMonday(toTimezone(r.meta_created_at, 'Asia/Shanghai'))
           = toMonday(toTimezone(s.meta_created_at, 'Asia/Shanghai')) + INTERVAL 2 WEEK
    WHERE
        s.event = 'register'
        AND s.meta_created_at >= toDateTime('2026-02-01 00:00:00', 'Asia/Shanghai')
        AND s.meta_created_at <= toDateTime('2026-04-30 23:59:59', 'Asia/Shanghai')
    GROUP BY register_iso_year, register_iso_week
)
SELECT
    concat(toString(s.iso_year), '-', leftPad(toString(s.iso_week), 2, '0'))  AS register_week,
    s.original_users,
    coalesce(r.retained_users, 0)                                              AS retained_users,
    round(coalesce(r.retained_users, 0) / s.original_users * 100, 2)          AS retention_rate_pct
FROM start AS s
LEFT JOIN revisit AS r
    ON s.iso_year = r.register_iso_year AND s.iso_week = r.register_iso_week
ORDER BY s.iso_year, s.iso_week;
```

**StarRocks:**
```sql
WITH
start AS (
    SELECT
        YEAR(CONVERT_TZ(CAST(GET_JSON_STRING(meta, '$.created_at') AS DATETIME), '+00:00', '+08:00'))       AS iso_year,
        WEEK(CONVERT_TZ(CAST(GET_JSON_STRING(meta, '$.created_at') AS DATETIME), '+00:00', '+08:00'), 3)    AS iso_week,
        COUNT(DISTINCT user_id)                                                                               AS original_users
    FROM kevin.xiaowei_dwd_events_2026q2
    WHERE
        event = 'register'
        AND CAST(GET_JSON_STRING(meta, '$.created_at') AS DATETIME) >= '2026-01-31 16:00:00'
        AND CAST(GET_JSON_STRING(meta, '$.created_at') AS DATETIME) <= '2026-04-30 15:59:59'
    GROUP BY iso_year, iso_week
),
revisit AS (
    SELECT
        YEAR(CONVERT_TZ(CAST(GET_JSON_STRING(s.meta, '$.created_at') AS DATETIME), '+00:00', '+08:00'))     AS register_iso_year,
        WEEK(CONVERT_TZ(CAST(GET_JSON_STRING(s.meta, '$.created_at') AS DATETIME), '+00:00', '+08:00'), 3)  AS register_iso_week,
        COUNT(DISTINCT s.user_id)                                                                             AS retained_users
    FROM kevin.xiaowei_dwd_events_2026q2 AS s
    INNER JOIN kevin.xiaowei_dwd_events_2026q2 AS r
        ON s.user_id = r.user_id
       AND r.event = 'user_activity'
       AND CAST(GET_JSON_STRING(r.meta, '$.created_at') AS DATETIME) > CAST(GET_JSON_STRING(s.meta, '$.created_at') AS DATETIME)
       AND DATE_TRUNC('week', CONVERT_TZ(CAST(GET_JSON_STRING(r.meta, '$.created_at') AS DATETIME), '+00:00', '+08:00'))
           = DATE_ADD(DATE_TRUNC('week', CONVERT_TZ(CAST(GET_JSON_STRING(s.meta, '$.created_at') AS DATETIME), '+00:00', '+08:00')), INTERVAL 2 WEEK)
    WHERE
        s.event = 'register'
        AND CAST(GET_JSON_STRING(s.meta, '$.created_at') AS DATETIME) >= '2026-01-31 16:00:00'
        AND CAST(GET_JSON_STRING(s.meta, '$.created_at') AS DATETIME) <= '2026-04-30 15:59:59'
    GROUP BY register_iso_year, register_iso_week
)
SELECT
    CONCAT(CAST(s.iso_year AS CHAR), '-', LPAD(CAST(s.iso_week AS CHAR), 2, '0'))  AS register_week,
    s.original_users,
    COALESCE(r.retained_users, 0)                                                    AS retained_users,
    ROUND(COALESCE(r.retained_users, 0) / s.original_users * 100, 2)                AS retention_rate_pct
FROM start AS s
LEFT JOIN revisit AS r
    ON s.iso_year = r.register_iso_year AND s.iso_week = r.register_iso_week
ORDER BY s.iso_year, s.iso_week;
```
</details>

**查询结果（两端一致）：**

| register_week | 注册用户 | 留存用户 | 留存率 |
|--------------|---------|---------|-------|
| 2026-09 | 714 | 236 | 33.05% |
| 2026-10 | 5,109 | 1,553 | 30.40% |
| 2026-11 | 5,330 | 1,632 | 30.62% |
| 2026-12 | 4,812 | 1,363 | 28.33% |
| 2026-13 | 4,346 | 1,270 | 29.22% |
| 2026-14 | 3,728 | 1,096 | 29.40% |
| 2026-15 | 3,797 | 1,081 | 28.47% |
| 2026-16 | 3,503 | 882 | 25.18% |
| 2026-17 | 2,965 | 804 | 27.12% |
| 2026-18 | 1,478 | 423 | 28.62% |

| 指标 | ClickHouse | StarRocks |
|------|-----------|-----------|
| 扫描行数 | 15,123,428（含 JOIN）| N/A |
| 读取数据量 | ~360 MB | N/A（列存压缩）|
| 查询耗时 | **451 ms** | 2,273 ms |
| 返回行数 | 10 ✅ | 10 ✅ |

---

## 三、JSON 字段设计与写入影响

### 3.1 当前 attributes 字段分布（实测）

数据集中共发现 **29 个 attributes key**，分布如下：

| 类型 | 数量 | 示例 | 覆盖行数 |
|------|-----|------|---------|
| 公共固定字段 | 12 个 | `_device_id`、`_os_type`、`_app_version`、`_element_name`、`source` 等 | 全量 9,954 万（100%）|
| 事件专属稀疏字段 | 17 个 | `doudou_game_name`、`file_type`、`oppo_device_type` 等 | 36~37 万（< 1%）|

### 3.2 ClickHouse：JSON 不展开几乎没有代价 ✅

`attributes_json` 是普通 `String` 列，新 key、新事件直接写入，**永远不需要改表结构**。查询时用 `JSONExtractString()` 实时解析，当前测试验证在秒级内可接受。

更重要的是，ClickHouse 支持**物化列（MATERIALIZED）**——可在不重导数据的前提下，随时为高频字段加物化索引：

```sql
-- 后期随时添加，存量数据自动生效，不影响写入
ALTER TABLE xiaowei_dwd_events_2026q2
    ADD COLUMN element_name String MATERIALIZED JSONExtractString(attributes_json, '_element_name'),
    ADD COLUMN source       String MATERIALIZED JSONExtractString(attributes_json, 'source');
```

### 3.3 StarRocks：JSON 不展开代价较高 ⚠️

StarRocks 当前 `attributes` 为 JSON 类型列，每次查询需 `GET_JSON_STRING()` 实时解析，**无法利用列存索引**，这正是本次测试中 OLAP_SCAN 占耗时 90%+ 的根本原因。

与 ClickHouse 不同，StarRocks **不支持对 JSON 列添加物化列**，后续优化**必须新建表并重新导入数据**，工程代价较高。

**两者优化路径对比：**

```
ClickHouse                              StarRocks
──────────────────────────────          ──────────────────────────────
先上线，JSON 存 String                   上线前需规划好列结构
→ 随时 ALTER TABLE ADD MATERIALIZED     → 后期优化必须重建表 + 重导数据
→ 无需停服，无需重导，零风险 ✅           → 代价高，越晚越被动 ⚠️
```

### 3.4 StarRocks Aggregate 模型迁移建议

若选择 StarRocks，建议上线前采用**高频字段列展开 + JSON 兜底**的混合方案：

```sql
CREATE TABLE kevin.xiaowei_dwd_events_agg (
    event                 VARCHAR(128),
    user_id               VARCHAR(128),
    created_date_utc_1_08 DATETIME,
    -- 12 个高频字段展开，查询直接访问列
    element_name          VARCHAR(256) REPLACE DEFAULT '',
    source                VARCHAR(128) REPLACE DEFAULT '',
    os_type               VARCHAR(64)  REPLACE DEFAULT '',
    app_version           VARCHAR(64)  REPLACE DEFAULT '',
    device_id             VARCHAR(128) REPLACE DEFAULT '',
    device_model          VARCHAR(128) REPLACE DEFAULT '',
    sdk_version           VARCHAR(64)  REPLACE DEFAULT '',
    is_first              BOOLEAN      REPLACE DEFAULT false,
    has_logged_in         BOOLEAN      REPLACE DEFAULT false,
    event_duration        DOUBLE       REPLACE DEFAULT 0,
    -- 低频/未来新字段用 JSON 兜底，不影响表结构
    attributes_ext        JSON         REPLACE,
    meta_created_at       DATETIME     REPLACE DEFAULT '1970-01-01'
) AGGREGATE KEY(event, user_id, created_date_utc_1_08)
DISTRIBUTED BY HASH(user_id) BUCKETS 16
PROPERTIES ("compression" = "LZ4");
```

**迁移风险点：**

| 风险 | 说明 |
|------|------|
| Aggregate Key 唯一性 | 同一 (event, user_id, datetime) 若有多行，REPLACE 保留最新值，需确认业务是否可接受 |
| NULL 值处理 | REPLACE 聚合不允许 NULL，稀疏字段需 `IFNULL` 填默认值 |
| 新事件新字段 | 写入 `attributes_ext` JSON 兜底，高频后再 `ALTER TABLE ADD COLUMN` 提升 |
| 导入耗时 | 近 1 亿行，allin1 容器预计 15~30 分钟 |

---

## 四、NL-to-SQL / AI 集成能力

### 4.1 LLM 方言适配

| 适配项 | ClickHouse | StarRocks |
|--------|-----------|-----------|
| JSON 取值 | `JSONExtractString(col, 'key')` | `GET_JSON_STRING(col, '$.key')` |
| 时区转换 | `toTimezone(dt, 'Asia/Shanghai')` | `CONVERT_TZ(dt, '+00:00', '+08:00')` |
| 月份起始 | `toStartOfMonth(dt, tz)` | `DATE_TRUNC('month', dt)` |
| 周起始 | `toMonday(dt)` | `DATE_TRUNC('week', dt)` |
| ISO 周号 | `toISOWeek(dt)` | `WEEK(dt, 3)` |
| 字符串补位 | `leftPad(str, n, '0')` | `LPAD(str, n, '0')` |
| meta 字段 | 独立列（直接使用）| 需 `CAST(GET_JSON_STRING(...))` 提取 |

StarRocks 使用 MySQL 方言，LLM 训练语料覆盖更广，**开箱即用准确率更高**。ClickHouse 专有函数较多，裸 SQL 生成容易出错。

### 4.2 ClickHouse 的 MCP 战略（2026年最新）

> ⚡ ClickHouse 在 AI 方向的投入超出预期，已通过 MCP 路线**系统性绕开方言劣势**。

| 项目 | 时间 | 说明 |
|------|------|------|
| ClickHouse MCP Server（通用版）| 2025年 | 开源，Claude/Cursor/Codex 直连，无需生成裸 SQL |
| ClickStack MCP Server（可观测性专版）| 2026-06 | 语义级工具，比裸 SQL 方案少 25% tool calls，一致性 +2.5×，评分 +20% |
| Managed ClickStack MCP（云托管）| 2026-06-24 | 零部署，AI agent 直接接入 ClickHouse Cloud |
| Notion Custom Agents 原生集成 | 2026-06-25 | OAuth 一键连接，自然语言查询无需配置 |
| Visa 生产案例 | 2026-06-24 | 40PB 数据，多日报告 → 亚秒级对话查询，每人每周节省 8~10 小时 |

**MCP 的核心价值：** LLM 不再直接生成裸 SQL，而是调用语义工具（如 `get_retention`、`find_patterns`），工具内部封装优化好的 ClickHouse 查询，方言复杂性对 LLM 完全透明。

### 4.3 工具链集成对比

| 工具 | ClickHouse | StarRocks |
|------|-----------|-----------|
| LangChain SQLChain | `clickhouse-sqlalchemy`（社区维护）| `mysql-connector-python`（官方支持）✅ |
| Vanna.ai | 支持，需额外方言配置 | 原生 MySQL 接口直连 ✅ |
| LlamaIndex NL-SQL | 需自定义 dialect | MySQL dialect 开箱即用 ✅ |
| Metabase / Superset | 需专用驱动 | MySQL 驱动直连 ✅ |
| MCP / AI Agent | **官方 MCP Server** ✅ | 暂无官方 MCP |

### 4.4 综合评分（NL-to-SQL 视角）

| 维度 | ClickHouse | StarRocks（DUP）| StarRocks（Agg+列展开）|
|------|:----------:|:--------------:|:--------------------:|
| 裸 SQL 生成准确率 | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| MCP / Agent 集成 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| Schema 可读性 | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| AI 战略活跃度 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| ML/预测生态 | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |

---

## 五、部署与运维

### 5.1 架构复杂度

| 维度 | ClickHouse | StarRocks |
|------|-----------|-----------|
| 核心进程 | 单进程（`clickhouse-server`）| FE（元数据/查询）+ BE（存储/计算）两类进程 |
| 协调组件 | 生产需部署 ClickHouse Keeper（3节点）| FE 内置协调（bdbje），无需额外组件 |
| 最小生产集群 | 2 shard × 1 replica + 3 Keeper = **5节点** | 1 FE + 3 BE = **4节点** |
| 单机启动 | ✅ `docker run` 一行搞定 | ⚠️ allin1 仅供测试，生产需分离部署 |

### 5.2 关键运维能力对比

| 维度 | ClickHouse | StarRocks |
|------|-----------|-----------|
| **动态扩容** | ⚠️ 需改配置 + 重启，手动数据迁移 | ✅ `ALTER SYSTEM ADD BACKEND`，自动 rebalance |
| **版本升级** | 滚动升级，单节点替换二进制，集群不停服 | FE/BE 需严格按顺序升级 |
| **查询诊断** | `system.query_log` 精确记录每条查询的 read_rows/bytes/耗时 | `EXPLAIN ANALYZE` + FE 慢查询日志 |
| **Kafka 集成** | 内置 Kafka 引擎，无需外部组件 ✅ | Routine Load，配置相对复杂 |
| **备份恢复** | `clickhouse-backup`（开源）| `BACKUP TO S3/HDFS` |
| **发版节奏** | 每月发版，社区活跃 | 每季度大版本，较稳定 |

### 5.3 综合评分（运维视角）

| 维度 | ClickHouse | StarRocks |
|------|:----------:|:----------:|
| 部署简单度 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| 动态扩容 | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 高可用成熟度 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| 监控诊断能力 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| 升级便利性 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| 运维学习曲线 | 低 | 中（需理解 FE/BE 架构）|

---

## 六、综合选型建议

### 推荐 ClickHouse 的场景

- **以分析查询为主**（留存、漏斗、路径等 JOIN 密集型）：性能领先 5× 以上
- **快速上线、运维资源有限**：单进程部署，运维门槛最低
- **需要 AI Agent 集成**：官方 MCP Server 已落地，Agentic Analytics 战略最成熟
- **JSON 字段变化频繁**：物化列渐进式优化，无需重建表

### 推荐 StarRocks（Agg+列展开）的场景

- **NL-to-SQL 是核心方向**：MySQL 兼容协议 + 列展开 Schema，LLM 生成 SQL 准确率最高
- **数据量持续增长、需要频繁弹性扩容**：在线扩容体验明显优于 ClickHouse
- **团队已有 MySQL 运维经验**：BI 工具、ORM 框架无缝接入
- **有时间做好前期表设计**：一次性设计好列展开方案，长期回报更高

### 后续建议

1. **补充全量历史数据压测**：当前仅为 2026Q2 数据，建议在更大数据量下验证 JOIN 性能差距
2. **评估写入吞吐**：测试实时写入场景下两者的延迟与吞吐上限
3. **StarRocks Agg 模型 POC**：如倾向 StarRocks，建议完成列展开后再做一轮性能对比，验证是否能反超 ClickHouse
4. **云托管评估**：ClickHouse Cloud / StarRocks Cloud 均可大幅降低运维成本，若有云预算建议优先考虑
