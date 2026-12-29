# Agent core

## Agent

[Source](https://xiaolinnote.com/ai/agent/1_whatisagent.html)

- **Agent**: a system that pursues a goal by looping: decide, act, observe the result, decide again.
- **LLM vs. agent**: an LLM call returns text once; an agent keeps going until the goal is met.

```python
def agent(goal):
    state = [goal]
    while not done(state):
        action = llm_decide(state)
        state.append(execute(action))
    return final_answer(state)
```

## Agent components

[Source](https://xiaolinnote.com/ai/agent/2_components.html)

- **LLM**: makes decisions.
- **Tools**: functions that act on the outside world.
- **Memory**: state kept within and across tasks.
- **Planning**: splitting a goal into executable steps.

```python
class Agent:
    llm: Model
    tools: dict[str, Callable]
    memory: Memory
    planner: Planner
```

## Tool, agent, workflow

[Source](https://xiaolinnote.com/ai/agent/3_workflow_tools.html)

- **Tool**: a function the LLM can request. It makes no decisions.
- **Agent**: the LLM chooses the next step at run time.
- **Workflow**: the developer fixes the next step in code.
- **Agentic workflow**: a fixed workflow with agents inside the nodes that need judgement.

```python
def workflow(query):
    if classify(query) == "refund":      # code chooses the path
        return refund(query)
    return research_agent(query)         # the LLM chooses inside this node
```

## Design patterns

[Source](https://xiaolinnote.com/ai/agent/4_patterns.html)

- **ReAct**: alternate reasoning and action.
- **Plan-and-Execute**: write a full plan, then run it.
- **Reflection**: evaluate the output and improve it.

```python
PATTERNS = {
    "ReAct": "think -> act -> observe -> repeat",
    "Plan-and-Execute": "plan -> execute steps -> replan if needed",
    "Reflection": "generate -> evaluate -> revise",
}
```

## CoT and ReAct

[Source](https://xiaolinnote.com/ai/agent/5_react.html)

- **Chain of Thought (CoT)**: the model writes intermediate reasoning before its answer.
- **ReAct**: CoT plus tool use, as Thought → Action → Observation. Your code runs the loop, not the model.
- **Drift**: the agent gradually leaves the original goal.
- **Error propagation**: one wrong observation corrupts later steps.

```python
def react(question, max_steps=10):
    history = [question]
    for _ in range(max_steps):
        step = llm(history)              # Thought + Action
        if step.is_final:
            return step.answer
        observation = tools[step.tool](**step.args)
        history += [step, observation]
    return "step limit reached"
```

## Choosing a pattern

[Source](https://xiaolinnote.com/ai/agent/6_three_patterns.html)

- **Dynamic replanning**: revise the remaining plan after each result.
- **Reflexion**: Reflection that also saves the lesson from each failure for the next attempt.
- **Reflection is an add-on**: it improves ReAct or Plan-and-Execute and does not replace them.

```python
def choose(task):
    pattern = "Plan-and-Execute" if task.is_long else "ReAct"
    return pattern + (" + Reflection" if task.errors_are_costly else "")

def plan_and_execute(goal):
    plan, results = make_plan(goal), []
    while plan:
        results.append(run(plan.pop(0)))
        plan = replan(goal, plan, results)
    return summarize(results)
```

## Task decomposition

[Source](https://xiaolinnote.com/ai/agent/7_tasksplit.html)

- **Task decomposition**: splitting a task into smaller, checkable steps.
- **Static decomposition**: the developer fixes the steps.
- **Dynamic decomposition**: the LLM creates the steps.
- **Adaptive decomposition**: split a step further only when it fails.

```python
def solve(task, depth=0):
    result = attempt(task)
    if passes_check(result) or depth == MAX_DEPTH:
        return result
    return merge([solve(t, depth + 1) for t in split(task)])
```

## Hand-built vs. framework

[Source](https://xiaolinnote.com/ai/agent/13_handcode.html)

- **Hand-built agent**: you write the loop yourself. You get full control and easier debugging.
- **Framework agent**: a library provides the loop. It is faster to start, but adds abstraction and upgrade risk.

```python
use_framework = prototype or standard_use_case
hand_build = core_logic and (needs_control or needs_deep_debugging)
```

## Planning methods

[Source](https://xiaolinnote.com/ai/agent/14_planning.html)

- **CoT**: one linear reasoning path.
- **Tree of Thoughts (ToT)**: explore several branches and keep the best ones.
- **Graph of Thoughts (GoT)**: reasoning nodes can be merged and reused.

```python
def tree_of_thoughts(problem, width=3, depth=3):
    beam = [problem]
    for _ in range(depth):
        candidates = [t for s in beam for t in expand(s)]
        beam = sorted(candidates, key=score, reverse=True)[:width]
    return beam[0]
```

## Reflection

[Source](https://xiaolinnote.com/ai/agent/15_reflection.html)

- **Step-level reflection**: check after each step.
- **Task-level reflection**: check the final result.
- **Cross-review**: a different agent does the evaluation.
- **LATS**: tree search over actions, combined with reflection.

```python
def reflect(task, max_rounds=3):
    output = generate(task)
    for _ in range(max_rounds):
        review = evaluate(task, output)
        if review.passed:
            break
        output = revise(output, review.feedback)
    return output
```
