---
audience:
  - audiences:developers
  - audiences:senior-developers
  - audiences:team-leads
category: language
level: intermediate
tags:
  - languages:c++
  - data-and-ai:ai
  - concepts:code-review
  - practices:testing
  - practices:sanitizers
---

# Reviewing Generated C++

---

## Overview

- Why line-by-line reading fails at generated-code volume
- The catalogue of `LLM` `C++` failure modes
- A review method in passes
- The questions to ask of every generated function
- Interrogating the assistant as a review technique
- Automation as the first reviewer: warnings, analysis, `sanitizers`, `fuzzing`
- Testing machine-written code
- Calibrating scrutiny to risk, and knowing when to regenerate

---

## Why Line-by-Line Reading Fails

- Generated diffs are large, fluent and uniformly confident
- Plausible code lowers attention: the eye slides over familiar shapes
- Reading top to bottom mixes every concern at once
    - Naming, logic, lifetime, errors, style, all on each line
- The defects that matter are relational: this pointer, that thread, that container
- A method beats stamina

---

## Confident, Plausible, Wrong

- The characteristic shape of a generated defect
    - Idiomatic formatting and naming
    - A comment that describes the intended behavior, not the actual one
    - Correct on the common path, wrong at the boundary
- Human bugs often look like bugs; generated bugs look like good code
- Signal to watch for: a comment that claims something the code must earn

```cpp
// Thread-safe: uses an atomic counter.
std::atomic<int> count_;
std::vector<Item> items_;     // ...but items_ is not protected at all
```

---

## Failure Mode: Lifetime and Dangling

- Views and references returned from functions
- Reference members bound to constructor arguments
- Lambdas capturing locals by reference and stored for later
- Iterators held across a container modification
- Review rule: for every non-owning handle, find the owner and prove it outlives the use

---

## Failure Mode: Silent Ownership Transfer

```cpp
void Registry::add(Widget* w) {
    widgets_.emplace_back(w);       // widgets_ is vector<unique_ptr<Widget>>
}

// Caller, reasonably assuming add() only observes:
Widget local;
registry.add(&local);               // registry will delete a stack object
```

- A raw pointer parameter silently became ownership
- The fix is in the signature: `add(std::unique_ptr<Widget> w)`

---

## Failure Mode: Double Ownership

```cpp
auto* raw = new Session(cfg);
std::shared_ptr<Session> a(raw);
std::shared_ptr<Session> b(raw);    // second control block: double delete

class Node : public std::enable_shared_from_this<Node> {
    std::shared_ptr<Node> self() { return std::shared_ptr<Node>(this); }   // wrong
};
```

- The correct calls are `std::make_shared` and `shared_from_this()`
- Any `shared_ptr` constructed from a raw pointer is a review flag

---

## Failure Mode: Off-by-One Under Refactoring

- Code that was correct gets "simplified" and loses a boundary

```cpp
// Before: correct, inclusive end handled explicitly
for (std::size_t i = 0; i + 1 < v.size(); ++i) use(v[i], v[i + 1]);

// After a "simplifying" refactor: v.size() - 1 wraps to SIZE_MAX
// when v is empty, and the loop reads far out of bounds
for (std::size_t i = 0; i < v.size() - 1; ++i) use(v[i], v[i + 1]);
```

- Boundary arithmetic with `size_t` deserves a second look in every refactor
- `std::views::adjacent<2>` or `std::views::pairwise` removes the index entirely

---

## Failure Mode: Missing and Swallowed Errors

```cpp
auto cfg = load_config(path);         // std::expected<Config, Error>
use(*cfg);                            // dereferenced without checking

try {
    db.commit();
} catch (...) {
    // ignore: best effort          // a failed commit is now a success
}

if (write(fd, buf, n) < 0) return;   // partial writes silently accepted
```

- Look for every failure source and trace where its failure goes

---

## Failure Mode: Exception Safety Abandoned Halfway

```cpp
void Inventory::move_item(Id id, Shelf& from, Shelf& to) {
    auto item = from.remove(id);    // step 1 succeeds
    to.add(std::move(item));        // step 2 throws bad_alloc
}                                   // item is lost: in neither shelf
```

- Levels: no guarantee, basic (no leaks, valid state), strong (commit or rollback), no-throw
- Ask: what is the state of every object if this line throws?
- Fix by doing the throwing work first, then the non-throwing commit

---

## Failure Mode: UB Introduced by "Optimization"

```cpp
// Original, correct:
std::uint32_t v;
std::memcpy(&v, p, sizeof v);

// "Optimized" by the model to avoid the call:
std::uint32_t v = *reinterpret_cast<const std::uint32_t*>(p);   // aliasing, alignment
```

- The `memcpy` already compiles to a single load
- Any diff titled "optimize" or "faster" gets the `UB` catalogue applied line by line
- No optimization is accepted without a benchmark showing the gain

---

## Failure Mode: Obsolete Idioms

- `NULL` and `0` for pointers; `typedef`; `std::auto_ptr`
- `std::bind` and `std::function` where a lambda or template fits
- Manual `begin`/`end` loops; `std::for_each` with a functor class
- Two-phase initialization: constructor then `init()` returning `bool`
- `virtual` destructors missing in base classes copied from old tutorials
- A subset plus `clang-tidy` `modernize-*` catches most of this mechanically

---

## Failure Mode: Invented APIs

- The model calls functions that do not exist, or exist elsewhere
    - `std::string::contains` before `C++` 23, `std::vector::contains` never
    - Member functions borrowed from `Qt`, `Boost` or another library's type
    - Parameters in the wrong order, or overloads that were never added
- Usually the compiler catches it; the danger is when it *nearly* exists
    - A macro or a project helper with a similar name and different semantics
- Never trust an `API` you have not seen documented

---

## Failure Mode: Correct-Looking Concurrency

```cpp
class Counter {
    std::mutex m_;
    std::map<std::string, int> counts_;
public:
    void inc(const std::string& k) { std::lock_guard l(m_); ++counts_[k]; }
    int get(const std::string& k) const {
        auto it = counts_.find(k);           // no lock: data race with inc()
        return it == counts_.end() ? 0 : it->second;
    }
};
```

- The lock exists, so the class *looks* thread-safe
- Review every member access against the lock that should guard it

---

## Failure Mode: Tests That Match the Code

- Asked to "add tests", a model reads the implementation and asserts what it does
- The test passes, and it encodes the bug as the expected behavior

```cpp
// Implementation rounds half down by mistake.
TEST(Money, Rounds) {
    EXPECT_EQ(round_cents(2.345), 2.34);   // generated from the code: wrong
}
```

- Tests derived from the implementation verify consistency, not correctness

---

## A Review Method for Machine-Written C++

![review_passes](svg/courses/languages/c++/cpp-in-the-age-of-ai/05_reviewing_generated_cpp/review_passes.svg)

---

## Pass 1: Specification and Interface

- Does the change do what was asked, and only that?
- Did the public headers change? Was that requested?
- Do the signatures encode ownership and failure correctly?
- Are new dependencies, threads or global state introduced?
- If the interface is wrong, stop here: reviewing the body is wasted effort

---

## Pass 2: Ownership and Lifetime

- List every allocation, handle and resource in the diff
- For each: who owns it, who releases it, when?
- For each reference, pointer, view, iterator and capture: what does it point to, and does that outlive it?
- For each container mutation: is any iterator or reference into it still alive?
- This pass finds the defects no test will

---

## Pass 3: Error Paths and Failure Modes

- Enumerate every operation that can fail: allocation, I/O, parsing, lookup, system call
- For each: where does the failure go, and who observes it?
- Is the chosen error channel the one this layer uses?
- What is the exception safety level, and is it the documented one?
- Are resources released on every early return?

---

## Pass 4: Boundaries and Edge Cases

- Empty input, one element, maximum size
- Zero, negative, `INT_MIN`, `INT_MAX`, `SIZE_MAX`
- Unsigned subtraction and `size() - 1`
- Strings with embedded `NUL`, non-ASCII, very long lines
- Self-assignment, aliasing arguments, the same object passed twice

---

## Pass 5: Logic

- Only now read the body for whether the algorithm is right
- With the earlier passes done, this read is short and focused
- Compare against the contract, not against your expectation of a typical implementation
- Look for over-engineering: layers and templates the problem did not need

---

## Questions for Every Generated Function

- Who owns this, who frees it, what is its lifetime?
- What happens when this fails, and who observes the failure?
- What is the state of the object if this throws?
- What does this do at zero, one, and maximum?
- What is shared, and with which thread?
- Five questions; most generated defects fail at least one of them

---

## Interrogating the Assistant

- The assistant can be an aid to review, used carefully
- Productive questions
    - "Justify the lifetime of every reference and view in this function"
    - "Enumerate every way this function can fail and what happens in each case"
    - "Give a concrete input that breaks this code"
    - "Which design decisions did you make that I did not specify?"
- Ask in a fresh session, so it is not defending its earlier answer

---

## Where Self-Review Helps and Where It Agrees

- Genuinely useful
    - Enumerating cases you then check yourself
    - Finding mechanical issues: missing includes, unused variables, style
    - Producing a counter-example you can run
- Merely agreeable
    - "Is this code correct?" almost always yields "yes, with minor notes"
    - Objections are often met with capitulation, even when the code was right
- Treat its claims as hypotheses; only a test or a tool settles them

---

## Automation as the First Reviewer

![automation_first](svg/courses/languages/c++/cpp-in-the-age-of-ai/05_reviewing_generated_cpp/automation_first.svg)

---

## Warnings as Errors: Non-Negotiable

- Generated code that produces a warning is not finished
- `-Werror` makes the agent fix it before a human ever looks
- Useful warnings for generated code specifically
    - `-Wdangling-reference` (`GCC` 13+), `-Wreturn-stack-address`
    - `-Wshadow`, `-Wconversion`, `-Wsign-conversion`
    - `-Wnull-dereference`, `-Wuninitialized`
- Compile with both `GCC` and `Clang` in CI; they warn about different things

---

## Sanitizers: What Each One Catches

| Sanitizer | Flag | Catches |
| --- | --- | --- |
| ASan | `-fsanitize=address` | Out-of-bounds, use after free, double free, leaks |
| UBSan | `-fsanitize=undefined` | Signed overflow, misaligned access, bad casts, null |
| TSan | `-fsanitize=thread` | Data races, some deadlocks |
| MSan | `-fsanitize=memory` | Reads of uninitialized memory (`Clang` only) |

- ASan and UBSan combine; TSan and MSan each need their own build

---

## Sanitizers in CI

```cmake
option(SANITIZE "address,undefined | thread | memory" "")
if(SANITIZE)
    add_compile_options(-fsanitize=${SANITIZE} -fno-omit-frame-pointer -g)
    add_link_options(-fsanitize=${SANITIZE})
endif()
```

```bash
cmake -B build-asan -DSANITIZE=address,undefined && cmake --build build-asan
UBSAN_OPTIONS=halt_on_error=1 ctest --test-dir build-asan
```

- Make the sanitizer builds required checks, not optional jobs

---

## Valgrind Where Sanitizers Cannot Go

- Binaries you cannot rebuild: third-party, prebuilt plugins
- Platforms or toolchains without sanitizer support
- `memcheck` finds invalid reads, leaks and uninitialized use without recompiling
- `helgrind` and `drd` for threading errors
- Slower than sanitizers, by an order of magnitude or more; use it selectively

```bash
valgrind --error-exitcode=1 --leak-check=full ./build/tests
```

---

## Static Analysis and clang-tidy

- `clang-tidy` with `bugprone-*`, `cppcoreguidelines-*`, `performance-*`
- The `Clang` static analyzer (`clang --analyze`, `scan-build`) for path-sensitive bugs
- `GCC` `-fanalyzer` for `C`-style code paths
- Commercial analyzers where the domain demands them
- Put analysis inside the assistant's loop: it should see the findings and fix them before you do

---

## Fuzzing Generated Parsers

- Parsers, decoders and boundary-heavy code are where generated `C++` breaks most
- `libFuzzer` plus ASan and UBSan finds crashes no hand-written test reaches

```cpp
extern "C" int LLVMFuzzerTestOneInput(const std::uint8_t* data, std::size_t size) {
    std::string_view input(reinterpret_cast<const char*>(data), size);
    (void)parse_header(input);    // any crash or sanitizer report is a bug
    return 0;
}
```

```bash
clang++ -g -fsanitize=fuzzer,address,undefined fuzz_header.cpp header.cpp -o fuzz
./fuzz -max_total_time=300 corpus/
```

---

## Godbolt: What Did the Compiler Emit?

- Paste the function and check the output at `-O2`
- Confirms or refutes claims in the diff
    - "This avoids a copy"
    - "This is branchless"
    - "The compiler will vectorize this"
- Also shows when a check was removed because of `UB` in the code around it

---

## Testing Machine-Written Code

![tests_must_come_from_spec](svg/courses/languages/c++/cpp-in-the-age-of-ai/05_reviewing_generated_cpp/tests_must_come_from_spec.svg)

---

## The AI Must Not Be the Sole Author of Both

- If one model writes code and tests from the same understanding, they share its errors
- Separate the sources of truth
    - You write the test cases, the model writes the code
    - Or a separate session writes tests from the specification only, without seeing the code
- Review the tests as carefully as the code; a wrong expected value is a wrong specification

---

## Specification-Derived versus Implementation-Derived Tests

| Specification-derived | Implementation-derived |
| --- | --- |
| Written from the contract | Written from the code |
| Fail when the code is wrong | Pass when the code is wrong |
| Cover stated edge cases | Cover the paths that exist |
| Survive a rewrite | Break on a rewrite |

- Prompt: "Write tests for this header and these contract comments; do not read the `.cpp`"

---

## Property-Based Testing

- State a property that must hold for all inputs, and let the tool search for a counter-example
- A strong defence against plausible-but-wrong code

```cpp
RC_GTEST_PROP(Codec, RoundTrips, (const std::vector<std::uint8_t>& bytes)) {
    RC_ASSERT(decode(encode(bytes)) == bytes);
}

RC_GTEST_PROP(Sort, IsOrderedPermutation, (std::vector<int> v)) {
    auto out = my_sort(v);
    RC_ASSERT(std::ranges::is_sorted(out));
    RC_ASSERT(std::ranges::is_permutation(out, v));
}
```

---

## Coverage Is a Weak Signal

- Coverage says which lines ran, not whether their results were checked
- Generated tests easily reach high coverage with weak assertions
- Stronger signals
    - Mutation testing (`mull`, `dextool`): do the tests fail when the code is broken on purpose?
    - Boundary cases from the specification, explicitly listed and checked
    - Sanitizer-clean runs over fuzzed and property-generated inputs

---

## Calibrating Scrutiny to Risk

- Not every line deserves the same review
- Raise scrutiny for
    - Code on a trust boundary: parsing external input, authentication
    - Concurrency, memory management, `ABI`-visible types
    - Code that is hard to test or hard to observe in production
- Lower scrutiny for
    - Tests, tooling, build scripts, generated boilerplate with strong gates
- Decide the tiers in advance; do not decide them while tired

---

## When to Reject and Regenerate

- Regenerate when
    - The interface or ownership model is wrong
    - More than a few defects are found in one pass
    - The code solves a different problem than asked
    - Fixing it would mean rewriting most of it anyway
- Fix in place when
    - The structure is right and the defects are local
- Regenerating is cheap; review time spent polishing the wrong design is not
- Change the prompt or the specification before regenerating, or you get the same result

---

## Exercise: Review at Volume

1. Receive a generated pull request of a few hundred lines with a passing test suite
1. Review it with the five-pass method, timing each pass
1. Run the full automation stack: `-Werror`, `clang-tidy`, ASan, UBSan, TSan, a fuzzer for the parser
1. Write spec-derived tests for one function without reading its implementation
1. Decide: merge, fix, or regenerate, and defend the decision

---

## Discussion Points

- Which pass found the most defects? Which was fastest?
- Which defects did only the tools find, and which did only you find?
- Did the generated tests catch anything at all?

---

## Reviewing Generated C++ Recap

- Generated defects look like good code; method beats stamina
- Know the failure catalogue: lifetime, ownership, boundaries, errors, exception safety, `UB`, obsolete idioms, invented APIs, concurrency, self-confirming tests
- Review in passes: interface, ownership, errors, boundaries, then logic
- Let tools review first: warnings, analysis, `sanitizers`, `fuzzing`
- Tests must come from the specification, not from the code
- Calibrate scrutiny to risk; regenerate when the design is wrong
