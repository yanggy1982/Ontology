# Open Ontologies、Evonne 与模型推理血缘图

本文整理最近几轮问答，覆盖三件事：

1. [Open Ontologies](https://github.com/fabio-rovai/open-ontologies) 能做什么
2. Evonne 如何把 OWL 证明画成可交互图
3. 有哪些项目能显示模型推理过程的血缘图

前面已经整理过的内容见：

- [本体推理证据链](./本体推理证据链.md)
- [PostgreSQL 本体扩展](./PostgreSQL本体扩展.md)

---

# 一、Open Ontologies 能做什么

[Open Ontologies](https://github.com/fabio-rovai/open-ontologies) 是一个用 Rust 写的本体工程工具。它覆盖 **加载数据、推理、校验、解释、变更管理和可核验证书**。项目定位是：改生产本体之前先看影响，改完之后给审阅者一份不用信任推理机也能复核的证明。

引擎是 MIT 许可，发布成单个可执行文件，也可以当 MCP 服务器给 Claude / Cursor 调用。

## 能力一览

| 能力 | 具体做什么 |
|---|---|
| **OWL / RDFS 推理** | 物化推论。配置文件包括 `rdfs`、`owl-rl`、`owl-rl-ext`，以及 `owl-dl` |
| **可核验证书** | 推理后输出 `asserted.tsv` 和 `derivations.tsv`，用独立的 Lean 检查器复核每一步规则和前提 |
| **自定义规则** | 执行 SWRL、RIF Core 或 Horn 规则表；如果用了自定义规则，判定会标明“在所给规则下成立” |
| **证据链解释** | `onto_justify` 找出导致某结论或冲突的最小公理集；`onto_provenance` 给出推导来源 |
| **SHACL 校验** | 检查数据是否符合形状约束，并给出报告 |
| **可满足 / 不一致** | 能认证时给出有限模型或反驳；认证不了时会标明只是引擎自己的判断 |
| **生产变更** | 规划变更、评估影响范围和风险、锁定 IRI、应用、监控漂移、回滚 |
| **数据导入** | 把 CSV、JSON、XML、YAML、XLSX、Parquet、PostgreSQL、DuckDB 转成 RDF |
| **RAG 切片** | 检查检索出来的子图是否仍能推出原来的结论，而不只看覆盖率 |
| **本体对齐** | 核验 crosswalk / SSSOM 映射，证据不够时会把 `exactMatch` 降级 |
| **交给证明器** | 导出 TPTP、CLIF、SMT-LIB、LADR |
| **语义检索** | 带 embeddings 构建时可做文本 + Poincaré 双空间搜索 |

一个最小例子：

```turtle
ex:Espresso rdfs:subClassOf ex:Coffee .
ex:Coffee rdfs:subClassOf ex:Drink .
ex:myCup a ex:Espresso .
```

普通推理机能推出 `myCup` 是 `Drink`。Open Ontologies 还会留下推导证书，写明：

```text
rdfs9   myCup a Coffee     <- myCup a Espresso , Espresso subClassOf Coffee
rdfs11  Espresso subClassOf Drink  <- Espresso subClassOf Coffee , Coffee subClassOf Drink
rdfs9   myCup a Drink      <- myCup a Coffee , Coffee subClassOf Drink
```

之后任何人都可以离线运行检查器。如果有人把结论改成 `myCup a Beer`，检查器会拒绝，并指出是哪一行、哪条规则。

## 和证据链的关系

它和 Pellet justification 处在不同层：

- **Pellet / Openllet**：告诉你哪些公理导致了结论
- **Open Ontologies**：既能做 justification，也能给出逐步推导证书，并且证书可以被独立检查器复核

使用时要注意两点：

1. `derivations.tsv` 每条推论只记第一次走到的那条推导，适合做证书。真正问“哪些公理导致了这个结论”，要用 `onto_justify`。
2. 证书主要覆盖 `rdfs` / `owl-rl` / `owl-rl-ext`。`owl-dl` 走 tableau，不产出这种规则证书。

## 推理能力边界

它面向可审计的规则推理和工程变更，完整 OWL 2 DL 分类仍更适合 Pellet / HermiT / Openllet。

| 配置 | 能做什么 | 限制 |
|---|---|---|
| `rdfs` | 子类闭包、定义域/值域 | 规则很少 |
| `owl-rl` | 再加传递、对称、逆属性、`sameAs` 等 | 文档写明只用了部分 OWL 2 RL 规则 |
| `owl-rl-ext` | 再加存在/全称约束、交、并等 | 仍是规则推理 |
| `owl-dl` | SHIQ tableau：一致性、分类、ABox | 不支持 nominals；`owl:hasValue` 只是近似；数据类型范围会跳过 |

选型可以这样看：

- 要 **可审计的规则推理和证据链**，它很合适
- 要 **完整 OWL 2 DL 分类和解释**，用 Pellet / HermiT / Openllet

## 适合什么场景

比较适合：

- 学习和演示 RDFS / OWL RL 推理
- 给推理结果附上可复核证据链
- 把表格、数据库数据建成 RDF / 本体
- 用 SHACL 卡住脏数据
- 评估改一条公理会影响哪些结论
- 给 RAG 检查“取回来的切片还能不能推出原答案”
- 让 AI 助手通过 MCP 直接操作本体

更适合交给其他工具的工作：

- Protégé + Pellet 的完整 DL 建模
- pgRDF / pg_ripple 那种数据库内 SPARQL 存储
- Evonne 那种交互式证明树可视化

如果学习本体时关心“这条结论凭什么成立、改了之后会怎样”，这个项目值得试。

---

# 二、Evonne

**Evonne** 是一个开源的 Web 工具，专门把 OWL 本体推理的证据链画出来，并辅助调试本体。它来自德累斯顿工业大学，MIT 许可。

它和 Pellet / Protégé 给出的解释形态不同：

- Protégé + Pellet 通常给出一组 **justification**：哪些公理导致了结论
- Evonne 给出一棵可交互的 **proof**：这些公理经过哪些推理步骤，一步步推出结论

## 它能做什么

1. **解释一条推理结论**  
   例如解释为什么 `Student ⊑ Person`，或为什么某个类不可满足。

2. **可视化证明树**  
   节点颜色大致是：
   - 绿色：本体里原本就有的公理
   - 蓝色：推理得到的中间结论
   - 灰色：某一步推理规则
   - 紫色：最终结论

3. **高亮 justification**  
   点某个公理节点后，可以在本体视图里标出支撑它的最小公理集。

4. **计算 diagnoses**  
   如果某条结论不该成立，它可以算出最少要改哪些公理，用来修本体。

5. **交互浏览大证明**  
   可以展开、折叠、只看某一步，也可以切到线性布局或 Magic Mode，避免整棵树一次铺开。

6. **按已知术语压缩证明**  
   如果已经熟悉一部分术语，可以提供 signature，把这些部分收成 “Known”，只展开不熟的推理。

## 怎么用

创建项目时需要两样东西：

- 本体文件：`.owl` 或 `.xml`
- 推理机：**ELK** 或 **HermiT**

然后选择要证明的概念包含关系，以及证明生成方法，点 Explain。界面会同时给出：

- **Proof View**：证明树
- **Ontology View**：相关公理之间的依赖图

两种推理机的分工是：

| 推理机 | 适合 | 证明方式 |
|---|---|---|
| **ELK** | OWL 2 EL，大型分类本体 | 按 ELK 推理规则生成逐步证明 |
| **HermiT** | 更强的描述逻辑 | 先取 justification，再用 forgetting 等方法生成证明 |

Evonne 当前对接的是 ELK 和 HermiT。如果前面一直在用 Pellet，可以：

- 用 Pellet 看 justification
- 用 Evonne + ELK / HermiT 看同一结论的证明树

## 安装

Docker：

```bash
git clone https://github.com/imldresden/evonne.git
cd evonne
docker build . -t evonne
docker run -dp 3000:3000 evonne
```

然后打开 `http://localhost:3000`。

本地运行需要 Node.js 20+、Python、Java 16+：

```bash
npm install
npm start
```

官方资料：

- 文档：https://imldresden.github.io/evonne/
- 源码：https://github.com/imldresden/evonne
- 项目页：https://www.imld.de/en/research/research-projects/evonne/

## 适合什么场景

适合：

- 学习“这条 OWL 结论是怎么推出来的”
- 给别人讲解推理证据链
- 调试错误的子类关系或不可满足类
- 对比不同证明生成方法

更适合交给其他工具的工作：

- 用 Pellet 做完整 OWL 2 DL 推理服务
- 直接消费 PostgreSQL 里的 pgRDF / pg_ripple 结果
- 做生产系统里的大规模自动解释接口

---

# 三、模型推理过程的血缘图

有项目能显示模型推理过程的血缘图。先分清“血缘图”指哪一层，因为现有项目画的不是同一种图。

## 1. 大模型思维链 / 推理路径图

这类项目把模型输出的推理文本整理成流程图或树，适合看 CoT、ToT、自我修正。

| 项目 | 能显示什么 | 备注 |
|---|---|---|
| [ReasonGraph](https://github.com/ZongqianLi/ReasonGraph) | 把推理输出画成流程图，支持 CoT、ToT、Beam Search 等 | ACL 2025 Demo，有 [在线演示](https://huggingface.co/spaces/ZongqianLi/ReasonGraph) |
| [ReasoningLens](https://github.com/icip-cas/ReasoningLens) | 把很长的推理链变成可交互分层图，并标出回溯、验证、出错位置 | 基于 Open WebUI |
| [CoT2ToT](https://github.com/vale95ntino/cot2tot) | 把思维链转成有向图，可静态展示或动画播放 | `pip install cot2tot` |
| [ReasoningFlow](https://github.com/jinulee-v/reasoningflow-v0) | 把推理轨迹解析成 DAG，并可视化规划、反思、验证、回溯 | 偏研究 |
| [VISTA](https://github.com/grantzyr/vista-platform) | 多轮对话里自动生成推理依赖树 | 可做 what-if 分析 |
| [InteractiveKG](https://github.com/snudial/InteractiveKG) | 把 LLM 推理外化成可编辑知识图谱 | 人可以改节点和边 |

这类图回答的是：“模型表面上是按什么步骤想的”。  
它通常是对推理文本的结构化重建，反映的是生成文本里的步骤关系。

## 2. Agent 执行血缘图

如果关心的是一次回答里调用了哪些工具、检索了哪些文档、经过了哪些节点，这类更接近工程上的“血缘”。

| 项目 | 能显示什么 | 是否开源 |
|---|---|---|
| [Langfuse Agent Graphs](https://langfuse.com/docs/observability/features/agent-graphs) | 把 Agent 的 LLM 调用、工具调用、循环画成 DAG | 核心开源 |
| LangSmith | LangGraph 状态图、逐步执行、时间旅行调试 | 闭源 |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | 追踪检索、工具、生成各阶段 | 开源，偏时间线 |
| [tracegraph](https://github.com/memtomem/tracegraph) | 把 Agent trace 收成因果图，从失败往回追原因 | 开源 |
| [GraphTrace](https://github.com/vasantha-kumar-s/graphtrace) | 显示多跳检索路径，以及哪些证据真正被答案用到 | 开源 |

这类图回答的是：“这次答案经过了哪些步骤、用了哪些外部证据”。

## 3. 模型内部归因图

如果要的是更接近“模型内部怎么推出来的”，目前最接近血缘图的是归因图 / 电路追踪。

| 项目 | 能显示什么 |
|---|---|
| [circuit-tracer](https://github.com/decoderesearch/circuit-tracer) | 计算输入 token、内部特征、输出 logit 之间的归因关系 |
| [Neuronpedia Circuit Tracing](https://neuronpedia.org/graph) | 在线生成并交互浏览归因图 |

例如提示词是 `The capital of the state containing Dallas is`，图上可能看到近似路径：

```text
Dallas → Texas → capital → Austin
```

这比 CoT 文本更接近内部推理血缘。目前主要支持部分开源模型，比如 Gemma、Llama、Qwen 的部分规格，而且图是近似解释。

## 4. 如果指的是本体 / 知识图谱推理

前面聊过的工具也属于“推理血缘”，对象是本体和知识图谱：

- **Evonne**：OWL 证明树
- **Pellet / Openllet**：justification
- **pg_ripple**：`justify()` 证明树
- **Open Ontologies**：推导证书 + `onto_justify`

## 怎么选

1. **看大模型思维链怎么展开**：ReasonGraph、ReasoningLens
2. **看 Agent 一次运行用了哪些工具和文档**：Langfuse、Phoenix、tracegraph
3. **看模型内部特征如何影响输出**：circuit-tracer / Neuronpedia
4. **看 OWL 本体为什么推出某结论**：Evonne、Pellet

如果“模型”指大模型，可以先从 ReasonGraph 或 Langfuse 看起；如果要看内部血缘，再看 Neuronpedia 的归因图。
