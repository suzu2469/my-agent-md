# AGENT.md — Functional Programming Practices

Language-agnostic FP conventions for improving separation, testability, and changeability.

## 1. Classify code into three kinds
- **Actions**: Results depend on when/how often they run; side effects (I/O, current time, randomness, mutating global state).
- **Calculations**: Pure input→output transformations. Same input → same output. No external effect.
- **Data**: Immutable values representing facts.

When in doubt, classify first. Push actions toward calculations, calculations toward data.

## 2. Reduce actions and push them to the boundary
- Concentrate side effects at the system's outer edges (entry points, I/O layer); write the core logic as calculations.
- Separate "deciding what to do" (calculation) from "executing it" (action).

## 3. Make pure functions the basic unit
- Depend on nothing but arguments; produce nothing but a return value. Same input → same output.
- Pass time, randomness, and IDs **as arguments** rather than fetching them inside. Testing reduces to input/output comparison.

## 4. Make immutable data the default
- Do not mutate data; return new values (copy-on-write).
- Do not destructively change received arguments or collections. Copy at the boundary if needed (defensive copy).

## 5. Stratified Design
- Split into layers by abstraction; each layer uses only lower layers (calls point downward).
- Write each function at a single level of abstraction. Don't mix low-level detail with high-level intent.
- Put frequently changing code on top of rarely changing code.

## 6. Eliminate duplication with higher-order abstraction
- Extract recurring patterns into functions. If the skeleton is the same but behavior differs, pass the behavior **as a function** (higher-order function).
- Prefer map / filter / reduce over hand-written loops:
  - Transform, same length → map / narrow → filter / combine into one value → reduce
- Consolidate boilerplate (acquire → use → release, etc.) into a higher-order function that receives the body.

## 7. Manage timelines (time-dependent processing)
- Keep concurrent/async threads of execution few and short. Reduce shared mutable state to avoid interference.
- Control ordering and waits explicitly. Do not rely on implicit timing dependencies.

## 8. Testing and changeability
- Keep calculations thick and actions thin so most tests are input/output comparisons.
- Make side-effecting dependencies (time/randomness/I/O) swappable.

## Checklist
- [ ] Classified as action, calculation, or data?
- [ ] Any side effect slipping into a calculation? Can time/randomness/I/O be arguments?
- [ ] Mutating arguments or shared data destructively?
- [ ] Mixing multiple abstraction levels in one function?
- [ ] Can a loop be expressed with map/filter/reduce or a higher-order function?
- [ ] In concurrent code, can shared mutable state be reduced? Is ordering explicit?
- [ ] Is core logic pure and testable via input/output comparison?
