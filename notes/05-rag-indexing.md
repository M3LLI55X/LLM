# RAG: basics and indexing

## RAG

[Source](https://xiaolinnote.com/ai/rag/1_whatisrag.html)

- **RAG (retrieval-augmented generation)**: retrieve relevant external text, then generate an answer from it.
- **Offline stage**: load → chunk → embed → store.
- **Online stage**: embed query → retrieve → generate.

```python
def index(docs):
    for chunk in split(docs):
        db.add(embed(chunk.text), chunk.text, chunk.metadata)

def rag(question):
    chunks = db.search(embed(question), k=5)
    return llm(f"Answer only from: {chunks}\nQuestion: {question}")
```

## Problems RAG solves

[Source](https://xiaolinnote.com/ai/rag/2_rag_problems.html)

- **Knowledge cutoff**: the model does not know recent events.
- **Private knowledge gap**: internal data was never in training.
- **Hallucination**: without evidence, the model invents. RAG reduces this but does not remove it.

```python
needs_rag = is_recent(topic) or is_private(topic) or needs_citation(answer)
```

## RAG vs. fine-tuning

[Source](https://xiaolinnote.com/ai/rag/3_rag_vs_finetune.html)

- **Fine-tuning**: changes model weights. Best for style, format and skills.
- **RAG**: changes the model's input. Best for changing facts and citations.

```python
method = "RAG" if need == "knowledge" else "fine-tuning"   # they can be combined
```

## Chunking

[Source](https://xiaolinnote.com/ai/rag/4_chunking.html)

- **Chunk**: a piece of a document stored as one record: vector + text + metadata.
- **Fixed-size chunking**: split by length, with overlap.
- **Semantic / structural chunking**: split at paragraphs, headings or functions.
- **Parent–child chunking**: search small chunks, return the larger parent.
- **Late chunking**: embed the whole document first, then pool the token vectors per chunk.

```python
def fixed_chunks(tokens, size=500, overlap=50):
    return [tokens[i:i + size] for i in range(0, len(tokens), size - overlap)]

def parent_child_search(query):
    return {child.parent_text for child in child_index.search(query)}
```

## Preserving meaning

[Source](https://xiaolinnote.com/ai/rag/5_semantic_cuts.html)

- **Overlap**: neighbouring chunks share some text.
- **Sentence-window retrieval**: match one sentence, return its neighbours too.
- **Proposition chunking**: an LLM rewrites text into standalone facts.
- **Contextual retrieval**: add an LLM-written description of the chunk's place in the document before embedding.

```python
def contextual_embed(doc, chunk):
    context = llm(f"Situate this chunk in the document: {doc} {chunk}")
    return embed(context + chunk)

def sentence_window(sentences, hit, n=2):
    return sentences[max(0, hit - n): hit + n + 1]
```

## Embedding

[Source](https://xiaolinnote.com/ai/rag/6_embedding.html)

- **Embedding**: a vector representing text, where similar meanings are close together.
- **Cosine similarity**: the angle-based closeness of two vectors.
- **Choosing a model**: check language support, dimension and maximum input length, then test recall on your own data.

```python
def cosine(a, b):
    return dot(a, b) / (norm(a) * norm(b))
```

## Embedding generations

[Source](https://xiaolinnote.com/ai/rag/7_embedding_algos.html)

- **Static word vectors (Word2Vec, GloVe)**: one fixed vector per word.
- **Contextual vectors (BERT)**: a word's vector depends on its sentence.
- **Sentence embeddings (SBERT, BGE)**: one vector per text, trained for similarity. Standard for RAG.
- **Bi-encoder**: encodes texts separately, so document vectors can be precomputed.
- **Cross-encoder**: reads both texts together. More accurate but slower.
- **Contrastive learning**: pull similar pairs together and push different ones apart.

```python
bi_score = cosine(encode(query), stored_doc_vector)   # fast: retrieval
cross_score = model(query + "[SEP]" + document)       # slow: reranking
```

## Vector database

[Source](https://xiaolinnote.com/ai/rag/8_vectordb.html)

- **Vector database**: stores vectors and finds the most similar ones.
- **ANN (approximate nearest neighbour)**: fast search that may miss a few true matches.
- **HNSW**: ANN using a layered graph.
- **IVF**: ANN that clusters vectors and searches only the nearest clusters.

```python
def ivf_search(query, nprobe=8, k=5):
    clusters = nearest(centroids, query, nprobe)
    candidates = [v for c in clusters for v in members[c]]
    return nearest(candidates, query, k)
```

## Vector database in practice

[Source](https://xiaolinnote.com/ai/rag/9_vectordb_practice.html)

- **Scalar quantization (SQ8)**: store float32 values as int8, using about ¼ of the vector memory.
- **Segment compaction**: background merging of data files, which can slow queries during heavy writes.

```python
raw_bytes = n_vectors * dimensions * 4    # float32
sq8_bytes = n_vectors * dimensions * 1    # int8
```

## Updating the knowledge base

[Source](https://xiaolinnote.com/ai/rag/19_dynamic_update.html)

- **Incremental update**: re-index only changed documents.
- **Content hash**: a fingerprint used to detect changes.
- **Polling / webhook / message queue**: check on a schedule / source notifies you / events are streamed.

```python
def sync(doc):
    if doc.deleted:
        return db.delete(doc_id=doc.id)
    if sha256(doc.text) != saved_hash[doc.id]:
        db.delete(doc_id=doc.id)
        index([doc])
        saved_hash[doc.id] = sha256(doc.text)
```
