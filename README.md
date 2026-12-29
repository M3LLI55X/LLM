# LLM and agent study notes



## Notes

Each note follows the same pattern: term, definition, Python-style pseudocode. The code shows the idea and is not meant to run as is. A few entries marked *Correction* fix a point in the original article.

| Note | Topics |
|---|---|
| [Agent core](notes/01-agent-core.md) | Agent, Agent components, Tool, agent, workflow, Design patterns, CoT and ReAct, Choosing a pattern, Task decomposition, Hand-built vs. framework, Planning methods, Reflection |
| [Agent memory and context](notes/02-agent-memory-and-context.md) | Memory types, Storing memory, Memory compression, Context engineering, Session state, Compression threshold |
| [Multi-agent systems](notes/03-multi-agent.md) | Multi-agent system, Architectures, Collaboration and switching, Failure and conflict handling |
| [Agents in production](notes/04-agent-production.md) | Evaluation, Loops and oscillation, Latency and tracing, Task hallucination, Database security, Agent harness, Harness design, Self-evolution, Human confirmation, Execution variance |
| [RAG: basics and indexing](notes/05-rag-indexing.md) | RAG, Problems RAG solves, RAG vs. fine-tuning, Chunking, Preserving meaning, Embedding, Embedding generations, Vector database, Vector database in practice, Updating the knowledge base |
| [RAG: retrieval and quality](notes/06-rag-retrieval.md) | Online pipeline, Keyword vs. vector search, Query rewriting, Multi-route retrieval, Retrieval optimisation, RAG paradigms, Graph database, RAG hallucination, RAG evaluation, Hard parts of RAG, Knowledge conflict, RAG vs. long context, RAG vs. agentic file search |
| [Tool calling, MCP and Skills](notes/07-tools-mcp-skills.md) | Function calling, How models learn tools, Function-calling training, MCP, MCP components, MCP vs. function calling, When to use which, Reasoning models and tools, Agent Skill, MCP vs. Skill, Function calling, MCP, Skill, A2A, Tool routing, Tool reliability, CLI packaging, CLI vs. MCP, Execution sandbox, Skill loading |
| [Transport protocols and gateways](notes/08-transport-and-gateway.md) | MCP transports, SSE vs. WebSocket, WebRTC, LLM gateway |
| [LLM architecture](notes/09-llm-architecture.md) | LLM, Transformer, Attention variants, Position encoding, Tokenizer, Mixture of Experts |
| [LLM training](notes/10-llm-training.md) | Training stages, Scaling laws, Fine-tuning, LoRA, Post-training, DPO vs. PPO |
| [LLM inference and use](notes/11-llm-inference.md) | Decoding strategies, Temperature, top-k, top-p, KV cache and prompt caching, Quantization, Prompt engineering, Chain of Thought, Hallucination, Deployment frameworks, Model evaluation, Model selection, Long context |
| [LangChain and agent frameworks](notes/12-langchain.md) | Frameworks, Chain, Architecture, Building an agent, Tool registration, Memory, LangChain vs. LlamaIndex, LangChain4j, LangChain vs. LangGraph, LangGraph strengths, Version evolution, Deep Research |
| [AI-assisted coding](notes/13-ai-coding.md) | Modes of AI coding, Task specification, Code context, Code localization, Vibe coding vs. spec-driven, Task splitting, Generated code quality, Reviewing AI code, AI debugging, Test coverage, Coding context management, Stale code descriptions, Session handoff, Permission boundaries |

## Suggested order

1. **LLM basics:** LLM 1, 2, 5, 6, 13, 14, 18
2. **Agent foundations:** Agent 1–6
3. **Tools:** Tools 1, 4, 6, 9, 11, 17, 18
4. **Memory and context:** Agent 7–9, 12, 17, 18
5. **RAG:** RAG 1, 3, 4, 6, 11–14, 18
6. **Production agents:** Agent 19–26, 28; Tools 21
7. **Multi-agent:** Agent 10, 11, 16, 22; Tools 12

Read the LangChain and coding sections when you start building.


ref: (https://xiaolinnote.com/ai/).
