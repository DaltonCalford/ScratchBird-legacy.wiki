# What makes ScratchBird different

ScratchBird is not just a rewrite. It is a deliberate attempt to build the database I always wanted while staying honest about what it is and what it is not. The differences below are not marketing features. They are choices I made to keep the project clear, safe, and compatible.

---

## It starts with MGA, not WAL

I chose Firebird's Multi-Generational Architecture (MGA) because it is proven, predictable, and it keeps readers and writers from blocking each other. That decision also means ScratchBird does not rely on a write-ahead log. If logging is used, it is a write-after log (WAL) for replication or recovery, not the core of the engine. I wanted the transaction model to be clean first, not bolted on later.

---

## The engine speaks SBLR, not SQL

ScratchBird runs SBLR bytecode internally. SQL is a parser concern, not an engine concern. That boundary is deliberate. It keeps the engine stable, makes security checks consistent, and lets multiple dialects exist without turning the core into a mess. If the parser is the translator, the engine stays the law.

---

## Parsers emulate, they do not extend

The Firebird, PostgreSQL, and MySQL parsers are there to make clients feel at home, not to expand the language. I do not want a MySQL client to see ScratchBird-only features or Firebird-only behavior. Parity is the goal. That rule protects compatibility and prevents confusing, half-true behavior.

---

## I do not trust clients, even local ones

Local IPC clients are not trusted any more than network clients. Every SBLR payload is verified, cached, and security checked inside the engine. That discipline is a direct response to the risks I saw when AI started guessing. If the core trusts nothing, it stays harder to break.

---

## Isolation is a feature, not an accident

The network listener and parser processes are intentionally separated. It keeps one bad client or one bad parser from bringing down everything else. That is why the design favors pools of parsers, clear handoffs, and strong boundaries. It is old-school stability with modern tooling.

---

## Specs and tests come before speed

This project exists because I wanted a way to safely work on a complex system with AI in the loop. Specs, plans, and regression tests are not red tape. They are the guardrails that keep progress real. I would rather be slower and right than fast and wrong.

---

## It is not Firebird, and it is not trying to be

ScratchBird is a scratchpad by design. It is a place to learn, experiment, and prove ideas without pretending to be the original. The hope is that some of those ideas can flow back to Firebird, but the project stands on its own terms and its own rules.
