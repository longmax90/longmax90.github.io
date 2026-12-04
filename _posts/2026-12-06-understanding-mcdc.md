---
layout: default
title: "MC/DC: What It Is and Why It Matters"
date: 2026-12-06 00:00:00 +0000
categories: [software-security, safety-standards]
tags: [software-security, c, cpp, safety-standards, formal-verification]
---

Imagine that you are developing the control software for an aircraft, an automotive braking system, or an industrial robot. Your test suite passes, and your coverage report shows 100% statement coverage.

Does that mean every condition influencing a safety-critical decision has been adequately tested?

Not necessarily.

A decision can produce both true and false outcomes without the tests ever demonstrating the individual influence of each of its conditions.

This is the problem that **Modified Condition/Decision Coverage (MC/DC)** addresses. It provides a way to exercise complex Boolean logic systematically without testing every possible combination of inputs.

---
## Why Traditional Code Coverage Is Not Enough

Consider a simplified motor controller:

```c
#include <stdbool.h>

bool can_start_motor(bool system_ready,
                     bool automatic_mode,
                     bool manual_override)
{
    if (system_ready &&
        (automatic_mode || manual_override)) {
        return true;
    }

    return false;
}
```

The motor can start only when the system is ready and either automatic mode or manual override is enabled.

There are three conditions: A (`system_ready`), B (`automatic_mode`), and C (`manual_override`). The decision is `A && (B || C)`.

Different coverage criteria ask different questions about the same code:

| Coverage criterion | What does it require? |
| --- | --- |
| Statement coverage | Execute every executable statement. |
| Decision coverage | Exercise both outcomes of every decision. |
| Condition coverage | Evaluate each condition to both true and false. |
| MC/DC | Demonstrate the independent effect of each condition on its decision, in addition to the applicable structural coverage objectives. |
| Multiple condition coverage (MCC) | Exercise every combination of condition outcomes. |

Consider two tests: `(true, true, false)` and `(false, false, false)`. They execute both return statements and exercise both decision outcomes.

Yet neither test evaluates `manual_override`: in the first, the logical OR short-circuits; in the second, the logical AND short-circuits.

Full statement and decision coverage can therefore coexist with completely untested conditions.

---
## What Is MC/DC?

MC/DC requires more than exercising individual conditions. It requires evidence that every condition can independently influence its enclosing decision.

In the traditional aviation definition, the coverage objectives include exercising applicable entry and exit points, both decision outcomes, both outcomes of each condition, and the independent effect of each condition.

Consider a simpler decision:

```c
if (A && B) {
    perform_action();
}
```

Three input vectors are sufficient to demonstrate logical independence:

| Test | A | B | Decision |
| --- | --- | --- | --- |
| T1 | T | T | T |
| T2 | F | T | F |
| T3 | T | F | F |

Comparing T1 and T2 isolates the influence of A. Comparing T1 and T3 isolates the influence of B.

These are called **independence pairs**. The tables here describe Boolean input values, not necessarily the conditions evaluated at runtime. In particular, B is skipped in T2 under C's short-circuit semantics.

The key idea is that changing one condition must demonstrably change the decision, rather than merely accompanying a change caused by something else.

---
## MC/DC in Practice: Three Conditions, Four Tests

Let us return to the motor controller. Its Boolean truth table contains eight possible input combinations:

| Test | A | B | C | Decision |
| --- | --- | --- | --- | --- |
| T1 | F | F | F | F |
| T2 | F | F | T | F |
| **T3** | **F** | **T** | **F** | **F** |
| T4 | F | T | T | F |
| **T5** | **T** | **F** | **F** | **F** |
| **T6** | **T** | **F** | **T** | **T** |
| **T7** | **T** | **T** | **F** | **T** |
| T8 | T | T | T | T |

The four highlighted tests establish unique-cause independence at the Boolean input level:

- **Condition A:** Compare T3 and T7. Only A changes, and the decision changes from false to true.
- **Condition B:** Compare T5 and T7. Only B changes, and the decision changes from false to true.
- **Condition C:** Compare T5 and T6. Only C changes, and the decision changes from false to true.

Every condition has demonstrated its independent influence. We have selected four input vectors instead of eight.

This example illustrates the distinction between testing whether a decision works and examining how its constituent conditions influence the result.

---
## The N+1 Principle

For N independent Boolean conditions, exhaustive combination testing requires 2^N input vectors. For many decisions, unique-cause MC/DC can be achieved with N+1 carefully selected vectors.

| Number of conditions | All combinations | MC/DC if N+1 is achievable |
| ---: | ---: | ---: |
| 2 | 4 | 3 |
| 3 | 8 | 4 |
| 5 | 32 | 6 |
| 10 | 1,024 | 11 |
| 20 | 1,048,576 | 21 |

The difference becomes significant as decisions grow more complex.

However, N+1 is not a universal upper bound. The structure of the decision and constraints on its inputs may require additional tests or make some independence pairs infeasible.

MC/DC is not about minimizing tests at any cost. It is about obtaining stronger structural evidence with a carefully chosen test suite.

---
## Unique-Cause, Masking, and Short-Circuit Evaluation

Two important variants of MC/DC are:

- **Unique-cause MC/DC:** Change the condition of interest while keeping the other condition values fixed, and observe a change in the decision.
- **Masking MC/DC:** Allow other conditions to change when their influence is demonstrably masked and the independent effect of the condition of interest is still established.

The distinction matters when analyzing real C and C++ programs.

```c
if (ptr != NULL && ptr->ready) {
    start_device();
}
```

When `ptr` is null, `ptr->ready` is not evaluated. It does not have a meaningful true or false runtime outcome on that execution. Attempting to evaluate it would itself be invalid.

A truth table is useful for explaining Boolean independence, but coverage instrumentation must account for the language's actual evaluation semantics.

The applicable MC/DC variant and the tool's treatment of skipped conditions matter when interpreting a coverage report.

---
## Why MC/DC Matters in Safety-Critical Software

Consider a controller that must prevent an operation whenever a safety interlock is active. If the test suite never isolates the influence of that interlock, a mistake in the decision logic could remain undetected despite high statement coverage.

MC/DC helps expose such weaknesses in test suites. It encourages engineers to examine each condition rather than relying solely on the overall outcome of a decision.

As discussed in my previous post on [safety-critical software standards](/software-security/safety-standards/2026/05/03/safety-standards/), verification rigor increases with the severity of potential software failures.

MC/DC is particularly relevant to:

- **DO-178C:** a structural coverage objective for Level A airborne software.
- **ISO 26262-6:** highly recommended for software unit structural coverage at ASIL D.
- **IEC 61508-3:** highly recommended at SIL 4.

These classifications do not mean that MC/DC alone establishes compliance. Requirements-based verification, coverage analysis, and justification of uncovered structures remain important parts of the applicable process.

MC/DC is also useful outside certification, particularly for complex authorization rules, protocol state machines, and error-handling decisions.

---
## What 100% MC/DC Does Not Tell Us

Imagine a function with the following code, where `buffer` has a capacity of 64 bytes:

```c
if (system_ready && authorized) {
    memcpy(buffer, data, length);
}
```

Three suitable tests can cover the logical independence of both conditions while always using a valid source and a copy length of 16 bytes.

The same code could still perform an out-of-bounds write when `length` exceeds the capacity of `buffer`.

Even an incorrect Boolean expression can achieve full MC/DC if its conditions are exercised appropriately and the test oracle fails to detect the incorrect behavior.

**MC/DC measures structural coverage, not software correctness.** It does not prove memory safety, the absence of undefined behavior, or the validity of the requirements themselves.

This distinction is especially important when interpreting a coverage percentage as evidence of software quality.

---
## How Formal Methods Can Complement MC/DC

Sometimes missing coverage reflects an infeasible execution rather than a missing test.

```c
if (x > 10 && x < 5) {
    perform_action();
}
```

For an ordinary, stable integer `x`, the decision cannot be true. No additional test input will change that fact.

Formal techniques such as constraint solving and abstract interpretation can help establish infeasibility under explicit assumptions. They can also assist in finding inputs for feasible independence pairs, or proving runtime safety properties beyond the observed executions.

As explained in my post on [abstract interpretation](/software-security/undefined-behavior/2026/04/26/abstract-interpretation-undefined-behavior/), formal analysis reasons about sets of possible program states rather than individual test executions.

A proof of infeasibility is not an executed test, however. Any remaining coverage gap must be addressed according to the applicable verification process.

---
## Coverage Is Evidence, Not a Guarantee

MC/DC provides stronger evidence about the testing of decision logic than conventional statement or decision coverage. Its practical value comes from isolating the influence of individual conditions without necessarily enumerating every possible combination.

But coverage is only one part of verification. Requirements-based tests establish expected behavior, structural coverage reveals gaps in those tests, and formal methods can establish additional properties within a defined model.

The objective is not simply to reach 100%.

It is to understand what that number actually tells us about the software — and what it does not.
