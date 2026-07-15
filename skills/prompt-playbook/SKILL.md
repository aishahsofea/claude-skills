---
name: prompt-playbook
description: Checklist-based methodology for writing, iterating on, and evaluating LLM/agent prompts (from Anthropic's "The Prompting Playbook" talk). Use when the user is writing or debugging a system prompt, asks "why is my agent doing X wrong," wants to design evals for an LLM feature, or asks how to structure/improve an agent prompt.
---

# Prompt Playbook

A practical checklist for prompt work, not a long essay. Apply the relevant parts — don't force every step on a trivial change.

## 1. Evals before edits

Before changing a prompt, make sure there's a way to tell if the change helped. Build (or point to) a 3-tier eval suite:
- **Control cases** — unambiguous standard tasks that must always pass
- **Known failure modes / edge cases** — things that have broken before
- **Boundary tests** — when the agent should hand off to a human vs. refuse vs. act

If no evals exist, say so and propose a minimal set before iterating blindly.

## 2. Cleaning up a legacy prompt

- Strip redundant/copy-pasted content (e.g. raw website text dumped into the prompt)
- Separate distinct policies/sections with XML tags for structural clarity
- Define an explicit **output contract** for structured data (schema, examples), and back it with API/harness-level stop sequences — don't rely on wording alone to enforce format

## 3. Watch for overfitting

Defensive instructions written for an older/weaker model (e.g. "never state info that might be wrong") can make a newer, more capable model needlessly withhold correct info or over-refuse. When upgrading models, re-examine old guardrails instead of assuming they're still needed.

## 4. Instructions ≠ capability

Don't try to prompt your way to better math, logic, or lookups ("be more careful," "double-check your work"). If the model lacks a capability, give it a **tool** via tool use instead of more wording.

## 5. State both sides of a trade-off

If a prompt only emphasizes the cost of one path (e.g. "escalating to a human is expensive"), the model will over-optimize against it even when the other path is worse (e.g. losing customer trust). Spell out both sides explicitly.

## 6. Pick the right judge

- **Deterministic code/functions** for hard logic and rule violations (schedule conflicts, format checks, numeric constraints)
- **LLM-as-judge** only for fuzzy, subjective quality (tone, helpfulness, clarity)

## 7. Model choice and thinking are levers too

Switching models (e.g. Sonnet → Opus) or enabling adaptive/extended thinking can fix errors that no amount of prompt wording will. Weigh the accuracy gain against the token/latency cost — don't default to "more thinking" without checking if it's worth it.

## 8. Generate → Evaluate → Repair for complex logic

Instead of one giant mega-prompt trying to get a complex task right in one shot, split into small independent prompts:
1. **Generate** a draft
2. **Evaluate** it against constraints (prefer code checks per #6)
3. **Repair** narrowly based on what failed

This is usually cheaper, lower-latency, and each stage is independently testable/debuggable.
