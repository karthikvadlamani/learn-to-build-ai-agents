# Eval & Observability Learning Path — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Set up the project infrastructure (repo, GitHub Pages blog, folder structure) and implement the build phase of each of the 6 learning loops, progressing from a single LLM API call to a full observability dashboard.

**Architecture:** Each loop lives in its own directory with code, logs/traces, and a blog post. A shared `utils/` module provides logging and tracing helpers that compound across loops. GitHub Pages serves the blog from the `docs/` directory using Jekyll's built-in Markdown rendering.

**Tech Stack:** Python 3.10+, Anthropic SDK, ChromaDB (Loop 4), Streamlit (Loop 6), GitHub Pages + Jekyll for blog

---

## Task 0: Project Setup — Git, GitHub, Structure, and Blog

**Files:**
- Create: `README.md`
- Create: `.gitignore`
- Create: `requirements.txt`
- Create: `docs/_config.yml`
- Create: `docs/index.md`
- Create: `anki/.gitkeep`
- Create: loop directories with `.gitkeep` files

This task sets up the repository, pushes to GitHub, and configures GitHub Pages.

- [ ] **Step 0.1: Initialize git repo**

```bash
cd /Users/kvadlamani/Data-Science/Projects/learn-to-build-ai-agents
git init
```

- [ ] **Step 0.2: Create .gitignore**

```
# Python
__pycache__/
*.pyc
.venv/
venv/
*.egg-info/

# Environment and secrets
.env
*.pem
*credentials*

# OS
.DS_Store

# IDE
.vscode/
.idea/

# Logs and traces (keep structure, ignore large outputs)
*.log
```

- [ ] **Step 0.3: Create requirements.txt with initial dependencies**

```
anthropic>=0.40.0
python-dotenv>=1.0.0
```

Note: Additional dependencies (chromadb, streamlit) will be added in later loops when needed.

- [ ] **Step 0.4: Create README.md**

```markdown
# Learning to Build & Evaluate AI Agents

A hands-on learning journey from single LLM API calls to full agent observability dashboards.

## What This Is

Six progressive "Build-Measure" loops that teach agent engineering through the lens of **evaluation and observability** — the skill that makes all other agent skills improvable.

Each loop builds on the last:

| Loop | What I Build | What I Evaluate |
|------|-------------|-----------------|
| 1 | Single LLM API call | Response quality, latency, cost |
| 2 | LLM with tool calling | Tool selection accuracy |
| 3 | Multi-step agent | Decision tracing |
| 4 | Agent with RAG | Retrieval quality |
| 5 | Eval pipeline | Automated regression detection |
| 6 | Observability dashboard | End-to-end system health |

## Blog

I write about each loop as I complete it — what I learned, what I built, and what surprised me.

Read the posts in the [blog](docs/).

## Background

This project is inspired by the "7 Skills to Build AI Agents" framework. As a data scientist transitioning into agent engineering, I chose to enter through Skill #6 (Evaluation & Observability) because measuring and understanding systems is where my existing skills transfer most directly.
```

- [ ] **Step 0.5: Create folder structure**

Create the following directories and placeholder files:

```
loop-1-llm-api/
loop-2-tool-calling/
loop-3-simple-agent/
loop-4-rag-agent/
loop-5-eval-pipeline/
loop-6-observability/
anki/
docs/
```

Each loop directory gets an empty `.gitkeep` file to preserve the structure in git.

- [ ] **Step 0.6: Set up GitHub Pages blog**

Create `docs/_config.yml`:

```yaml
title: "Learning Agent Engineering"
description: "From API calls to observability dashboards"
theme: minima
baseurl: "/learn-to-build-ai-agents"
```

Create `docs/index.md`:

```markdown
---
layout: home
title: "Learning Agent Engineering"
---

# Learning Agent Engineering

A data scientist's journey into building and evaluating AI agents.

Posts will appear here as I complete each loop.
```

- [ ] **Step 0.7: Create GitHub repo and push**

```bash
gh repo create learn-to-build-ai-agents --public --source=. --push
```

After pushing, enable GitHub Pages in the repo settings (Settings > Pages > Source: Deploy from branch, Branch: main, Folder: /blog).

- [ ] **Step 0.8: Commit initial project setup**

```bash
git add README.md .gitignore requirements.txt docs/ anki/ loop-1-llm-api/ loop-2-tool-calling/ loop-3-simple-agent/ loop-4-rag-agent/ loop-5-eval-pipeline/ loop-6-observability/ 7-skills-to-build-ai-agents.md book-list.md docs/
git commit -m "chore: initial project setup with folder structure, blog config, and README"
git push
```

---

## Task 1: Loop 1 — Single LLM API Call with Logging

**Context:** This is the user's first time working with an LLM API. The engineering focus is on understanding *what to measure* and *why*, not on SDK syntax.

**Files:**
- Create: `loop-1-llm-api/call_llm.py`
- Create: `loop-1-llm-api/logger.py`
- Create: `loop-1-llm-api/logs/.gitkeep`
- Modify: `requirements.txt` (already has anthropic)
- Create: `.env` (user adds their API key — NOT committed)

**Concept Study (conversational — not code steps):**
Before building, discuss with the user:
- What is an LLM API vs. a chat interface?
- What are tokens, temperature, system/user messages?
- What makes a response "good"? Introduce the three things to always measure: latency, cost, quality.

- [ ] **Step 1.1: Create .env file for API key**

Create `.env` in project root:

```
ANTHROPIC_API_KEY=your-key-here
```

Prompt user: "Add your Anthropic API key to the `.env` file. You can get one from console.anthropic.com."

Verify `.env` is in `.gitignore` (it is — from Step 0.2).

- [ ] **Step 1.2: Create the logging module**

Create `loop-1-llm-api/logger.py`:

```python
import json
import os
from datetime import datetime, timezone


def log_llm_call(prompt, response, latency_ms, log_dir="loop-1-llm-api/logs"):
    """Log a single LLM call with the three things that matter: latency, cost, response."""
    os.makedirs(log_dir, exist_ok=True)

    log_entry = {
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "prompt": prompt,
        "response_text": response.content[0].text,
        "model": response.model,
        "latency_ms": round(latency_ms, 2),
        "input_tokens": response.usage.input_tokens,
        "output_tokens": response.usage.output_tokens,
        "total_tokens": response.usage.input_tokens + response.usage.output_tokens,
        "stop_reason": response.stop_reason,
    }

    log_file = os.path.join(log_dir, "calls.jsonl")
    with open(log_file, "a") as f:
        f.write(json.dumps(log_entry) + "\n")

    return log_entry
```

- [ ] **Step 1.3: Create the main script that calls Claude and logs results**

Create `loop-1-llm-api/call_llm.py`:

```python
import time
import anthropic
from dotenv import load_dotenv
from logger import log_llm_call

load_dotenv()

client = anthropic.Anthropic()


def call_and_log(prompt, system_message="You are a helpful assistant."):
    """Send a prompt to Claude and log the response with metrics."""
    start = time.time()
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1024,
        system=system_message,
        messages=[{"role": "user", "content": prompt}],
    )
    latency_ms = (time.time() - start) * 1000

    log_entry = log_llm_call(prompt, response, latency_ms)
    return log_entry


if __name__ == "__main__":
    test_prompts = [
        "What is the capital of France?",
        "Explain what an API is in one sentence.",
        "What is 42 * 17?",
    ]

    print("Running LLM calls and logging results...\n")
    for prompt in test_prompts:
        entry = call_and_log(prompt)
        print(f"Prompt: {prompt}")
        print(f"  Response: {entry['response_text'][:100]}...")
        print(f"  Latency: {entry['latency_ms']:.0f}ms")
        print(f"  Tokens: {entry['total_tokens']} (in:{entry['input_tokens']}, out:{entry['output_tokens']})")
        print()

    print("Logs saved to loop-1-llm-api/logs/calls.jsonl")
```

- [ ] **Step 1.4: Run the script and verify logging works**

```bash
cd /Users/kvadlamani/Data-Science/Projects/learn-to-build-ai-agents
python loop-1-llm-api/call_llm.py
```

Expected: Three prompts run, responses printed with latency and token counts. `loop-1-llm-api/logs/calls.jsonl` contains three JSON lines.

- [ ] **Step 1.5: Review the logs together**

```bash
cat loop-1-llm-api/logs/calls.jsonl | python -m json.tool --json-lines
```

Engineering discussion with user:
- Look at the latency numbers — what do they tell us?
- Look at token counts — which prompt used the most tokens and why?
- What would happen if we ran this 1000 times? What metrics would we want to track over time?

- [ ] **Step 1.6: Teach-back session**

Prompt the user to explain: "What happens between your Python script calling the API and getting a response back? What are tokens and why do they matter for evaluation?"

Probe for gaps. Ensure they understand: tokens drive cost, latency varies per call, logging is the foundation of all evaluation.

- [ ] **Step 1.7: Create Anki cards**

Create `anki/loop-1-llm-api.md`:

```markdown
# Loop 1: LLM API Fundamentals — Anki Cards

## Card 1
**Q:** What is a token?
**A:** The unit LLMs use to process text — roughly 3/4 of a word in English. Tokens drive cost (you pay per token) and latency (more tokens = slower).

## Card 2
**Q:** Why does temperature matter for evaluation?
**A:** Higher temperature = more variation between runs = harder to evaluate consistently. For evaluation, use temperature 0 to get deterministic results.

## Card 3
**Q:** What three things should you always log for an LLM call?
**A:** Latency (how long it took), token usage (how much it cost), and the raw response (what it said). These are the minimum for any evaluation.

## Card 4
**Q:** What is the difference between using ChatGPT in a browser and calling an LLM API?
**A:** The browser is a product with a UI. The API is a programmatic interface — you send structured requests and get structured responses, which you can log, measure, and automate.
```

User imports these into Anki manually.

- [ ] **Step 1.8: Write blog post draft**

Create `docs/loop-1-llm-api.md`:

```markdown
---
layout: post
title: "Loop 1: My First LLM API Call — and Why I Logged Everything"
date: 2026-04-XX
---

<!-- User fills this in using the structure:
  - What I learned (concept summary)
  - What I built (with code snippets and screenshots)
  - My teach-back explanation (the Feynman piece)
  - What surprised me / what I got wrong
-->
```

- [ ] **Step 1.9: Commit Loop 1**

```bash
git add loop-1-llm-api/ anki/loop-1-llm-api.md docs/loop-1-llm-api.md
git commit -m "feat: loop 1 — single LLM API call with latency, token, and response logging"
git push
```

---

## Task 2: Loop 2 — Tool Calling with Accuracy Scoring

**Context:** User now understands API basics. This loop introduces tool use and the engineering concept of contracts. The key evaluation insight is: *how do you know the model picked the right tool?*

**Files:**
- Create: `loop-2-tool-calling/tools.py`
- Create: `loop-2-tool-calling/call_with_tools.py`
- Create: `loop-2-tool-calling/test_cases.json`
- Create: `loop-2-tool-calling/scorer.py`
- Create: `loop-2-tool-calling/logs/.gitkeep`

**Concept Study (conversational):**
Before building, discuss:
- What is tool use / function calling? Why do agents need to take actions, not just generate text?
- What is a tool schema (contract)? Why does a vague contract cause failures?
- How do you evaluate tool selection — the concept of accuracy against a known-correct test set.

- [ ] **Step 2.1: Define three tools with schemas**

Create `loop-2-tool-calling/tools.py`:

```python
"""
Three simple tools with clear schemas.
The schemas ARE the contracts — they tell the model exactly what each tool does and expects.
"""

TOOL_DEFINITIONS = [
    {
        "name": "calculator",
        "description": "Perform basic arithmetic calculations. Use this for any math operations like addition, subtraction, multiplication, or division.",
        "input_schema": {
            "type": "object",
            "properties": {
                "expression": {
                    "type": "string",
                    "description": "A mathematical expression to evaluate, e.g. '42 * 17' or '100 / 4 + 3'",
                }
            },
            "required": ["expression"],
        },
    },
    {
        "name": "unit_converter",
        "description": "Convert a value from one unit to another. Supports temperature (celsius/fahrenheit/kelvin), distance (miles/kilometers/meters), and weight (pounds/kilograms/grams).",
        "input_schema": {
            "type": "object",
            "properties": {
                "value": {
                    "type": "number",
                    "description": "The numeric value to convert, e.g. 100",
                },
                "from_unit": {
                    "type": "string",
                    "description": "The source unit, e.g. 'celsius', 'miles', 'pounds'",
                },
                "to_unit": {
                    "type": "string",
                    "description": "The target unit, e.g. 'fahrenheit', 'kilometers', 'kilograms'",
                },
            },
            "required": ["value", "from_unit", "to_unit"],
        },
    },
    {
        "name": "word_counter",
        "description": "Count the number of words, characters, and sentences in a given text. Use this when asked about text length or word count.",
        "input_schema": {
            "type": "object",
            "properties": {
                "text": {
                    "type": "string",
                    "description": "The text to analyze",
                }
            },
            "required": ["text"],
        },
    },
]


def execute_tool(tool_name, tool_input):
    """Execute a tool and return the result. This is the 'real world' the agent interacts with."""
    if tool_name == "calculator":
        try:
            result = eval(tool_input["expression"])  # Simple eval for demo — NOT production safe
            return {"result": result}
        except Exception as e:
            return {"error": str(e)}

    elif tool_name == "unit_converter":
        value = tool_input["value"]
        from_u = tool_input["from_unit"].lower()
        to_u = tool_input["to_unit"].lower()

        conversions = {
            ("celsius", "fahrenheit"): lambda v: v * 9 / 5 + 32,
            ("fahrenheit", "celsius"): lambda v: (v - 32) * 5 / 9,
            ("miles", "kilometers"): lambda v: v * 1.60934,
            ("kilometers", "miles"): lambda v: v / 1.60934,
            ("pounds", "kilograms"): lambda v: v * 0.453592,
            ("kilograms", "pounds"): lambda v: v / 0.453592,
        }
        key = (from_u, to_u)
        if key in conversions:
            return {"result": round(conversions[key](value), 4), "from": from_u, "to": to_u}
        return {"error": f"Unsupported conversion: {from_u} to {to_u}"}

    elif tool_name == "word_counter":
        text = tool_input["text"]
        words = len(text.split())
        characters = len(text)
        sentences = text.count(".") + text.count("!") + text.count("?")
        return {"words": words, "characters": characters, "sentences": sentences}

    return {"error": f"Unknown tool: {tool_name}"}
```

- [ ] **Step 2.2: Create the tool-calling script with logging**

Create `loop-2-tool-calling/call_with_tools.py`:

```python
import json
import os
import time
from datetime import datetime, timezone

import anthropic
from dotenv import load_dotenv
from tools import TOOL_DEFINITIONS, execute_tool

load_dotenv()

client = anthropic.Anthropic()


def call_with_tools(prompt):
    """Send a prompt to Claude with tools available. Log everything."""
    start = time.time()
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1024,
        messages=[{"role": "user", "content": prompt}],
        tools=TOOL_DEFINITIONS,
    )
    latency_ms = (time.time() - start) * 1000

    # Extract tool use from response
    tool_calls = []
    text_response = ""
    for block in response.content:
        if block.type == "tool_use":
            tool_result = execute_tool(block.name, block.input)
            tool_calls.append({
                "tool_name": block.name,
                "tool_input": block.input,
                "tool_result": tool_result,
            })
        elif block.type == "text":
            text_response = block.text

    log_entry = {
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "prompt": prompt,
        "text_response": text_response,
        "tool_calls": tool_calls,
        "latency_ms": round(latency_ms, 2),
        "input_tokens": response.usage.input_tokens,
        "output_tokens": response.usage.output_tokens,
        "stop_reason": response.stop_reason,
    }

    os.makedirs("loop-2-tool-calling/logs", exist_ok=True)
    with open("loop-2-tool-calling/logs/calls.jsonl", "a") as f:
        f.write(json.dumps(log_entry) + "\n")

    return log_entry


if __name__ == "__main__":
    test_prompts = [
        "What is 234 * 56?",
        "Convert 100 degrees fahrenheit to celsius",
        "How many words are in the sentence: The quick brown fox jumps over the lazy dog",
    ]

    print("Running tool-calling tests...\n")
    for prompt in test_prompts:
        entry = call_with_tools(prompt)
        print(f"Prompt: {prompt}")
        if entry["tool_calls"]:
            for tc in entry["tool_calls"]:
                print(f"  Tool: {tc['tool_name']}")
                print(f"  Input: {tc['tool_input']}")
                print(f"  Result: {tc['tool_result']}")
        else:
            print(f"  No tool called. Text: {entry['text_response'][:100]}")
        print(f"  Latency: {entry['latency_ms']:.0f}ms")
        print()
```

- [ ] **Step 2.3: Create the test case dataset (golden set)**

Create `loop-2-tool-calling/test_cases.json`:

```json
[
  {"prompt": "What is 42 * 17?", "expected_tool": "calculator", "expected_input_keys": ["expression"]},
  {"prompt": "Calculate 1000 / 8", "expected_tool": "calculator", "expected_input_keys": ["expression"]},
  {"prompt": "What's 99 + 101?", "expected_tool": "calculator", "expected_input_keys": ["expression"]},
  {"prompt": "Convert 72 fahrenheit to celsius", "expected_tool": "unit_converter", "expected_input_keys": ["value", "from_unit", "to_unit"]},
  {"prompt": "How many kilometers is 26.2 miles?", "expected_tool": "unit_converter", "expected_input_keys": ["value", "from_unit", "to_unit"]},
  {"prompt": "Convert 80 kilograms to pounds", "expected_tool": "unit_converter", "expected_input_keys": ["value", "from_unit", "to_unit"]},
  {"prompt": "Count the words in: To be or not to be that is the question", "expected_tool": "word_counter", "expected_input_keys": ["text"]},
  {"prompt": "How many words are in this text: The rain in Spain falls mainly on the plain", "expected_tool": "word_counter", "expected_input_keys": ["text"]},
  {"prompt": "What is 2 to the power of 10?", "expected_tool": "calculator", "expected_input_keys": ["expression"]},
  {"prompt": "Convert 0 celsius to fahrenheit", "expected_tool": "unit_converter", "expected_input_keys": ["value", "from_unit", "to_unit"]}
]
```

- [ ] **Step 2.4: Create the accuracy scorer**

Create `loop-2-tool-calling/scorer.py`:

```python
import json
from call_with_tools import call_with_tools


def score_tool_accuracy(test_cases_path="loop-2-tool-calling/test_cases.json"):
    """Run all test cases and score: did the model pick the right tool with the right inputs?"""
    with open(test_cases_path) as f:
        test_cases = json.load(f)

    results = []
    correct_tool = 0
    correct_inputs = 0
    total = len(test_cases)

    print(f"Running {total} test cases...\n")
    for i, case in enumerate(test_cases):
        entry = call_with_tools(case["prompt"])

        # Check tool selection
        actual_tool = entry["tool_calls"][0]["tool_name"] if entry["tool_calls"] else None
        tool_match = actual_tool == case["expected_tool"]
        if tool_match:
            correct_tool += 1

        # Check input keys
        actual_keys = sorted(entry["tool_calls"][0]["tool_input"].keys()) if entry["tool_calls"] else []
        expected_keys = sorted(case["expected_input_keys"])
        input_match = actual_keys == expected_keys
        if input_match:
            correct_inputs += 1

        status = "PASS" if (tool_match and input_match) else "FAIL"
        print(f"  [{status}] {case['prompt'][:50]}...")
        if not tool_match:
            print(f"    Expected tool: {case['expected_tool']}, Got: {actual_tool}")
        if not input_match:
            print(f"    Expected keys: {expected_keys}, Got: {actual_keys}")

        results.append({
            "prompt": case["prompt"],
            "expected_tool": case["expected_tool"],
            "actual_tool": actual_tool,
            "tool_match": tool_match,
            "input_match": input_match,
        })

    # Scorecard
    print(f"\n{'='*50}")
    print(f"SCORECARD")
    print(f"{'='*50}")
    print(f"Tool selection accuracy: {correct_tool}/{total} ({correct_tool/total*100:.0f}%)")
    print(f"Input format accuracy:   {correct_inputs}/{total} ({correct_inputs/total*100:.0f}%)")
    print(f"Full pass rate:          {sum(1 for r in results if r['tool_match'] and r['input_match'])}/{total}")

    return results


if __name__ == "__main__":
    score_tool_accuracy()
```

- [ ] **Step 2.5: Run the scorer and review results**

```bash
cd /Users/kvadlamani/Data-Science/Projects/learn-to-build-ai-agents
python loop-2-tool-calling/scorer.py
```

Expected: A scorecard showing tool selection accuracy and input format accuracy across 10 test cases.

Engineering discussion:
- Were there any failures? What does the failure tell us about the schema?
- How would you improve a schema that caused a wrong tool selection?
- What's the difference between tool selection accuracy and end-to-end correctness?

- [ ] **Step 2.6: Teach-back session**

Prompt: "Explain what a tool schema is and why a vague schema causes problems. Give me an example of a bad schema vs. a good one."

- [ ] **Step 2.7: Create Anki cards**

Create `anki/loop-2-tool-calling.md`:

```markdown
# Loop 2: Tool Calling — Anki Cards

## Card 1
**Q:** What is a tool schema?
**A:** A structured contract that tells the LLM what a tool does, what inputs it expects (with types and descriptions), and what it returns. It's the interface between the model and the real world.

## Card 2
**Q:** What is tool selection accuracy?
**A:** The percentage of times the model chose the correct tool for a given prompt. Measured by comparing actual tool calls against a test set with known-correct answers.

## Card 3
**Q:** Why does a vague tool schema cause failures?
**A:** The model fills in gaps with imagination. If a schema says "input: string" without specifying format, the model might pass "John", "user_123", or "look up this person" — all valid strings, but potentially wrong inputs.

## Card 4
**Q:** What is the difference between tool selection accuracy and end-to-end correctness?
**A:** Tool selection accuracy = did it pick the right tool? End-to-end correctness = did the final answer come out right? You can pick the right tool with wrong inputs, or get lucky with the wrong tool.
```

- [ ] **Step 2.8: Write blog post draft and commit**

Create `docs/loop-2-tool-calling.md`:

```markdown
---
layout: post
title: "Loop 2: Teaching an LLM to Use Tools — and Measuring If It Gets It Right"
date: 2026-04-XX
---

<!-- User fills in -->
```

```bash
git add loop-2-tool-calling/ anki/loop-2-tool-calling.md docs/loop-2-tool-calling.md
git commit -m "feat: loop 2 — tool calling with schema design and accuracy scoring"
git push
```

---

## Task 3: Loop 3 — Multi-Step Agent with Tracing

**Context:** User now understands single API calls and tool use. This loop introduces the agent loop and tracing — the core engineering concept that makes multi-step systems debuggable.

**Files:**
- Create: `loop-3-simple-agent/agent.py`
- Create: `loop-3-simple-agent/tracer.py`
- Create: `loop-3-simple-agent/traces/.gitkeep`
- Reuse: `loop-2-tool-calling/tools.py` (import the tools)

**Concept Study (conversational):**
- What makes an agent different from a single LLM call? The loop: Observe → Think → Act → Repeat.
- State and memory — how does an agent track what it's already done?
- "An agent is a loop, not a pipeline" — what that means for evaluation.
- Why tracing is non-negotiable for multi-step systems.

- [ ] **Step 3.1: Create the tracer module**

Create `loop-3-simple-agent/tracer.py`:

```python
import json
import os
from datetime import datetime, timezone


class Tracer:
    """Records every step of an agent's execution for debugging and evaluation."""

    def __init__(self, request_id=None):
        self.request_id = request_id or datetime.now(timezone.utc).strftime("%Y%m%d_%H%M%S")
        self.steps = []
        self.start_time = datetime.now(timezone.utc)

    def record_step(self, step_type, data):
        """Record a single step in the agent's execution.

        step_type: 'llm_call', 'tool_use', 'tool_result', 'final_answer'
        data: dict with step-specific information
        """
        self.steps.append({
            "step_number": len(self.steps) + 1,
            "timestamp": datetime.now(timezone.utc).isoformat(),
            "type": step_type,
            **data,
        })

    def save(self, trace_dir="loop-3-simple-agent/traces"):
        """Save the complete trace to a JSON file."""
        os.makedirs(trace_dir, exist_ok=True)
        trace = {
            "request_id": self.request_id,
            "start_time": self.start_time.isoformat(),
            "end_time": datetime.now(timezone.utc).isoformat(),
            "total_steps": len(self.steps),
            "steps": self.steps,
        }
        path = os.path.join(trace_dir, f"{self.request_id}.json")
        with open(path, "w") as f:
            json.dump(trace, f, indent=2)
        return path

    def print_summary(self):
        """Print a human-readable summary of the trace."""
        print(f"\n{'='*60}")
        print(f"Trace: {self.request_id} ({len(self.steps)} steps)")
        print(f"{'='*60}")
        for step in self.steps:
            prefix = f"  Step {step['step_number']} [{step['type']}]"
            if step["type"] == "llm_call":
                print(f"{prefix}: Model deciding next action...")
            elif step["type"] == "tool_use":
                print(f"{prefix}: Called {step.get('tool_name', '?')} with {step.get('tool_input', {})}")
            elif step["type"] == "tool_result":
                print(f"{prefix}: Got result: {json.dumps(step.get('result', {}))[:100]}")
            elif step["type"] == "final_answer":
                print(f"{prefix}: {step.get('answer', '')[:100]}")
        print(f"{'='*60}\n")
```

- [ ] **Step 3.2: Create the agent with the agent loop**

Create `loop-3-simple-agent/agent.py`:

```python
import sys
import time

import anthropic
from dotenv import load_dotenv

sys.path.insert(0, "loop-2-tool-calling")
from tools import TOOL_DEFINITIONS, execute_tool
from tracer import Tracer

load_dotenv()

client = anthropic.Anthropic()

MAX_ITERATIONS = 10  # Safety limit — prevent infinite loops


def run_agent(user_request):
    """Run the agent loop: send request, use tools as needed, return final answer.

    The loop:
    1. Send messages to Claude (with tools available)
    2. If Claude wants to use a tool → execute it, add result to messages, go to 1
    3. If Claude gives a text response → that's the final answer, stop
    """
    tracer = Tracer()
    messages = [{"role": "user", "content": user_request}]

    print(f"\nAgent received request: {user_request}")
    print("-" * 40)

    for iteration in range(MAX_ITERATIONS):
        # Step 1: Ask the model what to do next
        tracer.record_step("llm_call", {
            "iteration": iteration + 1,
            "message_count": len(messages),
        })

        response = client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=1024,
            system="You are a helpful assistant. Use the provided tools to answer questions. Break complex requests into steps.",
            messages=messages,
            tools=TOOL_DEFINITIONS,
        )

        # Step 2: Process the response
        if response.stop_reason == "tool_use":
            # Model wants to use a tool — execute it and continue the loop
            # Build the assistant message with ALL content blocks
            messages.append({"role": "assistant", "content": response.content})

            # Process each tool use block
            tool_results = []
            for block in response.content:
                if block.type == "tool_use":
                    tracer.record_step("tool_use", {
                        "tool_name": block.name,
                        "tool_input": block.input,
                    })

                    result = execute_tool(block.name, block.input)

                    tracer.record_step("tool_result", {
                        "tool_name": block.name,
                        "result": result,
                    })

                    tool_results.append({
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": str(result),
                    })

                    print(f"  Step {iteration + 1}: Used {block.name}({block.input}) → {result}")

            messages.append({"role": "user", "content": tool_results})

        elif response.stop_reason == "end_turn":
            # Model is done — extract final answer
            final_text = ""
            for block in response.content:
                if hasattr(block, "text"):
                    final_text += block.text

            tracer.record_step("final_answer", {"answer": final_text})
            print(f"  Final answer: {final_text[:200]}")

            tracer.print_summary()
            trace_path = tracer.save()
            print(f"  Trace saved to: {trace_path}")
            return final_text

    print("  WARNING: Agent hit maximum iteration limit!")
    tracer.save()
    return "Agent exceeded maximum iterations."


if __name__ == "__main__":
    test_requests = [
        "What is 42 * 17, and then convert that result from miles to kilometers?",
        "Convert 100 fahrenheit to celsius, then calculate the celsius value squared.",
        "Count the words in 'To be or not to be' and then multiply that count by 7.",
    ]

    for request in test_requests:
        run_agent(request)
        print("\n" + "=" * 60 + "\n")
```

- [ ] **Step 3.3: Run the agent and review traces**

```bash
cd /Users/kvadlamani/Data-Science/Projects/learn-to-build-ai-agents
python loop-3-simple-agent/agent.py
```

Expected: Each request runs through multiple tool calls. Traces are saved as JSON files in `loop-3-simple-agent/traces/`.

- [ ] **Step 3.4: Review a trace file together**

```bash
cat loop-3-simple-agent/traces/<most-recent>.json | python -m json.tool
```

Engineering discussion:
- Walk through each step — was the agent's reasoning path sensible?
- Could you debug a failure without this trace? What if you only had the final answer?
- What would you add to this trace to make it more useful?
- Why does the MAX_ITERATIONS safety limit matter?

- [ ] **Step 3.5: Teach-back session**

Prompt: "Walk me through one of your traces step by step. Explain what the agent decided at each point and why. Then explain: what is tracing, and why couldn't you debug this agent without it?"

- [ ] **Step 3.6: Create Anki cards**

Create `anki/loop-3-simple-agent.md`:

```markdown
# Loop 3: Agent Loop & Tracing — Anki Cards

## Card 1
**Q:** What is an agent loop?
**A:** The repeating cycle: observe context → decide next action → execute action → observe result → decide again. It continues until the task is complete or a safety limit is hit.

## Card 2
**Q:** Why is "an agent is a loop, not a pipeline" an important distinction?
**A:** A pipeline has fixed steps in a fixed order. An agent decides its next step based on what happened in the previous step — the path is dynamic. This makes agents more flexible but harder to predict and evaluate.

## Card 3
**Q:** What is a trace?
**A:** A structured log of every decision and action an agent took during a single request. It records: what the model decided, which tool it called, what arguments it passed, what result it got, and what it decided next.

## Card 4
**Q:** Why is tracing non-negotiable for multi-step agents?
**A:** Without a trace, you only see the final answer. If it's wrong, you have no idea which step failed — was it the wrong tool? Wrong inputs? Wrong interpretation of results? Tracing gives you the full decision chain.

## Card 5
**Q:** Why do agents need a maximum iteration limit?
**A:** Without one, a confused agent can loop forever — calling tools, getting results it doesn't understand, and trying again. The limit is a reliability safeguard (Skill #4 from the framework).
```

- [ ] **Step 3.7: Write blog post draft and commit**

Create `docs/loop-3-simple-agent.md`:

```markdown
---
layout: post
title: "Loop 3: Building My First Agent — and Why I Can't Live Without Tracing"
date: 2026-04-XX
---

<!-- User fills in -->
```

```bash
git add loop-3-simple-agent/ anki/loop-3-simple-agent.md docs/loop-3-simple-agent.md
git commit -m "feat: loop 3 — multi-step agent with structured tracing"
git push
```

---

## Task 4: Loop 4 — RAG Agent with Retrieval Evaluation

**Context:** User now has a working agent with tracing. This loop adds retrieval (RAG) and evaluates retrieval quality using precision/recall — concepts the user already knows from data science.

**Files:**
- Create: `loop-4-rag-agent/rag.py`
- Create: `loop-4-rag-agent/agent.py`
- Create: `loop-4-rag-agent/eval_retrieval.py`
- Create: `loop-4-rag-agent/documents/` (10+ small text files)
- Create: `loop-4-rag-agent/test_cases.json`
- Create: `loop-4-rag-agent/eval-results/.gitkeep`
- Modify: `requirements.txt` (add chromadb)

**Concept Study (conversational):**
- What is RAG? Why can't agents rely only on training data?
- The retrieval pipeline: chunk → embed → store → query
- Retrieval precision and recall — same concepts from data science, new application
- "The model doesn't know the context is garbage" — why retrieval quality is the ceiling

- [ ] **Step 4.1: Add chromadb to requirements**

Add to `requirements.txt`:

```
anthropic>=0.40.0
python-dotenv>=1.0.0
chromadb>=0.5.0
```

```bash
pip install chromadb
```

- [ ] **Step 4.2: Create sample documents**

Create 10 text files in `loop-4-rag-agent/documents/`. These are a small knowledge base about a fictional company:

Create `loop-4-rag-agent/documents/company-overview.txt`:
```
Acme Robotics was founded in 2019 by Dr. Sarah Chen and Marcus Rivera. The company is headquartered in Austin, Texas. Acme builds autonomous warehouse robots that can navigate complex environments and handle fragile items. The company has 150 employees and raised $45 million in Series B funding in 2024.
```

Create `loop-4-rag-agent/documents/products.txt`:
```
Acme Robotics offers three main products. The PickBot 3000 is their flagship warehouse robot, capable of picking and placing items with 99.2% accuracy. The NavBot is a navigation module that can be retrofitted to existing warehouse equipment. The AcmeOS platform is a cloud-based fleet management system that coordinates multiple robots in a single warehouse.
```

Create `loop-4-rag-agent/documents/pricing.txt`:
```
PickBot 3000 pricing starts at $85,000 per unit with volume discounts available for orders over 10 units. NavBot modules are priced at $12,000 each. AcmeOS is a subscription service at $2,500 per month for up to 20 robots, with enterprise pricing available for larger deployments.
```

Create `loop-4-rag-agent/documents/support-policy.txt`:
```
Acme Robotics provides 24/7 technical support for all PickBot 3000 customers. Standard support includes remote diagnostics, software updates, and a 4-hour response time SLA. Premium support adds on-site repair within 24 hours and a dedicated account manager. Support contracts are renewed annually.
```

Create `loop-4-rag-agent/documents/return-policy.txt`:
```
All Acme Robotics hardware products come with a 30-day evaluation period. During this period, customers may return the product for a full refund minus shipping costs. After the evaluation period, returns are handled on a case-by-case basis. Software subscriptions can be cancelled at any time with 30 days notice.
```

Create `loop-4-rag-agent/documents/shipping.txt`:
```
Acme Robotics ships within the continental United States. Standard delivery takes 5-7 business days. Expedited shipping (2-3 business days) is available for an additional $500 per unit. International shipping is available for enterprise customers through our partner logistics network. All shipments include insurance and real-time tracking.
```

Create `loop-4-rag-agent/documents/technical-specs.txt`:
```
The PickBot 3000 weighs 180 kg and has a maximum payload capacity of 25 kg. It operates on a rechargeable lithium-ion battery with 8 hours of continuous operation. Charging takes 2 hours. The robot uses LIDAR and computer vision for navigation and can operate in temperatures between 5°C and 40°C. It requires a minimum aisle width of 1.2 meters.
```

Create `loop-4-rag-agent/documents/training.txt`:
```
Acme Robotics provides comprehensive training for warehouse staff. The standard training package includes 2 days of on-site training for up to 10 operators. Additional training sessions can be scheduled at $3,000 per day. Online training modules are available through the AcmeOS platform at no additional cost. All operators must complete safety certification before operating PickBot units.
```

Create `loop-4-rag-agent/documents/integrations.txt`:
```
AcmeOS integrates with major warehouse management systems including SAP WMS, Oracle WMS Cloud, and Manhattan Associates. REST API access is available for custom integrations. The API supports real-time robot status, task assignment, and analytics queries. API documentation is available at developer.acmerobotics.com.
```

Create `loop-4-rag-agent/documents/safety.txt`:
```
All PickBot 3000 units are equipped with emergency stop buttons, proximity sensors, and collision avoidance systems. The robots comply with ISO 3691-4 safety standards for automated guided vehicles. Monthly safety inspections are recommended. Acme provides a safety audit service for $5,000 that evaluates warehouse layout and identifies potential hazards.
```

- [ ] **Step 4.3: Create the RAG module**

Create `loop-4-rag-agent/rag.py`:

```python
import os
import chromadb
import anthropic
from dotenv import load_dotenv

load_dotenv()

client = anthropic.Anthropic()


def load_and_chunk_documents(doc_dir="loop-4-rag-agent/documents", chunk_size=200):
    """Load documents and split into chunks.

    Simple chunking by character count with overlap.
    In production, you'd think harder about chunk boundaries (paragraphs, sections).
    """
    chunks = []
    for filename in sorted(os.listdir(doc_dir)):
        if not filename.endswith(".txt"):
            continue
        filepath = os.path.join(doc_dir, filename)
        with open(filepath) as f:
            text = f.read().strip()

        # For these small docs, each file is one chunk
        chunks.append({
            "text": text,
            "source": filename,
            "chunk_id": f"{filename}:0",
        })
    return chunks


def build_vector_store(chunks):
    """Embed chunks and store in ChromaDB."""
    chroma_client = chromadb.Client()

    # Delete existing collection if it exists (for reruns)
    try:
        chroma_client.delete_collection("acme_docs")
    except Exception:
        pass

    collection = chroma_client.create_collection(
        name="acme_docs",
        metadata={"description": "Acme Robotics knowledge base"},
    )

    collection.add(
        ids=[c["chunk_id"] for c in chunks],
        documents=[c["text"] for c in chunks],
        metadatas=[{"source": c["source"]} for c in chunks],
    )

    return collection


def search_documents(collection, query, n_results=3):
    """Search the vector store and return the most relevant chunks."""
    results = collection.query(
        query_texts=[query],
        n_results=n_results,
    )

    retrieved = []
    for i in range(len(results["ids"][0])):
        retrieved.append({
            "chunk_id": results["ids"][0][i],
            "text": results["documents"][0][i],
            "source": results["metadatas"][0][i]["source"],
            "distance": results["distances"][0][i] if results["distances"] else None,
        })
    return retrieved


# Initialize on import
_chunks = load_and_chunk_documents()
_collection = build_vector_store(_chunks)


def search(query, n_results=3):
    """Public interface for the agent to call."""
    return search_documents(_collection, query, n_results)
```

- [ ] **Step 4.4: Create the RAG-enabled agent**

Create `loop-4-rag-agent/agent.py`:

```python
import json
import sys
import time

import anthropic
from dotenv import load_dotenv

sys.path.insert(0, "loop-3-simple-agent")
from tracer import Tracer

from rag import search

load_dotenv()

client = anthropic.Anthropic()

RAG_TOOL = {
    "name": "search_knowledge_base",
    "description": "Search the Acme Robotics knowledge base for information about products, pricing, support, shipping, specifications, training, integrations, safety, and company details. Use this tool whenever the user asks a question about Acme Robotics.",
    "input_schema": {
        "type": "object",
        "properties": {
            "query": {
                "type": "string",
                "description": "A natural language search query, e.g. 'What is the price of PickBot 3000?' or 'shipping options'",
            }
        },
        "required": ["query"],
    },
}

MAX_ITERATIONS = 10


def run_rag_agent(user_request):
    """Agent loop with RAG tool. Traces every step including retrieval details."""
    tracer = Tracer()
    messages = [{"role": "user", "content": user_request}]

    print(f"\nRAG Agent received: {user_request}")
    print("-" * 40)

    for iteration in range(MAX_ITERATIONS):
        tracer.record_step("llm_call", {"iteration": iteration + 1})

        response = client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=1024,
            system="You are a helpful customer support agent for Acme Robotics. Use the search_knowledge_base tool to find information before answering questions. Always base your answers on retrieved documents.",
            messages=messages,
            tools=[RAG_TOOL],
        )

        if response.stop_reason == "tool_use":
            messages.append({"role": "assistant", "content": response.content})
            tool_results = []

            for block in response.content:
                if block.type == "tool_use":
                    # Perform the search
                    retrieved = search(block.input["query"])

                    tracer.record_step("retrieval", {
                        "query": block.input["query"],
                        "num_results": len(retrieved),
                        "sources": [r["source"] for r in retrieved],
                        "distances": [r["distance"] for r in retrieved],
                        "chunks": [r["text"][:100] + "..." for r in retrieved],
                    })

                    # Format results for the model
                    context = "\n\n---\n\n".join(
                        f"[Source: {r['source']}]\n{r['text']}" for r in retrieved
                    )

                    print(f"  Step {iteration + 1}: Searched '{block.input['query']}'")
                    print(f"    Retrieved: {[r['source'] for r in retrieved]}")

                    tool_results.append({
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": context,
                    })

            messages.append({"role": "user", "content": tool_results})

        elif response.stop_reason == "end_turn":
            final_text = ""
            for block in response.content:
                if hasattr(block, "text"):
                    final_text += block.text

            tracer.record_step("final_answer", {"answer": final_text})
            print(f"  Answer: {final_text[:200]}")

            trace_path = tracer.save(trace_dir="loop-4-rag-agent/traces")
            return {"answer": final_text, "trace_path": trace_path, "tracer": tracer}

    return {"answer": "Max iterations exceeded", "trace_path": None, "tracer": tracer}


if __name__ == "__main__":
    questions = [
        "How much does the PickBot 3000 cost?",
        "What happens if I want to return a robot after 2 weeks?",
        "How long does the battery last and how long to recharge?",
    ]

    for q in questions:
        run_rag_agent(q)
        print("\n" + "=" * 60 + "\n")
```

- [ ] **Step 4.5: Create the retrieval evaluation script**

Create `loop-4-rag-agent/test_cases.json`:

```json
[
  {"question": "How much does the PickBot 3000 cost?", "relevant_sources": ["pricing.txt"]},
  {"question": "What is the return policy?", "relevant_sources": ["return-policy.txt"]},
  {"question": "How long does the battery last?", "relevant_sources": ["technical-specs.txt"]},
  {"question": "Does AcmeOS integrate with SAP?", "relevant_sources": ["integrations.txt"]},
  {"question": "What safety standards does the robot comply with?", "relevant_sources": ["safety.txt"]},
  {"question": "How many days of training are included?", "relevant_sources": ["training.txt"]},
  {"question": "Who founded Acme Robotics?", "relevant_sources": ["company-overview.txt"]},
  {"question": "What is the shipping time?", "relevant_sources": ["shipping.txt"]},
  {"question": "What does premium support include?", "relevant_sources": ["support-policy.txt"]},
  {"question": "What is the maximum payload of the robot?", "relevant_sources": ["technical-specs.txt"]}
]
```

Create `loop-4-rag-agent/eval_retrieval.py`:

```python
import json
from rag import search


def evaluate_retrieval(test_cases_path="loop-4-rag-agent/test_cases.json"):
    """Score retrieval quality using precision and recall — DS concepts applied to RAG."""
    with open(test_cases_path) as f:
        test_cases = json.load(f)

    results = []
    total_precision = 0
    total_recall = 0

    print(f"Evaluating retrieval quality on {len(test_cases)} test cases...\n")

    for case in test_cases:
        retrieved = search(case["question"], n_results=3)
        retrieved_sources = [r["source"] for r in retrieved]
        relevant_sources = case["relevant_sources"]

        # Precision: of what we retrieved, how much was relevant?
        relevant_retrieved = [s for s in retrieved_sources if s in relevant_sources]
        precision = len(relevant_retrieved) / len(retrieved_sources) if retrieved_sources else 0

        # Recall: of what was relevant, how much did we retrieve?
        recall = len(relevant_retrieved) / len(relevant_sources) if relevant_sources else 0

        total_precision += precision
        total_recall += recall

        status = "PASS" if recall == 1.0 else "FAIL"
        print(f"  [{status}] {case['question'][:50]}...")
        print(f"    Retrieved: {retrieved_sources}")
        print(f"    Expected:  {relevant_sources}")
        print(f"    Precision: {precision:.2f}, Recall: {recall:.2f}")

        results.append({
            "question": case["question"],
            "retrieved": retrieved_sources,
            "expected": relevant_sources,
            "precision": precision,
            "recall": recall,
        })

    n = len(test_cases)
    print(f"\n{'='*50}")
    print(f"RETRIEVAL SCORECARD")
    print(f"{'='*50}")
    print(f"Average Precision: {total_precision/n:.2f}")
    print(f"Average Recall:    {total_recall/n:.2f}")
    print(f"Perfect Recall:    {sum(1 for r in results if r['recall'] == 1.0)}/{n}")

    # Save results
    with open("loop-4-rag-agent/eval-results/retrieval-scores.json", "w") as f:
        json.dump({"summary": {"avg_precision": total_precision/n, "avg_recall": total_recall/n}, "cases": results}, f, indent=2)

    return results


if __name__ == "__main__":
    evaluate_retrieval()
```

- [ ] **Step 4.6: Run retrieval evaluation and review**

```bash
cd /Users/kvadlamani/Data-Science/Projects/learn-to-build-ai-agents
mkdir -p loop-4-rag-agent/eval-results
python loop-4-rag-agent/eval_retrieval.py
```

Engineering discussion:
- Which queries had low recall? What does that tell us about the embeddings or the chunking?
- How would you improve retrieval for the failing cases?
- What is the precision vs. recall trade-off here — what happens if you retrieve 5 docs instead of 3?

- [ ] **Step 4.7: Run the full RAG agent and compare with/without RAG**

```bash
python loop-4-rag-agent/agent.py
```

Discussion: What would happen if the agent answered these questions without RAG (from training data alone)? Why is "the model doesn't know the context is garbage" a dangerous failure mode?

- [ ] **Step 4.8: Teach-back, Anki, blog post, and commit**

Create `anki/loop-4-rag-agent.md`:

```markdown
# Loop 4: RAG — Anki Cards

## Card 1
**Q:** What is RAG (Retrieval Augmented Generation)?
**A:** Instead of relying on training data, you fetch relevant documents at query time and feed them into the LLM's context. The model answers based on retrieved information, not memorized knowledge.

## Card 2
**Q:** What is retrieval precision in RAG?
**A:** Of the documents retrieved, what fraction were actually relevant to the query. High precision = less noise in the context.

## Card 3
**Q:** What is retrieval recall in RAG?
**A:** Of the documents that were relevant, what fraction did we actually retrieve. Low recall = missing important information.

## Card 4
**Q:** Why does the phrase "the model doesn't know the context is garbage" matter?
**A:** The LLM treats whatever you put in context as truth. If retrieval returns irrelevant documents, the model will confidently answer using that irrelevant information. It has no way to know the context is wrong.

## Card 5
**Q:** Why does chunk size matter in RAG?
**A:** Too large → relevant info gets diluted by surrounding text. Too small → you lose context needed to understand the information. The right size depends on your documents and queries.
```

Create `docs/loop-4-rag-agent.md`:

```markdown
---
layout: post
title: "Loop 4: Adding RAG to My Agent — and Measuring Whether It Actually Helps"
date: 2026-04-XX
---

<!-- User fills in -->
```

```bash
git add loop-4-rag-agent/ anki/loop-4-rag-agent.md docs/loop-4-rag-agent.md requirements.txt
git commit -m "feat: loop 4 — RAG agent with retrieval precision/recall evaluation"
git push
```

---

## Task 5: Loop 5 — Automated Eval Pipeline

**Context:** User has agents with tracing and RAG. This loop builds the automated evaluation system — the core of Skill #6. The key engineering shift: from "I looked at it" to "the system measures it."

**Files:**
- Create: `loop-5-eval-pipeline/eval_harness.py`
- Create: `loop-5-eval-pipeline/golden_set.json`
- Create: `loop-5-eval-pipeline/llm_judge.py`
- Create: `loop-5-eval-pipeline/scorecards/.gitkeep`

**Concept Study (conversational):**
- Why manual evaluation doesn't scale ("vibes don't scale, metrics do")
- Three evaluation methods: exact match, heuristic checks, LLM-as-judge
- What is a regression? Why changes break things that used to work.
- Building golden sets — the known-good answers that anchor your evaluation.

- [ ] **Step 5.1: Create the golden test set**

Create `loop-5-eval-pipeline/golden_set.json`:

```json
[
  {
    "id": "price-pickbot",
    "question": "How much does the PickBot 3000 cost?",
    "expected_answer": "$85,000 per unit",
    "expected_source": "pricing.txt",
    "required_keywords": ["85,000", "85000"]
  },
  {
    "id": "return-period",
    "question": "How long is the evaluation period for returns?",
    "expected_answer": "30 days",
    "expected_source": "return-policy.txt",
    "required_keywords": ["30"]
  },
  {
    "id": "battery-life",
    "question": "How long does the PickBot battery last?",
    "expected_answer": "8 hours of continuous operation",
    "expected_source": "technical-specs.txt",
    "required_keywords": ["8 hours"]
  },
  {
    "id": "sap-integration",
    "question": "Does AcmeOS work with SAP?",
    "expected_answer": "Yes, AcmeOS integrates with SAP WMS",
    "expected_source": "integrations.txt",
    "required_keywords": ["SAP"]
  },
  {
    "id": "safety-standard",
    "question": "What safety standard does the PickBot comply with?",
    "expected_answer": "ISO 3691-4",
    "expected_source": "safety.txt",
    "required_keywords": ["ISO", "3691"]
  },
  {
    "id": "training-days",
    "question": "How many days of on-site training are included?",
    "expected_answer": "2 days for up to 10 operators",
    "expected_source": "training.txt",
    "required_keywords": ["2 days"]
  },
  {
    "id": "founders",
    "question": "Who founded Acme Robotics?",
    "expected_answer": "Dr. Sarah Chen and Marcus Rivera",
    "expected_source": "company-overview.txt",
    "required_keywords": ["Sarah Chen", "Marcus Rivera"]
  },
  {
    "id": "shipping-time",
    "question": "How long does standard shipping take?",
    "expected_answer": "5-7 business days",
    "expected_source": "shipping.txt",
    "required_keywords": ["5", "7"]
  },
  {
    "id": "premium-support",
    "question": "What does premium support include?",
    "expected_answer": "On-site repair within 24 hours and a dedicated account manager",
    "expected_source": "support-policy.txt",
    "required_keywords": ["on-site", "24 hours"]
  },
  {
    "id": "max-payload",
    "question": "What is the maximum weight the PickBot can carry?",
    "expected_answer": "25 kg",
    "expected_source": "technical-specs.txt",
    "required_keywords": ["25"]
  }
]
```

- [ ] **Step 5.2: Create the LLM-as-judge module**

Create `loop-5-eval-pipeline/llm_judge.py`:

```python
import json
import anthropic
from dotenv import load_dotenv

load_dotenv()

client = anthropic.Anthropic()


def judge_answer(question, expected_answer, actual_answer):
    """Use Claude as a judge to score the agent's answer on a 1-5 scale.

    This is LLM-as-judge: using one model to evaluate another model's output.
    It's useful when exact match is too strict but you still need automated scoring.
    """
    judge_prompt = f"""You are evaluating an AI agent's answer against a reference answer.

Question: {question}
Reference Answer: {expected_answer}
Agent's Answer: {actual_answer}

Score the agent's answer from 1 to 5:
1 = Completely wrong or irrelevant
2 = Partially relevant but key information is wrong
3 = Roughly correct but missing important details
4 = Correct with minor omissions or extra information
5 = Fully correct and complete

Respond with ONLY a JSON object:
{{"score": <1-5>, "reasoning": "<one sentence explanation>"}}"""

    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=200,
        messages=[{"role": "user", "content": judge_prompt}],
    )

    try:
        result = json.loads(response.content[0].text)
        return result
    except json.JSONDecodeError:
        return {"score": 0, "reasoning": "Failed to parse judge response"}
```

- [ ] **Step 5.3: Create the eval harness**

Create `loop-5-eval-pipeline/eval_harness.py`:

```python
import json
import os
import sys
import time
from datetime import datetime, timezone

sys.path.insert(0, "loop-4-rag-agent")
from agent import run_rag_agent
from llm_judge import judge_answer


def run_evaluation(golden_set_path="loop-5-eval-pipeline/golden_set.json", label="default"):
    """Run the full evaluation pipeline: exact match + heuristic + LLM-as-judge.

    Three complementary evaluation methods:
    1. Keyword match — are required keywords present in the answer?
    2. Heuristic checks — was the right source retrieved? Was the step count reasonable?
    3. LLM-as-judge — does a separate LLM think the answer is correct? (1-5 scale)
    """
    with open(golden_set_path) as f:
        test_cases = json.load(f)

    scorecard = {
        "label": label,
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "total_cases": len(test_cases),
        "results": [],
    }

    keyword_pass = 0
    source_pass = 0
    judge_scores = []

    print(f"\n{'='*60}")
    print(f"EVALUATION RUN: {label}")
    print(f"{'='*60}\n")

    for case in test_cases:
        print(f"Testing: {case['id']} — {case['question'][:50]}...")

        # Run the agent
        start = time.time()
        agent_result = run_rag_agent(case["question"])
        latency = time.time() - start
        actual_answer = agent_result["answer"]

        # 1. Keyword match
        answer_lower = actual_answer.lower()
        keywords_found = [kw for kw in case["required_keywords"] if kw.lower() in answer_lower]
        keyword_match = len(keywords_found) == len(case["required_keywords"])
        if keyword_match:
            keyword_pass += 1

        # 2. Heuristic: check if right source was retrieved (from trace)
        trace_steps = agent_result["tracer"].steps if agent_result.get("tracer") else []
        retrieved_sources = []
        for step in trace_steps:
            if step["type"] == "retrieval":
                retrieved_sources.extend(step.get("sources", []))
        source_match = case["expected_source"] in retrieved_sources
        if source_match:
            source_pass += 1

        # 3. LLM-as-judge
        judgment = judge_answer(case["question"], case["expected_answer"], actual_answer)
        judge_scores.append(judgment["score"])

        status = "PASS" if (keyword_match and source_match and judgment["score"] >= 4) else "FAIL"
        print(f"  [{status}] Keywords: {'PASS' if keyword_match else 'FAIL'}, "
              f"Source: {'PASS' if source_match else 'FAIL'}, "
              f"Judge: {judgment['score']}/5")

        scorecard["results"].append({
            "id": case["id"],
            "question": case["question"],
            "actual_answer": actual_answer[:200],
            "keyword_match": keyword_match,
            "keywords_found": keywords_found,
            "keywords_missing": [kw for kw in case["required_keywords"] if kw.lower() not in answer_lower],
            "source_match": source_match,
            "retrieved_sources": retrieved_sources,
            "judge_score": judgment["score"],
            "judge_reasoning": judgment["reasoning"],
            "latency_seconds": round(latency, 2),
        })

    # Summary
    n = len(test_cases)
    avg_judge = sum(judge_scores) / n if judge_scores else 0

    scorecard["summary"] = {
        "keyword_pass_rate": f"{keyword_pass}/{n} ({keyword_pass/n*100:.0f}%)",
        "source_pass_rate": f"{source_pass}/{n} ({source_pass/n*100:.0f}%)",
        "avg_judge_score": round(avg_judge, 2),
        "full_pass_rate": f"{sum(1 for r in scorecard['results'] if r['keyword_match'] and r['source_match'] and r['judge_score'] >= 4)}/{n}",
    }

    print(f"\n{'='*60}")
    print(f"SCORECARD: {label}")
    print(f"{'='*60}")
    print(f"Keyword pass rate: {scorecard['summary']['keyword_pass_rate']}")
    print(f"Source pass rate:   {scorecard['summary']['source_pass_rate']}")
    print(f"Avg judge score:    {scorecard['summary']['avg_judge_score']}/5")
    print(f"Full pass rate:     {scorecard['summary']['full_pass_rate']}")

    # Save scorecard
    os.makedirs("loop-5-eval-pipeline/scorecards", exist_ok=True)
    scorecard_path = f"loop-5-eval-pipeline/scorecards/{label}_{datetime.now().strftime('%Y%m%d_%H%M%S')}.json"
    with open(scorecard_path, "w") as f:
        json.dump(scorecard, f, indent=2)
    print(f"\nScorecard saved to: {scorecard_path}")

    return scorecard


if __name__ == "__main__":
    label = sys.argv[1] if len(sys.argv) > 1 else "baseline"
    run_evaluation(label=label)
```

- [ ] **Step 5.4: Run the baseline evaluation**

```bash
cd /Users/kvadlamani/Data-Science/Projects/learn-to-build-ai-agents
python loop-5-eval-pipeline/eval_harness.py baseline
```

Expected: A scorecard showing keyword, source, and judge scores for all 10 test cases.

- [ ] **Step 5.5: Make a change and detect a regression**

Modify the system prompt in `loop-4-rag-agent/agent.py` — change it to something vaguer, e.g., "You are a helpful assistant." Then run the eval again:

```bash
python loop-5-eval-pipeline/eval_harness.py after-prompt-change
```

Compare the two scorecards side by side. Discussion:
- Did the scores change? Which test cases regressed?
- This is why automated eval matters — you can now measure the impact of any change.
- Revert the system prompt change after the experiment.

- [ ] **Step 5.6: Teach-back, Anki, blog post, and commit**

Create `anki/loop-5-eval-pipeline.md`:

```markdown
# Loop 5: Eval Pipeline — Anki Cards

## Card 1
**Q:** What is LLM-as-judge?
**A:** Using an LLM to evaluate another LLM's output by scoring it against criteria or a reference answer. Useful when exact match is too strict but you need automated scoring.

## Card 2
**Q:** What are the limitations of LLM-as-judge?
**A:** The judge can be wrong too — it has biases (prefers longer answers, its own style). It costs money per evaluation. And it can't catch factual errors it doesn't know about. Always combine with other methods.

## Card 3
**Q:** What is a regression in agent evaluation?
**A:** When a change meant to improve the agent (new prompt, different model, updated tool) causes something that previously worked to break.

## Card 4
**Q:** Why do you need multiple evaluation methods?
**A:** Each method catches different problems. Keyword match catches missing facts. Source match catches retrieval failures. LLM-as-judge catches wrong reasoning. No single method catches everything.

## Card 5
**Q:** What is a golden set?
**A:** A curated set of test cases with known-correct answers that you run your agent against to measure quality. It's your ground truth for evaluation.
```

Create `docs/loop-5-eval-pipeline.md`:

```markdown
---
layout: post
title: "Loop 5: Building an Eval Pipeline — Because Vibes Don't Scale"
date: 2026-04-XX
---

<!-- User fills in -->
```

```bash
git add loop-5-eval-pipeline/ anki/loop-5-eval-pipeline.md docs/loop-5-eval-pipeline.md
git commit -m "feat: loop 5 — automated eval pipeline with keyword, heuristic, and LLM-as-judge scoring"
git push
```

---

## Task 6: Loop 6 — Observability Dashboard

**Context:** User now has automated evaluation. This loop adds observability — monitoring system health over time, not just correctness. This is the capstone.

**Files:**
- Create: `loop-6-observability/dashboard.py`
- Create: `loop-6-observability/data_loader.py`
- Modify: `requirements.txt` (add streamlit)

**Concept Study (conversational):**
- Observability vs. evaluation: "is it correct?" vs. "is it healthy?"
- Three pillars: logs, metrics, traces
- What to monitor in production: success rate trends, latency, cost, error rates
- How observability surfaces problems that evaluation misses

- [ ] **Step 6.1: Add streamlit to requirements**

Add to `requirements.txt`:

```
anthropic>=0.40.0
python-dotenv>=1.0.0
chromadb>=0.5.0
streamlit>=1.38.0
```

```bash
pip install streamlit
```

- [ ] **Step 6.2: Create the data loader**

Create `loop-6-observability/data_loader.py`:

```python
import json
import os
from pathlib import Path


def load_traces(trace_dirs=None):
    """Load all traces from Loop 3 and Loop 4 trace directories."""
    if trace_dirs is None:
        trace_dirs = ["loop-3-simple-agent/traces", "loop-4-rag-agent/traces"]

    traces = []
    for trace_dir in trace_dirs:
        if not os.path.exists(trace_dir):
            continue
        for filename in sorted(os.listdir(trace_dir)):
            if not filename.endswith(".json"):
                continue
            with open(os.path.join(trace_dir, filename)) as f:
                trace = json.load(f)
                trace["_source_dir"] = trace_dir
                traces.append(trace)
    return traces


def load_scorecards(scorecard_dir="loop-5-eval-pipeline/scorecards"):
    """Load all scorecards from Loop 5."""
    scorecards = []
    if not os.path.exists(scorecard_dir):
        return scorecards
    for filename in sorted(os.listdir(scorecard_dir)):
        if not filename.endswith(".json"):
            continue
        with open(os.path.join(scorecard_dir, filename)) as f:
            scorecards.append(json.load(f))
    return scorecards


def load_api_logs(log_dirs=None):
    """Load all API call logs from Loop 1 and Loop 2."""
    if log_dirs is None:
        log_dirs = ["loop-1-llm-api/logs", "loop-2-tool-calling/logs"]

    logs = []
    for log_dir in log_dirs:
        log_file = os.path.join(log_dir, "calls.jsonl")
        if not os.path.exists(log_file):
            continue
        with open(log_file) as f:
            for line in f:
                if line.strip():
                    entry = json.loads(line)
                    entry["_source"] = log_dir
                    logs.append(entry)
    return logs
```

- [ ] **Step 6.3: Create the Streamlit dashboard**

Create `loop-6-observability/dashboard.py`:

```python
import json
import sys

import streamlit as st

sys.path.insert(0, "loop-6-observability")
from data_loader import load_traces, load_scorecards, load_api_logs

st.set_page_config(page_title="Agent Observability", layout="wide")
st.title("Agent Observability Dashboard")

# --- Sidebar ---
st.sidebar.header("Data Sources")

traces = load_traces()
scorecards = load_scorecards()
api_logs = load_api_logs()

st.sidebar.metric("Traces", len(traces))
st.sidebar.metric("Scorecards", len(scorecards))
st.sidebar.metric("API Logs", len(api_logs))

# --- Tab Layout ---
tab1, tab2, tab3, tab4 = st.tabs(["Overview", "Traces", "Eval Scorecards", "API Logs"])

# --- Tab 1: Overview Metrics ---
with tab1:
    st.header("System Overview")

    if traces:
        col1, col2, col3 = st.columns(3)

        # Average steps per trace
        avg_steps = sum(t["total_steps"] for t in traces) / len(traces)
        col1.metric("Avg Steps per Request", f"{avg_steps:.1f}")

        # Tool usage frequency
        tool_counts = {}
        for trace in traces:
            for step in trace["steps"]:
                if step["type"] == "tool_use":
                    tool_name = step.get("tool_name", "unknown")
                    tool_counts[tool_name] = tool_counts.get(tool_name, 0) + 1

        col2.metric("Total Tool Calls", sum(tool_counts.values()))
        col3.metric("Unique Tools Used", len(tool_counts))

        if tool_counts:
            st.subheader("Tool Usage Frequency")
            st.bar_chart(tool_counts)

    if scorecards:
        st.subheader("Eval Score Trend")
        scores_over_time = []
        for sc in scorecards:
            scores_over_time.append({
                "label": sc["label"],
                "avg_judge_score": sc["summary"]["avg_judge_score"],
            })
        st.table(scores_over_time)
    else:
        st.info("No scorecards found. Run the eval pipeline (Loop 5) to see results here.")

# --- Tab 2: Trace Explorer ---
with tab2:
    st.header("Trace Explorer")

    if not traces:
        st.info("No traces found. Run the agent (Loop 3 or 4) to generate traces.")
    else:
        trace_ids = [t["request_id"] for t in traces]
        selected_id = st.selectbox("Select a trace", trace_ids)
        selected_trace = next(t for t in traces if t["request_id"] == selected_id)

        st.subheader(f"Trace: {selected_id}")
        st.write(f"**Total steps:** {selected_trace['total_steps']}")
        st.write(f"**Start:** {selected_trace['start_time']}")
        st.write(f"**End:** {selected_trace['end_time']}")

        for step in selected_trace["steps"]:
            step_type = step["type"]
            step_num = step["step_number"]

            if step_type == "llm_call":
                st.markdown(f"**Step {step_num}** — :blue[LLM Call] (iteration {step.get('iteration', '?')})")
            elif step_type == "tool_use":
                st.markdown(f"**Step {step_num}** — :green[Tool Use]: `{step.get('tool_name', '?')}`")
                st.code(json.dumps(step.get("tool_input", {}), indent=2), language="json")
            elif step_type == "tool_result":
                st.markdown(f"**Step {step_num}** — :orange[Tool Result]")
                st.code(json.dumps(step.get("result", {}), indent=2), language="json")
            elif step_type == "retrieval":
                st.markdown(f"**Step {step_num}** — :violet[Retrieval]: query='{step.get('query', '?')}'")
                st.write(f"Sources: {step.get('sources', [])}")
            elif step_type == "final_answer":
                st.markdown(f"**Step {step_num}** — :red[Final Answer]")
                st.write(step.get("answer", ""))

# --- Tab 3: Eval Scorecards ---
with tab3:
    st.header("Evaluation Scorecards")

    if not scorecards:
        st.info("No scorecards found. Run loop-5-eval-pipeline/eval_harness.py to generate them.")
    else:
        for sc in scorecards:
            with st.expander(f"Scorecard: {sc['label']} ({sc['timestamp'][:10]})"):
                col1, col2, col3 = st.columns(3)
                col1.metric("Keyword Pass Rate", sc["summary"]["keyword_pass_rate"])
                col2.metric("Source Pass Rate", sc["summary"]["source_pass_rate"])
                col3.metric("Avg Judge Score", f"{sc['summary']['avg_judge_score']}/5")

                st.subheader("Per-case results")
                for r in sc["results"]:
                    status = "PASS" if (r["keyword_match"] and r["source_match"] and r["judge_score"] >= 4) else "FAIL"
                    color = "green" if status == "PASS" else "red"
                    st.markdown(f":{color}[{status}] **{r['id']}** — Judge: {r['judge_score']}/5 — {r['judge_reasoning']}")

# --- Tab 4: API Logs ---
with tab4:
    st.header("API Call Logs")

    if not api_logs:
        st.info("No API logs found. Run Loop 1 or Loop 2 to generate them.")
    else:
        # Latency distribution
        latencies = [log.get("latency_ms", 0) for log in api_logs]
        st.subheader("Latency Distribution (ms)")
        st.bar_chart(latencies)

        # Token usage
        total_input = sum(log.get("input_tokens", 0) for log in api_logs)
        total_output = sum(log.get("output_tokens", 0) for log in api_logs)

        col1, col2, col3 = st.columns(3)
        col1.metric("Total API Calls", len(api_logs))
        col2.metric("Total Input Tokens", f"{total_input:,}")
        col3.metric("Total Output Tokens", f"{total_output:,}")
```

- [ ] **Step 6.4: Run the dashboard**

```bash
cd /Users/kvadlamani/Data-Science/Projects/learn-to-build-ai-agents
streamlit run loop-6-observability/dashboard.py
```

Open in browser and explore all four tabs. If some tabs are empty, run earlier loops first to generate data.

- [ ] **Step 6.5: Generate more data to populate the dashboard**

Run the agent and eval pipeline multiple times to create enough data:

```bash
python loop-3-simple-agent/agent.py
python loop-4-rag-agent/agent.py
python loop-5-eval-pipeline/eval_harness.py run-2
python loop-5-eval-pipeline/eval_harness.py run-3
```

Refresh the dashboard and observe the data.

- [ ] **Step 6.6: Intentionally break something and observe**

Engineering exercise: modify a tool to return errors (e.g., make `search` in `rag.py` always return empty results). Run the eval pipeline again:

```bash
python loop-5-eval-pipeline/eval_harness.py broken-retrieval
```

Refresh the dashboard. Discussion:
- How did the dashboard surface the problem?
- What would you alert on in production?
- What's the difference between this (observability) and what we did in Loop 5 (evaluation)?

Revert the change after the experiment.

- [ ] **Step 6.7: Teach-back, Anki, blog post, and commit**

Create `anki/loop-6-observability.md`:

```markdown
# Loop 6: Observability — Anki Cards

## Card 1
**Q:** What is the difference between evaluation and observability?
**A:** Evaluation measures correctness against known answers (offline, test-time). Observability monitors system health and behavior in real-time (online, production-time). You need both.

## Card 2
**Q:** What are the three pillars of observability?
**A:** Logs (what happened — event records), Metrics (aggregate measurements over time — success rate, latency), Traces (the path a single request took through the system — decision chain).

## Card 3
**Q:** Why do you need observability in addition to evaluation?
**A:** Eval tells you the agent is correct on test cases. Observability tells you it's healthy in production — catching rising latency, cost spikes, tool failures, and new failure modes that your golden set doesn't cover.

## Card 4
**Q:** What should you monitor for an agent in production?
**A:** Success rate over time, average latency per request, cost per request (tokens), tool usage and failure rates, retrieval quality metrics, and error rates.

## Card 5
**Q:** What is a trace drill-down?
**A:** The ability to go from an aggregate metric (e.g., "success rate dropped") to the specific trace of a single failing request to see exactly which step went wrong. This is how you debug production issues.
```

Create `docs/loop-6-observability.md`:

```markdown
---
layout: post
title: "Loop 6: Building an Observability Dashboard — Seeing Inside My Agent"
date: 2026-04-XX
---

<!-- User fills in -->
```

```bash
git add loop-6-observability/ anki/loop-6-observability.md docs/loop-6-observability.md requirements.txt
git commit -m "feat: loop 6 — streamlit observability dashboard with traces, scorecards, and API logs"
git push
```

---

## Task 7: Final Polish — README, Blog Index, and Wrap-up

**Files:**
- Modify: `README.md` (add completion status)
- Modify: `docs/index.md` (add links to all posts)

- [ ] **Step 7.1: Update blog index with links to all posts**

Update `docs/index.md`:

```markdown
---
layout: home
title: "Learning Agent Engineering"
---

# Learning Agent Engineering

A data scientist's journey into building and evaluating AI agents.

## Posts

1. [My First LLM API Call — and Why I Logged Everything](loop-1-llm-api.html)
2. [Teaching an LLM to Use Tools — and Measuring If It Gets It Right](loop-2-tool-calling.html)
3. [Building My First Agent — and Why I Can't Live Without Tracing](loop-3-simple-agent.html)
4. [Adding RAG to My Agent — and Measuring Whether It Actually Helps](loop-4-rag-agent.html)
5. [Building an Eval Pipeline — Because Vibes Don't Scale](loop-5-eval-pipeline.html)
6. [Building an Observability Dashboard — Seeing Inside My Agent](loop-6-observability.html)
```

- [ ] **Step 7.2: Update README with completion status**

Add to the bottom of `README.md`:

```markdown
## Status

- [x] Loop 1: LLM API Call with Logging
- [x] Loop 2: Tool Calling with Accuracy Scoring
- [x] Loop 3: Multi-Step Agent with Tracing
- [x] Loop 4: RAG Agent with Retrieval Evaluation
- [x] Loop 5: Automated Eval Pipeline
- [x] Loop 6: Observability Dashboard
```

- [ ] **Step 7.3: Final commit**

```bash
git add README.md docs/index.md
git commit -m "docs: update README and blog index with all loop links"
git push
```
