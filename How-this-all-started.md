# How this all started

This page explains why ScratchBird exists and why I chose to build it the way it is.

---

> **Timeline (high level)**
> - **1995** - Interbase ships with Delphi and Borland tools; I start using it daily.
> - **AI breakthrough era** - Layoff + new AI coding tools; I use them to learn Python.
> - **Firebird 6 deep dive** - I ask AI to map the codebase and compare code vs comments.
> - **ScratchBird born** - One-week migration to a renamed project; clean compile.
> - **First feature win** - Linux trusted authentication based on the Windows code.
> - **Guardrails moment** - A risky remote-query experiment proves AI needs strict constraints.
> - **Dec 2025** - Codex joins Claude, Gemini-cli, and Ollama in the verification loop.
> - **Reset and rebuild** - Old work archived; specs-first development becomes the rule.

## The long relationship with Firebird

I first met Firebird (then Interbase) in 1995. It shipped with Delphi and the Borland tools I was using. It was stable, fast, and single-file, which made it easy to manage. When it went open-source I wanted to contribute, but the codebase felt like a maze of C-to-C++ migrations, many authors, and hidden complexity.

For years I admired it from a distance and told myself I would eventually figure it out.

---

## The catalyst

Two things changed everything at once: I was laid off, and AI coding tools like Gemini and Claude were suddenly good enough to be useful. I used them to learn Python, and that showed me a new path: AI could be my translator and guide through a huge, unfamiliar system.

That gave me a mission: pull down Firebird 6, map the code, and finally learn it well enough to contribute.

---

## Why "ScratchBird"

I created a new project name for two reasons:

- To avoid confusion with the real Firebird project.
- To give myself a safe sandbox while I shook the rust off my C++ skills.

The name also reflects a 25-year itch to make Firebird do things I always wished it could.

With AI handling the heavy lifting, the initial migration took about a week instead of months, and I got a clean compile. That was the start of ScratchBird.

---

## When the refactor hit the wall

Not long after those first articles, it became obvious that the AIs of the time could not safely refactor the original codebase. Firebird had custom tools, unique solutions, and decades of C-to-C++ history, and the models did not understand the full picture. I could see them guessing.

I had to decide whether to keep wrestling with that reality. I chose to keep going, but with a new approach: AI was good (not perfect), so it needed a strict process.

---

## Early wins and hard lessons

My first task was small: bring trusted authentication to Linux by following the Windows implementation. AI helped me research, code, and document it, and a two-day task became a few hours. That felt like a breakthrough.

The next task was ambitious: remote database query support. I gave the AI a big idea and too much freedom. It changed code all over the project, invented APIs, and produced something unsafe and non-standard.

That failure taught the most important lesson of this project: AI needs guardrails. It is a powerful assistant, not a decision-maker.

---

## Building the guardrails

When I started, AI did not have features that are now standard (like skills). The context window was small, and when a model did not know how to do something, it would keep going and waste time on the wrong work.

So I treated AI like any other programming language: define goals, compile specifications, build plans, create processes, and make sure I had ways to detect when the AI was wrong.

The core pattern became cross-checking:

- One AI reads specs and writes plans and test specifications.
- A second AI reads the tests and builds the tools or harnesses.
- A third AI uses those tools to verify whether the code matches the tests.

Sometimes that trio was Claude, Gemini-cli, and Ollama on my home lab. Later I added Codex (December 2025). With that process in place, I archived the old work in git history and began again with a clean, spec-driven foundation.

This turned ScratchBird into a real experiment: can AI handle a large, complex project without failing, and can I manage it to completion?

---

## The testing turning point

After that near-miss, I focused on safety. The fastest way to build safe software was to build a test harness.

Instead of asking AI to rewrite thousands of SQL tests, I asked it to build a tool that could convert legacy suites into command-line regression tests. That shift paid off immediately: I had repeatable tests and real confidence that new work was not breaking old behavior.

---

## Why ScratchBird is built the way it is

These experiences shaped the core philosophy:

- **Architecture clarity** over shortcuts. Strict boundaries between the engine, parsers, and wire protocols prevent hidden coupling and AI-driven mistakes.
- **MGA correctness** over MVCC lookalikes. The project is anchored to Firebird's Multi-Generational Architecture and its specific rules.
- **Compatibility without betrayal.** Emulated parsers must match their dialects and must not expose ScratchBird-only features.
- **Tests as armor.** Every major change needs a regression path, because speed without safety is a trap.
- **Process discipline.** Specs, plans, and independent verification are required to keep the AI honest.
- **Human validation.** AI can move fast, but the final 5 percent is still expert judgment.

---

## What changed for me

ScratchBird started as a dream to contribute to a beloved database. It turned into a full re-think of my role as a developer: less pure coder, more architect, validator, and guide.

That is why ScratchBird is not just a rewrite. It is a deliberate attempt to build the database I always wanted, with the discipline and guardrails that make long-term progress possible.
