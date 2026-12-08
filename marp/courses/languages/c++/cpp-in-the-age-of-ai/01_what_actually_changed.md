---
audience:
  - audiences:developers
  - audiences:senior-developers
  - audiences:systems-programmers
  - audiences:team-leads
  - audiences:architects
category: language
level: intermediate
tags:
  - languages:c++
  - data-and-ai:ai
  - data-and-ai:llm
  - practices:productivity
---

# What Actually Changed

---

## Overview

- Where `AI` generation of `C++` stands as of 2026
- Why `C++` is the hardest mainstream language for a model to get right
- What models are genuinely good at, and genuinely bad at, in `C++`
- The gap between productivity and correctness, and why it widens
- The new job description: specifier, reviewer, verifier

---

## The State of AI C++ Generation in 2026

- Assistants write a large fraction of new `C++` that reaches production
    - Inline completion in the editor
    - Chat that produces whole functions and classes
    - Agents that edit many files, run the build and fix their own errors
- Output quality has risen sharply: most generated code compiles first time
- Compiling is not the bar that matters in `C++`
    - A program can compile, pass its tests, and still be undefined
- The volume of code has grown faster than the capacity to read it

---

## What Did Not Change

- The language: lifetime, ownership, `undefined behavior`, the memory model
- The compiler: it still assumes your program is correct
- The cost of a bug in production: a crash, a corruption, a `CVE`
- Accountability: the engineer who merges the code owns it
- What changed is *who types*, and therefore *where the expertise must sit*

---

## Why C++ Is the Hardest Language for a Model

![why_cpp_is_hard](svg/courses/languages/c++/cpp-in-the-age-of-ai/01_what_actually_changed/why_cpp_is_hard.svg)

---

## Manual Object Lifetime, No Safety Net

- `Java`, `Python`, `Go`: a dangling reference is impossible or caught at run time
- `Rust`: the borrow checker rejects it at compile time
- `C++`: the program reads freed memory and usually keeps going
- A model predicts *tokens that look right*, it does not track lifetimes
- So the language that needs lifetime reasoning most gets it least

```cpp
const std::string& name_of(const User& u) {
    return u.first + " " + u.last;   // returns a reference to a temporary
}
```

---

## Undefined Behavior: The Silent Failure

- `undefined behavior` compiles cleanly, often without a warning
- It frequently does the expected thing in debug builds
- It frequently passes the unit tests the same model wrote
- It surfaces later: a new compiler, a new flag, a different input size
- A model that is right 98% of the time is wrong in exactly the place that hurts

---

## Forty Years of Idiom in One Corpus

- Public `C++` spans `C++` 98, 03, 11, 14, 17, 20 and 23
- Each era has its own "correct" way to do the same thing

| Task | Old idiom | Modern idiom |
| --- | --- | --- |
| Own a buffer | `new char[n]` | `std::vector<char>` |
| Optional result | return `-1` or `nullptr` | `std::optional` |
| Error | error code + `errno` | `std::expected` |
| Iterate | index loop | range-`for`, ranges |
| Constant | `#define` | `constexpr` |

---

## The C++98 Gravity Problem

- There is far more old `C++` on the internet than new `C++`
- Tutorials, answers and textbooks from 2000 to 2012 dominate the data
- Ask for "a class that holds a buffer" without context and you get:

```cpp
class Buffer {
    char* data_;
    size_t size_;
public:
    Buffer(size_t n) : data_(new char[n]), size_(n) {}
    ~Buffer() { delete[] data_; }
    // no copy constructor, no copy assignment: double free on copy
};
```

- It compiles. It passes a test that never copies a `Buffer`.

---

## Templates and Distant Errors

- Template errors appear at the point of instantiation, not the point of the mistake
- Overload resolution can silently pick a different function than intended
- Models are weak at predicting which overload or specialization is chosen
- Generated template code can be correct for the one type in the test and wrong for the next
- Diagnostics run to hundreds of lines; a model often "fixes" the last line, not the cause

---

## What Models Are Good and Bad At

![good_at_bad_at](svg/courses/languages/c++/cpp-in-the-age-of-ai/01_what_actually_changed/good_at_bad_at.svg)

---

## Genuinely Good: Boilerplate and Glue

- Adapters between two interfaces you already defined
- Serialization and deserialization for a known struct
- Comparison operators, `operator<<`, `std::hash` specializations
- `CMake` boilerplate for a new target
- Command-line parsing scaffolding
- The common factor: the contract is obvious and the result is easy to check

---

## Genuinely Good: STL and Mechanical Rewrites

- Picking the right algorithm: `std::partition`, `std::equal_range`, `std::transform_reduce`
- Rewriting a hand-written loop into an algorithm or a range pipeline
- Mechanical migration across versions
    - `boost::optional` to `std::optional`
    - `typedef` to `using`, `NULL` to `nullptr`
    - `std::bind` to lambdas
- Test scaffolding and fixtures for `GoogleTest` or `Catch2`

---

## Genuinely Good: Explaining Code

- "What does this template do?" on a legacy header
- "Why does this compile?" on a confusing overload set
- "Summarize the ownership in this module"
- Treat the answer as a hypothesis to check, not as a fact
- Explanation is cheap to verify: you can read the code it points to

---

## Genuinely Bad: Ownership and Lifetime

- Inside one function a model usually gets lifetime right
- Across a call boundary it loses track
    - Who keeps the pointer that was passed in?
    - Does the callback outlive the object it captured?
    - Is this `string_view` pointing into something that will move?
- These are exactly the bugs `C++` does not report

---

## Genuinely Bad: Concurrency and the Memory Model

- Generated concurrent code tends to *look* synchronized
    - A `mutex` exists, but one access path does not take it
    - An `atomic` flag, but `memory_order_relaxed` where acquire/release was needed
- Data races are `undefined behavior` and rarely reproduce in tests
- Models have seen far more wrong concurrent code than right concurrent code

---

## Genuinely Bad: Performance and Architecture

- "This is efficient" from a model is a claim, not a measurement
    - Accidental copies, needless allocation, cache-hostile layouts
- Architecture spans more than the `context window`
    - The model sees a few files; the system has hundreds
    - It invents a local abstraction instead of using the global one
- It rarely says "I do not know"; uncertainty comes out as confident code

---

## The Productivity/Correctness Gap

![productivity_correctness_gap](svg/courses/languages/c++/cpp-in-the-age-of-ai/01_what_actually_changed/productivity_correctness_gap.svg)

---

## Why the Gap Widens with Codebase Size

- Small project: you can read everything that is generated
- Growing project: generation volume grows linearly with prompts
- Understanding grows much more slowly, and is bounded by human attention
- Interactions between generated pieces grow faster than either
- The unread remainder is where `undefined behavior`, lifetime bugs and drift accumulate

---

## Redefining the Job

![author_to_verifier](svg/courses/languages/c++/cpp-in-the-age-of-ai/01_what_actually_changed/author_to_verifier.svg)

---

## From Author to Specifier, Reviewer and Verifier

- **Specifier**: decides the contract before any code exists
- **Constrainer**: defines which `C++` the machine may write
- **Verifier**: runs the compiler, `sanitizers` and analysis as the first reviewer
- **Reviewer**: reads what the tools cannot judge
- All four roles need *more* `C++` knowledge than typing did, not less

---

## Exercise: Accept, Then Doubt

1. Ask your assistant for a class that owns a dynamically sized buffer and supports copying
1. Accept the result without editing it and write a quick test that passes
1. Now compile with `-fsanitize=address,undefined` and add a test that copies, moves and self-assigns
1. Record every defect you find and which tool found it
1. Repeat the request with "`C++` 20, Rule of Zero, no raw `new`" and compare

---

## Discussion Points

- Which of the defects would code review have caught without the sanitizer run?
- How much did one line of constraint change the output?
- Where in your own codebase would a "compiles, passes tests, still wrong" defect hide?

---

## What Actually Changed Recap

- `AI` raised `C++` productivity enormously and made correctness harder
- `C++` combines silent failure with a training corpus full of obsolete idiom
- Models excel at mechanism with an obvious contract
- Models fail at lifetime, concurrency, performance and architecture
- The job moved from writing code to specifying, constraining, verifying and reviewing it
