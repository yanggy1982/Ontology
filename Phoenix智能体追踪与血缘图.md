# Phoenix：智能体追踪与血缘图

[Phoenix](https://github.com/Arize-ai/phoenix) 是 Arize 做的 AI 可观测与评估平台，用来追踪、查看和改进智能体运行过程。它可以本机或 Docker 自托管。

平台本身使用 **Elastic License 2.0**：可以免费给自己或公司内部使用，但不能把它再包装成对外托管服务。客户端和 OpenInference 采集库使用 Apache 2.0。

它和 ReasonGraph 看的不是同一层东西：

- **Phoenix** 记录一次 Agent 运行的执行血缘：模型调用、工具调用、检索、耗时、token
- **ReasonGraph** 画的是某一次模型输出里的思维链步骤

前面相关文档：

- [Open Ontologies、Evonne 与模型推理血缘图](./OpenOntologies-Evonne-模型推理血缘图.md)
- [本体推理证据链](./本体推理证据链.md)

---

## 它能做什么

1. **追踪一次 Agent 运行**  
   一条 trace 就是一次请求从开始到结束的完整路径。里面的 span 分别对应模型调用、工具调用、检索、embedding，以及业务代码。

2. **用 span 树看血缘**  
   打开一条 trace 后，Phoenix 会按嵌套关系展开执行过程，例如：

```text
AGENT  research-assistant
├── LLM     决定下一步
├── TOOL    search knowledge base
│   └── RETRIEVER  vector search
│       └── EMBEDDING  embed query
└── LLM     根据检索结果作答
```

点开某个 span，可以看到输入、输出、prompt、工具参数、检索文档、token 和延迟。

3. **看多智能体 / 图结构**  
   对 LangGraph、CrewAI、OpenAI Agents 这类框架，采集器会带上 `graph.node.id`、`graph.node.parent_id`。Phoenix 可以用这些信息展示节点关系和 handoff。日常排查时，最常用的仍是 span 树。

4. **按会话回看多轮对话**  
   同一轮对话的多条 trace 会归到一个 session，方便从头看到尾。

5. **评估和实验**  
   可以给线上 trace 打分，把失败样本收成数据集，再对比改 prompt 或改 Agent 前后的效果。

---

## 接到智能体框架

Phoenix 基于 OpenTelemetry。框架侧通常只要加对应的 OpenInference 采集器。

### LangChain / LangGraph

```python
from phoenix.otel import register
from openinference.instrumentation.langchain import LangChainInstrumentor

tracer_provider = register(
    project_name="my-agent",
    endpoint="http://localhost:6006/v1/traces",
)
LangChainInstrumentor().instrument(tracer_provider=tracer_provider)

agent.invoke({"messages": [{"role": "user", "content": "订单 1234 到哪了？"}]})
```

LangGraph 也走同一个 `LangChainInstrumentor`。

应用侧采集库：

```bash
pip install arize-phoenix-otel openinference-instrumentation-langchain
```

### AgentScope 1.x

AgentScope 1.x 自己就会发 OpenTelemetry trace，直接指到本机 Phoenix：

```python
import agentscope

agentscope.init(tracing_url="http://localhost:6006/v1/traces")
```

本机 `phoenix serve` 默认不需要 API key。

### AgentScope 2.0

AgentScope 2.0 不再使用 `agentscope.init(tracing_url=...)`。需要自己配置 OpenTelemetry，再给 Agent 加上 `TracingMiddleware`：

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

from agentscope.agent import Agent
from agentscope.middleware import TracingMiddleware

provider = TracerProvider()
provider.add_span_processor(
    BatchSpanProcessor(
        OTLPSpanExporter(endpoint="http://localhost:6006/v1/traces")
    )
)
trace.set_tracer_provider(provider)

agent = Agent(
    name="assistant",
    system_prompt="You are a helpful assistant.",
    model=model,
    toolkit=toolkit,
    middlewares=[TracingMiddleware()],
)
```

跑完后执行：

```python
provider.force_flush()
```

否则进程退出前，span 可能还在批量队列里。

---

## 本机怎么跑

先启动 Phoenix：

```bash
pip install arize-phoenix
phoenix serve
```

或者：

```bash
docker run -p 6006:6006 -p 4317:4317 arizephoenix/phoenix:latest
```

然后打开 [http://localhost:6006](http://localhost:6006)。

- UI 和 OTLP HTTP：`6006`
- OTLP gRPC：`4317`

跑一次 Agent 后，到 Phoenix 的 Traces 页打开对应记录，就能顺着 span 树看这次推理经过了哪些步骤。

---

## 如何画图并获取图

图不是接入后自动导出的一张图片。AgentScope 负责跑 Agent 并产出事件或 span，Phoenix 负责存轨迹和画图，API 负责把图背后的节点数据取回来。

### 三种查看入口

| 在哪里看 | 实际画出来的是什么 | 怎么获取 |
|---|---|---|
| AgentScope 2.0 Web UI | 对话流：thinking、tool call、tool result | 看页面，或订阅 `/sessions/{id}/stream` |
| Langfuse | Tree / Timeline / Graph | 页面上看，或用 Observations API 拉 JSON |
| Phoenix | span 树，必要时再看节点关系 | 页面上看，或用 Client / REST 拉 span |

AgentScope 自己的 Web UI 更像实时执行记录。要看可回放的血缘图，把轨迹送到 Phoenix 更合适。

### 在 Phoenix 界面上看图

1. 打开 http://localhost:6006
2. 进入项目的 **Traces**
3. 点开刚才那次运行
4. 展开 span 树

你会看到类似：

```text
agent reply
├── model call
├── tool: search
│   └── tool result
└── model call
```

点某个 span，能看到输入、输出、工具参数和耗时。

### 从 Phoenix 取回图的数据

界面上的图，底层是“节点 + 父子关系”。Phoenix 提供的是 span 数据，不是单独的 PNG 导出接口。通常先取 JSON 或 DataFrame，再自己画。

Python Client：

```python
from phoenix.client import Client

client = Client()
df = client.spans.get_spans_dataframe(project_name="default")

trace_df = df[df["context.trace_id"] == "<trace_id>"]
print(trace_df[["name", "span_kind", "parent_id", "start_time"]])
```

REST：

```bash
curl "http://localhost:6006/v1/projects/default/spans?trace_id=<trace_id>"
```

Phoenix 里用 `parent_id` 还原树：

```python
nodes = []
edges = []
for _, row in trace_df.iterrows():
    nodes.append({
        "id": row.name,
        "label": row["name"],
        "kind": row.get("span_kind"),
    })
    parent_id = row.get("parent_id")
    if parent_id:
        edges.append({"from": parent_id, "to": row.name})
```

### 从 AgentScope 自己取事件

如果暂时不接 Phoenix，可以直接收事件流：

```python
from agentscope.event import EventType
from agentscope.message import UserMsg

nodes = [{"id": "user", "label": "用户问题"}]
edges = []
last = "user"
thinking = []

async for event in agent.reply_stream(UserMsg(name="user", content="查订单 1234")):
    if event.type == EventType.THINKING_BLOCK_DELTA:
        thinking.append(event.delta)
    elif event.type == EventType.THINKING_BLOCK_END:
        node_id = f"think-{event.block_id}"
        nodes.append({"id": node_id, "label": "".join(thinking)[:80]})
        edges.append({"from": last, "to": node_id})
        last = node_id
        thinking = []
    elif event.type == EventType.TOOL_CALL_START:
        node_id = f"tool-{event.tool_call_id}"
        nodes.append({"id": node_id, "label": f"调用 {event.tool_call_name}"})
        edges.append({"from": last, "to": node_id})
        last = node_id
    elif event.type == EventType.TOOL_RESULT_END:
        node_id = f"result-{event.tool_call_id}"
        nodes.append({"id": node_id, "label": "工具结果"})
        edges.append({"from": last, "to": node_id})
        last = node_id
```

如果走的是 AgentScope Agent Service，同样的事件在：

```text
GET /sessions/{session_id}/stream
GET /sessions/{session_id}/messages
```

### 自己把图画出来

拿到 `nodes` 和 `edges` 后，可以生成 Mermaid：

```python
def to_mermaid(nodes, edges):
    lines = ["graph TD"]
    for node in nodes:
        label = str(node["label"]).replace('"', "'")
        lines.append(f'  {node["id"]}["{label}"]')
    for edge in edges:
        lines.append(f'  {edge["from"]} --> {edge["to"]}')
    return "\n".join(lines)

print(to_mermaid(nodes, edges))
```

输出会像这样：

```mermaid
graph TD
  user["用户问题"]
  think1["先判断要不要查订单"]
  tool1["调用 get_order"]
  result1["工具结果"]
  answer["最终回答"]
  user --> think1 --> tool1 --> result1 --> answer
```

把这段 Mermaid 放到支持 Mermaid 的 Markdown 或网页里，就能看到图。

---

## 适合什么场景

适合：

- 看 Agent 一次运行为什么这样回答
- 查是哪次工具调用、哪次检索出了问题
- 对比延迟、token、失败率
- 把失败样本留下来做评估
- 本地保存 span 树，再自己分析或画图

更适合交给其他工具的工作：

- ReasonGraph 那种思维链流程图
- Evonne 那种 OWL 证明树
- Neuronpedia 那种模型内部归因图

---

## 怎么选

1. **只想看这次 Agent 怎么跑的**：开 AgentScope Web UI
2. **想看可回放的血缘图**：接到 Phoenix，打开 Traces 页
3. **想本地保存 span 树，再自己分析**：用 `get_spans_dataframe()` 取回
4. **想把图嵌进自己的系统**：用 API 取出节点和父子关系，再生成 Mermaid 或前端图

---

## 官方资料

- 文档：https://arize.com/docs/phoenix
- 源码：https://github.com/Arize-ai/phoenix
- 启动说明：https://arize.com/docs/phoenix/get-started
- LangChain 接入：https://arize.com/docs/phoenix/integrations/python/langchain/langchain-tracing
- LangGraph 接入：https://arize.com/docs/phoenix/integrations/python/langgraph/langgraph-tracing
- 导出 span：https://arize.com/docs/phoenix/tracing/how-to-tracing/importing-and-exporting-traces/extract-data-from-spans
