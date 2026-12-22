# PostgreSQL：GIS、数据分析与大模型插件

做 GIS、数据分析和大模型时，PostgreSQL 常用扩展可以按这三条线来选。当前环境是 PostgreSQL 19，`pgvector` 已经装好；PostGIS 等多数 GIS 扩展也能从当前软件源直接安装。

## GIS

核心是 **PostGIS**。真正做地图、坐标、空间关系，几乎都从它开始。

| 扩展 | 作用 | 当前环境能否直接装 |
|---|---|---|
| `postgis` | 点线面、坐标系、空间索引、距离/相交/缓冲区 | 可以，包名 `postgresql-19-postgis-3` |
| `postgis_raster` | 栅格，如遥感影像、DEM | 随 PostGIS 提供 |
| `postgis_topology` | 拓扑，适合路网、行政区划 | 随 PostGIS 提供 |
| `postgis_sfcgal` | 三维空间计算 | 随 PostGIS 提供 |
| `pgrouting` | 最短路径、路网分析 | 可以，需先有 PostGIS |
| `h3` | Uber H3 六边形网格索引 | 可以 |
| `mobilitydb` | 轨迹、移动对象 | 可以 |
| `pointcloud` | 激光雷达点云 | 可以 |
| `ogr_fdw` | 直接读 Shapefile、GeoJSON 等 GIS 文件 | 可以 |
| `earthdistance` + `cube` | 简单球面距离 | 已自带，能力远弱于 PostGIS |

启用示例：

```sql
CREATE EXTENSION postgis;
CREATE EXTENSION postgis_raster;
SELECT ST_Distance(
  ST_SetSRID(ST_MakePoint(116.40, 39.90), 4326)::geography,
  ST_SetSRID(ST_MakePoint(121.47, 31.23), 4326)::geography
);
```

只算“两点大概多远”，用 `earthdistance` 就够；要做围栏、相交、投影、热力图，用 PostGIS。

## 数据分析

PostgreSQL 本身就能做不少分析：窗口函数、`GROUP BY`、`JSONB`、物化视图。扩展主要是补三类能力：更快的分析引擎、时序/列存、跨源取数。

| 扩展 | 作用 | 说明 |
|---|---|---|
| `pg_stat_statements` | 看哪些 SQL 慢 | 已自带，分析前建议先开 |
| `tablefunc` | 交叉表、透视 | 已自带 |
| `pg_trgm` | 模糊匹配、相似度 | 已自带 |
| `pg_partman` | 大表按时间/范围分区 | 可安装 |
| `pg_cron` | 库内定时汇总、刷新物化视图 | 可安装 |
| `plpython3u` / `plr` | 在库内跑 Python / R | `plr` 可安装 |
| `postgres_fdw` / `file_fdw` | 查其他库、读 CSV | 已自带 |
| `pg_duckdb` | 把 DuckDB 嵌进 Postgres，加速聚合、窗口、读 Parquet | 当前源里没有，需换镜像或另装 |
| TimescaleDB | 时序超表、压缩、连续聚合 | 适合监控、IoT、日志 |
| Citus | 分片、列存，做分布式分析 | 单机数据量还不大时通常用不到 |
| `pg_clickhouse` | 把重分析推到 ClickHouse | 分析负载已经明显拖累业务库时再用 |

经验上可以这样选：

- 日常报表、百万级以内：原生 SQL + 分区 + 物化视图就够
- 经常扫大表做 `GROUP BY`、读 Parquet：优先看 `pg_duckdb`
- 数据带强时间轴：TimescaleDB
- 单机已经扛不住：再考虑 Citus 或外部分析引擎

`pg_duckdb` 会和业务查询抢同一台机器的 CPU/内存，更适合放在只读副本上。

## 大模型 / RAG

现在更稳妥的做法是：**向量检索放在数据库里，切分、embedding、生成放在应用层。**

| 扩展 | 作用 | 现状 |
|---|---|---|
| `pgvector` | `vector` 类型、余弦/L2 距离、HNSW / IVFFlat 索引 | 已安装 1.0.0，这是事实标准 |
| `pgvectorscale` | 在 pgvector 之上加 StreamingDiskANN，适合千万级以上向量 | 活跃，当前容器未装 |
| VectorChord | 另一套高性能向量索引 | 可作 pgvector 的替代/补充 |
| `pg_trgm` | 关键词检索，常和向量检索做混合搜索 | 已自带 |
| Apache AGE | 图查询，适合知识图谱 + RAG | 需另装 |
| `http` | 在 SQL 里调外部 embedding / LLM API | 可安装，生产里更常见的是应用层调用 |
| `plpython3u` | 库内跑自定义 Python 逻辑 | 官方镜像通常要另装 |

已经不太建议作为新项目依赖的：

- `pgai`：2026 年 2 月起不再维护
- PostgresML（`pgml`）：项目方已停止运营

现在就可以直接做向量检索：

```sql
CREATE TABLE docs (
  id bigserial PRIMARY KEY,
  content text,
  embedding vector(1536)
);

CREATE INDEX ON docs USING hnsw (embedding vector_cosine_ops);

SELECT id, content
FROM docs
ORDER BY embedding <=> '[...]'::vector
LIMIT 5;
```

混合检索通常是：`pg_trgm` 或全文检索先召回一批，再用 `pgvector` 按语义重排。

## 如果三条线一起做

比较常见的组合是：

1. **PostGIS**：空间数据
2. **pgvector**：语义检索
3. **pg_trgm**：关键词检索
4. **pg_stat_statements**：观察查询性能
5. 数据量上来后再加 **pg_duckdb** 或 **pgvectorscale**

当前容器已经具备第 2、3、4 项。
