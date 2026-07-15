# AGENT.md — Functional Programming Practices

This document is a language-agnostic set of functional programming (FP) practices for
coding agents and developers. It is not about specific language features; it covers
general ideas for improving the structure, separation, and testability of code.

---

## 1. Classify code into three kinds

Consciously distinguish every piece of code as one of the following:

- **Actions**: Things whose result depends on when or how many times they run.
  They have side effects. Examples: DB writes, HTTP requests, reading the current time,
  stdout, mutating global state.
- **Calculations**: Pure transformations from input to output. Same input always yields
  the same output, with no external effect. Examples: summing, filtering, formatting.
- **Data**: Immutable values that represent facts. They do nothing by themselves.
  Examples: config values, records, constants.

**Guideline**: When in doubt, classify first. Actions are the hardest to work with,
calculations are easier, data is the easiest. Push actions toward calculations, and
calculations toward data, wherever possible.

---

## 2. Reduce actions and push them to the boundary

- Keep side effects (actions) few, and concentrate them at the outer edges of the system
  (entry points, the I/O layer, controllers).
- Build the core of the business logic from calculations (pure functions); do not mix in
  side effects.
- Separate "deciding" from "executing." Decide what to do with calculations (returning
  data), and perform the actual execution in a thin action layer.

```
[Read input: action]
      ↓ data
[Decide what to do: calculation]
      ↓ data (a description of commands/results)
[Execute: action]
```

---

## 3. Make pure functions the basic unit

When writing calculations, write them as pure functions. A pure function:

- Does not depend on inputs other than its arguments (does not directly read global
  variables, the current time, or randomness).
- Has no output other than its return value (does not mutate arguments or external state).
- Always returns the same output for the same input.

**Benefits**: Testing reduces to comparing arguments and return values. Concurrent
execution and reuse become safe. Reasoning stays local.

Obtain values like the current time, IDs, or randomness **as arguments** rather than
fetching them inside the function. This keeps the function a calculation.

---

## 4. Make immutable data the default

- Do not mutate data; create and return new data (copy-on-write).
- Do not destructively overwrite shared values. In particular, do not return arguments or
  externally received collections as-is; if a change is needed, copy first, then change.
- Defensively copy incoming external data at the boundary, and treat it as immutable
  internally, to prevent unexpected mutation.

---

## 5. Stratified Design

Split code into layers of abstraction. Each layer uses only the layers below it.

- **Lower layers**: Built-in language features and general utilities. Stable, low change
  frequency.
- **Middle layers**: Reusable, domain-independent operations.
- **Upper layers**: Business policy. High change frequency.

**Guidelines**:
- Write each function at a single level of abstraction. Do not mix low-level details and
  high-level intent in the same function.
- Put frequently changing code on top of rarely changing code.
- Keep call arrows pointing downward (upper uses lower, never the reverse).

---

## 6. First-order and higher-order abstraction

- Extract recurring processing patterns into functions (first-order abstraction).
- When "the skeleton of the process is the same but part of the behavior differs," pass
  that behavior **as a function** and consolidate it into a higher-order function
  (higher-order abstraction).
- Express collection operations with higher-order iteration patterns like
  map / filter / reduce rather than hand-written loops. Intent becomes clear and bugs
  decrease.

**Choosing map/filter/reduce**:
- Transform each element into a sequence of the same length → map
- Narrow elements by a condition → filter
- Combine the whole sequence into a single value → reduce

---

## 7. First-class values and first-class operations

- Treat not only values but also "operations" and "behaviors" as first-class values when
  you can (passing functions as arguments, return values, and data).
- Consolidate recurring boilerplate (pre-processing → body → post-processing, or
  acquire resource → use → release) into a higher-order function that receives the body
  as a function, eliminating duplication.

---

## 8. Manage timelines (time-dependent processing)

- Treat places where multiple actions run concurrently or asynchronously as
  "timelines" (threads of execution).
- Keep timelines as **few and short** as possible. Reducing shared mutable state reduces
  interference between timelines.
- Where ordering or completion waits are needed, control them explicitly (barriers,
  queues, run-once mechanisms, etc.). Do not rely on implicit timing dependencies.
- Serialize access to shared resources, or avoid sharing altogether.

---

## 9. Testing and changeability

- By keeping calculations (pure functions) thick and actions thin, make most of the
  test surface testable through input/output comparison alone.
- Test actions by first extracting their internal logic as calculations.
- Make side-effecting dependencies (time, randomness, I/O) injectable as arguments or
  boundary interfaces so they can be swapped during testing.

---

## Checklist for the agent

When writing or reviewing code, verify:

- [ ] Is this function an action, a calculation, or data? Did I classify it consciously?
- [ ] Am I slipping a side effect into a calculation? Can I turn time/randomness/I/O into arguments?
- [ ] Am I destructively mutating arguments or shared data? Can I return a new value instead?
- [ ] Am I mixing multiple levels of abstraction in one function?
- [ ] Can a hand-written loop be expressed with map / filter / reduce?
- [ ] Can a duplicated process skeleton be extracted into a higher-order function?
- [ ] In concurrent/async processing, can I reduce shared mutable state? Is ordering explicit?
- [ ] Did I make the core logic pure so it can be tested via input/output comparison?
