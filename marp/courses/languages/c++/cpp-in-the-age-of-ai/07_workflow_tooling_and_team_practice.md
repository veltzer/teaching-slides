---
audience:
  - audiences:developers
  - audiences:senior-developers
  - audiences:team-leads
  - audiences:architects
category: language
level: intermediate
tags:
  - languages:c++
  - data-and-ai:ai
  - data-and-ai:agents
  - practices:productivity
---

# Workflow, Tooling and Team Practice

---

## Overview

- The `AI`-assisted `C++` workflow, end to end
- Tools in practice: completion, chat and agents on `C++` codebases
- Context management for large `C++` codebases
- Team policy: where generation is allowed, and with which review
- Measuring whether it is working
- Staying employable as the field changes

---

## The Workflow End to End

![end_to_end_loop](svg/courses/languages/c++/cpp-in-the-age-of-ai/07_workflow_tooling_and_team_practice/end_to_end_loop.svg)

---

## Tight Loops: Compile and Test Inside Generation

- The best results come when the assistant can run the build and the tests itself
- Each iteration: generate, compile, read diagnostics, fix, run tests, fix
- You review a result that already compiles cleanly and passes the gates
- Without the loop, you become the compiler's messenger

```markdown
## Before reporting a task as done
- cmake --build build (warnings are errors)
- ctest --test-dir build --output-on-failure
- cmake --build build-asan && ctest --test-dir build-asan
- run-clang-tidy -p build on the changed files
```

---

## Feeding the Model Diagnostics

- Give it the full, verbatim diagnostic, not your summary of it
    - The first compiler error, with the "required from here" chain
    - The sanitizer report with the stack trace and allocation site
    - The failing test's output
- Ask for the cause before the fix: "Explain what this ASan report means, then propose a fix"
- Reject fixes that silence the symptom
    - A cast that removes a warning, a `-Wno-...` flag, a disabled test

---

## Working with CMake and the Build System

- Models write plausible `CMake` that is often old-style
    - `include_directories` and `add_definitions` instead of target-based commands
    - Global `CMAKE_CXX_FLAGS` edits instead of `target_compile_options`
- State the conventions: targets, `PRIVATE`/`PUBLIC`, presets, the minimum version
- Generated build files are code: review them, and keep them in the subset

```cmake
add_library(orders src/orders/order_service.cpp)
target_include_directories(orders PUBLIC include)
target_link_libraries(orders PUBLIC core PRIVATE storage)
```

---

## Inline Completion versus Chat versus Agents

| Mode | Strength | Risk in `C++` |
| --- | --- | --- |
| Inline completion | Fast, local, low friction | Accepting with `Tab` without reading |
| Chat | Explanation, design discussion, drafts | Copy-paste outside the build loop |
| Agentic tools | Multi-file changes with build and test feedback | Large diffs, accidental decisions |

- Use each for what it is good at; most `C++` work benefits from agents with a tight loop

---

## Tools on C++ Codebases

- `GitHub Copilot`: completion and chat in the editor, agent mode for multi-file work
- `Cursor`: an editor built around chat and agentic edits, with project rules
- `Claude Code` and other terminal agents: run builds, tests and tools directly
- All of them read project instruction files; all can be given the build and test commands
- Pick tools by how well they run *your* build loop, not by demo quality

---

## clangd as the Assistant's Navigator

- `clangd` gives editors, and many agents, real semantic information
    - Go to definition across templates and macros
    - Find references, call hierarchy, type of an `auto`
- It needs a compilation database: `compile_commands.json`

```bash
cmake -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
ln -s build/compile_commands.json .
```

- An agent that can query `clangd` or the compilation database guesses less

---

## Local Models and Confidentiality

- `C++` code is often the most sensitive code a company owns
    - Firmware, trading systems, codecs, defence and medical devices
- Know where your code goes: which vendor, which region, what retention
- Local models run on your own hardware and send nothing out
    - Weaker than frontier models, but improving quickly
    - Fine for completion, explanation and mechanical refactoring
- Policy question first, tool choice second

---

## Context Management for Large C++ Codebases

![what_goes_in_context](svg/courses/languages/c++/cpp-in-the-age-of-ai/07_workflow_tooling_and_team_practice/what_goes_in_context.svg)

---

## Headers, Translation Units and Context

- Headers are the high-value context: they carry interfaces and contracts
- Implementation files are needed only for the code being changed
- A header that includes half the project drags half the project into a naive context
- Give the model the interface it implements, the interfaces it calls, and one exemplar

---

## Templates and Macros as Context Amplifiers

- A template's behavior depends on every type it is instantiated with
    - Understanding it may require the definitions of those types
- A macro's meaning depends on its definition, which may be far away
- Heavy template or macro code therefore needs more context per line
- Prefer giving the model the concept definitions and the macro definitions explicitly
- One more reason the subset limits macros and metaprogramming

---

## Choosing What the Model Sees

- What it must see
    - The task, the contract, the relevant headers, the exemplar, the instruction file
    - The exact diagnostic it must fix
- What it must not see
    - Secrets, credentials, customer data, keys in test fixtures
    - Code under licenses or agreements that forbid sharing it
- Use ignore files the tools respect; check what an agent can read before running it

---

## Team Policy: Where Generation Is Permitted

![trust_tiers](svg/courses/languages/c++/cpp-in-the-age-of-ai/07_workflow_tooling_and_team_practice/trust_tiers.svg)

---

## Trust Tiers by Module

- Assign each module a tier, record it in the repository
    - **Safety-critical**: generation forbidden, or allowed only as drafts that a human rewrites
    - **Core**: generation allowed, strong gates, two reviewers
    - **Peripheral**: generation allowed, standard gates, one reviewer
    - **Tests and tooling**: generation encouraged, light review
- Use `CODEOWNERS` so the right reviewers are required automatically

---

## Review Requirements as a Function of Tier

| Tier | Gates | Reviewers | Extra |
| --- | --- | --- | --- |
| Safety-critical | All, plus domain tools | Two, one specialist | Traceability to requirements |
| Core | `-Werror`, tidy, ASan, UBSan, TSan | Two | Spec-derived tests |
| Peripheral | `-Werror`, tidy, ASan, UBSan | One | |
| Tests and tooling | Build and run | One, light | |

---

## Provenance

- Record what was generated, by which tool, and who accepted it
    - Commit trailers or pull request labels; keep it cheap
- Why it matters
    - Incident analysis: where should we look first?
    - Audits and regulated domains: who is accountable?
    - Learning: which kinds of generated changes cause defects?
- Provenance is not blame: the accepting engineer owns the code, however it was produced

---

## Licensing and Intellectual Property

- Generated code may resemble training data, including licensed code
    - Enable duplicate-detection filters where the tool offers them
    - Be careful with long, distinctive generated blocks
- Check vendor terms: ownership of output, use of your code for training, indemnity
- Some industries and customers require a declaration of `AI` use
- Involve legal early; this is a policy decision, not a developer's call

---

## Onboarding Juniors

- The risk: juniors who can produce code they cannot review
- The fundamentals still have to be learned the slow way
    - Lifetime, ownership, `UB`, the memory model
- Practices that help
    - Write by hand first, then compare with generated code
    - Explain every accepted generated change in their own words
    - Pair with a senior on review of generated code
    - Graduated access: from tests and tooling up to core modules

---

## Measuring Whether It Is Working

- Defect rates: escaped defects per change, by tier and by provenance
- Review time: per change and per line, and whether it is falling or rising
- Sanitizer and analysis findings: caught in CI versus found later
- Code churn: how often generated code is rewritten soon after merging
- Developer perception, surveyed: do people understand the code they own?

---

## Signals That Drift Is Accumulating

- Rising duplication and complexity metrics
- More distinct error and logging styles per module
- Review comments repeating the same convention correction
- Longer time to make changes in modules that were heavily generated
- Fewer people able to explain how a module works
- Each signal is a trigger for a coherence review and an instruction file update

---

## Where This Is Going

- Models will keep getting better at `C++` mechanics
- Agents will run longer, change more, and verify more of their own work
- The bottleneck moves further towards specification, architecture and verification
- `C++` itself is evolving: contracts, safety profiles, hardening of the standard library
- The engineers who thrive will be the ones who can say precisely what correct means

---

## Staying Employable

- Deepen what reviewing needs: lifetime, `UB`, concurrency, performance, the `ABI`
- Get good at specification: contracts, invariants, tests from requirements
- Own architecture: module boundaries, interfaces, conventions
- Master the verification toolchain: sanitizers, analysis, fuzzing, profiling
- Learn the assistants deeply, including where they fail
- Keep writing some code by hand

---

## Exercise: Draft a Team Policy

1. List the modules of a system you know and assign each a trust tier
1. For each tier, define the gates, the reviewers and any extra requirements
1. Write the build-and-test section of an instruction file for an agent
1. Choose three metrics you would track, and the threshold that triggers action
1. Present the policy to a peer, who argues for one tier being looser or stricter

---

## Discussion Points

- Which module did you find hardest to place in a tier?
- What would your organization's legal or security team add to the policy?
- Which metric would be easiest to collect today, and which would be most useful?

---

## Workflow, Tooling and Team Practice Recap

- Specify, constrain, generate, verify, review, integrate, with a tight inner loop
- Give the assistant the compiler, the tests and the full diagnostics
- Choose completion, chat or agents by task; give tools real semantic context
- Decide deliberately what enters the context, and what never does
- Set policy by trust tier, record provenance, and handle licensing up front
- Measure defects, review time, findings, churn and drift
