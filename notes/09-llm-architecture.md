# LLM architecture

## LLM

[Source](https://xiaolinnote.com/ai/llm/what_is_llm.html)

- **LLM**: a large neural network pretrained to predict the next token.
- **Autoregressive**: each new token depends on all previous ones.
- **Traditional NLP**: usually one model per task. An LLM handles many through prompts.

```python
def generate(tokens):
    while tokens[-1] != EOS:
        tokens.append(sample(model(tokens)))
    return tokens
```

## Transformer

[Source](https://xiaolinnote.com/ai/llm/transformer_architecture.html)

- **Self-attention**: each token gathers information from other tokens by relevance.
- **Query / Key / Value**: what I look for / what I offer for matching / the content passed on.
- **Multi-head attention**: several attentions run in parallel.
- **FFN**: a small network applied to each token separately.
- **Encoder**: sees both directions; suited to understanding.
- **Decoder**: sees only earlier tokens; suited to generation. Most LLMs are decoder-only.

```python
def attention(X):
    Q, K, V = X @ Wq, X @ Wk, X @ Wv
    scores = Q @ K.T / sqrt(d_k)
    scores = mask_future(scores)          # decoder only
    return softmax(scores) @ V

def block(x):
    x = x + attention(norm(x))
    return x + ffn(norm(x))
```

## Attention variants

[Source](https://xiaolinnote.com/ai/llm/mha_mqa_gqa_flash_attention.html)

- **MHA**: every head has its own K and V.
- **MQA**: all heads share one K and V. Smallest cache, some quality loss.
- **GQA**: groups of heads share K and V. A balance of both.
- **FlashAttention**: computes the same attention in blocks to reduce memory traffic. It changes the implementation, not the model.

```python
kv_heads = {"MHA": n_heads, "GQA": n_groups, "MQA": 1}[variant]
kv_cache_bytes = 2 * layers * kv_heads * head_dim * seq_len * bytes_per_value
```

## Position encoding

[Source](https://xiaolinnote.com/ai/llm/position_encoding.html)

- **Position encoding**: tells attention the token order.
- **Sinusoidal**: adds fixed sin/cos values to embeddings (absolute position).
- **RoPE**: rotates Q and K by position, so their product reflects relative distance. The most common choice.
- **ALiBi**: subtracts a distance penalty from attention scores.

```python
x = embedding + sinusoidal(pos)                    # sinusoidal
q, k = rotate(q, pos_q), rotate(k, pos_k)          # RoPE
score = q @ k - slope * abs(pos_q - pos_k)         # ALiBi
```

## Tokenizer

[Source](https://xiaolinnote.com/ai/llm/tokenizer.html)

- **Token**: the unit a model reads, often part of a word.
- **Tokenizer**: converts text to token IDs and back.
- **BPE**: builds a vocabulary by repeatedly merging the most frequent adjacent pair.
- **Special token**: a marker such as end-of-text or a chat role.

```python
def train_bpe(corpus, vocab_size):
    symbols = split_into_bytes(corpus)
    vocab = set(symbols)
    while len(vocab) < vocab_size:
        pair = most_frequent_adjacent_pair(symbols)
        symbols = merge(symbols, pair)
        vocab.add(pair)
    return vocab
```

## Mixture of Experts

[Source](https://xiaolinnote.com/ai/llm/moe.html)

- **MoE**: replaces one FFN with many expert FFNs, using only a few per token.
- **Router**: selects the experts.
- **Total vs. active parameters**: all must be stored; only the active ones are computed.
- **Load balancing**: prevents a few experts from getting all the tokens.

```python
def moe(x, k=2):
    probs = softmax(router(x))
    top = argtopk(probs, k)
    weights = probs[top] / sum(probs[top])
    return sum(w * experts[i](x) for w, i in zip(weights, top))
```
