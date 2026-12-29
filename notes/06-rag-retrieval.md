# RAG: retrieval and quality

## Online pipeline

[Source](https://xiaolinnote.com/ai/rag/10_online_workflow.html)

- **Recall stage**: quickly find many candidates.
- **Rerank stage**: accurately reorder them and keep the best few.

```python
def answer(question):
    query = rewrite(question)
    candidates = hybrid_search(query, k=50)
    evidence = rerank(query, candidates)[:5]
    return llm(build_prompt(question, evidence))
```

## Keyword vs. vector search

[Source](https://xiaolinnote.com/ai/rag/11_retrieval_types.html)

- **Keyword / sparse search (BM25)**: matches words. Strong for names, codes and exact terms.
- **Vector / dense search**: matches meaning. Strong for synonyms and paraphrases.
- **Hybrid search**: runs both and merges the results.

```python
def hybrid_search(query, k):
    return rrf([bm25.search(query, k), vectors.search(embed(query), k)])[:k]
```

## Query rewriting

[Source](https://xiaolinnote.com/ai/rag/12_query_rewrite.html)

- **Query rewrite**: turn a vague question into a clear search query.
- **HyDE**: generate a hypothetical answer and search with its embedding.
- **Step-back prompting**: also search for a more general question.
- **Multi-query**: search several versions of the question.

```python
rewritten = llm(f"Rewrite as a standalone search query: {history} {question}")
hyde_hits = search(embed(llm(f"Write a passage answering: {question}")))
multi_hits = rrf([search(embed(q)) for q in llm_variants(question, n=3)])
```

## Multi-route retrieval

[Source](https://xiaolinnote.com/ai/rag/13_multi_retrieval.html)

- **Multi-route retrieval**: collect candidates by several methods, then merge.
- **RRF (reciprocal rank fusion)**: merge by rank position, not raw score.

```python
def rrf(rankings, k=60):
    score = defaultdict(float)
    for ranking in rankings:
        for rank, doc in enumerate(ranking, start=1):
            score[doc] += 1 / (k + rank)
    return sorted(score, key=score.get, reverse=True)
```

## Retrieval optimisation

[Source](https://xiaolinnote.com/ai/rag/14_retrieval_opt.html)

- **Index layer**: how knowledge is stored.
- **Query layer**: how the question is transformed.
- **Recall layer**: which search routes run.
- **Rerank layer**: which results reach the prompt.

```python
result = rerank(multi_route_search(transform_query(question), index=parent_child))
```

## RAG paradigms

[Source](https://xiaolinnote.com/ai/rag/15_advanced_paradigms.html)

- **Naive RAG**: retrieve, then generate.
- **Advanced RAG**: adds query rewriting, hybrid search and reranking.
- **Modular RAG**: interchangeable components.
- **Self-RAG**: the model decides whether to retrieve and critiques the evidence.
- **CRAG**: detects poor retrieval and corrects it, for example with web search.
- **GraphRAG**: uses an entity graph and community summaries for global questions.
- **Agentic RAG**: an agent retrieves repeatedly as needed.

```python
def crag(question):
    docs = retrieve(question)
    if grade(question, docs) < THRESHOLD:
        docs = web_search(question)
    return generate(question, docs)
```

## Graph database

[Source](https://xiaolinnote.com/ai/rag/16_graph_db.html)

- **Graph database**: stores entities as nodes and relations as edges.
- **Multi-hop question**: needs several linked relations to answer.

```python
def graph_rag(question):
    frontier, facts = entities_in(question), []
    for _ in range(MAX_HOPS):
        edges = graph.neighbors(frontier)
        facts += edges
        frontier = [e.target for e in edges]
    return llm(question, facts)
```

## RAG hallucination

[Source](https://xiaolinnote.com/ai/rag/17_hallucination.html)

- **Retrieval failure**: no useful evidence, so the model guesses.
- **Faithfulness failure**: evidence exists, but the model goes beyond it.
- **Quality gate**: refuse when retrieval scores are too low.
- **Citation check**: confirm each claim is supported by a source.

```python
def grounded_answer(question):
    evidence = [d for d in retrieve(question) if d.score >= THRESHOLD]
    if not evidence:
        return "I don't know."
    claims = llm_json(question, evidence)     # [{claim, source_id}]
    return [c for c in claims if supports(evidence[c.source_id], c.claim)]
```

## RAG evaluation

[Source](https://xiaolinnote.com/ai/rag/18_evaluation.html)

- **Hit@K**: share of questions with a correct chunk in the top K.
- **MRR**: average of 1 / rank of the first correct chunk.
- **Context recall**: how much of the needed information was retrieved.
- **Context precision**: how much of the retrieved content is relevant and ranked high.
- **Faithfulness**: share of answer claims supported by the context.
- **Answer relevancy**: how directly the answer addresses the question.

```python
hit_at_k = mean(any(d in q.relevant for d in q.results[:k]) for q in queries)
mrr = mean(1 / first_correct_rank(q) if found(q) else 0 for q in queries)
faithfulness = supported_claims / total_claims
```

## Hard parts of RAG

[Source](https://xiaolinnote.com/ai/rag/20_hardest_parts.html)

- **Document parsing**: extracting clean text from PDFs, tables and images.
- **Retrieval tuning**: finding which stage causes a miss.
- **Evaluation**: measuring answers reliably enough to guide changes.

```python
def diagnose(case):
    if not in_corpus(case.evidence):   return "parsing"
    if not in_results(case.evidence):  return "retrieval"
    if not is_correct(case.answer):    return "generation"
```

## Knowledge conflict

[Source](https://xiaolinnote.com/ai/rag/21_knowledge_conflict.html)

- **Knowledge conflict**: sources disagree. Similarity shows relevance, not truth.
- **Resolution order**: applicability → authority → version status → effective date.

```python
def resolve(docs, user):
    valid = [d for d in docs if d.applies_to(user) and d.is_active(now())]
    top = max(d.authority for d in valid)
    best = [d for d in valid if d.authority == top]
    return report_conflict(best) if disagree(best) else best
```

## RAG vs. long context

[Source](https://xiaolinnote.com/ai/rag/22_rag_long_context.html)

- **Long context**: how much the model *can* read.
- **RAG**: selects what it *should* read.

```python
if small_corpus and needs_whole_picture:
    context = all_documents
else:
    context = expand_to_sections(retrieve(question))
```

## RAG vs. agentic file search

[Source](https://xiaolinnote.com/ai/rag/23_rag_vs_file_search.html)

- **Pre-built index**: process once, query many times. Best for frequent, similar questions.
- **Agentic file search**: the agent decides what to read next. Best for following references or code.

```python
def file_search(question):
    notes = []
    while not enough(notes, question):
        action = llm_next(question, notes)    # grep, list or read
        notes.append(run(action))
    return llm(question, notes)
```
