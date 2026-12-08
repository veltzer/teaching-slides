---
audience:
  - audiences:developers
  - audiences:senior-developers
  - audiences:systems-programmers
category: language
level: intermediate
tags:
  - languages:c++
  - data-and-ai:ai
  - concepts:code-review
  - practices:sanitizers
---

# Capstone

---

## Overview

- A specification is given, without an implementation
- You decide the ownership model, interfaces and error model
- The implementation is generated under an enforced `C++` subset
- The result is verified by warnings, `sanitizers` and static analysis
- You review a peer's generated code and report what you find
- A group debrief on what was caught, missed, and found only by tools

---

## The Capstone Flow

![capstone_flow](svg/courses/languages/c++/cpp-in-the-age-of-ai/08_capstone/capstone_flow.svg)

---

## The Specification: A Bounded Message Log

- A component that stores the most recent messages received from a network
    - Messages arrive as raw byte buffers, each with a length-prefixed header
    - Parse each message: header fields, then payload
    - Keep at most `N` messages; the oldest are evicted first
    - Writers: one network thread; readers: any number of query threads
    - Queries: by sequence number, and "all messages since sequence `S`"
- Malformed input must never crash the process or corrupt the log

---

## Your Decisions First

- Before any generation, write and commit
    - The public header with contract comments
    - The ownership model: who owns messages, what readers receive
    - The error model for parsing and for queries
    - The threading model: which lock protects what, or why none is needed
    - A test list derived from the specification
- These are reviewed by the instructor before you generate

---

## Questions Your Design Must Answer

- Do readers get copies, shared ownership, or views, and what keeps a view valid?
- What happens to a reader holding a message that is evicted?
- What does the parser return for a truncated header? For a length larger than the buffer?
- Can a slow reader block the network thread?
- Which operations are `noexcept`, and why?

---

## Generation Under the Subset

- Provide the assistant with
    - Your instruction file with the subset and target declaration
    - Your header, unchanged and marked as not to be modified
    - Your test list
- The build enforces
    - `-std=c++23 -Wall -Wextra -Wpedantic -Werror -Wconversion -Wold-style-cast`
    - The course `clang-tidy` configuration with warnings as errors
- Let the agent iterate until the build and tests pass

---

## Verification

1. Build and test with `GCC` and with `Clang`
1. Run the tests under ASan plus UBSan, and separately under TSan
1. Fuzz the parser with `libFuzzer` for a fixed budget of runs
1. Write at least two property-based tests: round trip, and eviction order
1. Record every finding, which tool found it, and how it was fixed

---

## Cross-Review

- Exchange repositories with another student
- Review their generated implementation with the five-pass method
    - Interface, ownership and lifetime, error paths, boundaries, logic
- Write a short review report
    - Defects found, with a failing test or a sanitizer report where possible
    - Places where generated code deviates from their own header contract
    - Decisions you think were delegated by accident
- Do not run their tools first: read, then verify your findings with tools

---

## Debrief

- What did review catch that the tools did not?
- What did the tools catch that review missed?
- What did nobody catch until the peer review?
- Which human decision, made well, prevented a whole class of defects?
- Which decision was delegated by accident, and what did it cost?
- What would you put in your instruction file next time?

---

## Capstone Recap

- The human work was the specification, the interface, the ownership and the error model
- The generated work was fast; the verification was what made it trustworthy
- Tools and review find different defects; both are required
- The skills of this course are a single loop: specify, constrain, generate, verify, review
