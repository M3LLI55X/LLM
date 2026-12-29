# AI-assisted coding

## Modes of AI coding

[Source](https://xiaolinnote.com/ai/coding/ai_programming_modes.html)

- **Code completion**: suggests code at the cursor. You drive.
- **Chat generation**: discusses and writes code. You run and check it.
- **Agent coding**: reads, edits, runs and fixes within granted permissions.

```python
def coding_agent(task):
    while not tests_pass() and budget.ok():
        edit(llm(task, read_files(), test_output()))
    return diff()
```

## Task specification

[Source](https://xiaolinnote.com/ai/coding/task_specification.html)

- **Constraint**: a rule the solution must obey.
- **Preference**: desirable but optional.
- **Acceptance criterion**: an observable result under a stated condition.

```python
task = {
    "goal": "Filter orders by status",
    "current_behavior": "...",
    "constraints": ["keep API compatible"],
    "out_of_scope": ["database schema"],
    "acceptance": ["given status=paid, only paid orders are returned"],
}
```

## Code context

[Source](https://xiaolinnote.com/ai/coding/code_context.html)

- **Code context**: the project information needed for this change: target code, callers, types, tests, config and errors.
- **Selection rule**: include what could change the implementation or its verification.

```python
context = [target, *callers(target), *types_used(target), *tests_for(target), error_log]
context = [c for c in context if affects_decision(c, task)]
```

## Code localization

[Source](https://xiaolinnote.com/ai/coding/code_localization.html)

- **Code localization**: finding the code responsible for a behaviour.
- **Text search**: best with an exact name or error message.
- **Semantic search**: best with a vague description.
- **Symbol navigation**: follow definitions and references.

```python
def locate(issue):
    if issue.exact_strings:
        hits = grep(issue.exact_strings)
    else:
        hits = semantic_search(issue.text)
    related = [h for h in hits if confirmed_by_reading(h)]
    return related + callers(related) + callees(related)
```

## Vibe coding vs. spec-driven

[Source](https://xiaolinnote.com/ai/coding/vibe_coding_vs_spec_driven.html)

- **Vibe coding**: iterate on visible results with little code review. Good for throwaway prototypes.
- **Spec-driven development**: agree behaviour and criteria first, then build and check against them.
- **spec.md / plan.md / tasks.md**: what / how / in what order.

```python
def vibe(idea):
    app = generate(idea)
    while not looks_right(app):
        app = generate(feedback(app))

def spec_driven(need):
    spec = confirm(write_spec(need))
    for task in make_tasks(make_plan(spec)):
        verify(implement(task), spec)
```

## Task splitting

[Source](https://xiaolinnote.com/ai/coding/task_decomposition.html)

- **Verifiable unit**: a task small enough to understand and test alone.
- **Vertical slice**: a thin feature working end to end.
- **Dependency**: work that must finish first.

```python
while remaining:
    ready = [t for t in remaining if t.depends_on <= done]
    batch = without_file_conflicts(ready)
    parallel(*[implement_and_test(t) for t in batch])
    done |= {t.id for t in batch}
    remaining = [t for t in remaining if t.id not in done]
integration_test()
```

## Generated code quality

[Source](https://xiaolinnote.com/ai/coding/generated_code_quality.html)

- **Quality**: meets requirements, preserves existing behaviour and integrates safely. Running is only the minimum.
- **Test oracle**: the source of the expected result. Use requirements, not the generated code.
- **Regression test**: checks that old behaviour still works.

```python
ok = all([build(), type_check(), lint(), new_tests(), regression_tests(), review(diff())])
```

## Reviewing AI code

[Source](https://xiaolinnote.com/ai/coding/ai_code_review.html)

- **Diff review**: judge the actual changes, not the AI's summary.
- **Confirmed defect**: has a trigger, an expected result and a different actual result.

```python
def review(change):
    for suspicion in find_suspicions(change):
        trigger = minimal_case(suspicion)
        if run(trigger) != expected_by_requirement(trigger):
            report(trigger, expected_by_requirement(trigger), run(trigger))
```

## AI debugging

[Source](https://xiaolinnote.com/ai/coding/ai_debugging.html)

- **Minimal reproduction**: the smallest case that shows the bug.
- **Hypothesis test**: a check that separates possible causes.
- **Root cause**: the source of the error, not only where it appears.

```python
def debug(bug):
    assert fails(bug.reproduction)
    for cause in ranked_hypotheses(bug):
        if experiment_confirms(cause):
            fix(cause)
            assert not fails(bug.reproduction)
            add_regression_test(bug)
            return
```

## Test coverage

[Source](https://xiaolinnote.com/ai/coding/generated_test_coverage.html)

- **Code coverage**: which lines ran. Does not prove correctness.
- **Business coverage**: which business rules were tested.
- **Mutation testing**: break the code deliberately; good tests should fail.

```python
for rule in business_rules:
    for case in (normal, boundary, no_permission, duplicate, failure):
        add_test(given=case.state, when=rule.action, then=rule.expected(case))

weak_tests = [m for m in mutants(code) if tests_pass(m)]
```

## Coding context management

[Source](https://xiaolinnote.com/ai/coding/context_management.html)

- **Working summary**: goal, constraints, decisions, code state, test status and next step.
- **Pointer**: a path or symbol kept in place of the full text.

```python
summary = {
    "goal": "...", "constraints": ["..."], "decision": "...",
    "changed": ["orders.py:list_orders"],
    "verified": {"unit": "passed at commit abc123"},
    "unverified": ["pagination"], "next": "test page 2",
}
```

## Stale code descriptions

[Source](https://xiaolinnote.com/ai/coding/stale_code_description.html)

- **Code description**: a summary used to find code. The source remains the truth.
- **Stale description**: its source or dependencies have changed.
- **Invalidation**: mark it unusable before rebuilding it.

```python
def get_description(symbol):
    d = descriptions[symbol]
    if d.input_hash != hash_of(symbol.source, symbol.dependencies):
        d.valid = False
        return read_source(symbol)
    return d.text
```

## Session handoff

[Source](https://xiaolinnote.com/ai/coding/session_handoff.html)

- **Session handoff**: passing requirements, code and progress to a new session.
- **Reconciliation**: comparing the handoff note with the real workspace before continuing.

```python
def continue_work():
    note = read("HANDOFF.md")
    actual = git_status() + git_diff()
    state = reconcile(note, actual)
    check_side_effects(note.commands_already_run)   # do not blindly rerun
    return state.next_step
```

## Permission boundaries

[Source](https://xiaolinnote.com/ai/coding/permission_boundaries.html)

- **Task authorisation**: what the user allowed.
- **Tool permission**: what the tool can technically do. Ability is not authorisation.
- **Isolation**: what the environment blocks.
- **Prompt injection**: untrusted content that tries to give the AI instructions.

```python
def may_run(action, request):
    if action.requested_by == "external_content":
        return False                        # data is not authorisation
    if not within(action, request.scope) or action.high_impact:
        return ask_user(action)
    return sandbox.allows(action)
```
