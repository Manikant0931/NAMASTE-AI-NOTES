<div align="center">

# Namaste AI Notes — Episode 9: How AI Learns to Reason (Reward Models & Thinking)

**By Manikant Mishra** · 27 Dec, 2026 · 16 min read

![Author](https://img.shields.io/badge/Author-Manikant%20Mishra-informational?style=for-the-badge)
![Date](https://img.shields.io/badge/Updated-27%20Dec%2C%202026-lightgrey?style=for-the-badge)
![Series](https://img.shields.io/badge/Series-Namaste%20AI-blueviolet?style=for-the-badge)
![Episode](https://img.shields.io/badge/Episode-09%20AI%20Reasoning-blue?style=for-the-badge)
![Topics](https://img.shields.io/badge/Topics-Chain%20of%20Thought%20%7C%20RLVR%20%7C%20ToT%20%7C%20GoT-success?style=for-the-badge)

</div>

---

## Table of Contents
1. [Can AI Truly Reason?](#can-ai-truly-reason)
2. [Direct Generation vs. Reasoning-Oriented Generation](#direct-generation-vs-reasoning-oriented-generation)
3. [Reasoning Models and Inference-Time Computation](#reasoning-models-and-inference-time-computation)
4. [Chain of Thought (CoT) and The Overthinking Trap](#chain-of-thought-cot-and-the-overthinking-trap)
5. [RLHF vs. RLVR / RLVF (Verifiable Rewards)](#rlhf-vs-rlvr--rlvf-verifiable-rewards)
6. [The 3 Types of Evaluators (Judges)](#the-3-types-of-evaluators-judges)
7. [Reasoning Structures: CoT vs. Tree of Thoughts vs. Graph of Thoughts](#reasoning-structures-cot-vs-tree-of-thoughts-vs-graph-of-thoughts)
8. [Historical Note: Google Brain and DeepMind](#historical-note-google-brain-and-deepmind)
9. [Limits of Reasoning Models and The Core AI Triad](#limits-of-reasoning-models-and-the-core-ai-triad)
10. [End-of-Chapter Reflection and Interview Questions](#end-of-chapter-reflection-and-interview-questions)
11. [Recommended Papers and Tools](#recommended-papers-and-tools)
12. [Episode 9 Action Checklist](#episode-9-action-checklist)

---

## Can AI Truly Reason?

Standard LLMs can easily explain quantum physics, draft a book on DNA science, or add simple numbers. Yet when older models faced multi-step logic, tricky math, or complex debugging, they often failed confidently.

Think about how humans make thoughtful decisions:
* **Choosing a vacation:** You recall past trips, weigh places you loved against new destinations, and make a reasoned decision.
* **Choosing a thoughtful gift:** You consider history, personal preferences, and usefulness—which is why you would never gift someone scissors or a knife.

Traditional LLMs rely mostly on **direct generation**—producing immediate next-token responses shaped by pre-training and post-training. Modern AI takes a major leap forward with **Reasoning-Oriented Generation**: teaching models to pause, work through problems step by step, and verify logic before outputting a final answer.

---

## Direct Generation vs. Reasoning-Oriented Generation

```mermaid
flowchart TD
    Q["Complex User Problem"]

    subgraph Direct["Direct Generation (Fast Pattern Matching)"]
        D1["Immediate Next-Token Prediction"] --> D2["Fast Output<br/>(High Risk of Logic Traps)"]
    end

    subgraph Reason["Reasoning-Oriented Generation (Deliberate Thinking)"]
        R1["Break Problem Into Sub-Steps"] --> R2["Evaluate Options & Check Logic"]
        R2 --> R3["Self-Correct Edge Cases"]
        R3 --> R4["Verified Final Answer"]
    end

    Q --> D1
    Q --> R1

    style Q fill:#1e293b,stroke:#475569,color:#ffffff
    style D2 fill:#dc2626,stroke:#7f1d1d,color:#ffffff
    style R1 fill:#0284c7,stroke:#0c4a6e,color:#ffffff
    style R2 fill:#4f46e5,stroke:#312e81,color:#ffffff
    style R3 fill:#7c3aed,stroke:#4c1d95,color:#ffffff
    style R4 fill:#16a34a,stroke:#14532d,color:#ffffff
```

### Worked Examples: Why Step-by-Step Reasoning Wins

| Problem | Fast Direct Guess (Common Trap) | Reasoning-Oriented Step-by-Step Solution |
| :--- | :--- | :--- |
| **Apple Word Problem:** John has 2 apples, eats 1, buys 4 more, and gives half to Mary. How many left? | Guesses a whole number based on similar riddles | Starts with `2` -> eats `1` (`1` left) -> buys `4` (`5` total) -> gives half (`5 / 2 = 2.5`). **Answer: `2.5` apples.** |
| **Percentage Trap:** A company grows revenue by `20%`, then loses `20%`. What is the net change? | Sees `+20%` and `-20%` and guesses **`0%`** | Start at `100` -> `+20%` gives `120` -> `-20%` leaves `80% of 120 = 96`. **Answer: `4%` net decrease.** |
| **Code Debugging:** A line throws a runtime error | Immediately says *"Delete this line"* | Inspects requirements, traces surrounding code, checks edge cases, tests hypotheses, and fixes the root cause. |

> [!NOTE]
> **Direct vs. Reasoning Trade-Off:** For simple factual lookups or straightforward generation, thinking longer adds unnecessary latency with little value. For coding, math, research, and multi-constraint planning, deliberate step-by-step computation dramatically improves accuracy.

---

## Reasoning Models and Inference-Time Computation

> **Definition:** **Reasoning Models** are specialized AI systems that spend extra computation during **inference** to pause, explore intermediate steps, verify assumptions, and retry before giving a final answer.

* **A New Scaling Dimension:** Historically, AI intelligence scaled mostly by increasing **training compute**. Today, **inference-time compute** (how much useful computation a model performs while answering) and **post-training** are major drivers of capability.
* **Notable Milestone — DeepSeek-R1:** Demonstrated publicly how Reinforcement Learning can incentivize strong step-by-step reasoning chains directly before answering (visible in modern reasoning model UIs as a "thinking" phase).
* **Reinforcement Learning Heritage:** RL-driven reasoning builds on decades of research—most famously **AlphaGo (2016)**, which used Reinforcement Learning to defeat Go world champion Lee Sedol **4 games to 1**.

---

## Chain of Thought (CoT) and The Overthinking Trap

**Chain of Thought (CoT)** refers to generating explicit intermediate reasoning steps before arriving at the final conclusion.

### Classic Intuition Test: The Bat and Ball Problem
> **Question:** A bat and a ball together cost **INR 110**. The bat costs **INR 100 more** than the ball. How much does the ball cost?

* **Fast Intuitive Guess:** Most humans immediately blurt out `INR 10` (which would make the bat `INR 110` and the total `INR 120`—wrong).
* **Chain-of-Thought Algebraic Solution:**
  Let the cost of the ball be $x$. Then the bat costs $x + 100$:

  $$x + (x + 100) = 110$$
  $$2x = 110 - 100$$
  $$2x = 10 \implies x = 5$$

  **Correct Answer:** The ball costs **INR 5** (and the bat costs **INR 105**).

### Beware of Overthinking

> [!WARNING]
> **More Thinking Does Not Guarantee Perfection:**
> * More reasoning tokens increase the *probability* of reaching the right answer, but never guarantee certainty.
> * **Overthinking:** Research shows that pushing the reasoning budget past a useful threshold leads to diminishing returns—and can even cause a model to second-guess and **abandon an initially correct answer**.

---

## RLHF vs. RLVR / RLVF (Verifiable Rewards)

In Episode 8, we covered **RLHF** (using human preferences to train a Reward Model). However, not every task needs a subjective human judge.

**RLVR / RLVF (Reinforcement Learning from Verifiable Rewards / Feedback)** trains models on tasks that have an **objective, undeniable right or wrong answer**, verified automatically by code, compilers, or mathematical rules.

```mermaid
flowchart LR
    TASK{"Is the Task Answer<br/>Objectively Verifiable?"}

    TASK -- "No (Subjective Taste)<br/>e.g., Travel Itinerary, Tone, Essay" --> HUM["Human Evaluators Rank Outputs"]
    HUM --> RLHF["RLHF<br/>(Preference-Based Reward Model)"]

    TASK -- "Yes (Exact Truth / Tests)<br/>e.g., Math, Coding Unit Tests, Chess" --> AUTO["Automated Program / Compiler / Rules"]
    AUTO --> RLVR["RLVR / RLVF<br/>(Objective Verifiable Reward Signal)"]

    style TASK fill:#1e293b,stroke:#475569,color:#ffffff
    style HUM fill:#d97706,stroke:#78350f,color:#ffffff
    style RLHF fill:#7c3aed,stroke:#4c1d95,color:#ffffff
    style AUTO fill:#0284c7,stroke:#0c4a6e,color:#ffffff
    style RLVR fill:#16a34a,stroke:#14532d,color:#ffffff
```

| Dimension | RLHF (Human Feedback) | RLVR / RLVF (Verifiable Feedback) |
| :--- | :--- | :--- |
| **Best Domain** | Subjective tasks (writing style, helpfulness, travel plans, tone) | Objective tasks (`5 + 5`, math problems, coding tests, chess) |
| **Who Evaluates?** | Human reviewers (slow, expensive, subjective) | Automated verifiers, unit tests, or strict rules (fast, objective) |
| **Signal Strength** | Noisy and approximate (humans can disagree) | Clean, exact, and scalable reward signal |

---

## The 3 Types of Evaluators (Judges)

Modern AI pipelines rely on three primary categories of evaluators to score model outputs:

| Evaluator Type | How It Works | Strengths | Limitations |
| :--- | :--- | :--- | :--- |
| **1. Deterministic Evaluator** | Checks exact answers, compilers, unit tests, or schema validators | **Best whenever possible:** 100% objective, fast, reproducible | Works only for verifiable, rule-based domains |
| **2. Human Evaluator** | People or domain experts inspect and grade responses | Captures nuance, ethics, and real human taste | Slow, expensive, hard to scale, subject to human disagreement |
| **3. Model Evaluator (LLM-as-a-Judge)** | Uses another LLM to grade and rank outputs | Scalable and much faster/cheaper than human reviewers | Vulnerable to biases (such as **position bias**, where answer order skews scoring) and reliability gaps |

---

## Reasoning Structures: CoT vs. Tree of Thoughts vs. Graph of Thoughts

Researchers have expanded linear step-by-step reasoning into richer search structures:

```mermaid
flowchart TD
    subgraph CoT["1. Chain of Thought (Linear)"]
        C1["Step 1"] --> C2["Step 2"] --> C3["Step 3"] --> C4["Answer"]
    end

    subgraph ToT["2. Tree of Thoughts (Branch & Backtrack)"]
        T0["Problem"] --> T1["Path A"]
        T0 --> T2["Path B"]
        T1 --> T1F["Dead End (Backtrack)"]
        T2 --> T2S["Evaluated Valid Path"] --> TANS["Answer"]
    end

    subgraph GoT["3. Graph of Thoughts (Network & Merge)"]
        G0["Problem"] --> G1["Idea A"]
        G0 --> G2["Idea B"]
        G1 --> G3["Synthesized Thought"]
        G2 --> G3
        G3 -. "Refine / Loop" .-> G1
        G3 --> GANS["Answer"]
    end

    style C4 fill:#0284c7,stroke:#0c4a6e,color:#ffffff
    style T1F fill:#dc2626,stroke:#7f1d1d,color:#ffffff
    style TANS fill:#4f46e5,stroke:#312e81,color:#ffffff
    style G3 fill:#7c3aed,stroke:#4c1d95,color:#ffffff
    style GANS fill:#16a34a,stroke:#14532d,color:#ffffff
```

| Strategy | Mental Model | How It Solves Hard Problems |
| :--- | :--- | :--- |
| **Chain of Thought (CoT)** | Single straight line | Generates sequential intermediate steps from prompt to final answer |
| **Tree of Thoughts (ToT)** | Branching puzzle solver | Explores multiple candidate paths in parallel, checks progress, and **backtracks** when an idea fails |
| **Graph of Thoughts (GoT)** | Interconnected mind map | Breaks problems into a network of nodes that can **branch, loop, refine, and merge** multiple insights together |

---

## Historical Note: Google Brain and DeepMind

Two powerhouse Google AI research divisions shaped much of modern deep learning and RL before officially merging in **2023** into a single organization: **Google DeepMind**.

| Original Lab | Founded / Joined Google | Core Historical Focus |
| :--- | :--- | :--- |
| **Google Brain** | Founded in **2011** | Large-scale deep learning and neural networks powering everyday products like Google Translate and Google Photos (and co-creating the Transformer) |
| **DeepMind** | Acquired by Google in **2014** | Artificial General Intelligence (AGI), strategic game mastery (AlphaGo), and deep scientific breakthroughs |

---

## Limits of Reasoning Models and The Core AI Triad

> [!IMPORTANT]
> **Visible Reasoning Is Not Necessarily Faithful:** The step-by-step "thinking" text displayed by a reasoning model does not always faithfully reflect the exact hidden internal computations that produced its final answer.

Even advanced reasoning models still have real limits:
* They can **hallucinate** convincing but fabricated details.
* They can make **arithmetic slips** without external calculators or code execution.
* They can **misunderstand ambiguous requirements** or build long reasoning chains on **false assumptions**.

### The Complete Modern AI Capability Formula

```mermaid
flowchart LR
    K["Knowledge<br/>(Pre-Trained Patterns & Facts)"] --> AI["Capable Modern AI System"]
    R["Reasoning<br/>(CoT, RLVR & Inference Compute)"] --> AI
    T["Tools<br/>(Code Execution, Search, APIs & DBs)"] --> AI

    style K fill:#0284c7,stroke:#0c4a6e,color:#ffffff
    style R fill:#4f46e5,stroke:#312e81,color:#ffffff
    style T fill:#0d9488,stroke:#134e4a,color:#ffffff
    style AI fill:#16a34a,stroke:#14532d,color:#ffffff
```

Reasoning alone is not enough—combining **Knowledge + Reasoning + Tools** unlocks reliable real-world engineering systems (we dive into **Tools** next).

---

## End-of-Chapter Reflection and Interview Questions

1. Can a reasoning model still **hallucinate**?
2. Does **more thinking** always produce a better answer?
3. What is the difference between **direct generation** and **reasoning-oriented generation**?
4. What is **Chain of Thought (CoT)**?
5. Why does a reasoning model require **more computation during inference**?
6. What is a **Reward Model**, and why is it needed?
7. What is the difference between **RLHF** and **RLVR / RLVF**?
8. Why are some tasks easy to verify automatically while others require human evaluation?
9. What is **LLM-as-a-Judge**?
10. What are the limitations and possible biases (such as position bias) of using an **LLM as a judge**?
11. What is **Reward Hacking**, and how is **Goodhart's Law** related to **Reward Over-Optimization**?
12. Can an AI make a thoughtful decision without simply agreeing with the user?
13. Does reasoning mean that an AI actually **"thinks"** like a human?
14. If extra inference computation improves reasoning, is there a point where **thinking more makes the answer worse**?

---

## Recommended Papers and Tools

* **Reasoning Model Paper:** [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning (arXiv)](https://arxiv.org/abs/2501.12948)
* **Try a Reasoning Model Live:** [DeepSeek Chat](https://chat.deepseek.com/)
* **Foundational CoT Paper:** [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models (arXiv)](https://arxiv.org/abs/2201.11903)
* **RLHF Foundations:** [Fine-Tuning Language Models from Human Preferences (arXiv)](https://arxiv.org/abs/1909.08593)
* **InstructGPT Paper:** [Training Language Models to Follow Instructions with Human Feedback (arXiv)](https://arxiv.org/abs/2203.02155)

---

## Episode 9 Action Checklist

- [ ] Test a multi-step math or debugging prompt on a reasoning model (like DeepSeek-R1) and observe its intermediate reasoning trace.
- [ ] Explain the difference between **RLHF** and **RLVR / RLVF** using concrete subjective vs. verifiable examples.
- [ ] Compare **Deterministic**, **Human**, and **LLM-as-a-Judge** evaluators—and note why **position bias** matters.
- [ ] Contrast **Chain of Thought (CoT)**, **Tree of Thoughts (ToT)**, and **Graph of Thoughts (GoT)**.
- [ ] Answer all 14 reflection questions aloud before moving on to **Episode 10**.

---

<div align="center">
  <sub>Notes by <b>Manikant Mishra</b> · Updated 27 Dec, 2026 · Namaste AI Series</sub>
</div>
