# Fast Learning Feedback Loop

A practical learning method for turning tutorials, reading, and AI assistance into independent ability through real tasks and short feedback cycles.

[简体中文说明](README.zh-CN.md)

## What it is

This Skill applies seven learning principles to planning and coaching:

1. Learn by doing.
2. Shorten the feedback loop.
3. Struggle before searching or asking AI.
4. Learn just in time.
5. Use retrieval to verify mastery.
6. Connect new knowledge to prior experience.
7. Let learning compound.

It helps learners move from “I understand the explanation” to “I can do it on my own.”

## Install

Copy `SKILL.md` into your agent's skills directory as a folder named `fast-learning-feedback-loop`:

```text
<skills-directory>/fast-learning-feedback-loop/SKILL.md
```

For agents that support repository-based skills, you can also clone this repository and register its root as a skill source.

## When to use

- Planning a focused learning or onboarding path for a skill, tool, workflow, or subject.
- Breaking out of passive tutorial consumption and creating an observable result.
- Using search or AI while keeping the learner's own reasoning active.
- Applying Hades (`@0xHvdes`)'s *The Principles of Learning Faster*.

## Suggested prompts

- “I want to build a small Python automation and package it as a reusable tool within two weeks. Help me choose a concrete first task and a short feedback loop.”
- “I have watched many frontend tutorials but still struggle to build a page. Design a practice plan that gets me producing and testing small outputs.”
- “I tend to ask AI for answers as soon as I meet a new concept. Help me practice forming a hypothesis, testing it, and checking my understanding from memory.”

## Learning cycle

**Choose a task → make an attempt → observe the result → get targeted feedback → adjust → repeat without help.** Search and AI are useful when they unblock a specific step. Follow explanations with an independent recall or practice check.

## Source

The method is informed by Hades (`@0xHvdes`), [“The Principles of Learning Faster”](https://x.com/0xHvdes/status/2094075106096009695). The Skill file adapts the ideas into a practical coaching workflow.

## Repository contents

- [`SKILL.md`](SKILL.md) — agent Skill instructions, in English.
- [`README.md`](README.md) — English overview and installation notes.
- [`README.zh-CN.md`](README.zh-CN.md) — 简体中文说明。

## License

No license has been specified. All rights are reserved by default. Contact the repository owner before redistributing or adapting these files beyond applicable legal exceptions.
