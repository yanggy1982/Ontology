# PostgreSQL 本体扩展

PostgreSQL 做本体，核心不是“再装一个图数据库”，而是补上 **RDF / SPARQL / OWL / SHACL** 这套语义网能力。当前环境是 PostgreSQL 19，相关扩展大多不在官方默认源里。

## 真正面向本体的扩展

| 扩展 | 能做什么 | 和 PostgreSQL 19 的关系 |
|---|---|---|
| **pgRDF**（`pgrdf`） | 本地存 RDF，SPARQL 1.1 查询/更新，RDFS / OWL 2 RL 推理，SHACL 校验 | 源码支持 15–19；官方预编译包目前主要是 PG 18；Pigsty 有 PG 19 包 |
| **pg_ripple** | 更完整的知识图谱引擎：SPARQL 1.1、SHACL、RDFS、OWL 2 RL/EL/QL、Datalog 推理，还可和 `pgvector` 做混合检索 | 目前明确支持 **PostgreSQL 18**，19 尚未测试 |
| **rdf_fdw** | 用 SQL 查远程 SPARQL 端点，比如 Wikidata、DBpedia、外部三元组库 | Pigsty 有 PG 19 包；它是联邦查询，不是本地本体库 |
| **pg_liquid** | 用 Datalog 风格写类层次、子类闭包、本体断言 | Pigsty 有 PG 19 包；上游主要验证到 PG 18，项目还比较早 |

如果目标是“在 PostgreSQL 里落地 OWL 本体”，优先看 **pgRDF** 和 **pg_ripple**。

pgRDF 更贴近当前这套 PostgreSQL 19 环境，典型用法是：

```sql
CREATE EXTENSION pgrdf;

SELECT pgrdf.add_graph('http://example.org/onto');
SELECT pgrdf.parse_turtle(
  '@prefix owl: <http://www.w3.org/2002/07/owl#> .
   @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
   @prefix ex: <http://example.org/> .
   ex:Student rdfs:subClassOf ex:Person .
   ex:alice a ex:Student .',
  pgrdf.graph_id('http://example.org/onto')
);

SELECT * FROM pgrdf.sparql('
  PREFIX ex: <http://example.org/>
  SELECT ?s WHERE { ?s a ex:Person }
');
```

推理之后，`alice` 可以被识别为 `Person`，这就是本体推理，不只是普通图查询。

## 容易被当成“本体扩展”、其实不是的

| 扩展 | 实际定位 | 适不适合本体 |
|---|---|---|
| **Apache AGE** | 属性图 + Cypher | 适合知识图谱遍历，不直接支持 RDF / OWL / SPARQL / SHACL |
| **onesparse** | 把图变成稀疏矩阵做 PageRank、BFS | 图算法，不是本体推理 |
| **pgvector** | 向量检索 | 适合“本体概念 + 语义检索”，本身不做 OWL 推理 |
| **ltree** | 树形路径，如 `root.animal.mammal` | 已自带，适合简单分类树，表达不了完整本体 |

Apache AGE 在知识图谱项目里很常见，但它建模的是“节点-边-属性”，不是 OWL 的类、属性、公理体系。

## 不装扩展也能做，但能力有限

PostgreSQL 自带能力已经能支撑一部分本体工作：

- 递归 CTE：做子类闭包、祖先/后代查询
- `ltree`：存分类路径
- `JSONB`：存可变属性
- 普通三元组表：`subject, predicate, object`

这适合教学和小型分类体系。一旦需要 SPARQL、OWL 推理、SHACL 校验，还是要上专门扩展。

## 怎么选

按目标选就行：

1. **学本体、做 OWL/RDF/SPARQL**：优先 `pgrdf`
2. **要更强的 OWL 2 EL/QL、Datalog、SHACL 规则**：看 `pg_ripple`，但更适合单独起一套 PostgreSQL 18
3. **本体数据在外部 SPARQL 库**：用 `rdf_fdw`
4. **只要知识图谱遍历，不要求语义推理**：用 Apache AGE
5. **本体 + 大模型检索**：`pgrdf` / `pg_ripple` 再加 `pgvector`

结合当前这台 PostgreSQL 19，比较实际的组合是：

- `pgrdf`：本体存储、SPARQL、推理、校验
- `pgvector`：概念和文本的语义检索
- 需要对接 Wikidata 时再加 `rdf_fdw`
