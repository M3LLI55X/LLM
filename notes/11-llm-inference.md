# LLM inference and use

## Decoding strategies

[Source](https://xiaolinnote.com/ai/llm/decoding_strategies.html)

- **Decoding**: choosing the next token from the model's probabilities.
- **Greedy**: always take the most likely token.
- **Beam search**: keep the B best partial sequences.
- **Sampling**: draw a token at random by probability.
- **Speculative decoding**: a small model drafts tokens; the large model verifies them.

```python
def beam_search(prompt, B=4):
    beams = [(0.0, prompt)]
    for _ in range(MAX_LEN):
        options = [(s + logp, seq + [t]) for s, seq in beams
                   for t, logp in top_tokens(seq, B)]
        beams = nlargest(B, options, key=lambda b: b[0])
    return beams[0][1]
```

## Temperature, top-k, top-p

[Source](https://xiaolinnote.com/ai/llm/temperature_top_p_top_k.html)

- **Temperature**: controls randomness. Low is focused, high is varied.
- **Top-k**: sample only from the k most likely tokens.
- **Top-p (nucleus)**: sample from the smallest set whose probabilities add up to p.

```python
def sample(logits, T=0.7, top_p=0.9):
    if T == 0:
        return argmax(logits)
    ranked = sort_desc(softmax(logits / T))     # [(token, prob), ...]
    nucleus, total = [], 0
    for token, prob in ranked:
        nucleus.append((token, prob))
        total += prob
        if total >= top_p:
            break
    return weighted_choice(nucleus)
```

## KV cache and prompt caching

[Source](https://xiaolinnote.com/ai/llm/kv_cache_prompt_caching.html)

- **KV cache**: stores earlier tokens' K and V so they are not recomputed *within* one generation.
- **Prompt caching**: reuses the computation of an identical prefix *across* requests.
- **Rule**: put fixed content first and changing content last.

```python
cache = []
for token in sequence:
    q, k, v = project(token)
    cache.append((k, v))
    output = attend(q, cache)

prompt = system_rules + tool_schemas + user_message    # stable -> changing
```

## Quantization

[Source](https://xiaolinnote.com/ai/llm/quantization.html)

- **Quantization**: storing weights with fewer bits (FP16 → INT8 → INT4) to save memory.
- **GPTQ**: quantizes weights step by step and compensates for the error.
- **AWQ**: protects the weights that matter most, judged by activations.
- **NF4**: a 4-bit format for bell-shaped weights, used by QLoRA.
- **GGUF**: a file format used by llama.cpp, not a quantization algorithm.
- *Correction:* the article says GPTQ passes the error to the next layer. It adjusts the remaining unquantized weights in the *same* layer.

```python
def quantize_int8(w):
    scale = max(abs(w)) / 127
    return round(w / scale), scale

def dequantize(q, scale):
    return q * scale

model_gb = n_params * bits / 8 / 1e9        # 7B at 4 bits = 3.5 GB
```

## Prompt engineering

[Source](https://xiaolinnote.com/ai/llm/prompt_engineering.html)

- **Prompt engineering**: writing and testing instructions for reliable output.
- **Five parts**: role, task, context, output format, examples.
- **Few-shot prompting**: including examples in the prompt.

```python
prompt = f"""
Role: {role}
Task: {task}
Context: {context}
Output format: {json_schema}
Examples: {examples}
"""
score = mean(check(llm(prompt, case.input), case.expected) for case in test_set)
```

## Chain of Thought

[Source](https://xiaolinnote.com/ai/llm/cot.html)

- **Zero-shot CoT**: ask for step-by-step reasoning without examples.
- **Few-shot CoT**: show worked examples.
- **Self-consistency**: sample several solutions and take the majority answer.
- **Limits**: more tokens and latency, and an early mistake can spread.

```python
def self_consistency(question, n=5):
    answers = [final_answer(llm(question + " Think step by step.", T=0.7))
               for _ in range(n)]
    return Counter(answers).most_common(1)[0][0]
```

## Hallucination

[Source](https://xiaolinnote.com/ai/llm/hallucination.html)

- **Hallucination**: plausible output that is false or unsupported.
- **Factual / reasoning / context**: invented fact / broken logic / contradicts the input.
- **Calibration**: confidence matches actual correctness.
- **Constrained decoding**: only tokens allowed by a format can be generated.

```python
def reduce_hallucination(question):
    evidence = retrieve(question)
    if not evidence:
        return "I don't know."
    answer = llm(question, evidence, temperature=0)
    return answer if supported(answer, evidence) else "Unverified"
```

## Deployment frameworks

[Source](https://xiaolinnote.com/ai/llm/deployment_frameworks.html)

- **vLLM**: high-throughput GPU serving.
- **SGLang**: GPU serving that is strong with shared prefixes.
- **TGI**: Hugging Face's serving tool.
- **llama.cpp**: local and CPU inference.
- **PagedAttention**: stores the KV cache in small pages to avoid wasted memory.
- **Continuous batching**: new requests join as soon as others finish.
- **RadixAttention**: stores shared prefixes once, in a tree.

```python
def continuous_batching(queue):
    batch = []
    while queue or batch:
        while queue and has_memory(batch):
            batch.append(queue.pop(0))
        generate_one_token(batch)
        batch = [r for r in batch if not r.finished]
```

## Model evaluation

[Source](https://xiaolinnote.com/ai/llm/evaluation_metrics.html)

- **Benchmark**: a standard public test.
- **MMLU / HumanEval / SWE-bench / GSM8K / GPQA**: knowledge / code functions / real repository issues / school maths / graduate science.
- **Data contamination**: test questions appeared in the training data.
- **Business evaluation set**: labelled examples from your own real requests.

```python
cases = label(sample(real_requests, 100))
accuracy = mean(grade(model(c.input), c.expected) for c in cases)
```

## Model selection

[Source](https://xiaolinnote.com/ai/llm/model_selection.html)

- **Model selection**: choosing by task quality, cost, latency and compliance, not leaderboard rank alone.
- **Model routing**: sending each request to the cheapest suitable model.

```python
def route_model(request):
    options = [m for m in models if m.compliant and m.score[request.type] >= MIN]
    return min(options, key=lambda m: m.cost)
```

## Long context

[Source](https://xiaolinnote.com/ai/llm/23_long_context_lost_middle.html)

- **Context window**: the maximum tokens a model accepts.
- **Effective context**: the length at which it still works reliably.
- **Lost in the middle**: information in the middle is used less well than at the start or end.

```python
def arrange(evidence):
    best = rerank(evidence)[:6]
    return best[0::2] + best[1::2][::-1]     # strongest at both ends

for length, position in product(LENGTHS, ["start", "middle", "end"]):
    results[length, position] = test_recall(length, position)
```
