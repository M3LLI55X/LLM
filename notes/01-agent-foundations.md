# Agent foundations: English study notes

Condensed from articles 1–6 of the [Agent section of Xiaolin's interview notes](https://xiaolinnote.com/ai/agent/agent_info.html) (Chinese). These are summaries in my own words, not a translation. Boxes marked **Check** are additions that are not in the original: places where the article is imprecise or incomplete.

Sources: [1](https://xiaolinnote.com/ai/agent/1_whatisagent.html) · [2](https://xiaolinnote.com/ai/agent/2_components.html) · [3](https://xiaolinnote.com/ai/agent/3_workflow_tools.html) · [4](https://xiaolinnote.com/ai/agent/4_patterns.html) · [5](https://xiaolinnote.com/ai/agent/5_react.html) · [6](https://xiaolinnote.com/ai/agent/6_three_patterns.html)

## 1. What is an agent?

**An agent is a system that pursues a goal through an autonomous loop: perceive → plan → act → perceive again.** Tool calling is only one part of it.

A bare LLM has three limits, and an agent adds something for each:

| Limit of a bare LLM | What the agent adds |
|---|---|
| Knowledge stops at the training cutoff | Tools that fetch live data |
| It only produces text and cannot act | Tools that send, write or execute |
| It keeps no state between calls | Short-term and long-term memory |

The last ingredient is **self-correction**. When a search finds nothing or an API returns an error, the agent reads the result and tries another way. A fixed script does not.

**The model decides; your code executes.** The model outputs a tool name and arguments. Your program runs the tool and passes the result back.

**Why agents took off recently:** models became good enough at multi-step reasoning, function calling gave tool requests a structured format, and the surrounding ecosystem (frameworks, vector databases, APIs) matured.

**Two protocols to tell apart:**

- **MCP** (Model Context Protocol, Anthropic, 2024) connects an agent to *tools*. It turns M agents × N tools worth of custom adapters into one shared standard. Its roles are host (the app), client (the connection) and server (exposes the capabilities).
- **A2A** (Agent2Agent, Google, 2025) connects an agent to *other agents*. Each one publishes an Agent Card describing what it can do.

## 2. The four components

| Component | Job | Company analogy |
|---|---|---|
| LLM | Understands and decides | The boss |
| Tools | Act on the outside world | Contractors |
| Memory | Keeps state | The archive |
| Planning | Splits a goal into steps | The project manager |

### LLM

- The **system prompt** sets role, limits and output format. It is your most direct control over behaviour.
- Choose a model on reasoning ability, reliability of tool calls, context window, latency and cost.
- A common split is a strong model for planning and key decisions, and a small one for classification or extraction.

### Tools

A tool definition is a name, a description and a parameter schema. It contains no execution logic. Four design rules:

1. **One job per tool.**
2. **Precise descriptions.** "Query data" is too vague. "Query the internal sales database, filterable by date and product category" tells the model when to use it.
3. **Readable errors.** "`city` must not be empty" lets the model fix its call. "Error 400" does not.
4. **Few parameters**, with defaults where possible.

### Memory

- **Short-term** memory is the context window: the state of the current task. When it fills up, you summarise older steps or keep only a sliding window. Both lose information.
- **Long-term** memory lives outside the context, often in a vector database, and is retrieved when relevant. It can be *semantic* (facts), *episodic* (past events) or *procedural* (how to do something).
- Storing everything creates noisy retrieval, so score importance before saving.
- **Memory decay** ranks old items lower: `score = semantic similarity × time decay`. Decay quickly for customer support, slowly for legal records.

### Planning

- **CoT** (Chain of Thought) follows one line of reasoning.
- **ToT** (Tree of Thoughts) explores several branches and keeps the best, at a higher cost.
- **Plan-and-Execute** and **ReAct** are the two main ways to organise the work (sections 4–5).

> **Check:** The article describes MCP *tools* as operations that change the outside world. Tools can also be read-only, such as a search. The clearer distinction is who controls them: the model chooses tools, the application supplies resources, and the user picks prompts.

## 3. Tools vs. agent vs. workflow

Ask one question: **who decides what happens next?**

| | Tool | Agent | Workflow |
|---|---|---|---|
| Who decides | Nobody; it only executes | The LLM, at run time | The developer, in code |
| Predictability | High | Low | High |
| Flexibility | Does one thing | High | Low |
| Debugging | Easy | Hard | Easy |
| Best for | One capability | Tasks with an unknown path | Stable business processes |

They nest inside one another, so you rarely choose just one. A workflow is *not* "several agents chained together": its nodes can be plain LLM calls, tools or agents.

**Agentic workflow** is the usual production choice: a fixed skeleton in code, with an agent only at the nodes that need judgement. Start with the simplest workflow and upgrade a node when fixed logic stops being enough.

**Every agent loop needs stop conditions**, normally several at once:

- the model says it is finished
- maximum number of steps
- token budget
- timeout

Log each step too, because the same input can take a different path next time.

**Five workflow patterns** (from Anthropic's engineering guidance):

| Pattern | Idea |
|---|---|
| Prompt chaining | Each step's output feeds the next |
| Routing | Classify the input, then send it to the right branch |
| Parallelization | Run independent subtasks together, then merge |
| Orchestrator–workers | A central LLM splits up the work and delegates it |
| Evaluator–optimizer | One LLM generates, another critiques, and they repeat |

> **Check:** The article's sample agent loop runs only the first tool call in each response. Models can request several at once, so real code must run all of them and return a result for each.

## 4. From CoT to ReAct

**CoT** makes the model write out intermediate steps. Each written step becomes context for the next, much like doing arithmetic on paper. *Zero-shot* CoT adds an instruction such as "think step by step"; *few-shot* CoT shows worked examples, which is more consistent but uses more tokens. On its own, CoT cannot fetch facts.

**ReAct** (Reasoning + Acting) mixes reasoning with tool use:

```text
Thought:      I need Apple's market cap first
Action:       search("Apple market cap")
Observation:  ...result inserted by your code...
Thought:      Now I need Google's
...
Final Answer: ...
```

Reasoning gives the actions direction, and observations give the reasoning facts.

**The model does not loop by itself.** Each call produces one next step, and your code drives the cycle:

```python
def react(question, tools, max_steps=10):
    history = [question]
    for _ in range(max_steps):
        step = llm(history)                 # one Thought + Action
        if step.is_final:
            return step.answer
        history.append(step)
        history.append(run_tool(step, tools))  # the Observation
    return "Stopped: step limit reached"
```

The original version parsed `Action:` lines out of text. Modern models return structured tool calls, which is more reliable, but the loop is the same.

**Two weaknesses:**

- **Drift:** with no overall plan, the agent follows interesting side results and forgets the goal.
- **Error propagation:** a wrong early observation is trusted by every later step.

> **Check:** The article credits CoT, including the "think step by step" phrase, to Wei et al. (2022). That paper introduced *few-shot* CoT; the zero-shot phrase comes from Kojima et al. (2022).

## 5. ReAct vs. Plan-and-Execute vs. Reflection

| | ReAct | Plan-and-Execute | Reflection |
|---|---|---|---|
| Idea | Decide one step at a time | Plan everything, then execute | Generate → evaluate → improve |
| Solves | Uncertain, changing situations | Drift on long tasks | Poor output quality |
| Weakness | Drifts | Rigid; a bad plan is costly | Extra calls and latency |
| Use for | Search, Q&A, exploration | Reports, multi-step research | Code, legal or formal documents |

**Reflection is an add-on.** It sits on top of either of the others and does not replace them. Cap it at about 2–3 rounds.

Two upgrades:

- **Dynamic replanning:** after each step, check whether the remaining plan still makes sense and rewrite it if not. This fixes rigidity at the cost of extra calls.
- **Reflexion:** as well as retrying, the agent writes down *why* it failed and carries that lesson into the next attempt, like a notebook of past mistakes. On the HumanEval coding benchmark, the reported result for GPT-4 rose from about 80% to 91%. Code suits this well because tests give clear feedback.

**Cost.** The article's illustration, for 5 steps of about 2,000 tokens each:

- ReAct resends its full history: 2k + 4k + 6k + 8k + 10k = **30k** input tokens.
- Plan-and-Execute passes summaries: 3k plan + 7.5k steps + 4k final = **14.5k**.
- Reflection adds roughly 30–100% on top.

Plan-and-Execute can also use a strong model to plan and a cheap one to execute. The article claims this saves 70–90%, but gives no source.

> **Check:** The article calls ReAct's growth "linear". Each *call* grows linearly, but the *total* grows roughly with the square of the number of steps, so 10 steps cost about 110k tokens, not 60k. Prompt caching can cut the price of the repeated history a lot. The Plan-and-Execute figure also assumes one call per step, and it rises if each step runs its own ReAct loop.

**How to choose:**

1. Simple or exploratory task → ReAct.
2. Long task with a clear goal → Plan-and-Execute, plus replanning if surprises are common.
3. Mistakes are expensive → add Reflection.
4. Lessons should carry over between attempts → add Reflexion.

A common combination is a global plan, ReAct inside each step, and one Reflection pass at the end. Start with ReAct, measure, and add only what you need.

## Test yourself

Answer aloud before opening each one.

<details><summary>Is ChatGPT with web search switched on automatically an agent?</summary>

Not because of the tool alone. Look for the loop: does it choose its own steps, react to results and continue until the goal is met?
</details>

<details><summary>Who runs the tool, and who runs the loop?</summary>

Your code does both. The model only outputs the next decision.
</details>

<details><summary>A workflow contains three LLM calls. Is it an agent?</summary>

No, if code decides the path between them. The number of LLM calls does not matter.
</details>

<details><summary>Why not use a pure agent for everything in production?</summary>

Its path varies, so it is harder to test, reproduce and debug, and its cost is harder to bound. An agentic workflow keeps the flexibility only where it is needed.
</details>

<details><summary>Your ReAct agent forgets its goal at step 8. What do you try?</summary>

Add a global plan with replanning, keep the goal and progress visible in the context, compress old observations, and set a step limit.
</details>

## Chinese terms you will meet

| Chinese | English |
|---|---|
| 大模型 | large language model |
| 智能体 | agent |
| 工具调用 | tool calling |
| 上下文窗口 | context window |
| 短期 / 长期记忆 | short-term / long-term memory |
| 向量数据库 | vector database |
| 思维链 | Chain of Thought |
| 规划 / 执行 | planning / execution |
| 反思 | reflection |
| 幻觉 | hallucination |
| 召回 | retrieval (recall) |
| 微调 | fine-tuning |
| 面试官 | interviewer |
