# Lesson 6 — Capabilities and Limitations

> Course: **AI Fluency** · Personal notes

---

## 1. The core idea

To work well with AI you need to **understand its strengths and limitations**, just as you would with a **new collaborator** on a team: you do not hand them any task without knowing what they are good at and what they are not.

---

## 2. Main limitations

### 2.1 Bounded by training data
- The model only "knows" what it saw during training.
- It has a **knowledge cutoff date**: it does not know about events after it was trained (unless it has tools such as web search).

### 2.2 Incorrect information and hallucinations
- It can make mistakes.
- **Hallucination:** when the model produces something that **sounds convincing and plausible but is actually wrong** (an invented figure, a quote that does not exist, a library function that does not exist).
- Why does it happen? Because it works on **statistical patterns**: it generates what *looks like* a likely answer; it does not look things up in a database of verified facts.

> Rule of thumb: verify data, numbers, quotes, and references before using them in anything important.

### 2.3 Limited context window
- The **context window** is the amount of information it can process **at once**.
- If a document or conversation is too long, part of the information falls outside and the model does not take it into account.

### 2.4 Non-deterministic output
- If you ask the same question twice, **it may answer differently**.
- This is because it makes **probabilistic decisions** when choosing each word.

| Great for… | Needs care when… |
|---|---|
| Brainstorming | You need **consistency** |
| Creative writing | You need **accuracy** (data, calculations, critical code) |
| Exploring alternatives | The result must be reproducible |

### 2.5 Temperature
- The parameter that **controls the model's randomness**.
  - **Low temperature:** more predictable, conservative, and consistent answers.
  - **High temperature:** more varied and creative answers (with more risk of drifting off).

### 2.6 It has no access to your information
- It is like having a **brilliant partner who has no access to your database** or files: it can reason very well, but if you do not give it the information it needs, it cannot solve the problem with real data.
- That is why **giving it context** in the prompt is key.

---

## 3. Human + AI: each brings something different

| The human provides | The AI provides |
|---|---|
| Critical thinking | Speed |
| Judgment | Scale (a lot of work at once) |
| Creativity (direction, vision) | Pattern recognition |
| Ethical oversight | Ability to process large amounts of information |

**Conclusion:** the best collaboration combines both sides. AI speeds up and expands the work; the person decides, validates, and is responsible for the result.

---

## Summary

- Treat AI like a **new collaborator**: know its strengths and limits.
- It is bounded by its **training data** and its **cutoff date**.
- It can **hallucinate**: answers that sound right but are false, so verify.
- Limited **context window**.
- **Non-deterministic** output; **temperature** controls randomness.
- It does not know your information unless you provide it.
- Human = judgment, ethics, critical thinking. AI = speed, scale, patterns.
