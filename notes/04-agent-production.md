# Agents in production

## Evaluation

[Source](https://xiaolinnote.com/ai/agent/19_evaluation.html)

- **Tool-level evaluation**: was the right tool called with the right arguments?
- **Trajectory evaluation**: were the steps reasonable, allowed and not repeated?
- **End-to-end evaluation**: did the real goal state occur?
- **Online evaluation**: success rate, human takeover, latency and cost with real users.
- **LLM-as-a-judge**: an LLM scores open-ended output. Calibrate it against human scores.
- **Release gate**: a check that must pass before deployment.

```python
def evaluate(case, run):
    if any(a in case.forbidden_actions for a in run.actions):
        return FAIL                               # hard gate
    if case.goal_state is not None:
        return run.final_state == case.goal_state # deterministic first
    return llm_judge(run.output, case.rubric)
```

## Loops and oscillation

[Source](https://xiaolinnote.com/ai/agent/20_loop_stability.html)

- **Path oscillation**: the agent moves between the same states (A → B → A).
- **No-progress loop**: actions continue but the task gets no closer to completion.
- **Action fingerprint**: a hash of tool + arguments, used to detect repeats.

```python
def guard(step, state, seen):
    key = hash((step.tool, normalize(step.args), state.progress))
    seen[key] += 1
    if budget_exceeded():
        return "STOP_AND_REPORT"
    if seen[key] >= 3:
        return "BLOCK_PATH_AND_REPLAN"
    return "CONTINUE"
```

## Latency and tracing

[Source](https://xiaolinnote.com/ai/agent/21_agent_latency_trace.html)

- **TTFT**: time to first token.
- **P50 / P95 / P99**: the latency that 50 / 95 / 99% of requests stay under.
- **Trace**: the full record of one request.
- **Span**: one timed operation inside a trace.
- **Critical path**: the chain of spans that determines total time.

```python
with trace(request_id):
    with span("retrieval"):
        docs = search(query)
    with span("llm", tokens=count(docs)):
        answer = llm(query, docs)

bottleneck = max(critical_path(slow_trace), key=lambda s: s.duration)
```

## Task hallucination

[Source](https://xiaolinnote.com/ai/agent/23_task_hallucination.html)

- **Text hallucination**: a false statement.
- **Task hallucination**: claiming an action is done when it is not.
- **Tool-result hallucination**: misreading or inventing a tool result.
- **Execution receipt**: evidence that a tool really ran.

```python
def finish(task):
    if task.receipt is None:
        return "NOT_EXECUTED"
    actual = read_external_state(task)
    if actual is None:
        return "UNKNOWN"                 # never report as success
    return "VERIFIED" if actual == task.goal_state else "FAILED"
```

## Database security

[Source](https://xiaolinnote.com/ai/agent/24_database_security.html)

- **Least privilege**: grant only the access the task needs.
- **Row-level security**: the database limits which rows an identity can see.
- **Allowlist**: anything not explicitly permitted is rejected.
- **Text-to-SQL**: an LLM turns a question into SQL. Treat the SQL as untrusted.

```python
def safe_query(question, session):
    ast = parse_sql(llm_to_sql(question))
    require(ast.type == "SELECT")
    require(ast.tables <= ALLOWED_TABLES and ast.columns <= ALLOWED_COLUMNS)
    return readonly_db.run(ast, tenant=session.tenant_id,   # from login, not the LLM
                           timeout=5, max_rows=100)
```

## Agent harness

[Source](https://xiaolinnote.com/ai/agent/25_harness.html)

- **Harness**: the program around the model that runs the loop, tools, context, state, permissions and stop conditions.
- **Model vs. harness**: the model proposes an action; the harness checks and executes it.

```python
agent = model + harness     # harness = loop + tools + context + state + limits
```

## Harness design

[Source](https://xiaolinnote.com/ai/agent/26_harness_design.html)

- **Context assembler**: builds each model input.
- **Tool executor**: validates and runs tool requests.
- **State store**: saves progress for recovery.
- **Verifier**: checks evidence against the acceptance criteria.
- **Run budget**: limits on steps, time and cost.

```python
def harness(task):
    state = store.load(task.id)
    while budget.ok():
        out = model(assemble_context(state))
        if out.tool_call:
            state.add(executor.run(out.tool_call))
        elif verifier.passed(task, state):
            return out.text
        else:
            state.add("Not complete: criteria not met")
        store.save(state)
    return "budget exhausted"
```

## Self-evolution

[Source](https://xiaolinnote.com/ai/agent/27_self_evolution.html)

- **Self-evolution**: turning verified experience into better future behaviour.
- **Experience update**: store a lesson and recall it when relevant.
- **Strategy update**: improve the prompt, skill or workflow.
- **Model update**: retrain the parameters.

```python
def evolve(run, policy):
    lesson = extract_lesson(run, root_cause(run))
    candidate = policy.with_lesson(lesson)
    if score(candidate, unseen_tasks) > score(policy, unseen_tasks) \
            and no_regression(candidate, old_tasks):
        return release(candidate, rollback_to=policy)
    return policy
```

## Human confirmation

[Source](https://xiaolinnote.com/ai/agent/28_human_confirmation.html)

- **Clarification**: asking for missing meaning or parameters.
- **Approval**: asking permission for a specific action.
- **Human takeover**: a person handles what the system cannot.
- **Bound approval**: approval valid only for that exact action and version of its arguments.

```python
def before_execute(action, grants):
    if action.is_ambiguous:
        return ask_clarification(action)
    if fingerprint(action) in grants or within_scope(action, grants):
        return execute(action)
    return request_approval(action, bind_to=fingerprint(action))
```

## Execution variance

[Source](https://xiaolinnote.com/ai/agent/30_execution_variance.html)

- **Execution variance**: the same user text leads to different runs.
- **Causes**: different hidden context, sampling, changed tool data, concurrency, or a new model version.
- **Replay**: rerunning with recorded events to find where runs split.
- **Caution**: `temperature=0` or a fixed seed reduces variance but does not guarantee identical output.

```python
def first_difference(run_a, run_b):
    for i, (a, b) in enumerate(zip(run_a, run_b)):
        for part in ("request", "model_output", "tool_result", "state"):
            if a[part] != b[part]:
                return i, part
```
