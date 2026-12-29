# LLM training

## Training stages

[Source](https://xiaolinnote.com/ai/llm/llm_training.html)

- **Pretraining**: predict the next token on huge text. Builds knowledge.
- **SFT (supervised fine-tuning)**: learn from instruction–answer pairs. Builds the assistant format.
- **Alignment**: learn human preferences and safety.

```python
model = pretrain(random_init, web_text)
model = sft(model, instruction_answer_pairs)
model = align(model, preferences)
```

## Scaling laws

[Source](https://xiaolinnote.com/ai/llm/scaling_law_emergence.html)

- **Scaling law**: loss falls predictably, as a power law, with more parameters, data and compute.
- **Chinchilla ratio**: about 20 training tokens per parameter for a fixed training budget. It is not a data limit.
- **Emergent ability**: a skill that seems to appear suddenly at scale. Some cases may be caused by the metric used.

```python
loss = a * compute ** (-alpha) + irreducible_loss
optimal_tokens = 20 * n_parameters
```

## Fine-tuning

[Source](https://xiaolinnote.com/ai/llm/finetuning.html)

- **Full fine-tuning**: update every weight.
- **PEFT**: update only a small set of parameters. LoRA is the common method.
- **QLoRA**: LoRA on a 4-bit base model.
- **Two separate choices**: *which weights* (full, LoRA) and *which objective* (SFT, DPO).

```python
def improve(task):
    for method in (better_prompt, few_shot, rag):   # try these first
        if method(task).good_enough:
            return method
    return qlora_sft
```

## LoRA

[Source](https://xiaolinnote.com/ai/llm/lora.html)

- **LoRA**: freeze the original weight `W` and train two small matrices whose product is added to it.
- **Rank (r)**: the inner size of those matrices. Larger means more capacity.
- **Merging**: add the product into `W`, so inference has no extra cost.

```python
class LoRA:
    def __init__(self, W, r, alpha):
        self.W = freeze(W)                       # d_out x d_in
        self.A = random(r, W.d_in)
        self.B = zeros(W.d_out, r)               # starts with no effect
        self.scale = alpha / r

    def forward(self, x):
        return self.W @ x + self.scale * (self.B @ (self.A @ x))
```

## Post-training

[Source](https://xiaolinnote.com/ai/llm/post_training.html)

- **Post-training**: training after pretraining. This article uses it for the stages after SFT.
- **Reward model**: scores answers according to learned preferences.
- **RLHF**: optimise the model against a reward learned from human preferences.
- **GRPO**: RL that compares several answers to one prompt, with no value model.
- **Rejection sampling**: generate many answers, keep the best, then run SFT on them.
- **RLAIF**: like RLHF, but AI provides the feedback.
- *Correction:* the article describes GRPO's baseline as relative ranking. It is the group's mean reward, normalised by its standard deviation.

```python
def grpo_step(prompt, G=8):
    answers = [policy.sample(prompt) for _ in range(G)]
    r = [reward(a) for a in answers]
    advantage = [(x - mean(r)) / (std(r) + 1e-8) for x in r]
    policy.update(answers, advantage)

def rejection_sampling(prompt, n=16):
    return max((policy.sample(prompt) for _ in range(n)), key=reward)
```

## DPO vs. PPO

[Source](https://xiaolinnote.com/ai/llm/dpo_vs_ppo.html)

- **PPO**: RL that improves the policy in small, clipped steps using reward scores.
- **DPO**: learns directly from chosen/rejected answer pairs, with no separate reward model.

```python
def dpo_loss(prompt, good, bad, beta=0.1):
    good_gain = logp(policy, prompt, good) - logp(reference, prompt, good)
    bad_gain = logp(policy, prompt, bad) - logp(reference, prompt, bad)
    return -log_sigmoid(beta * (good_gain - bad_gain))

def ppo_loss(ratio, advantage, eps=0.2):       # ratio = new_prob / old_prob
    return -min(ratio * advantage, clip(ratio, 1 - eps, 1 + eps) * advantage)
```
