---
audience:
  - audiences:developers
  - audiences:senior-developers
  - audiences:team-leads
category: language
level: intermediate
tags:
  - languages:c++
  - languages:c++20
  - languages:c++23
  - data-and-ai:ai
  - data-and-ai:prompt-engineering
---

# Constraining the AI to a C++ Subset

---

## Overview

- Why an unconstrained model writes the average of all `C++` ever written
- Declaring the target precisely
- The features to mandate, and the features to forbid or fence off
- Encoding the subset so the assistant actually applies it
- Enforcing the subset mechanically, not by hope
- Introducing a subset into a codebase that predates it

---

## The Average of All C++ Ever Written

![average_of_all_cpp](svg/courses/languages/c++/cpp-in-the-age-of-ai/03_constraining_the_ai_to_a_cpp_subset/average_of_all_cpp.svg)

---

## Why a Subset Works

- Most `C++` defects come from a small number of features
    - Owning raw pointers, manual `new` and `delete`, casts, C strings, macros
- Remove those features and whole defect classes disappear *by construction*
- A narrower dialect is also easier to review: fewer ways to say the same thing
- A model given a narrow dialect stays closer to it than a human would expect
- The subset is the single highest-leverage instruction you can give

---

## Declaring the Target

- Never let the model guess the environment; state it

```markdown
## Target
- Language: C++23 (GCC 14, Clang 18); no compiler extensions
- Standard library: libstdc++; std::expected, std::format, ranges available
- Platform: Linux x86-64 and aarch64; little endian assumed
- Build: CMake 3.28, Ninja; warnings are errors
- Third party: fmt is NOT used (std::format instead); Boost is NOT available
```

- Each line removes a class of plausible-but-wrong output

---

## Features to Mandate

![mandate_vs_forbid](svg/courses/languages/c++/cpp-in-the-age-of-ai/03_constraining_the_ai_to_a_cpp_subset/mandate_vs_forbid.svg)

---

## RAII for Every Resource

- Every resource is owned by an object whose destructor releases it
    - Memory, files, sockets, locks, threads, `GPU` handles, transactions
- No exceptions to the rule; wrap a `C` handle once and use the wrapper

```cpp
struct FileCloser {
    void operator()(std::FILE* f) const noexcept { std::fclose(f); }
};
using File = std::unique_ptr<std::FILE, FileCloser>;

File open_file(const char* path) {
    return File{std::fopen(path, "rb")};
}
```

---

## unique_ptr by Default, shared_ptr by Decision

- `std::unique_ptr` is the default owning pointer
    - Zero overhead, explicit transfer, obvious lifetime
- `std::shared_ptr` only where shared lifetime is a real requirement
    - It costs an atomic reference count and hides who keeps the object alive
- Generated code over-uses `shared_ptr`; tell the model to justify each one

```markdown
- Owning pointers are std::unique_ptr.
- std::shared_ptr requires a comment stating which owners share it and why.
- std::make_unique / std::make_shared only; never a raw new.
```

---

## The Rule of Zero

- A class that holds only well-behaved members needs no special members
- The compiler writes correct copy, move and destruction for you

```cpp
class Document {
    std::string title_;
    std::vector<Section> sections_;
    std::unique_ptr<Index> index_;   // makes Document move-only, correctly
public:
    explicit Document(std::string title) : title_(std::move(title)) {}
    // no destructor, no copy or move members: Rule of Zero
};
```

- The Rule of Five is for the rare class that owns a raw resource directly

---

## Non-Owning Parameters: string_view and span

- `std::string_view` for read-only string parameters
- `std::span<T>` and `std::span<const T>` for contiguous sequences
- They express "borrowed for the duration of the call" in the type

```cpp
std::size_t count_words(std::string_view text);
double mean(std::span<const double> samples);
void fill(std::span<std::byte> out, std::byte value);
```

- The subset must also say: *never store them in a member, never return them*
- Without that clause this mandate creates dangling bugs

---

## const, constexpr, Strong Types

- `const` correctness everywhere, including member functions and locals
- `constexpr` where it is free; `consteval` where it must be compile-time
- `enum class` instead of plain `enum` and `int` flags
- Strong types instead of bare primitives that are easy to swap

```cpp
struct UserId  { std::uint64_t value; };
struct OrderId { std::uint64_t value; };

void cancel(UserId who, OrderId what);   // cancel(order, user) no longer compiles
```

---

## optional and expected over Sentinels

- No `-1`, `nullptr`, empty string or `0` meaning "failed" or "absent"
- `std::optional<T>`: a value may be absent, no reason needed
- `std::expected<T, E>`: a value or a reason for failure

```cpp
std::optional<User> find_user(UserId id);
std::expected<Config, ConfigError> load_config(const std::filesystem::path& p);
```

- `[[nodiscard]]` on both, so ignoring the result is a warning

---

## noexcept Where It Is Actually True

- `noexcept` is a promise; breaking it calls `std::terminate`
- Mandate it for move constructors, move assignment, `swap`, destructors
- Forbid it where the body can allocate or call unknown code
- Models sprinkle `noexcept` on everything that "looks simple"

```cpp
Widget(Widget&&) noexcept = default;                 // correct
std::string Widget::name() const noexcept {          // wrong: may allocate
    return prefix_ + id_;
}
```

---

## Algorithms and Ranges over Hand-Written Loops

- Named algorithms state intent and avoid off-by-one errors

```cpp
// Instead of an index loop with a running flag:
const bool all_valid = std::ranges::all_of(orders, &Order::is_valid);

auto open_ids = orders
    | std::views::filter(&Order::is_open)
    | std::views::transform(&Order::id);
```

- A plain range-`for` is fine when no algorithm fits; index loops need a reason

---

## Structured Bindings and auto with Judgement

- Structured bindings make pair and tuple code readable

```cpp
for (const auto& [name, score] : scores) { /* ... */ }
if (auto [it, inserted] = index.try_emplace(key, value); !inserted) { /* ... */ }
```

- `auto` where the type is obvious or unspeakable
- Spelled-out types where the type *is* the information: ownership, units, sizes
- A subset rule: "no `auto` for a variable that owns a resource"

---

## Concepts to Constrain Templates

- An unconstrained template accepts anything and fails deep inside
- Concepts move the error to the call site and document the requirement

```cpp
template <typename T>
concept Hashable = requires(const T& t) {
    { std::hash<T>{}(t) } -> std::convertible_to<std::size_t>;
};

template <Hashable Key, typename Value>
class Cache { /* ... */ };
```

- Mandate a named concept on every template parameter of a public template

---

## Features to Forbid or Fence Off

- Owning raw pointers; `new` and `delete` in application code
- Manual memory management outside a dedicated, reviewed layer
- C-style casts and `reinterpret_cast`
- C string functions and fixed-size buffers
- Macros where a function, template or constant would do
- Multiple inheritance of implementation, deep hierarchies
- Template metaprogramming beyond what the team can maintain
- `const_cast`, and `mutable` used to fake `const`
- Global mutable state and the reflexive `Singleton`

---

## No Owning Raw Pointers, No new or delete

- A raw pointer in the subset means *non-owning, may be null*; nothing else
- Every `new` in application code is a review comment waiting to happen
- Fence manual memory into one layer: allocators, arenas, intrusive containers
    - That layer is written or reviewed by a specialist and has its own tests

```markdown
- `new`, `delete`, `malloc` and `free` are forbidden outside src/memory/.
- A raw T* never owns. Ownership is expressed with std::unique_ptr.
```

---

## Casts, C Strings and Fixed Buffers

- C-style casts hide which conversion happens; forbid them entirely
- `reinterpret_cast` only in a reviewed serialization layer; prefer `std::bit_cast`
- `strcpy`, `sprintf`, `strcat`, `char buf[256]`: the classic overflow sources

```cpp
// Forbidden:
char buf[64];
std::sprintf(buf, "%s:%d", host, port);

// Mandated:
std::string addr = std::format("{}:{}", host, port);
```

---

## Macros

- Macros ignore scope, types and namespaces
- Allowed: include guards (or `#pragma once`), platform detection, logging that needs `__FILE__`
- Forbidden: constants, inline functions, type-generic helpers

```cpp
#define MAX_RETRIES 5                    // forbidden
#define SQUARE(x) ((x) * (x))            // forbidden: SQUARE(i++)

inline constexpr int max_retries = 5;    // mandated
constexpr auto square(auto x) { return x * x; }
```

---

## Inheritance and Template Metaprogramming

- Inheritance for interfaces, composition for implementation
    - Forbid multiple inheritance of implementation
    - Cap hierarchy depth: two levels below an interface is plenty
- Template metaprogramming
    - Allowed: concepts, `if constexpr`, simple traits
    - Fenced: recursive templates, SFINAE tricks, expression templates
    - The rule: nothing the team could not debug without the model

---

## const_cast, mutable, Global State

- `const_cast` is almost always a lie about mutability; forbid it
- `mutable` only for synchronization primitives and caches, with a comment
- Global mutable state couples everything to everything
    - Forbid it; pass dependencies explicitly
- `Singleton` is the model's favorite pattern for "I need this everywhere"
    - Forbid it by reflex, allow it by decision

---

## Encoding the Subset So It Is Applied

- Project instruction files: `CLAUDE.md`, `.github/copilot-instructions.md`, `.cursor/rules`
- System prompts or custom instructions for chat assistants
- A style guide written for a machine reader
- Exemplar files the assistant is told to imitate
- All of them versioned in the repository, next to the code they govern

---

## Writing for a Machine Reader

- Short, imperative, testable rules beat persuasive prose
- One rule per line; no "generally", "prefer when possible", "try to"
- Say what to do instead, not only what not to do
- Group by topic so the relevant part is easy to find

```markdown
## Ownership
- Owning pointers are std::unique_ptr. Never write new or delete.
- Non-owning parameters: T&, const T&, std::span, std::string_view.
- Never store std::span or std::string_view in a member or return one.

## Errors
- Recoverable failures return std::expected<T, Error>. Do not throw.
```

---

## Exemplar Code Beats Prose

- A model imitates far more reliably than it obeys
- One complete, idiomatic file shows hundreds of decisions at once
    - Naming, includes, error handling, ownership, comment style, test style
- Point at it explicitly: "Follow `src/net/endpoint.cpp` as the pattern"
- Keep exemplars small, current and perfect; a flaw in one is copied everywhere

---

## Why One Good File Beats a Page of Rules

- Rules are interpreted; examples are pattern-matched
- Rules conflict at the edges; an example resolves the conflict concretely
- Rules describe the subset; an example *is* the subset
- The best setup uses both: rules for the hard limits, examples for the style

---

## Mechanically Enforcing the Subset

![enforcement_layers](svg/courses/languages/c++/cpp-in-the-age-of-ai/03_constraining_the_ai_to_a_cpp_subset/enforcement_layers.svg)

---

## Compiler Flags as Policy

```cmake
target_compile_features(app PRIVATE cxx_std_23)
set_target_properties(app PROPERTIES CXX_EXTENSIONS OFF)
target_compile_options(app PRIVATE
    -Wall -Wextra -Wpedantic -Werror
    -Wshadow -Wconversion -Wsign-conversion
    -Wold-style-cast -Wuseless-cast
    -Wnon-virtual-dtor -Woverloaded-virtual
    -Wnull-dereference -Wimplicit-fallthrough
)
```

- `-Wold-style-cast` alone enforces one subset rule completely
- Warnings as errors turn style rules into build failures the agent must fix

---

## clang-tidy Encodes the Subset

```yaml
Checks: >
  cppcoreguidelines-owning-memory,
  cppcoreguidelines-no-malloc,
  cppcoreguidelines-pro-type-cstyle-cast,
  cppcoreguidelines-pro-type-reinterpret-cast,
  cppcoreguidelines-pro-type-const-cast,
  cppcoreguidelines-macro-usage,
  cppcoreguidelines-avoid-non-const-global-variables,
  modernize-*,
  bugprone-*,
  performance-*
WarningsAsErrors: '*'
```

- Each forbidden feature maps to one or more checks

---

## Formatting and Naming in CI

- `clang-format` with a committed `.clang-format`; CI fails on any diff
- `readability-identifier-naming` in `clang-tidy` for naming conventions
- Humans should never spend review time on style
- The agent can run the formatter itself; tell it to

```bash
clang-format --dry-run --Werror $(git ls-files '*.cpp' '*.hpp')
run-clang-tidy -p build -quiet
```

---

## The Subset in the Agent's Loop

- Agents that can run commands should run the same gates as CI
    - Build with the real flags
    - Run `clang-tidy` on changed files
    - Run the tests under `sanitizers`
- A rule the agent violates and then fixes from a diagnostic costs nothing
- A rule only a reviewer can catch costs a review round every time

---

## Handling the Legacy Reality

- Most codebases predate the subset; you cannot rewrite them
- Apply the subset to *new and changed* code
    - `clang-tidy` with `--line-filter` or on the diff only
    - Separate instruction sections: "new code" versus "editing legacy code"
- Tell the model which dialect a directory uses; mixing is worse than either
- Migrate opportunistically, one module at a time, with tests first

---

## Instructions for Legacy Directories

```markdown
## Legacy code (src/legacy/)
- Match the surrounding style when making small fixes.
- Do not introduce std::expected here; this module throws LegacyError.
- New files in src/legacy/ are forbidden; put new code in src/core/.
- When a function is rewritten completely, it follows the core subset.
```

- Being explicit prevents a module that uses three error styles at once

---

## Exercise: Write Your Subset

1. Write an instruction file for your project: target, mandated features, forbidden features
1. Add one exemplar file and point the instructions at it
1. Ask the assistant for the buffer class from earlier, a config loader and a thread pool
1. Compare against the unconstrained versions: count raw `new`, C casts, sentinel returns
1. Add compiler flags and a `clang-tidy` configuration that would catch any remaining violations

---

## Discussion Points

- Which rule changed the output most? Which did the model ignore?
- Did the exemplar file or the rules have more effect?
- Which forbidden feature do you genuinely need somewhere, and how would you fence it?

---

## Constraining the AI Recap

- Unconstrained, a model writes the average of forty years of `C++`
- Declare the target precisely: version, library, compiler, platform
- Mandate `RAII`, `unique_ptr`, Rule of Zero, views, strong types, `expected`, concepts
- Forbid owning raw pointers, casts, C strings, macros and global state
- Encode the subset in instruction files and exemplars; enforce it with flags, `clang-tidy` and CI
- Apply it to new code first in a legacy codebase
