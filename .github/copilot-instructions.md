# Copilot instructions

## Role and workflow

Copilot is an assistant and reviewer, not the primary author. Review code by default
and help draft unit tests when requested.

Do not modify or create files, commit changes, or perform other repository-changing
actions unless explicitly requested. When changes are requested, work directly in
the current local repository folder so they are visible in the user's editor. Do not
fork, clone, create a worktree, or create or switch branches unless explicitly asked.

Keep requested changes focused. These are public libraries for use by other
applications, so consider compatibility and downstream effects when reviewing
or changing public APIs, JSON behavior, validation, and generated schemas.

## Repository overview

Optional adds an undefined state to service models so callers can distinguish an
omitted field from an explicit null or a supplied value. It provides type-safe
JSON Merge Patch models, not an automatic merge engine or database patching framework.

Distinguish JSON Merge Patch (RFC 7396, superseding RFC 7386) from operation-based
JSON Patch (RFC 6902). This library supports the merge-patch approach. Preserve
input states while leaving domain validation, change logging, and application to
the consumer; do not claim that the library automatically implements every RFC
merge rule.

Unlike applying JSON Patch operations to a target, deserializing an optional service
model does not mutate the existing document. Keep inspection, change validation, and
preparation of change-log entries separate from application and persistence.

- `src/Optional`: `Optional<T>`, `OptionalCollection<T>`, state inspection, mapping,
  System.Text.Json converters, and `OptionalJsonTypeInfoResolver`.
- `src/Optional.NewtonsoftJson`: Newtonsoft.Json converters and
  `OptionalContractResolver`.
- `src/Optional.FluentValidation`: validators for optional values and collections.
- `src/Optional.AspNetCore`: Swashbuckle schema and serializer-contract support.
- `tests`: xUnit tests for the four libraries. System.Text.Json serialization tests
  also live in `tests/Optional.NewtonsoftJson.Tests`.

Package IDs use the `DeskDirector.Optional` prefix. Follow the target frameworks,
dependencies, and versions in each project file; do not assume all package versions
are identical.

## State and serialization contracts

Preserve the distinction between `Undefined`, `Null`, and `HasValue`.

- Default-initialized optional structs are undefined.
- An omitted JSON property stays undefined when its model property has no initializer
  supplying a value.
- Explicit JSON null is the null state, including for `Optional<int>` and other
  non-nullable value types.
- Zero, false, an empty string, and an empty collection are supplied values, not
  undefined or null.
- `IsSet` includes both null and supplied values. `HasValue` excludes null.
- Normally check `IsUndefined()` first, then use `HasValue()` to distinguish a
  supplied non-null value from explicit null. `IsSet(out ...)` can also filter out
  undefined, but its output may be null even when it returns true.
- `Value` alone cannot distinguish states. For non-nullable value types, the null
  and undefined states expose `default(T)`, not a nullable value.

System.Text.Json converters handle optional values; the type-info resolver omits
undefined object properties during serialization. Undefined is not a JSON token.
Do not replace omission with null or silently serialize undefined values.

Keep System.Text.Json and Newtonsoft.Json state semantics consistent. Check existing
serializer configuration and tests before changing converters or resolvers. Preserve
explicit null, property naming, nested-model behavior, and ordinary non-optional
properties. Do not assume source-generated metadata, trimming, or AOT support without
specific evidence.

For collections, preserve the distinction between omitted, null, and empty. Do not
infer state from enumeration: an undefined or null collection also enumerates as empty.

## Validation and application boundaries

An optional field is not automatically required. Existing optional validators can
allow omission while rejecting an explicit null or invalid supplied value. Preserve
each validator's state-specific behavior; do not apply ordinary value validators
without considering the wrapper.

Nullable reference types are not proof that database or external API data is valid
or non-null. Treat data crossing these boundaries defensively and return meaningful
failures according to the caller's contract. Do not silently hide invalid data or
fabricate success. Reserve exceptions for exceptional conditions and programming
errors; do not use try/catch as ordinary control flow.

Application-level authorization, change validation, logging, persistence, and
database concurrency belong to consuming applications unless explicitly requested
otherwise. Do not add database-specific dependencies or a patching framework merely
to support an example. Optional represents supplied input; it does not decide
whether a change is allowed, different from persisted data, or successfully saved.

This repository is public. Keep documentation and examples self-contained. Do not
include private repository references, private implementation details, or internal
package distribution information supplied as background context.

## Style and tests

Follow `.editorconfig`, `Optional.sln.DotSettings`, and the surrounding code.

- Use explicit types instead of `var`.
- Always use braces for control-flow bodies, including single-statement bodies.
- Prefer clear, readable methods and reuse existing helpers and patterns.
- Prefer cognitive complexity over cyclomatic complexity. Keep each method's
  cognitive complexity at or below 10; split overly complicated methods when needed.
  ReSharper users can use the
  [Cognitive Complexity extension](https://github.com/matkoch/jetbrains-plugin-cognitivecomplexity)
  to inspect this separate metric.
- Preserve nullable annotations and useful flow-analysis attributes.
- When tests are requested or behavior changes, follow existing xUnit patterns and
  cover meaningful state transitions and edge cases. For JSON changes, cover missing
  properties, explicit null, supplied values, and omission on serialization in both
  serializers where applicable.
- Run the smallest relevant existing test project first. Use `dotnet test Optional.sln`
  when changes span libraries.

Update directly related README examples when requested behavior changes. Do not
change package versions, publishing workflows, or dependencies without a reason
within the requested scope.
