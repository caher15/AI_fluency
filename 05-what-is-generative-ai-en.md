# Lesson 5 — What is Generative AI?

> Course: **AI Fluency** · Personal notes

---

## 1. Traditional AI vs. Generative AI

| | Traditional AI | Generative AI |
|---|---|---|
| What it does | **Analyzes** existing data | **Creates** new content |
| Examples | Spam filtering, fraud detection, product recommendations | Writing text, generating code, images, summaries |
| Typical question | "Is this A or B?" | "Write / create X for me" |

**Key idea:** traditional AI *recognizes* patterns in data; generative AI uses those patterns to *produce* something that did not exist before.

---

## 2. What is an LLM?

**LLM = Large Language Model.**

- **Language Model:** its job is to **predict and generate human language**. At its core, it predicts the most likely next word (or piece of a word, called a *token*) given the text that came before.
- **Large:** because it contains **billions of parameters**. Parameters are the "internal settings" the model learns during training; the more it has, the more complex patterns it can capture.

> Analogy: it is like the autocomplete on a phone keyboard, but trained on vastly more text and able to stay coherent across long answers.

---

## 3. The three pillars that made generative AI possible

### 3.1 Algorithms
- **Neural networks:** systems loosely inspired by the brain, made of layers of "neurons" that learn patterns from examples.
- **Transformer architecture:** the major breakthrough. It lets the model pay **attention** to every word in a text at once and understand how they relate to each other, even when they are far apart. It is the foundation of almost every modern LLM.

### 3.2 Data
- There was an **explosion of digital data** available for training.
- Models learn from sources such as **the web, books, and code repositories**.
- More, and more varied, data means the model sees more examples of how language is used.

### 3.3 Computation
- Specialized hardware that runs millions of operations in parallel:
  - **GPUs** (Graphics Processing Units)
  - **TPUs** (Tensor Processing Units, designed specifically for AI)
  - **Clusters:** thousands of these chips connected and working together.

---

## 4. Scaling laws

Researchers found that **increasing compute, data, and model size improves capabilities in a predictable way**.

```
more data + more compute + more parameters  ->  more capable model
```

This explains why models have improved so quickly in recent years: investment went into scaling all three ingredients.

---

## 5. How is an LLM trained?

### Step 1 — Pre-training
- The model is shown a huge amount of text and asked to **predict what comes next**.
- This is how it learns **relationships between words**, grammar, facts about the world, writing styles, and reasoning patterns.
- Result: a model that "knows" a lot about language but does not yet behave like a helpful assistant.

### Step 2 — Fine-tuning
- The model is trained on more specific examples so that it:
  - Follows instructions.
  - Is helpful and answers clearly.
  - **Avoids generating harmful content.**
- This often involves **human feedback**: people rate responses and the model learns which ones are better. (Known as RLHF, *Reinforcement Learning from Human Feedback*.)

---

## 6. Context window

The context window is the AI's **"working memory"** during a conversation.

It contains:
- Your prompts (messages).
- The AI's responses.
- Any other information you have shared (documents, code, images).

**Limitation:** the AI **cannot access content outside its current context window**. If something is not there (or has dropped out because the conversation is too long), the model does not "see" it.

> Analogy: it is like a desk. You can only work with the papers on top of the desk; whatever is stored in another room does not count.

---

## 7. What makes generative AI powerful?

1. **It processes vast amounts of information** during training and learns complex patterns.
2. **It adapts to new tasks through *in-context learning*:** without retraining, you can give it examples or instructions in the prompt and it learns the task on the spot.
3. **It shows *emergent capabilities* from scale:** abilities that were not explicitly programmed (translating, step-by-step reasoning, writing code) and that appear once the model is large enough.

---

## Summary

- Generative AI **creates**; traditional AI **analyzes**.
- An LLM predicts the next token and has billions of parameters.
- Pillars: **algorithms (transformers) + data + compute**.
- **Scaling laws:** more scale leads to more capability.
- Training: **pre-training** (predict text) → **fine-tuning** (helpful and safe, with human feedback).
- **Context window** = limited working memory.
- Power: complex patterns, *in-context learning*, and emergent capabilities.
