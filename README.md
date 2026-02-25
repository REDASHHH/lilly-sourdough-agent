# Lilly — The Sourdough Agent 🥖🤖

Lilly is a beginner-friendly sourdough **chat-style assistant** I built to guide first-time bakers through the entire sourdough process—step by step—using my sourdough starter (also named **Lilly**). The goal is simple: help someone bake a great first loaf without needing me on call for every fold, proof check, or “is this normal?” moment.

---

## Why I Built This

A lot of my friends and relatives started using my sourdough starter **Lilly** to bake their first loaves. Their first attempts came with nonstop questions like:

- “Is my starter active enough?”
- “My dough is too sticky—did I ruin it?”
- “How do I know bulk fermentation is done?”
- “Is this overproofed or underproofed?”
- “Why is my crumb gummy or dense?”

Sourdough is also very sensitive to **temperature, region, and climate**—which means the “perfect timing” can change depending on where someone lives. I realized I couldn’t always be present to guide them through each step, and searching for the right video online every time is slow and overwhelming. There’s a lot of content, but beginners don’t know what applies to their exact situation.

So I built **Lilly the Sourdough Agent**: a practical, always-available baking companion that gives consistent, structured help based on what the baker is observing in real time.

---

## What Lilly Does

### ✅ Step-by-step guidance (like a coach)
Lilly follows a structured flow through the sourdough process:

**Starter → Mix → Bulk → Shape → Proof → Bake → Review**

At each stage, Lilly:
- asks short, beginner-friendly questions
- suggests the next action
- recommends a timer plan
- tells you what to watch for (visual + feel cues)

### ✅ Troubleshooting for beginner problems
Lilly includes a rule-based troubleshooting system that maps:

**Symptom → Likely causes → Fixes → Next experiment**

Examples:
- starter not rising / sluggish starter
- hooch and feeding timing
- dough too sticky or tearing
- dense crumb / no oven spring
- burnt bottom / gummy crumb
- overproof vs underproof
- shaping issues and “pancake” loaves

### ✅ Built-in baker’s math (no spreadsheet needed)
- dough scaling for 1+ loaves
- hydration %, salt %, levain % calculations
- levain build breakdown (flour + water contribution)

### ✅ Logs everything for learning + consistency
Each bake becomes a **session** (saved in SQLite), including:
- stage changes
- notes (folds, temps, timing)
- troubleshooting decisions
- outcomes (crumb, spring, flavor)

This creates a repeatable feedback loop: each bake generates data that improves the next bake.

---

## Problem Solving + Creative Approach

This project is creative, but it’s also practical engineering:

- **Turned a hands-on craft into a structured workflow**  
  Sourdough is subjective and messy. I modeled it as clear stages with check-ins and next-step logic.

- **Designed for climate differences**  
  Instead of relying on fixed times, Lilly is built around **observations** (rise %, bubbles, dough feel, poke test) and logs temperature when available.

- **Reduced information overload**  
  Instead of sending beginners to long videos, Lilly gives the right guidance *in the moment*, in a conversational format.

- **Beginner-first UX**  
  Short questions, clear actions, and easy experiments—no jargon required.

---

## How It Works (Tech Overview)

**MVP Architecture**
- **Python** (core logic + rules engine)
- **SQLite** (session logs + notes)
- **Streamlit** (local web app UI)
- **Rule-based decision engine** for reliability  
  *(Optional future LLM layer for more natural conversation.)*

**Key Components**
- Stage system: starter → bake
- `troubleshoot()` rules engine
- `formula_from_targets()` baker’s math calculator
- `log_event()` and session persistence for repeatability

---

## Getting Started (Run Locally)

### Requirements
- Python 3.10+
- Streamlit

### Install
```bash
pip install streamlit
