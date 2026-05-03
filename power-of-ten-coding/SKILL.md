---
name: power-of-ten-coding
description: |
  Applies NASA JPL's "Power of Ten" safety-critical coding rules to any programming language.
  Use this skill whenever the user asks for a code review, wants to write safe or robust code,
  is working on production/critical systems, or asks about coding standards, best practices,
  or defensive programming. Also trigger when the user mentions safety-critical systems,
  embedded systems, reliability, code quality, or static analysis. Even for general-purpose
  code reviews or "how should I write this function", apply these principles — they improve
  clarity and correctness in any context, not just aerospace or safety-critical domains.
---

# Power of Ten — Safety-Critical Coding Rules

Derived from Gerard J. Holzmann's *The Power of Ten – Rules for Developing Safety Critical Code* (NASA/JPL).

These rules are stated in terms of **intent and structure**, not syntax. Apply them to whatever language the code is written in — the principles are the same.

---

## The Ten Rules

### Rule 1 — Simple Control Flow
Restrict all code to simple, linear control flow. Do not use unconditional jumps, non-local exits, or recursion (direct or indirect).

**What this means in practice:**
- Every function call must eventually return to its caller.
- The call graph of the program must be acyclic — no function should ever lead back to itself.
- When recursion seems natural, replace it with an explicit stack or queue managed in a loop.

**Why:** An acyclic call graph can be statically verified for termination. Recursion makes stack depth unbounded and call paths untraceable.

---

### Rule 2 — Bounded Loops
Every loop must have a fixed upper bound that a reader — or a static tool — can verify without running the code.

**What this means in practice:**
- Loops that iterate over a collection are bounded by the collection size, which must itself be bounded.
- Loops with dynamic termination conditions must include an explicit counter and an assertion that the counter did not reach its ceiling.
- A loop that is intentionally non-terminating (e.g., a process scheduler) must be provably non-terminating — document this explicitly.

**Why:** Runaway loops are a primary source of system hangs. A provable bound makes termination a checkable property, not an assumption.

---

### Rule 3 — No Dynamic Allocation After Initialization
All resources — memory, file handles, connections, buffers — must be acquired during an initialization phase. Runtime allocation in the operational path is not permitted.

**What this means in practice:**
- Allocate everything you need at startup; release everything at shutdown.
- Hot paths (loops, request handlers, callbacks) must not create new heap objects.
- When a fixed pool is needed, allocate it once and reuse.

**Why:** Runtime allocation introduces unpredictable latency, fragmentation, and a class of errors (leaks, use-after-free, double-free) that are eliminated when allocation is bounded and initialization-time-only.

---

### Rule 4 — Short Functions
No function should exceed what fits on a single printed page — approximately 60 lines including declarations.

**What this means in practice:**
- A function that requires scrolling to read is too long.
- A function that does more than one thing should be split.
- The function name must accurately describe its entire behavior — if naming it is hard, the function is doing too much.

**Why:** A function is the unit of verification. If a function cannot be understood and checked as a single unit, it cannot be verified.

---

### Rule 5 — Assertion Density
Every function must contain at least two assertions — one checking preconditions on inputs, one checking postconditions on outputs or state. Assertions must be side-effect free.

**What this means in practice:**
- Assertions are not error handling — they document and enforce assumptions that must never be violated.
- An assertion that can never fail, or that always fails, violates the rule. Every assertion must be reachable and falsifiable.
- When an assertion fails, the function must return an explicit error to its caller rather than continuing or crashing silently.

**Why:** Assertion density is directly correlated with defect detection rate. Assertions make implicit assumptions explicit and catch violations at the point of origin.

---

### Rule 6 — Minimal Scope
Every variable, constant, and data object must be declared at the narrowest scope in which it is used.

**What this means in practice:**
- Declare a variable at the point it is first assigned, not at the top of the function.
- Global and module-level mutable state is a last resort and must be justified.
- A variable must not be reused for two different logical purposes within the same scope.

**Why:** Narrow scope limits where a value can be modified. The fewer the locations where a variable can be assigned, the easier it is to reason about its value and diagnose incorrect behavior.

---

### Rule 7 — Check Every Return Value; Validate Every Input
Every function that can fail must have its return value or error signal checked by the caller. Every function must validate the validity of its inputs before using them.

**What this means in practice:**
- If a return value is intentionally ignored, this must be marked explicitly in code — a comment or an explicit discard expression — not left silent.
- Input validation happens at the top of the function, before any computation.
- Errors propagate upward explicitly; they are never swallowed or converted to silent no-ops.

**Why:** Unhandled errors are one of the most common causes of production failures. Validation at every boundary prevents corrupt state from propagating through the system.

---

### Rule 8 — Limit Metaprogramming
Code generation, macro expansion, conditional compilation, and reflective dispatch must be minimized. Where they exist, they must be simple, fully transparent, and justified.

**What this means in practice:**
- Constructs that generate or transform code at compile time or runtime must expand into complete, readable syntactic units.
- Conditional compilation creates exponential combinations — each instance must be explicitly justified.
- Reflective dispatch (calling functions by name at runtime, dynamic code evaluation) must not appear in operational paths.

**Why:** Metaprogramming is invisible to static analyzers and makes code unreadable to human reviewers. Every hidden code path is a hidden defect vector.

---

### Rule 9 — Limit Indirection
Data access must not involve more than one level of indirection. Indirection must not be hidden behind aliases, macros, or type definitions.

**What this means in practice:**
- Follow the data: if tracing a value's origin requires following more than one level of reference, the design needs to be simplified.
- Callbacks, function references, and dynamic dispatch must be used sparingly and documented with call-flow information.
- The type system must not be used to obscure what kind of indirection is occurring.

**Why:** Deep indirection obscures data flow from both humans and tools. Aliasing errors and dangling references are invisible when indirection is layered.

---

### Rule 10 — Zero Warnings; Daily Static Analysis
All code must compile — from day one — at the strictest available warning level, with zero warnings. At least one static analyzer must run on every change.

**What this means in practice:**
- A warning is a suspected defect. Zero warnings means zero tolerated suspicions.
- If a warning appears to be incorrect, the code must be rewritten until the warning disappears — suppression requires explicit justification.
- Static analysis runs in CI, not just before release. Issues found after merging are more expensive to fix.

**Why:** Static analyzers find real defects cheaply and quickly. Tolerating warnings breeds blindness to them. A codebase with zero warnings makes every new warning immediately visible.

---

## How to Apply These Rules

### Reviewing Existing Code
Work through each rule in order. For each one, state whether the code passes or fails, identify the specific violation, and show a corrected version. Use this structure:

```
Rule 1 — Control Flow: PASS / FAIL
[specific finding and fix if failed]

Rule 2 — Bounded Loops: PASS / FAIL
...
```

### Writing New Code
Before writing a function, confirm:
1. The call it makes will not recurse back to itself.
2. Every loop has an identifiable bound.
3. No new heap allocation occurs in the operational path.
4. The function will stay under 60 lines.
5. At least two assertions are planned.
6. Every variable will be declared at first use.
7. Every callee's return value will be checked.
8. No metaprogramming is required.
9. Data access is at most one level of indirection.
10. The code will pass strict static analysis with zero warnings.

### Quick Reference

| # | Rule | Core Constraint |
|---|------|----------------|
| 1 | Simple control flow | Acyclic call graph; no recursion |
| 2 | Bounded loops | Every loop has a provable maximum |
| 3 | No runtime allocation | Acquire all resources at initialization |
| 4 | Short functions | ≤ 60 lines; one responsibility |
| 5 | Assertion density | ≥ 2 assertions per function; side-effect free |
| 6 | Minimal scope | Declare at point of use; no mutable globals |
| 7 | Check return values | No silent failures; validate all inputs |
| 8 | Limit metaprogramming | No hidden code paths; no dynamic evaluation |
| 9 | Limit indirection | At most one level; no hidden aliases |
| 10 | Zero warnings | Strict analysis from day one; no suppressions |
