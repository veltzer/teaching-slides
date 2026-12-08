---
audience:
  - audiences:developers
  - audiences:senior-developers
  - audiences:systems-programmers
category: language
level: intermediate
tags:
  - languages:c++
  - languages:c++20
  - data-and-ai:ai
  - concepts:code-review
---

# What a C++ Programmer Still Must Know

---

## Overview

- Why reviewing demands deeper knowledge than writing
- Object lifetime and ownership
- `undefined behavior`
- The memory model and concurrency
- Value semantics, copying and lambda captures
- Templates and overload resolution
- Performance reasoning
- The build and the `ABI`
- Skill erosion, and how to counteract it

---

## Reviewing Needs More Knowledge Than Writing

![writer_vs_reviewer](svg/courses/languages/c++/cpp-in-the-age-of-ai/04_what_a_cpp_programmer_still_must_know/writer_vs_reviewer.svg)

---

## Why the Bar Went Up

- A writer can stay inside the parts of `C++` they know well
- A reviewer reads whatever the model chose, including the parts they avoid
- Generated code uses features fluently and sometimes wrongly
- You cannot reject a defect you cannot see
- The knowledge in this chapter is the minimum for signing off on `C++` you did not write

---

## Object Lifetime: Storage Duration

| Storage | Begins | Ends |
| --- | --- | --- |
| Automatic | At the declaration | At the end of the scope |
| Static | First use or program start | Program exit |
| Thread | Thread start | Thread exit |
| Dynamic | `new` or allocator | `delete`, or the owner's destructor |
| Temporary | Expression evaluation | End of the full-expression, usually |

- Every reference and pointer is only valid within its target's lifetime

---

## Temporaries and Their Lifetime

- A temporary dies at the end of the full-expression that created it

```cpp
std::string make_name();

const char* p = make_name().c_str();   // p dangles at the semicolon
std::puts(p);                          // UB

std::puts(make_name().c_str());        // fine: same full-expression
```

- Models produce the first form when "simplifying" the second

---

## Lifetime Extension and Its Limits

- Binding a temporary *directly* to a `const T&` or `T&&` local extends it

```cpp
const std::string& a = make_name();          // extended: fine
const std::string& b = make_names().first;   // extended: member of a temporary
const std::string& c = std::max(make_name(), other);   // dangles
const std::string& d = wrapper(make_name()).get();     // dangles
```

- Extension does not pass through function calls or return values
- Range-`for` over a member of a temporary dangled until `C++` 23

```cpp
for (auto& x : make_config().items()) { }    // UB before C++23
```

---

## Dangling References: The Most Common Defect

- Returning a reference or pointer to a local or a temporary
- Storing a reference to a parameter that the caller passed as a temporary
- Capturing by reference in a callback that runs later
- Keeping a view into a container that reallocates
- Every one of them compiles; some trigger a warning, most do not

---

## Dangling: Stored Reference Members

```cpp
class Logger {
    const std::string& prefix_;     // reference member
public:
    explicit Logger(const std::string& p) : prefix_(p) {}
    void log(std::string_view m) const {
        std::println("{}: {}", prefix_, m);
    }
};

Logger make_logger() {
    return Logger{"net"};   // binds prefix_ to a temporary std::string
}
```

- Review rule: every reference or view member needs a lifetime argument

---

## Reference and Iterator Invalidation

| Container | Operation | Invalidates |
| --- | --- | --- |
| `vector` | `push_back` with reallocation | all iterators, references |
| `vector` | `insert`, `erase` | from the position onward |
| `deque` | insert in the middle | all iterators, references |
| `unordered_map` | insert with rehash | iterators (not references) |
| `map`, `set` | `erase` | only the erased element |

- Generated loops that modify the container they iterate are a top review target

---

## Invalidation in Generated Code

```cpp
// Looks reasonable, is UB when push_back reallocates.
for (auto& task : tasks) {
    if (task.needs_retry()) {
        tasks.push_back(task.retry_copy());
    }
}

// Also UB: reference into the vector kept across the push_back.
Task& first = tasks.front();
tasks.push_back(make_task());
first.run();
```

---

## string_view and span Dangling

- Views are pointers in disguise; they never own and never extend a lifetime

```cpp
std::string_view host_of(const Url& u) {
    return u.to_string().substr(0, u.host_len());   // view of a temporary
}

std::span<const int> evens(std::span<const int> v) {
    std::vector<int> out;
    std::ranges::copy_if(v, std::back_inserter(out), is_even);
    return out;                                     // span of a dead vector
}
```

---

## Why Models Produce View Dangling

![dangling_string_view](svg/courses/languages/c++/cpp-in-the-age-of-ai/04_what_a_cpp_programmer_still_must_know/dangling_string_view.svg)

---

## Ownership Across API Boundaries

- Every pointer or reference crossing a boundary needs an answer
    - Does the callee keep it after returning?
    - Who frees it, and with which deallocator?
    - Can the caller destroy it while the callee still uses it?
- `C` APIs and callbacks are where this goes wrong most
- Prefer signatures that make the answer visible: `unique_ptr` in, value out, view only for the call

---

## Ownership Across Threads

- An object shared with another thread must outlive every use in that thread

```cpp
void start(Worker& w) {
    std::string job = "rebuild";
    std::thread t([&] { w.run(job); });   // captures job by reference
    t.detach();                           // job dies when start returns
}
```

- Use `std::jthread` with an owner that joins, and move data into the thread
- Detached threads in generated code deserve an immediate question

---

## Undefined Behavior: What It Licenses

- The standard places *no requirements* on a program that executes `undefined behavior`
- The compiler may assume it never happens, and optimize on that assumption
- Consequences are not limited to the line with the bug
    - Earlier code may be removed
    - Checks may be deleted
    - Behavior can change between compiler versions or flags
- "It works on my machine" is not evidence for code with `undefined behavior`

---

## The UB Catalogue

- Out-of-bounds access on arrays, `vector::operator[]`, pointers
- Use after free, use after move-from where the type gives no guarantee, double free
- Signed integer overflow
- Strict aliasing violations: reading an object through an unrelated type
- Reading uninitialized variables
- Data races on non-atomic objects
- Invalid downcasts with `static_cast`
- Misaligned access
- Null pointer dereference, infinite loops without side effects

---

## UB Examples a Model Writes

```cpp
int sum = 0;
for (int x : values) sum += x;                 // signed overflow on large input

float f = 1.0f;
std::uint32_t bits = *reinterpret_cast<std::uint32_t*>(&f);   // aliasing
std::uint32_t ok = std::bit_cast<std::uint32_t>(f);           // correct

auto* d = static_cast<Derived*>(base_ptr);     // UB if it is not a Derived

std::uint32_t read_u32(const std::byte* p) {
    return *reinterpret_cast<const std::uint32_t*>(p);   // misaligned, aliasing
}
```

---

## Why UB Survives Testing

- Tests run in debug builds where the optimizer does not exploit `UB`
- Tests use small inputs that never overflow or exceed a buffer
- Out-of-bounds reads usually return some garbage that happens to work
- Use after free reads memory that has not been reused yet
- Data races need a specific interleaving that the test machine never produces
- The defect is real; the test simply never looks where it is

---

## How Optimization Exposes UB

![ub_to_production](svg/courses/languages/c++/cpp-in-the-age-of-ai/04_what_a_cpp_programmer_still_must_know/ub_to_production.svg)

---

## Optimization Example: The Deleted Null Check

```cpp
void process(Packet* p) {
    auto len = p->length;     // dereference: compiler infers p != nullptr
    if (p == nullptr) {       // so this check is provably dead
        return;               // and is removed at -O2
    }
    consume(p, len);
}
```

- A model "adds a null check" after the dereference and believes it fixed the crash
- The reviewer must know the check is worthless where it stands

---

## Memory Model: Data Races versus Race Conditions

- **Data race**: two threads access the same memory location, at least one writes, no synchronization
    - It is `undefined behavior`, full stop
- **Race condition**: the result depends on timing, even with correct synchronization
    - It is a logic bug, not `UB`
- Code can be data-race free and still have race conditions

```cpp
if (!cache.contains(k)) {    // each call locks internally: no data race
    cache.insert(k, load(k));  // but check-then-act is a race condition
}
```

---

## Happens-Before

![happens_before](svg/courses/languages/c++/cpp-in-the-age-of-ai/04_what_a_cpp_programmer_still_must_know/happens_before.svg)

---

## Atomics and Memory Ordering

| Ordering | Guarantees |
| --- | --- |
| `seq_cst` | One global order of all `seq_cst` operations; the default |
| `acquire` / `release` | Writes before the release are visible after the acquire |
| `relaxed` | Atomicity only; no ordering of other memory |

- `relaxed` is correct for counters nobody synchronizes on
- `relaxed` on a "ready" flag is a bug that `x86` hides and `ARM` reveals
- Rule for review: any non-default ordering needs a written justification

---

## Why Generated Concurrent C++ Deserves the Most Suspicion

- Training data is full of concurrent code that is subtly wrong
- Concurrency bugs are timing dependent; tests rarely catch them
- The model cannot run your code under contention in its head
- Generated code often looks *more* careful than it is
    - Locks everywhere, except on one path
    - `atomic` members whose combination is not atomic

```cpp
std::atomic<int> head, tail;            // each atomic...
bool empty() const { return head == tail; }   // ...the pair is not
```

---

## Lock Scope and Deadlock Ordering

- Lock scope: hold a lock exactly as long as the invariant is broken, no longer
    - Never call unknown code, callbacks or I/O under a lock
- Deadlock: two locks taken in different orders on different paths
    - Use `std::scoped_lock(a, b)` to take several locks without deadlock
- Shared state that was never declared shared
    - A member read from a callback that runs on another thread
    - A `static` local cache inside a function called from a pool

---

## Value Semantics: Copy versus Move

- Copy: the source is unchanged, the destination is independent
- Move: resources are transferred, the source is in a valid but unspecified state
- Guaranteed copy elision when returning a prvalue: no copy, no move
- Named return value optimization: usually elided, not guaranteed

```cpp
std::vector<int> build() {
    std::vector<int> v(1000);
    return v;                 // NRVO or move, never a copy
    // return std::move(v);   // pessimization: prevents NRVO
}
```

---

## Accidental Copies in Generated Code

```cpp
for (auto item : large_items) { }            // copies every element
for (const auto& item : large_items) { }     // intended

auto cfg = get_config();                     // fine if it returns by value
auto cfg = registry.config();                // copies if config() returns a reference

void submit(std::vector<Job> jobs);          // by value: fine if callers move in
submit(jobs);                                // ...but this copies
```

- Each one compiles silently and costs only time, until it is in the hot path

---

## Lambda Captures and the Lifetime Trap

```cpp
auto make_handler(Connection& c) {
    std::string tag = c.name();
    return [&] { log(tag); c.reply(); };   // tag dies when make_handler returns
}

auto make_handler2(Connection& c) {
    return [tag = c.name(), &c] { log(tag); c.reply(); };   // tag copied in
}
```

- `[&]` is fine for a lambda consumed immediately, as in an algorithm
- `[&]` in anything stored, returned, or posted to a queue is a review flag
- `[this]` has the same problem when the object can die first

---

## Templates: Reading Generated Template Code

- You need to predict *what gets instantiated* for the types in play
- Key questions
    - Which types does this template accept, and what happens for the others?
    - Is the parameter a forwarding reference or an rvalue reference?
    - Does `auto` deduce a value, a reference, or a proxy?

```cpp
template <typename T> void f(T&& x);   // forwarding reference: binds to anything
void g(std::string&& x);               // rvalue reference: only rvalues

std::vector<bool> flags(8);
auto b = flags[0];                     // proxy, not a bool copy
```

---

## Implicit Conversions and the Wrong Overload

```cpp
void send(const std::string& text);
void send(bool flush);

send("hello");        // calls send(bool): pointer to bool beats user conversion
```

```cpp
void scale(double factor);
void scale(int percent);

scale(1.5f);          // float to double: promotion, picks double
scale(100u);          // unsigned to int or double: ambiguous, does not compile
```

- Mark single-argument constructors `explicit`; avoid overload sets on convertible types

---

## Surviving Template Error Messages

- Read the *first* error, not the last
- Find the line in *your* code, the "required from here" line
- Look for the unmet requirement, often a missing operator or a `const` mismatch
- Concepts shorten this dramatically: "constraints not satisfied" plus the reason
- Feed the full message to the assistant, but check its diagnosis against the first error

---

## Performance Reasoning

- Cost model a reviewer must carry
    - A cache miss costs on the order of a hundred cycles
    - A heap allocation costs far more than the arithmetic around it
    - Each pointer indirection risks a cache miss
- Contiguous data beats linked data for almost every traversal
- `std::vector` beats `std::list` even for many middle insertions at small sizes

---

## "The AI Said It Is Efficient" Is Not a Measurement

- Models assert performance properties they cannot know
- Measure with a benchmark harness, not intuition

```cpp
static void BM_Lookup(benchmark::State& state) {
    auto index = build_index(state.range(0));
    for (auto _ : state) {
        benchmark::DoNotOptimize(index.find(random_key()));
    }
}
BENCHMARK(BM_Lookup)->Range(1 << 10, 1 << 20);
```

- Profile with `perf` before accepting any "optimization" diff

---

## Reading Generated Assembly When It Matters

- Use `Godbolt` or `objdump -d` to check what the compiler actually emitted
- Questions assembly answers
    - Was the loop vectorized?
    - Was the virtual call devirtualized?
    - Was the bounds check hoisted?
    - Was the "optimized" bit trick compiled into the same instructions anyway?
- You do not need to write assembly; you need to read twenty lines of it

---

## The Build: Translation Units and Linkage

- Each `.cpp` is compiled alone into an object file
- Headers are pasted into each translation unit that includes them
- External linkage: one definition shared across the program
- Internal linkage (`static`, anonymous namespace): private to one translation unit
- `inline` functions and variables: may be defined in many units, must be identical

---

## The One Definition Rule

- A function, class or variable with external linkage has exactly one definition
- Classes and inline functions may appear in many units only if all definitions are identical
- Violations are often *no diagnostic required*: silent `UB`

```cpp
// a.cpp                          // b.cpp
struct Point { int x, y; };       struct Point { double x, y; };
// Both link. Code from a.cpp and b.cpp now disagree about Point.
```

- Generated code invents small helper structs with common names; put them in a namespace

---

## ABI Breaks That Compile Cleanly

![abi_break](svg/courses/languages/c++/cpp-in-the-age-of-ai/04_what_a_cpp_programmer_still_must_know/abi_break.svg)

---

## What Breaks the ABI

- Adding, removing or reordering data members of an exported class
- Changing the type of a member or a parameter
- Adding a virtual function or reordering virtual functions
- Changing an inline function that callers have already inlined
- Changing default template arguments, or a `noexcept` on a function type
- Mitigation: the pimpl idiom, versioned interfaces, `abi-compliance-checker`

---

## Include Hygiene and Build Cost

- Generated headers tend to include everything that might be needed
- Each unnecessary include costs compile time in every translation unit that includes the header
- Forward declare in headers, include in sources
- Use `include-what-you-use` or `clang-tidy` `misc-include-cleaner`
- Watch for `<iostream>`, `<regex>` and heavy template libraries in widely used headers

---

## Knowing the Standard Library Well Enough

- The model picks a tool; you must recognize when it is the wrong tool
    - `std::map` where `std::unordered_map` or a sorted `vector` fits better
    - `std::list` for a queue instead of `std::deque`
    - `std::endl` in a loop flushing every line
    - `std::shared_ptr` where a `unique_ptr` or a value suffices
    - `std::regex` on a hot path
    - Hand-rolled `split`, `trim` or `clamp` when the library has one
- Breadth matters more than depth here: know what exists

---

## Skill Erosion

- What atrophies under heavy `AI` use
    - Recalling `API` details without looking them up
    - Writing non-trivial code from a blank file
    - Debugging from first principles
    - Holding a design in your head
- Some of that loss is fine; lifetime, `UB` and concurrency reasoning is not

---

## Counteracting Skill Erosion Deliberately

- Write some code by hand, regularly, on purpose
- Predict before you read: what would the correct implementation look like?
- Explain generated code to a colleague without notes
- Debug the first round yourself before asking the model
- Keep reading: the standard's changes, conference talks, compiler release notes
- Treat every defect you catch as a study topic, not just a fix

---

## Exercise: Find the Bug That Passes

1. You receive five generated functions, each with a passing test suite
1. Each contains one defect from this chapter: dangling view, invalidation, signed overflow, data race, wrong overload
1. Find each defect by reading, before running any tool
1. Then run `-fsanitize=address,undefined` and `-fsanitize=thread`
1. Record which defects you found by reading, which by tools, and which by neither

---

## Discussion Points

- Which category was hardest to spot by reading?
- Which defects did no sanitizer catch, and why?
- What knowledge did you need that you had not used in a while?

---

## What a C++ Programmer Still Must Know Recap

- Reviewing requires a map of everything that can go wrong
- Lifetime: temporaries, extension limits, dangling references, invalidation, views
- `UB` survives tests and appears under optimization
- Concurrency: data races are `UB`; non-default memory orders need justification
- Watch copies, captures, overloads and template deduction
- Measure performance; know the build, the `ODR` and the `ABI`
- Counter skill erosion on purpose
