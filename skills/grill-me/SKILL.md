---
name: grill-me
description: "Stress-test a claim, plan or decision with follow-up questions. Use one-question practice for an essay argument or viva, or conduct a branching decision interview."
argument-hint: "<claim or plan> [Ask one question at a time.]"
---

# Grill me

Choose the interview mode from the request.

**One question at a time.** If the learner asks for this format, or wants a viva-style challenge to an essay claim, start by asking for one assumption, distinction, or piece of evidence. Ask in the learner's requested language. An English academic claim or case can be practiced in English. Stop there and wait. After each answer, identify one supported point or one gap and ask the single next question that tests it. Keep the recommended answer hidden until the learner has attempted the question or asks to see it. Anchor feedback to the supplied material when possible. If an exact source or page is unavailable, say so. Let the learner stop or request a recap.

Example claim: “Any firm that trains its staff practices soft HRM.” First question: “What would you need to know about why the company provides the training?”

**Plan or decision.** For a broader interview without the one-at-a-time request, use the procedure below.

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), inspect the supplied material with the tools available in this host; don't ask the user for anything you could look up yourself. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
