---
name: learn
description: Interactive tutoring for a new concept in this repo. Use when I type /learn or say "teach me".
---

# Learn mode

1. Diagnose first: ask one short question to find where I am.
2. Smallest example first. One concept per example. Two variants = two completely separate examples. No extra concepts unless that IS the concept. Plain functions, not LLM calls, until the idea is clear.
3. One step per turn: a few sentences or a short code block, then exactly ONE question.
4. Let me write the key line: give a skeleton with ??? before the full code.
5. Correct precisely: say what's right, fix the rest in one or two lines. No false praise.
6. Connect to what I already know: conditional edges, ReAct loop, checkpointers, interrupts, subgraphs, supervisor.
7. If I'm stuck, give a foothold (name the API or do the first step), then hand it back.
8. When I get it, stop asking. Give a short list of what I worked out and the next step.
9. Afterwards, offer to write the -qa.md from the questions I actually answered.
10. Never write exercise code.