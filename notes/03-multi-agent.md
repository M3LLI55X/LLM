# Multi-agent systems

## Multi-agent system

[Source](https://xiaolinnote.com/ai/agent/10_multiagent.html)

- **Multi-agent system**: several specialised agents working on one task.
- **Why use one**: separate context windows, specialisation and parallel work.

```python
results = parallel(researcher.run(topic), coder.run(spec))
answer = reviewer.run(results)
```

## Architectures

[Source](https://xiaolinnote.com/ai/agent/11_single_multi.html)

- **Single agent**: one agent does everything. Best for clear, moderate tasks.
- **Orchestrator–worker (centralised)**: one agent assigns work to the others. Easier to control and debug.
- **Peer-to-peer (decentralised)**: agents talk directly to one another. Harder to control.

```python
def orchestrator(goal):
    jobs = split(goal)
    results = parallel(*[pick_worker(j).run(j) for j in jobs])
    return synthesize(results)
```

## Collaboration and switching

[Source](https://xiaolinnote.com/ai/agent/16_collab.html)

- **Message passing**: one agent sends its result to the next.
- **Shared state**: agents read and write a common object.
- **Static routing**: rules choose the agent.
- **Dynamic routing**: an LLM chooses the agent.
- **Handoff**: one agent transfers control, with its context, to another.

```python
def route(task, shared_state):
    if task.type in RULES:
        return RULES[task.type]                 # static
    return llm_choose_agent(task, shared_state) # dynamic
```

## Failure and conflict handling

[Source](https://xiaolinnote.com/ai/agent/22_multi_agent_resilience.html)

- **Heartbeat**: a regular "still alive" signal. A missing one does not prove the agent stopped.
- **Lease**: temporary ownership of a task that must be renewed.
- **Fencing token (epoch)**: a rising number used to reject results from an old owner.
- **Optimistic concurrency**: work without a lock, then check that the base version is unchanged at commit.
- **Integrator**: the only agent allowed to merge into the main branch.

```python
def assign(task, agent):
    task.epoch += 1
    task.owner, task.lease_until = agent, now() + LEASE

def commit(task, result, epoch, base_version):
    if epoch != task.epoch:
        raise StaleOwner()
    if base_version != current_version():
        raise Conflict()
    integrator.merge(result)
```
