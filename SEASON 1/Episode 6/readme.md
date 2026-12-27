<div align="center">

# Namaste AI Notes — Episode 6: How LLMs Work (Neural Networks, Transformers & Attention)

**By Manikant Mishra** · 27 Dec, 2026 · 15 min read

![Author](https://img.shields.io/badge/Author-Manikant%20Mishra-informational?style=for-the-badge)
![Date](https://img.shields.io/badge/Updated-27%20Dec%2C%202026-lightgrey?style=for-the-badge)
![Series](https://img.shields.io/badge/Series-Namaste%20AI-blueviolet?style=for-the-badge)
![Episode](https://img.shields.io/badge/Episode-06%20Transformers%20%26%20Attention-blue?style=for-the-badge)
![Topics](https://img.shields.io/badge/Topics-Neural%20Networks%20%7C%20Self--Attention%20%7C%20FFN%20%7C%20Softmax-success?style=for-the-badge)

</div>

---

## Table of Contents
1. [Neural Networks: The Computational Mind](#neural-networks-the-computational-mind)
2. [How Next-Token Generation Loops Until Completion](#how-next-token-generation-loops-until-completion)
3. [Breaking Down GPT: Generative Pre-trained Transformer](#breaking-down-gpt-generative-pre-trained-transformer)
4. [Attention and Self-Attention Explained](#attention-and-self-attention-explained)
5. [Inside a Transformer Block: Complete Architecture Flow](#inside-a-transformer-block-complete-architecture-flow)
6. [Layer Normalization (LayerNorm)](#layer-normalization-layernorm)
7. [Multi-Head Causal (Masked) Self-Attention](#multi-head-causal-masked-self-attention)
8. [Residual (Skip) Connections](#residual-skip-connections)
9. [Feed-Forward Network (FFN)](#feed-forward-network-ffn)
10. [Linear Layer and Softmax: Producing the Final Prediction](#linear-layer-and-softmax-producing-the-final-prediction)
11. [Authors of Attention Is All You Need (2017)](#authors-of-attention-is-all-you-need-2017)
12. [Interactive Visualizers and Further Reading](#interactive-visualizers-and-further-reading)
13. [Episode 6 Action Checklist](#episode-6-action-checklist)

---

## Neural Networks: The Computational Mind

Humans make smart decisions using our brain. Modern AI machines achieve intelligence through a computational equivalent: the **Neural Network**.

Consider the incomplete sentence: `"The Pizza is _____"`

Possible next words include *hot*, *cold*, *delicious*, *round*, or *tasty*. Choosing which token comes next is the job of the **Neural Network**:
1. The input sentence is split into **tokens**.
2. Tokens are converted into numerical **embeddings** (vectors).
3. That array of embeddings enters the **Neural Network**, which computes the most probable next token.

---

## How Next-Token Generation Loops Until Completion

An LLM does not generate an entire paragraph in one single jump. It operates in an **autoregressive loop**—predicting one token, appending it to the prompt, and feeding the updated sequence right back into the network:

```mermaid
flowchart LR
    IN["Input Sentence<br/>'The Pizza is'"] --> TOK["Tokenizer &<br/>Embeddings"]
    TOK --> NN["Neural Network<br/>(Transformer)"]
    NN --> NEXT["Predicted Next Token<br/>'hot'"]
    NEXT --> CHK{"Stopping Condition Met?<br/>(EOS Token / Max Length)"}
    CHK -- "No (Append & Repeat)" --> IN
    CHK -- "Yes" --> DONE["Final Complete Response"]

    style IN fill:#1e293b,stroke:#475569,color:#ffffff
    style TOK fill:#0284c7,stroke:#0c4a6e,color:#ffffff
    style NN fill:#4f46e5,stroke:#312e81,color:#ffffff
    style NEXT fill:#7c3aed,stroke:#4c1d95,color:#ffffff
    style DONE fill:#16a34a,stroke:#14532d,color:#ffffff
```

* **When does it stop?** Termination is controlled by stopping logic built into the LLM—most commonly when the model predicts a special **End-of-Sequence (`EOS`)** token or reaches a configured token limit.

---

## Breaking Down GPT: Generative Pre-trained Transformer

**GPT** stands for **Generative Pre-trained Transformer**.

| Letter | Term | What It Means |
| :--- | :--- | :--- |
| **G** | **Generative** | Generates fresh answers from learned patterns instead of purely retrieving stored copies (*"Ye ratta nahi marta, ye samajh ke jawab deta hai"*). |
| **P** | **Pre-trained** | Already trained beforehand on massive corpora of text, code, and knowledge. |
| **T** | **Transformer** | The breakthrough neural network architecture introduced by Google in 2017 (*Attention Is All You Need*) that reads entire blocks of text in parallel using attention—replacing older sequential **RNNs** and **LSTMs**. |

> [!NOTE]
> **GPT vs. ChatGPT:** "GPT" is not exclusive to ChatGPT. Virtually all modern frontier LLMs (ChatGPT, Claude, Gemini, Llama, DeepSeek) are built on Generative Pre-trained Transformer architectures—OpenAI was simply the first mover to brand its assistant **ChatGPT**.

> **Core Hierarchy:** The heart of the modern LLM Neural Network is the **Transformer**, and the heart of the Transformer is **Attention**.

---

## Attention and Self-Attention Explained

* **Attention:** A mechanism that allows a model to decide *which* parts of the input matter most for the current prediction—and *how much* weight to assign each part while ignoring less relevant noise.
* **Self-Attention:** Every token in a sentence examines all surrounding tokens simultaneously to build contextual relationships.

Consider: *"The **cat** sat on the mat because **it** was tired."*

```mermaid
flowchart LR
    W1["The"] --- W2["cat"] --- W3["sat"] --- W4["on"] --- W5["the"] --- W6["mat"] --- W7["because"] --- W8["it"] --- W9["was tired"]

    W8 -. "Strong Self-Attention<br/>('it' refers to 'cat')" .-> W2
    W8 -. "Weak Attention" .-> W6

    style W2 fill:#16a34a,stroke:#14532d,color:#ffffff
    style W8 fill:#7c3aed,stroke:#4c1d95,color:#ffffff
    style W6 fill:#475569,stroke:#1e293b,color:#ffffff
```

Before 2017, older architectures like RNNs processed tokens one by one and routinely lost track of long-range relationships. Self-Attention solved this by connecting related tokens directly across the entire sequence.

---

## Inside a Transformer Block: Complete Architecture Flow

Before entering the Transformer layers, input text is converted into **Token Embeddings** and combined with **Positional Embeddings**. Inside the Transformer, data flows through repeated blocks of normalization, attention, skip connections, and feed-forward layers before reaching the final prediction stage:

```mermaid
flowchart TD
    IN["Input Tokens"] --> EMB["Token Embedding + Positional Embedding"]
    EMB --> LN1["Layer Normalization (LayerNorm)"]
    LN1 --> MHA["Multi-Head Causal Self-Attention<br/>(Tokens Communicate)"]
    MHA --> ADD1["Residual / Skip Connection (+)"]
    EMB -. "Skip Input (x)" .-> ADD1

    ADD1 --> LN2["Layer Normalization (LayerNorm)"]
    LN2 --> FFN["Feed-Forward Network (FFN)<br/>(Each Token Processes Independently)"]
    FFN --> ADD2["Residual / Skip Connection (+)"]
    ADD1 -. "Skip Input" .-> ADD2

    ADD2 --> LNF["Final Layer Normalization"]
    LNF --> LIN["Linear Layer<br/>(Projects to Vocabulary Scores)"]
    LIN --> SOFT["Softmax Layer<br/>(Converts Scores to % Probabilities)"]
    SOFT --> OUT["Predicted Next Token"]

    style IN fill:#1e293b,stroke:#475569,color:#ffffff
    style EMB fill:#0284c7,stroke:#0c4a6e,color:#ffffff
    style LN1 fill:#475569,stroke:#1e293b,color:#ffffff
    style MHA fill:#4f46e5,stroke:#312e81,color:#ffffff
    style ADD1 fill:#0d9488,stroke:#134e4a,color:#ffffff
    style LN2 fill:#475569,stroke:#1e293b,color:#ffffff
    style FFN fill:#7c3aed,stroke:#4c1d95,color:#ffffff
    style ADD2 fill:#0d9488,stroke:#134e4a,color:#ffffff
    style LNF fill:#475569,stroke:#1e293b,color:#ffffff
    style LIN fill:#d97706,stroke:#78350f,color:#ffffff
    style SOFT fill:#d97706,stroke:#78350f,color:#ffffff
    style OUT fill:#16a34a,stroke:#14532d,color:#ffffff
```

---

## Layer Normalization (LayerNorm)

As vectors pass through dozens of mathematical matrix operations across layers, internal numbers (activations) can explode to huge values or vanish toward zero.

| Aspect | Explanation |
| :--- | :--- |
| **The Problem** | Numerical activations can grow too large or shrink too small, making training unstable or painfully slow. |
| **The Fix** | **LayerNorm** rescales the numbers inside each layer so they maintain a stable distribution—targeting a **mean (average) of `0`** and a **variance (spread) of `1`**. |
| **The Goal** | Keeps math numerically stable so deep Transformers learn smoothly without breaking. |

> [!TIP]
> **Open Research Question:** When Layer Normalization rescales numbers inside a layer, does the model lose important information or "memory"? Research how learnable scale (`gamma`) and shift (`beta`) parameters in LayerNorm address this and add your findings here.

---

## Multi-Head Causal (Masked) Self-Attention

You will see the attention block referred to by several overlapping names: **Attention**, **Self-Attention**, **Masked Attention**, **Causal Self-Attention**, and **Multi-Head Attention**. Here is what each qualifier adds:

### 1. Masked / Causal Self-Attention
* **Masked:** Hides future tokens in the sequence.
* **Causal:** Respects cause-and-effect order (past leads to future). Information flows strictly in one direction: **past to present**.
* Every token can attend to **itself and all earlier tokens**, but is **blocked from peeking at future tokens** (which would be cheating during next-word prediction).

| Current Token | Tokens It Can See (Allowed) | Tokens Hidden (Masked) |
| :--- | :--- | :--- |
| `The` | `The` | `cat`, `sat`, `down` |
| `cat` | `The`, `cat` | `sat`, `down` |
| `sat` | `The`, `cat`, `sat` | `down` |
| `down` | `The`, `cat`, `sat`, `down` | *(none)* |

### 2. Multi-Head Attention
Instead of running a single attention pass, the Transformer runs **many self-attention heads in parallel**. Each head can specialize in tracking a different relationship at the same time (for example, one head tracks pronouns, another tracks grammar, and another tracks topic context).

> **Combined Definition:** **Multi-Head Causal Self-Attention** allows every token to gather context from previous tokens across multiple parallel attention heads while strictly preventing it from looking into the future.

---

## Residual (Skip) Connections

A **Residual Connection** (also called a **Skip Connection**) creates a direct shortcut that bypasses a layer and **adds the original input back** to the layer's output:

$$\text{Output} = x + \text{Attention}(x)$$

### Worked Numeric Example

```mermaid
flowchart LR
    X["Original Input (x)<br/>[1.0, 2.0, 3.0]"] --> ATT["Attention Layer<br/>Attention(x) = [0.2, -0.5, 0.7]"]
    ATT --> PLUS["Add (+)<br/>x + Attention(x)"]
    X -. "Skip Connection" .-> PLUS
    PLUS --> RES["Updated Vector<br/>[1.2, 1.5, 3.7]"]

    style X fill:#1e293b,stroke:#475569,color:#ffffff
    style ATT fill:#4f46e5,stroke:#312e81,color:#ffffff
    style PLUS fill:#0d9488,stroke:#134e4a,color:#ffffff
    style RES fill:#16a34a,stroke:#14532d,color:#ffffff
```

> [!IMPORTANT]
> **Why Residual Connections Matter:** A Transformer layer does **not** throw away what it already knows and rebuild representations from scratch. Instead, each layer learns a targeted **update** and adds it directly on top of the existing representation.

---

## Feed-Forward Network (FFN)

After Multi-Head Attention and its residual connection (followed by another LayerNorm), data enters the **Feed-Forward Network (FFN)**—a hidden multi-layer neural network that refines each token's embedding.

| Sub-Layer | How Tokens Interact | Mental Model |
| :--- | :--- | :--- |
| **Self-Attention** | Tokens look at **other tokens** in the sequence (e.g., `"bank"` checks `"river"`) | **Communication:** Tokens talk to each other to gather context |
| **Feed-Forward Network (FFN)** | Each token is processed **independently** through hidden layers | **Thinking:** Each token individually processes and refines what it learned |

> **Rule of Thumb:** *Attention lets tokens communicate; FFN lets each token process what it learned.*

---

## Linear Layer and Softmax: Producing the Final Prediction

After the final Transformer block and Layer Normalization, the model converts its internal numerical representation into an actual predicted next word using two final layers:

```mermaid
flowchart LR
    H["Final Token Representation<br/>(Hidden Vector)"] --> LIN["Linear Layer<br/>(Maps to Raw Scores for Every Word in Vocab)"]
    LIN --> SOFT["Softmax Layer<br/>(Converts Raw Scores to % Adding Up to 100%)"]
    SOFT --> PROB["Probabilities Example:<br/>pizza: 62% | cat: 18%<br/>dog: 12% | car: 8%"]
    PROB --> PICK["Selected Next Token:<br/>'pizza'"]

    style H fill:#4f46e5,stroke:#312e81,color:#ffffff
    style LIN fill:#d97706,stroke:#78350f,color:#ffffff
    style SOFT fill:#7c3aed,stroke:#4c1d95,color:#ffffff
    style PROB fill:#0284c7,stroke:#0c4a6e,color:#ffffff
    style PICK fill:#16a34a,stroke:#14532d,color:#ffffff
```

* **Linear Layer:** A mathematical projection that changes the vector's shape to output one raw score (logit) for every token in the model's vocabulary.
* **Softmax Layer:** Acts like a referee, converting all raw scores into clean **percentages that sum to 100%** so the model can select the next token.

---

## Authors of Attention Is All You Need (2017)

The eight researchers behind the landmark 2017 Transformer paper:

| Author | Profile | Contact |
| :--- | :--- | :--- |
| **Ashish Vaswani** | [LinkedIn](https://www.linkedin.com/in/ashish-vaswani-99892181) | `avaswani@google.com` |
| **Noam Shazeer** | [LinkedIn](https://www.linkedin.com/in/noam-shazeer-73238914) | `noam@google.com` |
| **Niki Parmar** | [LinkedIn](https://www.linkedin.com/in/nikiparmar) | `nikip@google.com` |
| **Jakob Uszkoreit** | [LinkedIn](https://www.linkedin.com/in/jakob-uszkoreit-6b586071) | `usz@google.com` |
| **Llion Jones** | [LinkedIn](https://www.linkedin.com/in/llion-jones-06752011) | `llion@google.com` |
| **Aidan N. Gomez** | [LinkedIn](https://www.linkedin.com/in/aidangomez) | `aidan@cs.toronto.edu` |
| **Lukasz Kaiser** | [LinkedIn](https://www.linkedin.com/in/%C5%82ukasz-kaiser-6091391) | `lukaszkaiser@google.com` |
| **Illia Polosukhin** | [LinkedIn](https://www.linkedin.com/in/illia-polosukhin-77b6538) | `illia.polosukhin@gmail.com` |

---

## Interactive Visualizers and Further Reading

* **3D Interactive LLM Walkthrough:** [LLM Visualization — Brendan Bycroft](https://bbycroft.net/llm) (Step visually through Embeddings, LayerNorm, Multi-Head Attention, FFN, Linear, and Softmax)
* **Minimal Code Implementation:** [nanoGPT by Andrej Karpathy — GitHub](https://github.com/karpathy/nanoGPT)
* **Foundational Paper:** [Attention Is All You Need (2017 PDF)](https://arxiv.org/pdf/1706.03762)
* **Diagram Reference:** Orange Cyberdefense — *Forging Forward with GenAI*

---

## Episode 6 Action Checklist

- [ ] Trace the full **autoregressive generation loop** from input tokens to the `EOS` stopping condition.
- [ ] Explain each component inside a Transformer block: **LayerNorm**, **Multi-Head Causal Self-Attention**, **Residual Connections**, **FFN**, **Linear**, and **Softmax**.
- [ ] Open [bbycroft.net/llm](https://bbycroft.net/llm) and step interactively through a live Transformer forward pass.
- [ ] Research the open question on whether **Layer Normalization** causes information loss and document your answer in your notes.
- [ ] Browse [Andrej Karpathy's nanoGPT](https://github.com/karpathy/nanoGPT) to see how these exact blocks translate into Python code before moving on to **Episode 7 (Model Training)**.

---

<div align="center">
  <sub>Notes by <b>Manikant Mishra</b> · Updated 27 Dec, 2026 · Namaste AI Series</sub>
</div>
