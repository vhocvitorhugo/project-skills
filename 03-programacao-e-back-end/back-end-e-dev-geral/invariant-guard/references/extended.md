# Conteúdo modularizado

| Time / date | DST transition, leap second/day, timezone offset, epoch boundary |
| Concurrent | empty contention, single thread, max contention, cancellation mid-op |

## Output discipline

Code you emit must:

- Have one comment per loop stating the invariant (use `// inv:` or `# inv:`).
- Have one comment per recursion stating the base case and measure.
- Handle every edge case you listed in step 5, or explicitly delegate ("throws on empty — caller responsibility").
- Assert preconditions at function entry when the language supports it cheaply.
- Use types (sum types, newtypes, non-empty, non-null) over runtime checks where the language allows.

## When to escalate or redirect

- The function is performance-critical and you have not picked the algorithm — go back to **`lemmaly`** first; pick the algorithm, then state its invariants here.
- The technique is mathematical (probabilistic, FFT, geometry) — load **`mathguard`**; invariants for approximate algorithms include ε-bounds, not equality.
- The code is concurrent — invariants must account for interleaving; explicitly state "single-threaded only" if that is the assumption.

## Rationalizations to watch for

| Excuse | Reality |
| --- | --- |
| "I know this algorithm — single pass, done." | Knowing the loop ≠ knowing the contract. The trap usually lives in the postcondition the loop does not enforce. |
| "I traced it in my head, it works." | Mental tracing skips edge cases. Write the invariant; check it implies the postcondition. |
| "Edge cases are obvious." | Then write them down in 30 seconds. If they are obvious, the table is cheap. If they are not, the table just saved you. |
| "Tests will catch it." | Tests catch the examples you thought of. The trap is the example you did not. A correctly proved postcondition covers its assumptions; writing it alone proves nothing. |
| "The postcondition is implied." | An invariant need not equal the postcondition; it must imply it together with the exit condition and preconditions. When they differ (Boyer–Moore, leftmost search, QuickSelect), you need a second pass, an extra check, or auxiliary state. |
| "Adding a verification pass feels redundant." | Boyer–Moore voting + verification is still O(n). "Feels redundant" is the rationalization that ships the bug. |

## Red flags — STOP and write the invariant first

- About to write `while (...)` without having stated what is true on entry.
- About to write `if (i === n − 1)` or `if (i === n)` — boundary suspicious, restate the invariant.
- About to recurse without naming the base case in this message.
- About to write `// TODO: handle empty` — handle it now or change the type so empty is impossible.
- About to use `==` on floats.
- About to compare across signed/unsigned or across types where overflow rolls.
- About to silently swallow an error in the middle of a loop ("just continue").
- Tests pass but you did not actually state what the function guarantees.
- "It works on the examples I tried."

## Verification checklist

Before claiming the function is correct:

- [ ] Every loop has a one-line `// inv:` comment in code.
- [ ] Every loop has a termination argument written down (in comment or PR description).
- [ ] Every recursion names its base case and measure in code.
- [ ] The function's postcondition is written and is implied by the exit state of the last loop.
- [ ] Every applicable edge case from the table has a test or an explicit "delegated to caller" note.
- [ ] At least one test exercises each non-trivial boundary (empty, singleton, max, off-by-one).
- [ ] Illegal states the function rejects are either unrepresentable in the type, or asserted at entry.
- [ ] For approximate/randomized algorithms (escalated to mathguard): ε-bounds are part of the postcondition, not equality.

Cannot check every box? The code is example-correct, not behavior-correct. Either fill the gap or downgrade the function's claimed contract.

## Limitations

- **Not an automated prover.** invariant-guard requires the author to *write* invariants; it does not mechanically check them. Pair with property-based tests for stronger evidence.
- **Concurrency is out of scope by default.** Stated invariants assume single-threaded execution unless explicitly extended; multi-threaded reasoning needs additional happens-before / linearizability arguments.
- **Float and overflow edge cases are language-specific.** The edge-case table is a checklist, not a substitute for understanding your language's numeric semantics.
- **Will slow down trivial code.** For one-liners that obviously cannot fail, the protocol is overhead; reserve it for non-trivial loops, recursion, and in-place mutation.
- **Documentation is the only enforcement.** If the author skips writing the invariants, this skill cannot detect that — pair with code review or a PR template that asks for the contract.

## The thesis, in one line

> **Tests verify examples. Invariants verify behavior. AI assistants ship example-correct, behavior-wrong code by default. invariant-guard makes them reason about behavior first.**

## Related Skills

- `lemmaly` — algorithm choice must be settled before invariants; load lemmaly first if the algorithm family is unclear.
- `mathguard` — ε-bounded postconditions for approximate / randomized algorithms.
- `complexity-cuts` — if 3+ optimization transformations have failed tests, the bug is a missing contract, not a missing optimization — escalate here.
