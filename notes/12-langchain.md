# LangChain and agent frameworks

The code here is simplified. Check the current library docs for exact imports and signatures.

## Frameworks

[Source](https://xiaolinnote.com/ai/langchain/agent_frameworks.html)

- **LangChain**: general building blocks for LLM apps and agents.
- **LangGraph**: stateful workflow graphs with loops, pauses and recovery.
- **LlamaIndex**: data loading, indexing and retrieval.
- **OpenAI Agents SDK**: lightweight agents, mainly for OpenAI models.
- **CrewAI**: role-based multi-agent teams.

```python
framework = {
    "standard tool agent": "LangChain",
    "complex stateful flow": "LangGraph",
    "document-heavy RAG": "LlamaIndex",
}[main_difficulty]
```

## Chain

[Source](https://xiaolinnote.com/ai/langchain/chain.html)

- **Chain**: fixed steps where each output feeds the next.
- **Runnable**: LangChain's common interface (`invoke`, `batch`, `stream`).
- **LCEL**: syntax that joins Runnables with `|`.

```python
chain = prompt | model | parser
answer = chain.invoke({"question": "What is RAG?"})
both = RunnableParallel(summary=summary_chain, keywords=keyword_chain)
```

## Architecture

[Source](https://xiaolinnote.com/ai/langchain/langchain_architecture.html)

- **langchain-core**: shared interfaces for messages, models, tools and Runnables.
- **Integration package**: an adapter for one provider.
- **State**: data that changes during a run.
- **Context**: trusted data fixed for one run, such as the user ID.
- **Store**: data kept across conversations.
- **Middleware**: code that runs around model or tool calls.

```python
layers = ["create_agent + middleware", "LangGraph runtime",
          "langchain-core", "provider integrations"]
```

## Building an agent

[Source](https://xiaolinnote.com/ai/langchain/build_agent.html)

- **create_agent**: LangChain's high-level agent constructor.
- **Structured output**: a final answer that follows a schema.

```python
agent = create_agent(
    model=model,
    tools=[search_orders],
    system_prompt="Help with orders only.",
    response_format=OrderAnswer,
    middleware=[retry, human_approval],
    checkpointer=checkpointer,
)
agent.invoke({"messages": [user_message]}, config={"configurable": {"thread_id": "t1"}})
```

## Tool registration

[Source](https://xiaolinnote.com/ai/langchain/tool_registration.html)

- **@tool**: turns a function into a tool. The usual choice.
- **StructuredTool**: builds a tool at run time.
- **BaseTool**: a class for full customisation.
- **ToolRuntime**: injects trusted data that the model must not fill in.

```python
@tool
def get_order(order_id: str, runtime: ToolRuntime) -> dict:
    """Get one order by ID."""
    user_id = runtime.context.user_id        # trusted, hidden from the model
    return db.find(order_id, owner=user_id)
```

## Memory

[Source](https://xiaolinnote.com/ai/langchain/memory.html)

- **Short-term**: State + `thread_id` + Checkpointer.
- **Long-term**: `namespace` + `key` + Store.
- **Checkpointer**: saves snapshots of one conversation thread.
- **Trim / delete / summarise**: hide from this call / remove permanently / replace with a summary.

```python
config = {"configurable": {"thread_id": "t1"}}          # short-term
store.put(("user_42", "preferences"), "language", {"value": "en"})   # long-term
store.get(("user_42", "preferences"), "language")
```

## LangChain vs. LlamaIndex

[Source](https://xiaolinnote.com/ai/langchain/langchain_vs_llamaindex.html)

- **LangChain**: focused on assembling agents and tools.
- **LlamaIndex**: focused on data and retrieval quality.

```python
@tool
def search_docs(query: str) -> str:
    """Search internal documents."""
    return str(llama_index_engine.query(query))    # data layer

agent = create_agent(model, tools=[search_docs])   # agent layer
```

## LangChain4j

[Source](https://xiaolinnote.com/ai/langchain/langchain4j.html)

- **LangChain4j**: an independent LLM framework for Java, not an official port.
- **AI Services**: declare an interface; the framework implements the LLM calls.

```python
class Assistant(Protocol):               # Python analogy of a Java interface
    def chat(self, message: str) -> str: ...

assistant = AiServices.create(Assistant, model, tools, memory)
```

## LangChain vs. LangGraph

[Source](https://xiaolinnote.com/ai/langchain/langchain_vs_langgraph.html)

- **LangChain**: high level. The agent loop is ready-made.
- **LangGraph**: low level. You define nodes, edges and state. LangChain agents run on it.
- **Node / Edge**: a processing step / the path to the next step.

```python
graph = StateGraph(State)
graph.add_node("draft", draft)
graph.add_node("review", review)
graph.add_edge(START, "draft")
graph.add_edge("draft", "review")
graph.add_conditional_edges("review", lambda s: END if s["ok"] else "draft")
app = graph.compile(checkpointer=checkpointer)
```

## LangGraph strengths

[Source](https://xiaolinnote.com/ai/langchain/langgraph_advantages.html)

- **Durable execution**: continue after a crash from saved progress.
- **Interrupt**: pause a node for human input.
- **Reducer**: the rule for merging updates to one state field.
- **Time travel**: replay or branch from an old checkpoint.
- **Subgraph**: a graph used as a node.

```python
class State(TypedDict):
    findings: Annotated[list, operator.add]    # reducer: append

def approve(state):
    decision = interrupt("Approve this payment?")
    return {"approved": decision}

app.invoke(Command(resume=True), config)       # continue after the pause
```

## Version evolution

[Source](https://xiaolinnote.com/ai/langchain/version_evolution.html)

- **Main changes**: split core from integrations → Runnable/LCEL → LangGraph runtime → v1 `create_agent` with middleware.
- **langchain-classic**: the package for old Chain APIs.

```python
old = LLMChain(llm=model, prompt=prompt)     # legacy
new = prompt | model                         # fixed flow
new_agent = create_agent(model, tools)       # model-driven flow
```

## Deep Research

[Source](https://xiaolinnote.com/ai/langchain/deep_research.html)

- **Deep Research**: an agent design for open questions that need many sources.
- **Research brief**: the clarified goal and scope.
- **Supervisor**: splits the topic and checks for gaps.
- **Researcher**: searches one subtopic in its own context.

```python
def deep_research(question):
    brief = clarify(question)
    evidence, topics = [], split(brief)
    while topics and budget.ok():
        evidence += parallel(*[researcher(t) for t in topics])
        topics = find_gaps(brief, evidence)
    return write_report(brief, evidence, citations=True)
```
