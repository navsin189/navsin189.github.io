## LLMs and Their Working

### Table of Contents
- [Disclaimer](#disclaimer)
- [Terminologies](#terminologies)
- [What am I trying to achieve?](#what-am-i-trying-to-achieve)
- [What is a LLM?](#what-is-a-llm)
- [How Does It Work?](#how-does-it-work)
  - [Tokens](#tokens)
  - [Embedding](#embedding)
  - [Positional Encoding](#positional-encoding)
  - [Transformers](#transformers)
    - [Self Attention](#self-attention)
    - [Feed Forward Network](#feed-forward-network)
  - [Generate Output](#generate-output)
- [Summary](#summary)

### Disclaimer
I'm running [IBM Granite4.2:3b](https://ollama.com/library/granite4.2:3b) LLM locally via Ollama.

### Terminologies
1. Prefill - The phase where the LLM processes all input tokens through the entire model (embedding, positional encoding, and all transformer layers) to build the initial KV cache.
2. Decode - The phase where the LLM generates output tokens.
3. KV Cache - Stored Key and Value vectors from self-attention, reused across decode steps.
4. LLM - Large Language Model

### What am I trying to achieve?
I'm trying to understand a high-level flow of how an LLM receives user input and generates output. There are a lot of nuances about tokens, how they get calculated, how they affect cost and so on. This blog covers what I understood.

### What is a LLM?
A Large Language Model is a neural network trained on massive amounts of text data. It learns patterns in language — grammar, facts, reasoning, tone — by predicting the next token over billions of examples. Once trained, it can generate human-like text, answer questions, summarize documents, write code, and more. It's "large" because of the sheer number of parameters (learned weights) it contains — Granite 4.2:3b has 3 billion of them.

### How Does It Work?
Here is the complete flow from prompt to output. Each section below explains one step in detail.

![LLM Flow: From Prompt to Output](blogs/llm_flow.svg)

You have heard that tokens are expensive, X company used all its tokens and blah blah — but **what are tokens**?
Before understanding tokens, let's understand what an LLM receives as input when a user queries.

Generally, there are two types of prompts:
- System Prompt: These are prompts written to tell the LLM what it is and how it should act. The below prompt tells the LLM to ignore queries not related to Infrastructure. These are basically invisible to users.
  - "You are a DevOps engineer, troubleshoot devs queries. If anything asked that are not related to DevOps, Cloud, SRE, mention you are a DevOps assistant and cannot help with their query."
  - "You are a helpful assistant with access to tools. Use the tools when the user's question requires them. Otherwise, answer directly from your knowledge."

- User Prompt: This is what the user passes to the LLM.
  - Explain me MCP
  - Solve this maths problem?
  - How to cook maggie?


As soon as the user hits enter, the LLM receives System Prompt + User Prompt as a single prompt.

**Example:**
```text
<|im_start|>system
You are a helpful assistant with access to tools. Use the tools when the user's question requires them. Otherwise, answer directly from your knowledge.<|im_end|>
<|im_start|>user
what is LLM?<|im_end|>
<|im_start|>assistant

<think>
The user asks "what is LLM?" which is a simple definition question. No tool needed. I can answer directly. Provide a clear definition: Large Language Model. Maybe mention it's a type of AI that generates text based on patterns learned from large datasets. Keep it concise.
</think>
```

#### TOKENS
In simple words, while training LLMs a list of letters and words is provided with a number associated with each. Similar to ASCII where "a" means [97](https://www.ascii-code.com/97), A means [65](https://www.ascii-code.com/65) and so on. Similarly a JSON file is created with lots of letters and words mapped to numbers.

So the prompt which I have mentioned above gets converted into a list/array of numbers.

For Example - I took some token mapping for word "kubernetes", however I was not able to find the exact word. So, I gathered the similar ones. You can checkout [tokenizer.json](https://huggingface.co/ibm-granite/granite-4.2-3b/raw/main/tokenizer.json) and [tokenizer_config.json](https://huggingface.co/ibm-granite/granite-4.2-3b/blob/main/tokenizer_config.json) for Granite4.2:3b

```json
{
    "ĠKubernetes": 67474,
    "/kubernetes": 80687,
    "ubernetes": 30927,
    "K": 42,
    "k": 74,
    "\"k": 64011,
    "Ķ": 242,
    "ķ": 243,
}
```
Explanation on some sign and tags:
- "Ġ" is used as whitespace by LLM so *"ĠKubernetes"* is equivalent to *" kubernetes"*(a whitespace in start).
- **`<|tag|>`** is used by LLMs to differentiate between prompts and internal token. You can check *tokenizer_config.json* for the same.

Here's a Python snippet that does the same
```python

from transformers import AutoTokenizer, AutoConfig

model = "ibm-granite/granite-4.2-3b"

tokenizer = AutoTokenizer.from_pretrained(model)

def tokenize_list_of_text():
    texts = [
        "kubernetes",
        "Kubernetes Kubernetes",
        "Kubernetes Cluster status"
    ]
    for text in texts:
        tokens = tokenizer.tokenize(text)
        token_ids = tokenizer.encode(text)
        print(text, "-->", tokens, '-->', len(tokens))
```

```text
kubernetes --> ['k', 'ubernetes'] --> 2 --> [74, 30927]
Kubernetes Kubernetes --> ['K', 'ubernetes', 'ĠKubernetes'] --> 3 --> [42, 30927, 67474]
Kubernetes Cluster status --> ['K', 'ubernetes', 'ĠCluster', 'Ġstatus'] --> 4 --> [42, 30927, 36480, 2704]
```

- As I mentioned, "kubernetes" was not present as a single word in the tokenizer.json so LLM divided `k` and `ubernetes`. This is called **Byte Pair Encoding (BPE)** — the tokenizer starts with individual characters and repeatedly merges the most frequent adjacent pairs into longer tokens. The `"merges"` list in tokenizer.json is exactly that sequence of learned merge rules.
```text
merges = [
  [
        "ĠK",
        "ubernetes"
      ],
      [
        "/k",
        "ubernetes"
      ],
]
```
**Note:** Based on model and its tokenizer, the token length and numerical IDs will differ.

**Flow:** Prompt → Token numerical mapping

#### Embedding
Tokens are just numbers at this point — `42` for "K", `30927` for "ubernetes". But a plain number doesn't capture meaning. Is token `42` similar to token `30927`? You can't tell from the numbers alone.

Embeddings solve this. Each token ID gets mapped to a dense vector — a list of numbers that positions the token in a high-dimensional space where similar meanings end up close together. During training, the model learns these vectors so that tokens appearing in similar contexts get similar embeddings. For example "k" which equals to 74 in token number might have embedding [0.343457, 1.231298, 0.975467, 0.551234, ...]. The length of embedding is dependent on the model.

```python
def get_model_config():
    config = AutoConfig.from_pretrained(model)
    print("Vocabulary Size: ", config.vocab_size)
    print("Hidden Size: ", config.hidden_size)
    print("Layers: ", config.num_hidden_layers)
    print("Attention Heads: ", config.num_attention_heads)
```
```text
Vocabulary Size:  100352
Hidden Size:  2560
Layers:  40
Attention Heads:  40
```
- **Vocabulary Size:** The tokenizer has 100,352 token IDs available.
- **Hidden Size:** Each token is represented by a 2560-dimensional vector embedding.
- **Layers:** The model has 40 sequential processing layers.
- **Attention Heads:** Each layer has 40 attention heads.

- The token embedding matrix maps every token ID to a vector.
- Its expected shape is `100352 x 2560`
- That means there are 100,352 rows, each containing 2560 learned numbers.
- **When your tokenizer converts a word or subword into a token ID, the model uses that ID to retrieve its corresponding embedding vector**.

```text
Token IDs: [42, 30927]
Number of token vectors: 2
Embedding dimension per token: 2560
Token 'K' (ID 42) -> length 2560, first 5: [-0.8279586434364319, -1.3079571723937988, 4.063749313354492, -4.968265056610107, 7.593883037567139]
Token 'ubernetes' (ID 30927) -> length 2560, first 5: [-0.8720391392707825, 11.773555755615234, 3.8814187049865723, -9.402481079101562, 3.3150548934936523]
```
**Flow:** Prompt → Token numerical mapping → Embedding corresponding to Token ID

#### Positional Encoding
The embedding matrix maps each token ID to a vector based on *what* the token is — not *where* it appears. That means "The bank approved my loan" and "loan my approved bank The" would produce the exact same set of embeddings, just in a different order. Without position information, the model treats them as identical — it has no concept of word order.

**Positional encoding** solves this by baking position information into each token *before* (or during) the transformer layers. The token embedding alone says "I am the word bank"; positional encoding adds "and I'm at position 2."

The original Transformer paper used additive encoding — a fixed position vector gets added to each token's embedding. But Granite 4.2 uses **RoPE (Rotary Position Embeddings)** which works differently — instead of adding a vector at the embedding stage, it rotates the Q and K vectors *inside* the attention mechanism. The key insight: two tokens that are the same distance apart always get the same rotation, regardless of where they appear in the sentence. So "bank" followed by "loan" gets the same distance signal whether they're at positions 2–3 or positions 50–51.

**Flow:** Prompt → Token numerical mapping → Embedding corresponding to Token ID → Positional Encoding

#### Transformers
[Transformers](https://poloclub.github.io/transformer-explainer/) are the core of an LLM. The whole LLM and GPT wave started after the transformer architecture was introduced. It is a neural network architecture that allows LLMs to predict the next token. But before generating it must understand what is being asked. Let's understand it with a clean example.

Two statements contain the same word but its meaning is totally different. You can tell the difference because you understand the surrounding context.
- The bank approved my loan.
- I sat near the river bank.

And as we saw, for an LLM "bank" would have the same token ID and the same embedding in both cases. It cannot tell the difference in meaning. To solve this, the **transformer** comes into the picture.

Think of a transformer layer as an assembly line with two stations. At the first station (Self Attention), every token looks at the tokens *before* it and figures out which ones are relevant — "loan" seeing "bank" before it learns the sentence is about finance, not a river. At the second station (Feed Forward Network), that updated understanding gets refined further. The input passes through 40 (for Granite) such stations (layers) in sequence, and by the end, every token's representation has been shaped by its context.

##### SELF ATTENTION
In layman's terms, it means making sure a token is aware of its surrounding tokens. It allows tokens to exchange information with other token positions. *How does it work?* Under the hood it runs the Query, Key and Value mechanism.

**What is Query, Key and Value mechanism**?
We will use "The bank approved my loan." example to understand this mechanism.

The statement gets tokenized into *tokens = ["The", "Ġbank", "Ġapproved", "Ġmy", "Ġloan", "."]*

- Query (Q): What information am I looking for? (What does this token need to know?)
- Key (K): What information can I offer? What am I about? (My identity and contextual matching features)
- Value (V): What information will I actually contribute? (The content I provide to tokens that attend to me)

Every token simultaneously produces all three — a Query, a Key, and a Value. But they don't appear out of thin air. Each one is computed by multiplying the token's embedding by a learned weight matrix:

```
Q = embedding × W_Q
K = embedding × W_K
V = embedding × W_V
```
> W_Q, W_K, W_V values are already known by model as it is a pretrained data.

Each attention head has its own set of W_Q, W_K, W_V — that's why different heads produce different Q, K, V for the same token and discover different relationships. No token is special; all of them are both asking and answering at the same time.

> [Each layer has its own weight matrices](https://huggingface.co/ibm-granite/granite-4.2-3b/blob/main/model.safetensors.index.json), and each head's weights are a slice of that layer's matrix. They're different values per head — just stored packed together for computational efficiency (one big matrix multiply is faster than 40 small ones on a GPU).

| Token | Query | Key | Value |
|-------|-------|-----|-------|
| The | Q_the | K_the | V_the |
| bank | Q_bank | K_bank | V_bank |
| approved | Q_approved | K_approved | V_approved |
| my | Q_my | K_my | V_my |
| loan | Q_loan | K_loan | V_loan |
| . | Q_. | K_. | V_. |

**Causal Masking:** LLMs use causal (left-to-right) attention — a token can only attend to tokens at its position or earlier, never to future tokens. This is enforced by a **causal mask** that blocks attention to later positions. So when computing attention for "bank" (position 2), it can only see "The" and itself — not "approved", "my", "loan", or ".":

```
Q_the  × [K_the, ✗,      ✗,          ✗,    ✗,      ✗ ]
Q_bank × [K_the, K_bank,  ✗,          ✗,    ✗,      ✗ ]
Q_appr × [K_the, K_bank,  K_approved, ✗,    ✗,      ✗ ]
Q_my   × [K_the, K_bank,  K_approved, K_my, ✗,      ✗ ]
Q_loan × [K_the, K_bank,  K_approved, K_my, K_loan, ✗ ]
Q_.    × [K_the, K_bank,  K_approved, K_my, K_loan, K_.]

✗ = masked (blocked by causal mask)
```

Only the last token "." sees the entire sentence. Each earlier token builds its understanding from what came before it, never peeking ahead. This is what makes LLMs autoregressive — they process left to right, one token at a time, which is also why KV caching works (a token's K and V never change based on what comes after it).

Self-attention to itself matters because sometimes a token's own identity is the most relevant signal. Think of "I am what I am" — the second "I" needs to attend to itself and to the first "I" to understand they're co-referential.

**So where does V come in?** The Q × K matching gives us attention weights — how much each token should pay attention to every other token. But we still need the actual information to aggregate. That's V. The final output for each token is a weighted sum of all the Value vectors, using those attention weights:

```
Attention(Q, K, V) = softmax(Q × K^T / √d_k) × V
```

So for "loan": it gets high attention weight for "bank" and low for "my". The output embedding for "loan" becomes mostly V_bank + a little V_my + ... — a mix weighted by relevance. That's how "loan" ends up with a representation that knows it's about banking.

There are 6 tokens and in `Granite4.2:3b` 40 attention heads are present. What are *attention heads*? Think of them as multiple reviewers reading the same document — one reviewer checks grammar, another checks logical flow, another checks factual consistency. Similarly, each attention head learns to focus on a different type of relationship between tokens. All 40 heads process every token, each discovering a different relationship. The number of KV heads differs based on models — it can be equal to the number of attention heads, or less. In the current model, only 8 KV heads are there, meaning every 5 attention heads share one KV (Key-Value) head. This is called **Grouped Query Attention (GQA)**.

**What is happening by matching query against keys?**
The initial embedding of a token does not correlate with other tokens. When a query is matched against keys, it generates **attention weights** — how much attention to pay to each position. Those weights then determine how much of each token's Value to include in the output. Based on these weights, the model understands which token is more related to what. Example:
- For **"loan"**, the head may give more attention to:

| key | attention weight |
| -------- | -------- |
| bank | High |
| my | Low |

**Why use so many attention heads?**
Since each head has its own W_Q, W_K, W_V weight matrices, each head learns to look for different things. If all 40 heads process "bank," one head might focus on noun-to-noun relationships (bank → loan), another picks up subject-to-object relationships, another cause-and-effect, and so on. The outputs of all 40 heads are concatenated and mixed together. Finally, the embedding of "bank" gets updated and passed to the next layer. In layman's terms, *different heads learn to focus on different relationships between words in the same sentence.*

**Note:** Attention scores are later converted into probabilistic values via softmax.

##### Feed Forward Network
It takes the output of the Self Attention phase and transforms it further. Attention figured out which tokens are relevant to each other — "bank" is closely related to "loan" and "approved" in this sentence. The FFN then refines that contextual representation using its learned weights, which is where much of the model's "world knowledge" lives. This happens at every transformer layer.

The LLM has now processed the inputs. Everything up to this point — tokenization, embedding lookup, positional encoding, and all 40 transformer layers — is the **Prefill** phase. The model processed the entire prompt in parallel and built the KV cache along the way.

**Flow:** Prompt → Token numerical mapping → Embedding corresponding to Token ID → Positional Encoding → Transformers (Self attention via Q, K, V → FFN) → generates meaningful embeddings

**Note:** After passing through all 40 transformer layers, the model holds a matrix of 6 rows (one per token in our example) × 2,560 columns. Because Row 6 (the last token ".") is the only vector that has attended to the complete prompt (thanks to causal masking), the model slices out just Row 6 — a single vector of 2,560 numbers.

#### Generate Output
This is the **Decode** phase — the model generates tokens one at a time.

**User Prompted:** What is the full form of LLM?

After processing the prompt through its Transformer layers, the model produces a set of scores called **logits** for possible next tokens. Token? Again? Yes, whatever the model outputs is also a token.

**Logits:** Deciding what comes next. The model's final layer produces a score for every token in its vocabulary — all 100,352 of them — in a single matrix multiplication. It doesn't search or filter; every token gets a score simultaneously. These scores are called **logits**. The highest-scoring tokens are the ones the model considers most likely to come next. 

**`lm_head`:** A giant table inside the model weights containing 100,352 columns — one column of 2,560 learned numbers for every single token in Granite's vocabulary.

| H | S | ubernetes | ... | 100,352 token |
| -------- | -------- | -------- | -------- | -------- |
| H_em1 | S_em1 | ubernetes_em1 | ..._em1 | 100352_em1 |
| H_em2 | S_em2 | ubernetes_em2 | ..._em2 | 100352_em2 |
| H_em3 | S_em3 | ubernetes_em3 | ..._em3 | 100352_em3 |
| H_em4 | S_em4 | ubernetes_em4 | ..._em4 | 100352_em4 |
| ... | ... | ... | ... | ... |
| H_em2560 | S_em2560 | ubernetes_em2560 | ..._em2560 | 100352_em2560 |

Now, the Row 6 embedding `[1 × 2560]` gets multiplied with the above table `[1 × 2560] × [2560 × 100352]` = `[1 × 100352]` and the output of each multiplication is a **logit**.

Example:
| Vocabulary | Logits |
| -------- | -------- |
| Large | 8.2 |
| Long | 3.1 |
| Loose | 1.4 |
| Leg | -1.2 |

**Softmax:** The logits are then converted into probabilities that sum to 100%:
| Vocabulary | Probability |
| -------- | -------- |
| Large | 89.8% |
| Long | 5.7% |
| Loose | 3.4% |
| Leg | 1.1% |

**Sampling:** Selecting the next token. Chooses a token probabilistically but based on controls can allow less likely candidates to be selected.
Two important controls are:
- **Temperature:** Controls how sharp or flat the probability distribution is. It scales the logits *before* softmax. Lower values (e.g. 0.2) make the distribution sharper — the highest-probability token dominates and the output becomes more predictable. Higher values (e.g. 1.5) flatten the distribution — lower-probability tokens get a better chance, making the output more creative and varied.
- **Top-P**: Restricts sampling to the smallest group of highest probability tokens whose cumulative probability reaches the configured threshold.

Now, "Large" is generated but it still has to find the "LM" value. For this, the model will use the "Large" token embedding and match it against the KV pairs, going through the same 40 transformer layers. The KV pairs have a cache from the previous iteration, and when "Large" gets matched, the new representation also gets stored in the cache. This method is called **Autoregressive Generation** — each newly generated token becomes part of the context for predicting the next token.

> **What happens when "Large" re-enters the Transformer?**
> Q_large, K_large, and V_large are computed fresh from the "Large" embedding. K_large and V_large get appended to the KV Cache, which already holds the keys and values from all previous tokens (the entire prompt + any previously generated tokens). Then only Q_large is matched against all cached keys — the previous tokens' queries (Q_the, Q_bank, etc.) are not recomputed. Their attention was already calculated during their own step. This is the whole point of the cache — you don't redo work. Without it, every new token would require reprocessing the entire sequence, and generation would get quadratically slower as the output grows.
>
> This works because of **causal masking** (explained above) — a token's K and V never change based on what comes after it, which is what makes the cache valid.


### Summary
When a prompt is sent to an LLM, it gets converted into tokens where each token is mapped to a token ID. A token ID doesn't carry meaning on its own, so each ID is mapped to a vector embedding (learned during model training). This embedding doesn't tell the model about the token's position in the sentence, so position information is baked in — Granite uses RoPE, which encodes position by rotating Q and K vectors inside the attention mechanism.

Now these embeddings are sent to the transformer. The transformer has N number of layers (40 in Granite) where each layer performs the self-attention mechanism. Self-attention means "how is a token related to another token." This mechanism provides an attention score to each token via the Q, K and V mechanism. Each token gets matched against all previous tokens and itself, never future tokens — this is called **causal masking** and it is an important concept. Based on attention scores, the model understands which token is more related to which. The output of attention is sent to the Feed Forward Network (FFN) that refines the contextual representation using its learned weights. This happens at each layer. Transformers help the model understand what the user is asking.

Now to generate output, the model produces scores (logits) for every token in its vocabulary, which get converted to probability scores via softmax. Based on temperature and other controls, the selection of the next token is decided. Lower the temperature value, the highest-probability token dominates and output becomes more predictable.

Once a token is generated, it goes back to the transformer layers where new Q, K and V get created for it. Now Q_token gets matched against all previous tokens whose K and V are already cached (thanks to **causal masking**). This is called autoregressive generation.


GitHub Repo - [Superintelligence/llm](https://github.com/navsin189/superintelligence/blob/main/llm/tokenizer.py)