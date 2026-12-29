# LLM and agent study notes

English study notes based on [Xiaolin's interview notes](https://xiaolinnote.com/ai/) (小林面试笔记), a Chinese blog on LLMs and agents. Credit for the original material goes to its author. The notes here are condensed summaries, not translations; follow the links for the full articles and diagrams.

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

## All articles

Titles are translated; the links go to the Chinese originals.

### Agent

1. [What is an agent, and how does it differ from an LLM?](https://xiaolinnote.com/ai/agent/1_whatisagent.html)
2. [Core components of an agent](https://xiaolinnote.com/ai/agent/2_components.html)
3. [Workflow vs. agent vs. tools](https://xiaolinnote.com/ai/agent/3_workflow_tools.html)
4. [Agent design patterns; agent vs. workflow](https://xiaolinnote.com/ai/agent/4_patterns.html)
5. [Reasoning modes and how ReAct works](https://xiaolinnote.com/ai/agent/5_react.html)
6. [ReAct vs. Plan-and-Execute vs. Reflection](https://xiaolinnote.com/ai/agent/6_three_patterns.html)
7. [Breaking down complex tasks](https://xiaolinnote.com/ai/agent/7_tasksplit.html)
8. [Agent memory and how to design it](https://xiaolinnote.com/ai/agent/8_memory.html)
9. [Short- and long-term memory: storage, granularity, use](https://xiaolinnote.com/ai/agent/9_memory_storage.html)
10. [What is a multi-agent system?](https://xiaolinnote.com/ai/agent/10_multiagent.html)
11. [Single-agent vs. multi-agent designs](https://xiaolinnote.com/ai/agent/11_single_multi.html)
12. [Memory compression methods](https://xiaolinnote.com/ai/agent/12_memcompress.html)
13. [Why hand-build an agent instead of using a framework?](https://xiaolinnote.com/ai/agent/13_handcode.html)
14. [Giving an LLM planning ability](https://xiaolinnote.com/ai/agent/14_planning.html)
15. [Reflection: why and how](https://xiaolinnote.com/ai/agent/15_reflection.html)
16. [Multi-agent collaboration and dynamic handoff](https://xiaolinnote.com/ai/agent/16_collab.html)
17. [Context engineering for agents](https://xiaolinnote.com/ai/agent/17_context_engineering.html)
18. [Multi-turn state, drift and resuming after interruption](https://xiaolinnote.com/ai/agent/18_session_state.html)
19. [Evaluating agents: test sets and metrics](https://xiaolinnote.com/ai/agent/19_evaluation.html)
20. [Oscillation, repeated calls and infinite loops](https://xiaolinnote.com/ai/agent/20_loop_stability.html)
21. [Using traces to fix latency in production](https://xiaolinnote.com/ai/agent/21_agent_latency_trace.html)
22. [Sub-agent timeouts, lost agents and conflicting edits](https://xiaolinnote.com/ai/agent/22_multi_agent_resilience.html)
23. [Task hallucination: claiming work that was never done](https://xiaolinnote.com/ai/agent/23_task_hallucination.html)
24. [Safe database access for agents](https://xiaolinnote.com/ai/agent/24_database_security.html)
25. [What is an agent harness?](https://xiaolinnote.com/ai/agent/25_harness.html)
26. [Designing a complete agent harness](https://xiaolinnote.com/ai/agent/26_harness_design.html)
27. [Self-evolving agents](https://xiaolinnote.com/ai/agent/27_self_evolution.html)
28. [When should an agent ask for human confirmation?](https://xiaolinnote.com/ai/agent/28_human_confirmation.html)
29. [Choosing a context compression threshold](https://xiaolinnote.com/ai/agent/29_context_compression_threshold.html)
30. [Why the same input gives different runs](https://xiaolinnote.com/ai/agent/30_execution_variance.html)

### RAG (retrieval-augmented generation)

1. [What is RAG? The full workflow](https://xiaolinnote.com/ai/rag/1_whatisrag.html)
2. [What problems does RAG solve?](https://xiaolinnote.com/ai/rag/2_rag_problems.html)
3. [RAG vs. fine-tuning](https://xiaolinnote.com/ai/rag/3_rag_vs_finetune.html)
4. [Document storage and chunking strategies](https://xiaolinnote.com/ai/rag/4_chunking.html)
5. [Avoiding chunks that cut meaning apart](https://xiaolinnote.com/ai/rag/5_semantic_cuts.html)
6. [What embeddings are; choosing and evaluating a model](https://xiaolinnote.com/ai/rag/6_embedding.html)
7. [Types of embedding algorithm](https://xiaolinnote.com/ai/rag/7_embedding_algos.html)
8. [Vector databases and how to choose one](https://xiaolinnote.com/ai/rag/8_vectordb.html)
9. [Vector databases in practice: scale and bottlenecks](https://xiaolinnote.com/ai/rag/9_vectordb_practice.html)
10. [What happens when a query arrives](https://xiaolinnote.com/ai/rag/10_online_workflow.html)
11. [Vector vs. keyword search](https://xiaolinnote.com/ai/rag/11_retrieval_types.html)
12. [Query rewriting](https://xiaolinnote.com/ai/rag/12_query_rewrite.html)
13. [Multi-route retrieval](https://xiaolinnote.com/ai/rag/13_multi_retrieval.html)
14. [Retrieval optimisation strategies](https://xiaolinnote.com/ai/rag/14_retrieval_opt.html)
15. [Advanced RAG paradigms](https://xiaolinnote.com/ai/rag/15_advanced_paradigms.html)
16. [When to add a graph database](https://xiaolinnote.com/ai/rag/16_graph_db.html)
17. [Reducing hallucination in RAG](https://xiaolinnote.com/ai/rag/17_hallucination.html)
18. [Measuring RAG quality](https://xiaolinnote.com/ai/rag/18_evaluation.html)
19. [Keeping the knowledge base up to date](https://xiaolinnote.com/ai/rag/19_dynamic_update.html)
20. [The hardest parts of real-world RAG](https://xiaolinnote.com/ai/rag/20_hardest_parts.html)
21. [When sources disagree, which should RAG trust?](https://xiaolinnote.com/ai/rag/21_knowledge_conflict.html)
22. [Why RAG still matters with long context windows](https://xiaolinnote.com/ai/rag/22_rag_long_context.html)
23. [RAG vs. agent-driven file search](https://xiaolinnote.com/ai/rag/23_rag_vs_file_search.html)

### Tool calling and protocols

1. [What is function calling?](https://xiaolinnote.com/ai/tools/1_function_calling.html)
2. [How LLMs learn to use tools](https://xiaolinnote.com/ai/tools/2_llm_tool_learning.html)
3. [How function calling is trained](https://xiaolinnote.com/ai/tools/3_fc_training.html)
4. [What is MCP?](https://xiaolinnote.com/ai/tools/4_what_is_mcp.html)
5. [The parts of MCP](https://xiaolinnote.com/ai/tools/5_mcp_components.html)
6. [MCP vs. function calling](https://xiaolinnote.com/ai/tools/6_mcp_vs_fc.html)
7. [When to use function calling and when MCP](https://xiaolinnote.com/ai/tools/7_fc_vs_mcp_usage.html)
8. [Why some reasoning models do not support MCP](https://xiaolinnote.com/ai/tools/8_reasoning_no_mcp.html)
9. [What is a Skill?](https://xiaolinnote.com/ai/tools/9_skill.html)
10. [MCP vs. Agent Skills](https://xiaolinnote.com/ai/tools/10_mcp_vs_skill.html)
11. [Function calling vs. Skills vs. MCP](https://xiaolinnote.com/ai/tools/11_fc_skill_mcp.html)
12. [The A2A protocol, and A2A vs. MCP](https://xiaolinnote.com/ai/tools/12_a2a_protocol.html)
13. [MCP transports](https://xiaolinnote.com/ai/tools/13_mcp_transport.html)
14. [WebSocket vs. SSE](https://xiaolinnote.com/ai/tools/14_sse_vs_websocket.html)
15. [WebRTC vs. WebSocket for AI conversation](https://xiaolinnote.com/ai/tools/15_webrtc_vs_ws.html)
16. [LLM gateways](https://xiaolinnote.com/ai/tools/16_llm_gateway.html)
17. [Tool routing with many tools](https://xiaolinnote.com/ai/tools/17_tool_routing.html)
18. [Handling bad arguments, timeouts and tool failures](https://xiaolinnote.com/ai/tools/18_tool_reliability.html)
19. [Why package agent tools as a CLI?](https://xiaolinnote.com/ai/tools/19_cli_packaging.html)
20. [CLI vs. MCP](https://xiaolinnote.com/ai/tools/20_cli_vs_mcp.html)
21. [Designing a code execution sandbox](https://xiaolinnote.com/ai/tools/21_execution_sandbox.html)
22. [How Skills are loaded](https://xiaolinnote.com/ai/tools/22_skill_loading.html)

### LLM engineering

1. [What is an LLM? Compared with traditional NLP](https://xiaolinnote.com/ai/llm/what_is_llm.html)
2. [Transformer basics: encoder and decoder](https://xiaolinnote.com/ai/llm/transformer_architecture.html)
3. [Attention variants: MHA, MQA, GQA, Flash Attention](https://xiaolinnote.com/ai/llm/mha_mqa_gqa_flash_attention.html)
4. [Position encoding: sin/cos, RoPE, ALiBi](https://xiaolinnote.com/ai/llm/position_encoding.html)
5. [Tokenizers](https://xiaolinnote.com/ai/llm/tokenizer.html)
6. [How LLMs are trained](https://xiaolinnote.com/ai/llm/llm_training.html)
7. [Scaling laws and emergent abilities](https://xiaolinnote.com/ai/llm/scaling_law_emergence.html)
8. [Fine-tuning methods](https://xiaolinnote.com/ai/llm/finetuning.html)
9. [LoRA](https://xiaolinnote.com/ai/llm/lora.html)
10. [Post-training: RLHF, DPO, GRPO, rejection sampling](https://xiaolinnote.com/ai/llm/post_training.html)
11. [DPO vs. PPO](https://xiaolinnote.com/ai/llm/dpo_vs_ppo.html)
12. [Decoding: greedy, beam search, sampling](https://xiaolinnote.com/ai/llm/decoding_strategies.html)
13. [Temperature, top-p and top-k](https://xiaolinnote.com/ai/llm/temperature_top_p_top_k.html)
14. [KV cache and prompt caching](https://xiaolinnote.com/ai/llm/kv_cache_prompt_caching.html)
15. [Quantization: INT8, INT4, AWQ, GPTQ](https://xiaolinnote.com/ai/llm/quantization.html)
16. [Prompt engineering](https://xiaolinnote.com/ai/llm/prompt_engineering.html)
17. [Chain of Thought: benefits and limits](https://xiaolinnote.com/ai/llm/cot.html)
18. [Why LLMs hallucinate, and how to reduce it](https://xiaolinnote.com/ai/llm/hallucination.html)
19. [Mixture of Experts](https://xiaolinnote.com/ai/llm/moe.html)
20. [Deployment: vLLM, TGI, llama.cpp, SGLang](https://xiaolinnote.com/ai/llm/deployment_frameworks.html)
21. [Evaluation metrics](https://xiaolinnote.com/ai/llm/evaluation_metrics.html)
22. [Comparing and choosing models](https://xiaolinnote.com/ai/llm/model_selection.html)
23. [Long context and "lost in the middle"](https://xiaolinnote.com/ai/llm/23_long_context_lost_middle.html)

### LangChain and frameworks

1. [Overview of agent frameworks](https://xiaolinnote.com/ai/langchain/agent_frameworks.html)
2. [Chains in LangChain](https://xiaolinnote.com/ai/langchain/chain.html)
3. [LangChain architecture](https://xiaolinnote.com/ai/langchain/langchain_architecture.html)
4. [Building an agent with LangChain](https://xiaolinnote.com/ai/langchain/build_agent.html)
5. [Registering tools](https://xiaolinnote.com/ai/langchain/tool_registration.html)
6. [Short- and long-term memory in LangChain](https://xiaolinnote.com/ai/langchain/memory.html)
7. [LangChain vs. LlamaIndex](https://xiaolinnote.com/ai/langchain/langchain_vs_llamaindex.html)
8. [What LangChain4j solves](https://xiaolinnote.com/ai/langchain/langchain4j.html)
9. [LangChain vs. LangGraph](https://xiaolinnote.com/ai/langchain/langchain_vs_langgraph.html)
10. [Advantages of LangGraph](https://xiaolinnote.com/ai/langchain/langgraph_advantages.html)
11. [Major LangChain version changes](https://xiaolinnote.com/ai/langchain/version_evolution.html)
12. [How Deep Research works](https://xiaolinnote.com/ai/langchain/deep_research.html)

### AI-assisted coding

1. [Completion vs. chat vs. agent coding](https://xiaolinnote.com/ai/coding/ai_programming_modes.html)
2. [Describing requirements, constraints and acceptance criteria](https://xiaolinnote.com/ai/coding/task_specification.html)
3. [What code context to provide](https://xiaolinnote.com/ai/coding/code_context.html)
4. [How coding agents find relevant code](https://xiaolinnote.com/ai/coding/code_localization.html)
5. [Vibe coding vs. spec-driven development](https://xiaolinnote.com/ai/coding/vibe_coding_vs_spec_driven.html)
6. [Splitting complex development work](https://xiaolinnote.com/ai/coding/task_decomposition.html)
7. [Ensuring the quality of generated code](https://xiaolinnote.com/ai/coding/generated_code_quality.html)
8. [Reviewing plausible but wrong AI code](https://xiaolinnote.com/ai/coding/ai_code_review.html)
9. [Debugging with errors, logs and tests](https://xiaolinnote.com/ai/coding/ai_debugging.html)
10. [Making generated tests cover key scenarios](https://xiaolinnote.com/ai/coding/generated_test_coverage.html)
11. [Keeping key information in long contexts](https://xiaolinnote.com/ai/coding/context_management.html)
12. [Avoiding outdated code descriptions](https://xiaolinnote.com/ai/coding/stale_code_description.html)
13. [Continuing work across sessions](https://xiaolinnote.com/ai/coding/session_handoff.html)
14. [Permissions and risk control](https://xiaolinnote.com/ai/coding/permission_boundaries.html)
