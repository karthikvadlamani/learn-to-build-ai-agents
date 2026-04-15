# Design: Learning AI Agent Engineering Through Evaluation & Observability

## Overview

A structured, self-paced learning path for a data scientist transitioning into AI agent engineering. The entry point is Skill #6 (Evaluation & Observability) from the "7 Skills to Build AI Agents" framework, with foundational skills built up progressively as needed.

The learning path produces both deep understanding and a public portfolio — code, evaluation artifacts, and written reflections — all housed in a single GitHub repository.

## Goals

- **Primary:** Build deep, compounding understanding of agent engineering through the lens of evaluation and observability
- **Secondary:** Position for a career transition into agent engineering / AI engineering roles
- **Artifact:** A public GitHub repo that serves as both a learning journal and a portfolio piece

## Learner Profile

- Data scientist with Python experience
- Familiar with metrics, experiments, precision/recall — but new to LLM APIs and agent architectures
- Prefers hands-on learning with theoretical grounding
- Available a few hours per week (2-3 hours)
- Uses the Feynman technique (teach-back) and Anki (spaced repetition) for retention

## Learning Philosophy: Engineering Over Coding

The focus of this learning path is **engineering judgment**, not code implementation. The user directs; Claude codes. This reflects the reality of modern agent engineering — AI handles implementation, humans handle architecture, design decisions, evaluation criteria, and trade-off analysis.

Concretely, this means:
- **Concept Study** emphasizes *why* decisions are made, not *how* to write the syntax
- **Hands-on Build** is collaborative: the user specifies what to build and what design choices to make; Claude writes the code. The user reviews and understands the code but does not need to write it from scratch.
- **Teach-back** focuses on engineering concepts: why this architecture, what trade-offs exist, how to evaluate correctness, how to diagnose failures — not on explaining code syntax
- **Anki Cards** capture engineering mental models, not API signatures

The skill being trained is: *given a problem, can you design the right system, choose the right evaluation strategy, and know when something is wrong?*

## Structure

### Format: Build-Measure Loops

Six loops progressing from simple to complex. Each loop follows a four-part cycle:

1. **Concept Study** — Targeted reading/watching to understand the engineering theory before building
2. **Hands-on Build** — User directs the design decisions, Claude implements. User reviews and understands the result.
3. **Teach-back** — Explain the engineering concepts back in simple terms (Feynman technique). Claude probes for gaps.
4. **Anki Cards** — Create flashcards capturing key concepts, definitions, and mental models

### Pace

- ~2-3 hours per week
- Each loop spans 1-2 weeks
- Total: approximately 8-12 weeks

---

## The 6 Loops

### Loop 1: Single LLM API Call

**Skills touched:** Foundation (LLM APIs)
**Evaluation focus:** Response quality, latency, cost

**Concept Study:**
- What is an LLM API? How does it differ from using ChatGPT in a browser?
- Key concepts: tokens, temperature, system/user messages, response structure
- What makes a response "good"? Introduction to evaluation thinking — latency, cost per call, output quality

**Hands-on Build:**
- Set up a Python project with the Anthropic SDK (Claude API)
- Write a script that sends a prompt and receives a response
- Log three things for every call: latency, token count, raw response
- Save logs to a JSON file

**Teach-back:** Explain what happens between your Python script calling the API and getting a response back. What are tokens and why do they matter?

**Anki Cards (examples):**
- What is a token? -> The unit LLMs use to process text, roughly 3/4 of a word in English
- Why does temperature matter for evaluation? -> Higher temperature = more variation between runs = harder to evaluate consistently
- What three things should you always log for an LLM call? -> Latency, token usage, raw response

---

### Loop 2: LLM with a Tool Call

**Skills touched:** Tool & Contract Design (Skill #2)
**Evaluation focus:** Tool selection accuracy, input/output correctness

**Concept Study:**
- What is tool use / function calling? Why do agents need it?
- Tool schemas and contracts — connecting back to Skill #2 from the video
- Evaluation question: how do you know the model picked the right tool with the right inputs?

**Hands-on Build:**
- Extend Loop 1 script: define 2-3 simple tools (e.g., weather lookup, calculator, unit converter)
- Send prompts that require tool use; log which tool was selected, arguments passed, tool return value
- Create a test set of 10 prompts with known correct tool + arguments — run them and score accuracy

**Teach-back:** Explain what a tool schema is and why a vague schema causes problems. Give an example of a bad schema vs. a good one.

**Anki Cards (examples):**
- What is a tool schema? -> A structured contract telling the LLM what inputs a tool expects and what it returns
- What is tool selection accuracy? -> The percentage of times the model chose the correct tool for a given prompt
- Why are example values important in schemas? -> They ground the model's understanding — without them, it guesses at format

---

### Loop 3: Simple Agent (Multi-Step)

**Skills touched:** System Design (Skill #1), Reliability (Skill #4)
**Evaluation focus:** Decision tracing, step-by-step logging

**Concept Study:**
- What makes an agent different from a single LLM call? The agent loop: Observe -> Think -> Act -> Repeat
- State and memory — how does an agent know what it's already done?
- Introduction to tracing: why multi-step systems are hard to debug
- Key concept: "an agent is a loop, not a pipeline"

**Hands-on Build:**
- Build a simple agent that accomplishes a user request in 2-4 steps (e.g., "Find the weather in Austin and convert the temperature to Celsius")
- Implement a tracer: a structured log recording every iteration of the agent loop — decision, tool called, result, next decision
- Save traces as JSON files
- Run 5-10 different requests and review the traces for sensible paths

**Teach-back:** Walk through a single trace from a test run. Explain each step the agent took and why. Explain what tracing is and why you couldn't debug this agent without it.

**Anki Cards (examples):**
- What is an agent loop? -> The repeating cycle of: observe context -> decide next action -> execute action -> observe result -> decide again, until done
- What is a trace? -> A structured log of every decision and action an agent took during a single request
- Why is an agent harder to evaluate than a single LLM call? -> The output depends on a chain of decisions — a wrong step early on compounds

---

### Loop 4: Agent with RAG

**Skills touched:** Retrieval Engineering (Skill #3)
**Evaluation focus:** Retrieval quality, context relevance

**Concept Study:**
- What is RAG and why do agents need it?
- The retrieval pipeline: chunking -> embedding -> vector store -> similarity query
- Retrieval metrics: precision and recall (connecting to existing data science knowledge)
- "The model doesn't know the context is garbage" — why retrieval quality sets the ceiling

**Hands-on Build:**
- Take a small set of documents (10-20 text files)
- Build a RAG pipeline: chunk docs, embed via API, store in ChromaDB
- Connect to Loop 3 agent as a "search documents" tool
- Evaluate retrieval: for 10 test questions with known answers, log which chunks were retrieved and score relevance
- Compare agent answers with and without RAG

**Teach-back:** Explain what an embedding is and why similar questions retrieve similar documents. Explain why chunking strategy matters — what goes wrong if chunks are too big or too small?

**Anki Cards (examples):**
- What is retrieval precision in RAG? -> Of the documents retrieved, what fraction were actually relevant
- What is an embedding? -> A numerical vector representing text meaning, where similar meanings are close in vector space
- Why does chunk size matter? -> Too large: relevant info diluted. Too small: surrounding context lost.

**Data science connection:** Retrieval precision/recall are the same concepts from classification, applied to document search.

---

### Loop 5: Eval Pipeline

**Skills touched:** Evaluation & Observability (Skill #6) — core focus
**Evaluation focus:** Automated testing, regression detection

**Concept Study:**
- Moving from manual to automated evaluation
- Types of evaluation: exact match, heuristic scoring, LLM-as-judge
- What is a regression and why do prompt/tool/model changes break things?
- Building evaluation datasets: "golden sets" with known-good answers
- "Vibes don't scale, metrics do"

**Hands-on Build:**
- Build a test harness that runs Loop 3-4 agents against test cases automatically
- Implement three evaluation methods:
  - Exact match: did the final answer match expected?
  - Heuristic checks: right tools used? Under step limit? Relevant docs retrieved?
  - LLM-as-judge: send (question, expected answer, agent answer) to Claude for 1-5 scoring
- Output a scorecard: pass/fail rates, average scores, latency per test case
- Run twice (before and after a small change) and compare scorecards to detect regressions

**Teach-back:** Explain what LLM-as-judge means, why it's useful, and its limitations. Explain why you need multiple evaluation methods.

**Anki Cards (examples):**
- What is LLM-as-judge? -> Using an LLM to evaluate another LLM's output by scoring against criteria or a reference answer
- What is a regression in agent evaluation? -> A change meant to improve the agent causes something that previously worked to break
- Why can't you rely only on exact match? -> Many valid responses are correct but worded differently — exact match marks them as failures

---

### Loop 6: Observability Dashboard

**Skills touched:** Evaluation & Observability (Skill #6) — capstone
**Evaluation focus:** End-to-end monitoring, system health

**Concept Study:**
- Observability vs. evaluation: "is it correct?" vs. "what is happening and is it healthy?"
- Three pillars of observability: logs, metrics, traces
- What to monitor in production: success rates, latency trends, cost tracking, error rates, tool failures
- Observability tools in the agent space (Langfuse, Arize Phoenix, or custom)

**Hands-on Build:**
- Build a dashboard (Streamlit app or Jupyter notebook with visualizations) reading from trace logs and eval results
- Display: success rate over time, average latency, cost per request, tool usage frequency, single-trace drill-down
- Run agent against test suite multiple times (simulating production traffic)
- Intentionally break something and observe how the dashboard surfaces the problem

**Teach-back:** Explain the difference between evaluation and observability. Explain the three pillars of observability with agent-specific examples.

**Anki Cards (examples):**
- Evaluation vs. observability? -> Evaluation measures correctness against known answers. Observability monitors health and behavior in real-time.
- Three pillars of observability? -> Logs (what happened), metrics (aggregate measurements), traces (path of a single request)
- Why observability in addition to evaluation? -> Eval covers test cases. Observability catches production issues: rising latency, cost spikes, tool failures.

---

## Writing & Publishing

### Blog (GitHub Pages)

Each loop produces a written reflection published via GitHub Pages from the same repository. The blog serves two purposes: deepening understanding through writing, and building a public portfolio.

**Each post follows this structure:**
- What I learned (concept summary)
- What I built (with code snippets and screenshots)
- My teach-back explanation (the Feynman piece)
- What surprised me / what I got wrong

### Publishing routine

- Write the post as a Markdown file in the repo
- GitHub Pages renders it automatically
- Optional: cross-post to Dev.to or similar for wider reach

---

## Repository Structure

```
learn-to-build-ai-agents/
  README.md                          # Project overview and framing
  7-skills-to-build-ai-agents.md     # Source transcript
  book-list.md                       # Reference books
  anki/                              # Anki flashcard decks (exportable)
  loop-1-llm-api/
    concept-notes.md
    main.py
    logs/
    blog-post.md
  loop-2-tool-calling/
    concept-notes.md
    main.py
    tools.py
    test-cases.json
    logs/
    blog-post.md
  loop-3-simple-agent/
    concept-notes.md
    agent.py
    tracer.py
    traces/
    blog-post.md
  loop-4-rag-agent/
    concept-notes.md
    agent.py
    rag.py
    documents/
    eval-results/
    blog-post.md
  loop-5-eval-pipeline/
    concept-notes.md
    eval_harness.py
    golden-set.json
    scorecards/
    blog-post.md
  loop-6-observability/
    concept-notes.md
    dashboard.py
    blog-post.md
  docs/                              # Design docs and specs
```

---

## Connections to the 7-Skill Framework

| Loop | Primary Skill | Supporting Skills |
|------|--------------|-------------------|
| 1 | Foundation (APIs) | — |
| 2 | #2 Tool & Contract Design | #6 Evaluation |
| 3 | #1 System Design | #4 Reliability, #6 Evaluation |
| 4 | #3 Retrieval Engineering | #6 Evaluation |
| 5 | #6 Evaluation & Observability | All previous |
| 6 | #6 Evaluation & Observability | #4 Reliability |

Skills #5 (Security) and #7 (Product Thinking) are not primary focuses of this path but will be touched on naturally as the agent becomes more complex.

---

## Success Criteria

By the end of the 6 loops, the learner should be able to:

1. Build a multi-step agent with tool use and RAG from scratch
2. Instrument it with tracing and structured logging
3. Build automated evaluation pipelines with multiple scoring methods
4. Build an observability dashboard that surfaces problems
5. Explain all of the above in simple terms (Feynman-verified)
6. Have a public GitHub repo and blog demonstrating all of the above
7. Speak confidently about agent evaluation and observability in interviews
