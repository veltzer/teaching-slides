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
  - data-and-ai:prompt-engineering
  - practices:testing
---

# The Division of Labor: What You Decide, What the AI Decides

---

## Overview

- The core principle: delegate mechanism, retain intent
- The decisions that must remain human, and why
- The decisions that can safely be delegated
- The grey zone, and a heuristic to resolve it
- Specifying before generating: contracts, header-first, test-first
- Sizing work so that review stays possible
- Noticing when you delegated a decision by accident

---

## Delegate Mechanism, Retain Intent

![delegate_mechanism_retain_intent](svg/courses/languages/c++/cpp-in-the-age-of-ai/02_the_division_of_labor/delegate_mechanism_retain_intent.svg)

---

## What "Intent" Means in C++

- *Intent* is everything a caller, a maintainer or a future version depends on
    - Who owns each object and when it dies
    - What the function promises, and what it requires
    - How failure is reported
    - Which thread may touch what
- *Mechanism* is how a function body keeps those promises
- Intent is expensive to change later; mechanism is cheap to regenerate

---

## Decisions That Must Remain Human

- Ownership model
- Public interfaces and `API` stability
- The error model
- Threading model and shared state boundaries
- Data layout where performance depends on it
- ABI commitments
- Dependency choice
- Anything with a safety, security or regulatory consequence

---

## Ownership Model

- Decide, per type, who owns and who borrows
    - `std::unique_ptr<T>`: exactly one owner, transfer is explicit
    - `std::shared_ptr<T>`: shared lifetime, a deliberate and costly choice
    - `T&`, `T*`, `std::span<T>`, `std::string_view`: borrowed, never freed
- Encode the decision in the types, so the generated code cannot ignore it
- A model left to choose tends to reach for `shared_ptr` "to be safe"
    - That hides the lifetime question rather than answering it

---

## Ownership in the Signature

```cpp
// The signature *is* the ownership decision.
class Scheduler {
public:
    void submit(std::unique_ptr<Job> job);       // takes ownership
    void inspect(const Job& job) const;          // borrows, no retention
    [[nodiscard]] Job* find(JobId id) noexcept;  // non-owning, may be null
    std::unique_ptr<Job> cancel(JobId id);       // gives ownership back
};
```

- Fix this header yourself, then let the model write the bodies

---

## Public Interfaces and API Stability

- The shape of an `API` outlives every implementation behind it
- Decisions that are hard to undo once callers exist:
    - Value versus reference parameters
    - Synchronous versus asynchronous
    - Which types appear in the signature
    - What is `noexcept`
- A model optimizes for the call site in front of it, not for every future caller
- Generated public headers should be rare and reviewed as design, not as code

---

## The Error Model

- `C++` offers several error channels, and mixing them is the real hazard

| Mechanism | Good for |
| --- | --- |
| Exceptions | Rare, unrecoverable-at-this-level failures |
| `std::expected<T, E>` | Expected, recoverable failures with detail |
| `std::optional<T>` | "Not found" with no further information |
| Error codes | `C` interop, `noexcept` boundaries |

- Choose per layer, write it down, give it to the assistant
- Unspecified, a model picks a different channel in every file

---

## The Error Model in Practice

```cpp
enum class ParseError { empty, bad_digit, overflow };

// Decided by a human: parsing failures are expected, so no exceptions.
[[nodiscard]] std::expected<int, ParseError>
parse_port(std::string_view text) noexcept;
```

- The model may now write the body
- It cannot quietly decide to throw, return `-1`, or log and return `0`

---

## Threading Model and Shared State

- Which objects are shared between threads, and which are confined to one
- Which lock protects which data, and in which order locks are taken
- Whether a type is thread-safe, thread-compatible, or thread-hostile
- These facts are invisible in a single function body
- A model writing one function cannot reconstruct them; you must state them

---

## Data Layout and ABI Commitments

- Data layout where performance matters
    - Structure of arrays versus array of structures
    - Padding, alignment, hot and cold field separation
- ABI commitments
    - Which types cross a shared-library boundary
    - Which members may never be added, reordered or resized
- A model will happily add a member to a struct that a plugin binary depends on

---

## Dependencies, Safety and Regulation

- Every library taken is a long-term cost: build time, upgrades, licenses, `CVE` exposure
    - A model suggests a dependency because it saw it often, not because you need it
- Anything with a safety, security or regulatory consequence stays human
    - Cryptography, authentication, input validation at trust boundaries
    - Medical, automotive, avionics and financial correctness requirements
- "The `AI` wrote it" is not an answer an auditor accepts

---

## Decisions Safely Delegated

- Function bodies whose contract you already fixed
- Algorithm and container selection within a stated complexity budget
- Boilerplate: getters, comparisons, serializers, adapters
- Test cases against a specification you wrote
- Mechanical refactoring with a defined end state
- Documentation of code that already exists

---

## Delegating a Function Body

- The header, the contract and the tests exist; the body is mechanism
- Verification is cheap: compile, run tests, run `sanitizers`
- If it is wrong, regenerate; nothing outside the function changed

```cpp
// Contract: returns the k largest values in descending order.
// Precondition: k <= values.size(). Complexity: O(n log k).
std::vector<int> top_k(std::span<const int> values, std::size_t k);
```

---

## Delegating Algorithm Choice Within a Budget

- State the budget, let the model pick the mechanism
    - "O(n log n), no allocation in the hot loop"
    - "At most 10,000 elements, simplicity over speed"
- Without a budget, you get the first idea in the training data
- With a budget, you can check the choice against a number

---

## Delegating Boilerplate

- Defaulted comparisons, formatters, hash functions, serializers
- Adapters between your types and a library's types
- Review cost is low because the pattern repeats

```cpp
struct Version {
    int major{}, minor{}, patch{};
    auto operator<=>(const Version&) const = default;
};

template <> struct std::formatter<Version> : std::formatter<std::string> {
    auto format(const Version& v, auto& ctx) const {
        return std::formatter<std::string>::format(
            std::format("{}.{}.{}", v.major, v.minor, v.patch), ctx);
    }
};
```

---

## Delegating Tests, Refactoring and Documentation

- Tests: delegate the typing, not the choice of what to test
    - You list the cases from the specification; the model writes them out
- Refactoring: delegate when the end state is precisely defined
    - "Replace every `NULL` with `nullptr` in this directory"
    - Not: "clean up this module"
- Documentation: delegate describing code that already exists and is reviewed
    - Then check it against the code; models describe what code *usually* does

---

## The Grey Zone

- Class decomposition: how many classes, which responsibilities
- Template design: how generic, which concepts constrain it
- Error propagation strategy inside a module
- Internal helper interfaces that are not public but are widely used
- These are design, yet small enough to try and throw away

---

## A Heuristic for the Grey Zone

![verify_quickly_heuristic](svg/courses/languages/c++/cpp-in-the-age-of-ai/02_the_division_of_labor/verify_quickly_heuristic.svg)

---

## Applying the Heuristic

- Delegate what you could verify quickly; retain what you could not
- "Quickly" means with tools and a short read, not with production traffic
- Examples
    - A parsing helper with exhaustive tests: delegate
    - A lock-free queue: retain, or delegate only as a draft to study
    - A class split inside one module: try it, discard if it reads badly
    - A change to a plugin `ABI`: retain

---

## Specifying Before Generating

- Generation without a specification produces code that defines its own contract
- You then review the code against itself, which always passes
- Write the contract first
    - Preconditions: what the caller must guarantee
    - Postconditions: what the function guarantees on success
    - Ownership and lifetime of every parameter and result
    - Failure behavior and exception safety level

---

## A Contract Written for a Model

```cpp
/// Inserts `value` under `key`, replacing any previous value.
/// Pre:  key is non-empty.
/// Post: get(key) == value; size() grows by at most one.
/// Ownership: copies key and value; retains no reference to the arguments.
/// Errors: throws std::bad_alloc only; strong exception guarantee.
/// Threads: not thread-safe; callers serialize access.
void put(std::string_view key, std::string_view value);
```

- Each line removes a decision the model would otherwise make silently

---

## Header-First Workflow

![header_first_workflow](svg/courses/languages/c++/cpp-in-the-age-of-ai/02_the_division_of_labor/header_first_workflow.svg)

---

## Header-First in Practice

1. Write the header: types, signatures, contracts, `[[nodiscard]]`, `noexcept`
1. Commit it on its own, so the interface is reviewed as design
1. Ask the assistant to implement the header without changing it
1. Reject any diff that touches the header unless you asked for it
1. Review the implementation against the contract comments

---

## Test-First Workflow

- `TDD` fits `AI` generation unusually well
    - The tests are an executable specification
    - The model gets a precise, mechanical definition of done
    - Agents can run the tests themselves and iterate
- The tests must come from the specification, not from the code
- Write or at least choose the cases yourself; let the model write the boilerplate

---

## A Test Written Before the Code

```cpp
TEST(ParsePort, RejectsEmpty) {
    EXPECT_EQ(parse_port(""), std::unexpected(ParseError::empty));
}
TEST(ParsePort, RejectsOverflow) {
    EXPECT_EQ(parse_port("65536"), std::unexpected(ParseError::overflow));
}
TEST(ParsePort, AcceptsBoundaries) {
    EXPECT_EQ(parse_port("0"), 0);
    EXPECT_EQ(parse_port("65535"), 65535);
}
```

---

## Stating Invariants

- An invariant is what must hold between every public call
- Models break invariants that are not written down, especially when refactoring
- State them where the assistant reads them: in the class comment and in code

```cpp
class Ring {
    // Invariant: head_ < cap_, tail_ < cap_, size_ <= cap_
    void check_invariant() const {
        assert(head_ < cap_ && tail_ < cap_ && size_ <= cap_);
    }
};
```

---

## Sizing the Unit of Work

- Review quality collapses as diff size grows
- A good unit of generated work:
    - Fits in one review sitting
    - Touches one module or one concern
    - Has a test that fails before and passes after
- "Implement the cache" is too big; "implement `put` against this header and these tests" is right
- Many small reviewed steps beat one large plausible diff

---

## Signs the Unit Was Too Big

- The diff changes files you did not mention
- New helper classes appear that nobody asked for
- You catch yourself skimming instead of reading
- The model's summary is the only description of what changed
- You cannot say which test proves which part of the change

---

## Delegating a Decision by Accident

- It happens when the prompt leaves a decision open and the model fills it
    - "Add caching to `UserService`": who owns the cache, how big, which thread?
    - "Make this faster": by changing the `API`?
    - "Handle the errors": by which channel?
- The output will contain an answer to each question
- The danger is not that the answer is wrong, it is that nobody chose it

---

## Detecting Accidental Delegation

- After generation, list the decisions the diff embodies
    - New ownership relations, new threads, new error paths, new dependencies
- For each one ask: did I decide this, or did I just receive it?
- Ask the assistant: "List every design decision you made that I did not specify"
    - It is surprisingly good at this question
- Anything on the list that belongs to the human set goes back for a decision

---

## Exercise: Draw the Line

1. Take a small feature from your own domain: a rate limiter, a config loader, a cache
1. Write down the human decisions: ownership, `API`, errors, threads
1. Write the header with contract comments, and three tests, by hand
1. Have the assistant implement it; reject any header change
1. Ask it to list the decisions it made; classify each one as mechanism or intent

---

## Discussion Points

- Which decisions did the model make that you had not noticed were open?
- Did the contract comments change the quality of the generated body?
- Where did your heuristic for the grey zone hold, and where did it fail?

---

## The Division of Labor Recap

- Delegate mechanism, retain intent
- Ownership, `API`, error model, threading, layout, `ABI`, dependencies and safety stay human
- Bodies, algorithms within a budget, boilerplate and tests from your spec can be delegated
- In the grey zone, delegate what you can verify quickly
- Specify first: header-first and test-first are the natural workflows
- Keep units of work small, and look for decisions you delegated by accident
