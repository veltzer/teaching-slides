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
  - practices:refactoring
---

# Keeping AI-Written C++ Readable

---

## Overview

- The long-term risk: locally plausible, globally incoherent code
- Why generated code drifts
- The symptoms of drift
- Readability as an explicit, stated requirement
- Anchoring generation to your codebase
- Comments and documentation in `AI`-written code
- Refactoring as a continuous activity
- Architecture as the human-owned artifact
- Metrics and gates that catch drift early

---

## Locally Plausible, Globally Incoherent

![locally_plausible](svg/courses/languages/c++/cpp-in-the-age-of-ai/06_keeping_ai_written_cpp_readable/locally_plausible.svg)

---

## The Risk Nobody Notices at First

- Early on, `AI` adoption looks like pure gain: more features, same team
- Every individual diff is reasonable and passes review
- The cost appears later, as a codebase that no single person understands
    - Changes take longer because every module is different
    - Bugs appear at the seams between differently styled modules
    - New team members cannot learn "the way we do things", because there is none
- Coherence is a property of the whole; review sees only parts

---

## Why Generated Code Drifts

![why_code_drifts](svg/courses/languages/c++/cpp-in-the-age-of-ai/06_keeping_ai_written_cpp_readable/why_code_drifts.svg)

---

## No Memory of Your Conventions

- Each generation starts from the prompt, the context and the training data
- Conventions you corrected in an earlier session are gone unless they are written down
- The same request in two sessions yields two different, both reasonable, designs
- Human teams converge through habit; a model converges only through context

---

## The Context Window Cannot Hold Your Architecture

- A large `C++` system has thousands of files and millions of lines
- The model sees the handful in context, plus whatever it searches for
- If the existing `StringUtil::split` is not in view, it writes a new one
- If the module's error type is not in view, it invents another
- Drift is the natural result of local optimization with partial information

---

## Statistically Average Code and Volume

- Without strong anchoring, output regresses to the typical style of the corpus
    - Not your style, not the best style: the most common style
- Volume amplifies everything
    - More code is produced than anyone reads carefully
    - Small inconsistencies accumulate faster than they are noticed
    - Each new file becomes context for the next generation, so drift compounds

---

## Symptom: Five Spellings of One Idea

```cpp
// src/net/      bool connect(const Endpoint&, std::string* err);
// src/storage/  std::expected<Handle, StorageError> open(Path);
// src/config/   Config load(Path);                 // throws ConfigError
// src/cache/    std::optional<Entry> get(Key);     // logs failures internally
// src/auth/     int verify(Token);                 // 0 ok, negative errno
```

- Each is defensible in isolation
- Together, every caller must learn five conventions
- Error handling is the most common victim; logging, naming and ownership follow

---

## Symptom: Duplicated Logic That No Longer Looks Duplicated

- The same algorithm generated twice, with different names and structure

```cpp
// src/http/headers.cpp
std::string_view trim(std::string_view s);

// src/config/parse.cpp
static std::string strip_ws(const std::string& in);

// src/cli/args.cpp
auto clean = [](std::string s) { /* erase leading and trailing spaces */ };
```

- Text-based duplicate detection misses it; the behavior differs subtly at the edges
- A bug fixed in one copy survives in the other two

---

## Symptom: Abstractions Invented Per File

- Every generation that needs a concept creates its own
    - `ConnectionManager`, `ConnectionPool`, `ConnPool`, `SocketRegistry`
- Each has a slightly different interface and lifetime model
- No system-level abstraction emerges, because none was ever specified
- The codebase has many small frameworks and no shared vocabulary

---

## Symptom: Comments That Restate the Code

```cpp
// Increment the counter
++counter_;

// Loop over all the items
for (const auto& item : items_) {
    // Check if the item is valid
    if (item.valid()) {
        // Process the item
        process(item);
    }
}
```

- Noise that hides the few comments that matter
- These comments also rot: the code changes, the narration does not

---

## Symptom: Over-Engineering

- Templates for code with one instantiation
- Interfaces with one implementation, "for testability", and no test that uses a second
- Factory, builder and strategy for a ten-line function
- Configuration options nobody asked for
- Layers of indirection that make a stack trace twenty frames deep

```cpp
template <typename Policy = DefaultRetryPolicy,
          typename Clock = std::chrono::steady_clock,
          typename Logger = NullLogger>
class RetryingFetcher;   // used exactly once, with all defaults
```

---

## Symptom: Inconsistent Neighbours and Silent Growth

- Neighbouring modules with different error handling, logging and naming
- Functions that grow a parameter and a branch with each request
    - Each diff adds a little; nobody refactors, because nobody wrote it
- Files that no longer fit in one screen, then in ten
- A function nobody can summarize in one sentence is a symptom, not a style

---

## Readability as a Stated Requirement

- If you do not ask for readability, you get average readability
- State it the way you state the subset: explicit, testable rules
- Ask for the simplest thing that satisfies the contract
- Supply naming conventions, rather than hoping for consistency
- Enforce a complexity budget mechanically
- Make the boring solution the default

---

## Asking for the Simplest Thing

```markdown
## Simplicity
- Write the simplest code that satisfies the contract and the tests.
- No templates unless there are at least two real instantiations today.
- No interface with a single implementation unless a test uses a fake.
- No configuration options that were not requested.
- Prefer a free function to a class; prefer a class to a hierarchy.
- If a standard library facility exists, use it instead of writing one.
```

- Rules like these remove most over-engineering at the source

---

## Naming Conventions Supplied, Not Hoped For

```markdown
## Naming
- Types: PascalCase. Functions and variables: snake_case.
- Members: trailing underscore (count_). Constants: snake_case, constexpr.
- Boolean functions read as questions: is_open(), has_value().
- Functions that can fail return std::expected; named try_* only if they
  return bool.
- Never abbreviate: connection, not conn; configuration, not cfg.
```

- Enforce with `readability-identifier-naming` so violations fail the build

---

## Enforcing a Complexity Budget

```yaml
CheckOptions:
  readability-function-size.LineThreshold: 60
  readability-function-size.ParameterThreshold: 5
  readability-function-size.NestingThreshold: 3
  readability-function-cognitive-complexity.Threshold: 20
```

- A hard limit forces decomposition at generation time, when it is cheap
- An agent that hits the limit splits the function itself
- Without a limit, generated functions grow until they are unreviewable

---

## Demanding the Boring Solution

- Boring code is code a reader understands at first sight
    - Standard containers, standard algorithms, obvious control flow
    - No clever bit tricks, no novel patterns, no surprising overloads
- Cleverness must earn its place with a measurement or a requirement
- Tell the model explicitly: "Prefer obvious over clever. Justify any cleverness in a comment."

---

## Anchoring Generation to Your Codebase

![anchoring_generation](svg/courses/languages/c++/cpp-in-the-age-of-ai/06_keeping_ai_written_cpp_readable/anchoring_generation.svg)

---

## Exemplar-Driven Generation

- "This file is the pattern, follow it"
    - One exemplar per kind of artifact: a service, a parser, a value type, a test
- The exemplar settles hundreds of small choices at once
- Keep exemplars small, current and reviewed with extra care
- Reference them by path in the instruction file and in prompts

```markdown
## Exemplars
- New value types follow src/core/money.hpp.
- New services follow src/orders/order_service.{hpp,cpp}.
- New tests follow tests/orders/order_service_test.cpp.
```

---

## Project Instruction Files as Convention Records

- `CLAUDE.md`, `AGENTS.md`, `.github/copilot-instructions.md`, `.cursor/rules/`
- Versioned with the code; changed by pull request; reviewed like code
- Hierarchical: a root file for the project, nested files for modules with special rules
- The durable answer to "each generation starts fresh"
- When review finds a new convention, it goes into the file, not only into the comment

---

## Keeping Architectural Decisions Where the Assistant Reads Them

- Architecture decision records (`ADR`s) in the repository
    - Context, decision, consequences: short and specific
- Module `README` files stating responsibilities and boundaries
- Reference them from the instruction file so they enter context when relevant

```markdown
# ADR-007: Errors in the storage layer
Decision: storage functions return std::expected<T, StorageError>.
They never throw and never log; callers decide.
Consequence: the storage layer is noexcept except for allocation.
```

---

## Regenerate Against Conventions, Do Not Patch Towards Them

- When a generated file violates conventions, there are two ways to fix it
    - Patch: many small review comments, many small fixes
    - Regenerate: fix the instruction or the exemplar, then generate again
- Patching fixes one file; fixing the anchor fixes every future file
- Generated code is cheap to regenerate; that is a feature to use

---

## Comments That Explain Intent

- Good comments say what the code cannot say
    - *Why* this approach, and which alternative was rejected
    - The invariant this code maintains
    - The external constraint: a protocol quirk, a hardware erratum, a bug workaround
- Tell the assistant: "Comment the why, never the what"

```cpp
// The vendor firmware drops the first frame after a reset (erratum 4.2),
// so we send a throwaway frame before the real one.
send(dummy_frame());
send(frame);
```

---

## Deleting Narrating Comments

- Narrating comments are noise and mislead when the code changes
- Delete them in review, and forbid them in the instruction file
- Ask the assistant to remove them: it is good at this mechanical task
- What remains is a short list of comments that each carry information

---

## Documenting Ownership and Lifetime in Headers

```cpp
class Parser {
public:
    /// Parses `input`. The returned tokens are views into `input`:
    /// they are valid only while `input` is alive and unchanged.
    [[nodiscard]] std::vector<Token> tokenize(std::string_view input) const;

    /// Takes ownership of `sink`; it is destroyed with the Parser.
    void set_sink(std::unique_ptr<Sink> sink);

    /// `observer` is not owned and must outlive this Parser.
    void add_observer(Observer& observer);
};
```

- These comments are read by the next human and by the next generation

---

## Recording What Was Generated and Reviewed

- Provenance helps decide where to look when something breaks
- Lightweight options
    - Commit trailers: `Generated-by: <tool>`, `Reviewed-by: <name>`
    - Pull request labels for `AI`-generated changes
    - A per-module note on its trust tier and review requirements
- Avoid per-line markers in the source: they rot and clutter

---

## Refactoring as a Continuous Activity

- Generation increases the rate of code arrival; refactoring must keep pace
- The assistant is a strong refactoring tool, given a defined end state
- Schedule it: refactoring is not what happens when there is time left over
- Measure it: duplication and inconsistency counts should fall, not rise

---

## Using the Assistant to Find What It Created

- Prompts that work well
    - "Find all functions in `src/` that trim whitespace from a string"
    - "List every error-handling style used in these five modules"
    - "Which classes in this directory manage a pool of connections?"
- Semantic search finds duplicates that text search misses
- Verify each finding; then consolidate deliberately

---

## Consolidating Divergent Implementations

1. Pick the canonical implementation, or write one, with tests from the specification
1. Run every existing call site's tests against it, to catch edge-case differences
1. Replace call sites one module at a time
1. Delete the old copies
1. Add the canonical one to the instruction file, so it is used next time

---

## Periodic Coherence Review

- A review of a module or a system as a whole, not of a diff
- Questions
    - How many error models, logging styles and naming styles are in use?
    - Which abstractions exist twice?
    - Do the module boundaries still match the architecture document?
- Outcomes: refactoring tasks, instruction file updates, new exemplars
- The assistant can draft the inventory; a human decides what to fix

---

## Deleting Generated Code Aggressively

- Generated code is cheap to produce and expensive to own
- Unused code still costs: build time, reading time, attack surface, context window space
- Delete
    - Dead functions and unused options
    - Speculative abstractions with one user
    - Experimental attempts that were never removed
- If it is needed again, it can be regenerated against current conventions

---

## Architecture as the Human-Owned Artifact

![module_boundaries](svg/courses/languages/c++/cpp-in-the-age-of-ai/06_keeping_ai_written_cpp_readable/module_boundaries.svg)

---

## Writing the System Model Down

- The architecture must exist in a form you can give to an assistant
    - A short system overview: modules, responsibilities, dependency direction
    - Interfaces between modules, as headers
    - Cross-cutting rules: errors, logging, threading, ownership
- If it lives only in senior engineers' heads, the model cannot respect it
- Writing it down helps the humans as much as the model

---

## Module Boundaries as the Unit of AI Work

- A module with a clear public header is a natural unit of delegation
    - Its interface is human-owned; its internals can be generated
    - Its tests define done
    - Its context fits: header, exemplar, local instruction file
- Cross-module changes are human-led, with generation inside each module
- Enforce the dependency direction in the build: no include of another module's internals

---

## Coherent Architecture Makes Generation Better

- With clear boundaries, the model needs less context to do the right thing
- With shared abstractions in view, it reuses instead of inventing
- With one error model, it has one pattern to imitate
- Coherence is not only a defence against bad generated code
- It is the main lever for getting *good* generated code

---

## Readability Metrics That Catch Drift Early

- Duplication: `jscpd`, `PMD CPD`, semantic clone detection
- Complexity: cognitive complexity per function, file length distribution
- Consistency: count of error styles, distinct logging calls, naming violations
- Dependency structure: cycles and boundary violations between modules
- Track trends over time; a single snapshot says little

---

## Review Gates for Drift

- In CI, fail on
    - New functions over the complexity budget
    - New naming violations
    - New dependency cycles or boundary violations
- In review, ask
    - Does this introduce a second way to do something we already do?
    - Is there an existing abstraction this should have used?
- In planning, reserve time for consolidation driven by the metrics

---

## Exercise: Make Drift Visible, Then Reverse It

1. Generate the same feature three times in three fresh sessions, without anchoring
1. Compare the three designs: error handling, naming, abstractions, size
1. Write an instruction file section and an exemplar that would make them converge
1. Regenerate three times again and compare
1. Use the assistant to find and consolidate one duplicated helper in the exercise codebase

---

## Discussion Points

- How different were the three unanchored versions?
- Which anchor had the most effect: rules, exemplar or architecture notes?
- Where in your own codebase has drift already happened?

---

## Keeping AI-Written C++ Readable Recap

- The long-term risk is code that is locally plausible and globally incoherent
- Drift comes from no memory, small context, average output and sheer volume
- State readability as a requirement: simplicity, naming, a complexity budget, boring code
- Anchor generation with instruction files, exemplars and written decisions
- Comment intent and ownership; delete narration
- Refactor continuously, delete aggressively, and keep architecture human-owned
