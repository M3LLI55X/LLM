# Agent memory and context

## Memory types

[Source](https://xiaolinnote.com/ai/agent/8_memory.html)

- **Sensory memory**: the raw current input. Lasts one call.
- **Short-term memory**: the context window. Lasts one task.
- **Long-term memory**: an external store, usually searched by meaning. Persistent.
- **Entity memory**: structured facts looked up exactly. Persistent.
- **Memory consolidation**: merging scattered memories into general knowledge.

```python
memory = {
    "sensory": current_input,
    "short_term": messages,
    "long_term": vector_db,
    "entity": {"user_42": {"language": "English"}},
}
```

## Storing memory

[Source](https://xiaolinnote.com/ai/agent/9_memory_storage.html)

- **Memory granularity**: the size of one stored item. A good default is one full interaction or one key event.
- **Memory recall**: retrieving relevant items and adding them to the prompt.

```python
def remember(event):
    if is_important(event):
        vector_db.add(vector=embed(event.text), text=event.text, time=now())

def recall(query, k=5):
    return vector_db.search(embed(query), k)
```

## Memory compression

[Source](https://xiaolinnote.com/ai/agent/12_memcompress.html)

- **Sliding window**: keep only the last N turns.
- **Summary compression**: replace old turns with a short summary.
- **Importance filtering**: keep only high-scoring items.
- **Structured extraction**: turn text into fields.

```python
def compress(messages, keep=10):
    old, recent = messages[:-keep], messages[-keep:]
    return [summarize(old)] + recent     # summary + sliding window
```

## Context engineering

[Source](https://xiaolinnote.com/ai/agent/17_context_engineering.html)

- **Context engineering**: selecting, ordering and budgeting everything the model sees on each call.
- **Prompt engineering**: wording the instructions. It is one part of context engineering.
- **Context isolation**: treating documents and tool output as data, never as instructions.

```python
def build_context(state, window, reserve_output):
    budget = window - reserve_output
    context = [instructions, state.goal, state.current_step]   # never dropped
    budget -= tokens(context)
    for item in rank_by_relevance(memory + evidence + tool_results):
        if tokens(item) <= budget:
            context.append(as_untrusted_data(item))
            budget -= tokens(item)
    return context
```

## Session state

[Source](https://xiaolinnote.com/ai/agent/18_session_state.html)

- **Conversation history**: the exact words exchanged.
- **Business state**: confirmed facts, such as dates and amounts.
- **Task state**: goal, current step and pending tools.
- **Intent anchor**: the stored core goal, which the model may not change on its own.
- **Checkpoint**: a saved state from which work can resume.
- **Idempotency key**: an ID that stops a repeated request from taking effect twice.

```python
@dataclass
class TaskState:
    task_id: str
    core_intent: str
    current_subtask: str
    pending_tools: list
    completed_steps: list
    status: str     # PLANNING -> EXECUTING -> WAITING_USER -> CHECKING -> DONE

def resume(task_id):
    state = load_checkpoint(task_id)
    for call in state.pending_tools:
        call.status = query_real_status(call.idempotency_key)
    return continue_from(state)
```

## Compression threshold

[Source](https://xiaolinnote.com/ai/agent/29_context_compression_threshold.html)

- **Compression threshold**: the point at which context is compressed. It depends on the space the next step needs, not a universal 80%.
- **Compression target**: the size after compression. If it is too close to the threshold, compression repeats constantly.

```python
def should_compress(used, window, expected_growth, reserve_output):
    return used + expected_growth + reserve_output > window
```
