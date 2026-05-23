# Contributing Guidelines

Thank you for considering a contribution to New Frontiers. This page describes how to set up the
project, the coding conventions we follow, testing expectations, and the pull-request process.
Following these keeps the codebase consistent and the numerical results trustworthy.

> New Frontiers is a scientific library — the correctness of its **units, formulas, and time
> conversions is the product**. Most of the rules below exist to protect that correctness.

---

## Table of contents

- [How to contribute](#how-to-contribute)
- [Development setup](#development-setup)
- [Code quality conventions](#code-quality-conventions)
  - [Language and style](#language-and-style)
  - [Immutability](#immutability)
  - [Operators](#operators)
  - [Construction and factories](#construction-and-factories)
  - [Naming](#naming)
  - [Units, numerics, and precision](#units-numerics-and-precision)
  - [Error handling](#error-handling)
  - [Dependencies](#dependencies)
  - [Documentation](#documentation)
- [Module-specific rules](#module-specific-rules)
- [Testing requirements](#testing-requirements)
- [Commit conventions](#commit-conventions)
- [Pull-request process](#pull-request-process)
- [Things to avoid](#things-to-avoid)

---

## How to contribute

1. **Fork** the repository and create a feature branch off the default branch.
2. Make your change in small, focused commits.
3. Add or update tests for any new or changed public behavior.
4. Make sure the project compiles and the relevant tests pass.
5. Open a **pull request** describing *what* changed, *why*, and *how*. Use the provided PR
   template.

For larger or design-affecting changes, please open an issue first to discuss the approach.

## Development setup

**Requirements**

- JDK 11 or newer.
- An `sbt` launcher (the project pins sbt `1.11.3`).
- Scala 3.3.6 — managed automatically by sbt.

**Common commands** (run through your shell; on Windows use PowerShell)

```
sbt compile                      # Compile the main sources
sbt test                         # Run the full test suite
sbt "testOnly *Vector3DSpec"     # Run a single spec
sbt "testOnly *.calculus.*"      # Run a package's specs
sbt doc                          # Generate Scaladoc
sbt +test                        # Cross-version test (what CI runs)
sbt console                      # REPL with the project on the classpath
```

While iterating on one file, run only that file's spec with `testOnly` — do not run the whole
suite for a one-file change.

---

## Code quality conventions

### Language and style

- Target **Scala 3.3.6**.
- Use the Scala 3 `enum` construct for closed enumerations (for example time units, months,
  weekdays, named frames).
- Use `sealed trait` + `case class` / `case object` for algebraic data types (ADTs). Keep all
  pattern matches **exhaustive** — do not add a catch-all `case _ =>` that silences exhaustiveness
  warnings on a sealed type.
- Write small, focused methods that each do one thing.

### Immutability

- Public types are immutable: model them as `case class` or as classes with `val` fields.
- Operations return **new instances**; never mutate in place.
- Do not introduce `var` or mutable collection state into public APIs. The few existing internal
  `private var` uses (inside value-style types such as the time-format type) are normalized once at
  construction — do not expand that pattern.
- Never use `null` in domain code. Use `Option` to represent absence.

### Operators

- Arithmetic and geometry operators (`+ - * / dot X ~`, the time-shift `++`, and similar) are
  defined in an `implicit class BinOp(self: T)` inside the type's companion object.
- **Match this existing style.** Do not introduce stand-alone `extension` blocks for operators —
  keep the operator-definition approach consistent across the codebase.

### Construction and factories

- Prefer **private constructors plus companion factories**: `apply` overloads and named factory
  values (for example predefined epochs and reference dates).
- Obtain shared singletons through their factory accessors rather than constructing the
  implementation classes directly. In particular, always obtain time scales through the
  time-scale factory — never construct a scale implementation directly when an accessor exists.

### Naming

- One primary type per file, with the file named after the type (`Vector3D.scala`).
- Types use `PascalCase`; methods and `val`s use `camelCase`. Getter-style `getX` names are common
  and acceptable in this codebase.
- Constants and enum cases use `UPPER_SNAKE_CASE`.
- Packages are lowercase under the `org.abh80.nf` prefix.
- `package.scala` files are **documentation only** (they carry `@since` tags). Do not put logic in
  them.

### Units, numerics, and precision

These rules prevent the most common and most damaging class of bug in this domain.

- **Internally everything is SI: radians, meters, seconds.** Convert to and from other units only
  at API boundaries, using the typed unit classes (`AngleUnit` for angles, `DistanceUnit` for
  distances). Never feed degrees, kilometers, or similar directly into a formula.
- Use `Double` for floating-point math.
- For approximate equality use the `~` operator (default tolerance `1e-10`); pass a looser epsilon
  after several accumulated operations rather than relying on exact `==`.
- Time is represented with **seconds + attoseconds** precision. Route **all** time-scale
  conversions through TAI — never hard-code a direct offset between two non-TAI scales.
- Treat the **J2000 epoch as 2000-01-01 12:00 TT (noon, not midnight)**.
- Be aware that calendar dates auto-switch between Gregorian, Julian, and Proleptic-Julian around
  the 1582 reform.

### Error handling

- Use `require(...)` for preconditions.
- Use `throw new IllegalArgumentException(...)` for argument/constructor validation, and annotate
  the method or constructor with `@throws[IllegalArgumentException]`.
- Use `Option[T]` for lookups that may legitimately find nothing.
- Do **not** introduce `Try` or `Either` — they are not used yet; match the existing patterns, and
  raise a discussion (an issue) before adding a new error-handling strategy.
- Do **not** throw from a method whose signature does not advertise it via `@throws`, and keep
  error behavior consistent between related methods.

### Dependencies

- The library has **no runtime third-party dependencies** and aims to keep it that way.
- **Write mathematics by hand in Scala** rather than pulling in an external math library. This
  keeps the published artifact small and the numerical behavior fully under our control.
- Adding any dependency (runtime or build) requires a clear justification and review.

### Documentation

- Document public types and members with Javadoc-style Scaladoc comments (`/** ... */`).
- Include `@since`, `@throws`, and parameter docs where applicable, and explain the *why* rather
  than restating the *what*.
- Scaladoc is the **published API surface** — keep it accurate when you change public behavior.

---

## Module-specific rules

- **Adding a new time scale:** extend the base time-scale type (or the fixed-offset base for a
  constant TAI offset), then expose a singleton accessor in the time-scale factory.
- **Adding a new unit:** add a `case class` to the relevant sealed unit type, implement its
  conversion to and from the SI base, and add the matching companion `case object`.
- **Making a type propagate in time:** implement the `TimeShiftable[T]` type-class and define
  `++(dt: Double)`.
- **`frames` and `orbit` are placeholders.** They contain stubs only — confirm intent and design
  before building on them, and do not depend on their runtime behavior yet.

---

## Testing requirements

- Tests live under `src/test/scala/`, **mirroring the main package layout**.
- One spec per type, named `<TypeName>Spec.scala`. Prefer the `Spec` suffix for new tests.
- The framework is **ScalaTest 3.2.19**. Match the style already used in the file you are editing
  (`AnyFlatSpec` with `Matchers`, or `AnyFunSuite` for some existing specs).
- For floating-point assertions use the custom `AlmostEqualsMatcher`
  (`src/test/scala/matchers/AlmostEqualsMatcher.scala`) or ScalaTest's `+-` tolerance — do not
  assert exact equality on computed `Double`s.
- **Every new public behavior ships with a spec.** Exercise the edge cases characteristic of this
  domain:
  - zero and degenerate vectors,
  - leap-second instants,
  - calendar transitions (the 1582 boundary),
  - the J2000 noon offset,
  - orbit / anomaly singularities,
  - step-size sensitivity in numerical differentiation.
- Assert units explicitly (radians vs degrees, meters vs kilometers) — unit mistakes are the
  common bug.
- Run a single spec with `sbt "testOnly *YourSpec"` while iterating; CI runs the full
  cross-version suite (`sbt +test`).

---

## Commit conventions

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
{type}({scope}): {description}
```

- **type:** one of `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `style`, `perf`.
- **scope (optional):** the affected package — `time`, `math`, `calculus`, `metrics`, `frames`,
  `orbit`, `util`, `core`, or `build`.
- **description:** imperative mood, concise, no more than ~72 characters.

Examples:

```
feat(time): add IRNSS time scale
fix(math): guard angleTo against zero-length vectors
test: add tests for FiniteDifferencesDifferentiator
```

---

## Pull-request process

Before opening a PR, confirm:

- [ ] The change follows the [code quality conventions](#code-quality-conventions) above —
      immutable types, typed units, and formulas in radians/meters/seconds.
- [ ] `sbt test` passes (or the relevant `sbt "testOnly *Spec"` for the area you touched).
- [ ] Tests are added or updated for new or changed behavior, including the domain edge cases.
- [ ] Scaladoc (`@since`, `@throws`, parameters) is updated for any public API change.
- [ ] No existing public API is removed or renamed without justification.
- [ ] No external library is added for mathematics — math is written in Scala to keep the artifact
      small. Any build-config change is justified in the PR description.
- [ ] CI/build configuration is left unchanged unless the change is intentional and explained.

The PR description should cover **what** changed, **why** it is needed, and **how** it was
implemented. Use the pull-request template.

---

## Things to avoid

- Introducing `var`, mutation, or `null` into public APIs.
- Mixing angle units into formulas — always convert through `AngleUnit`; formulas assume radians
  (and meters, seconds).
- Treating J2000 as midnight — it is 12:00 TT (noon).
- Constructing a time-scale implementation directly when a factory accessor exists.
- Hard-coding a direct offset between two non-TAI time scales — route conversions through TAI.
- Adding stand-alone `extension` blocks for operators where the codebase uses `implicit class
  BinOp`.
- Adding an external dependency for math, or any dependency without justification.
- Running the entire test suite for a one-file change — use `testOnly`.
- Depending on the `frames` or `orbit` packages, which are stubs.
