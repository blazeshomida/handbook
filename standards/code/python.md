# Python Standard

## Purpose

Use this standard when writing and reviewing Python library and application code. It covers Python-specific naming, modules, functions, typing, state, errors, and iteration.

Use [naming](naming.md) for semantic naming decisions, [code documentation](documentation.md) for documentation judgment, and [docstrings](docstrings.md) for Python API documentation. Use [tooling](../tooling.md) for dependency and tool choices; follow the project's declared Python version and toolchain.

## Naming

- Use `snake_case` for functions, methods, variables, parameters, and modules.
- Use `PascalCase` for classes and named types, and `UPPER_SNAKE_CASE` for constants and enum members.
- Use a leading underscore for non-public names. Reserve double-leading underscores for intentional name mangling and special names for Python's defined protocols.
- Preserve established domain abbreviations and external compatibility names when the project requires them.
- Prefer context-sensitive concise names over repeating a module or type name.

## Modules And Public APIs

Keep modules cohesive and public entry points deliberate.

- Use ordinary modules until a package has a meaningful responsibility or internal organization.
- Keep implementation modules private when callers should import from a public namespace.
- Declare public re-exports explicitly; use `__all__` when it clarifies the supported surface.
- Avoid wildcard imports, circular dependencies, and hidden work at import time.
- Keep parsing, domain computation, persistence, and presentation separate when they have distinct responsibilities.
- Use Python protocols such as `__iter__`, `__len__`, and `__contains__` where the object genuinely has those semantics.

## Type Safety

Preserve strict type checking where configured. Fix types at their source.

- Annotate public function and method parameters and return types; infer obvious local types.
- Avoid `Any`, unchecked casts, and type-check suppressions. Do not use them to bypass an incorrect model.
- Accept `object` or a suitable boundary representation for untrusted values, then validate and narrow before domain use.
- Use named types for important domain distinctions and unions for meaningful alternatives.
- Prefer read-only interfaces when mutation is not part of the contract.
- Use generics and protocols to preserve real type relationships or express concrete interoperability needs, not speculative extension points.

```python
def parse_port(value: object) -> int:
    if type(value) is not int or not 1 <= value <= 65535:
        raise ValueError("Expected a port between 1 and 65535")
    return value
```

Type annotations do not validate external data at runtime. In particular, consider Python's relationship between `bool` and `int` when accepting numeric inputs.

## Functions And State

Use functions for transformations and computations. Use classes when identity, invariants, or stateful behavior warrant them.

- Prefer composition over inheritance when capabilities vary independently.
- Use dataclasses for meaningful records or value objects; use frozen instances when mutation is not part of the contract. Freezing does not make nested mutable values immutable.
- Use enums for closed sets of domain states or variants when appropriate.
- Keep mutation explicit and avoid shared mutable defaults.
- Prefer keyword-only parameters when positional arguments would obscure meaning.
- Validate at the appropriate boundary and preserve state on rejection when atomicity is part of the contract.
- Use early returns for invalid or unsupported cases when they clarify control flow.

Do not require a class, protocol, or generic abstraction when a direct typed function is sufficient.

## Errors And Absence

Choose failure representations according to their meaning.

- Raise appropriate exceptions for invalid inputs, invalid transitions, and operational failures. Use standard exception types where their meanings fit.
- Use `None` for intentional absence when it has one clear meaning. Use explicit variants when absence has several consequential interpretations.
- Represent ordinary domain outcomes, including denials and unsuccessful attempts, as results or state when they are expected parts of the workflow.
- Catch only exceptions that can be handled meaningfully. Preserve the original cause with `raise ... from error` when translating failures.
- Do not return empty data or success to conceal an unexpected failure.
- Do not rely on `assert` for required runtime validation.
- Use context managers for resources that require deterministic cleanup.

Document the caller-visible failure contract using the [docstring standard](docstrings.md).

## Iteration And Computation

Use comprehensions for simple transformations and loops for branching, mutation, or multiple effects. Use generators when lazy iteration is useful; do not hide materialization or I/O behind an apparently cheap accessor.

Prefer standard-library operations and established numerical libraries over duplicated algorithms when they satisfy the required semantics. Measure before optimizing; do not trade correctness or type safety for speculative performance.

## Review Checklist

- Are names and interfaces idiomatic Python?
- Are public exports intentional and dependencies cohesive?
- Are untrusted values validated before use?
- Are types preserved without unsafe casts or suppression?
- Are mutation, absence, and failures explicit?
- Are abstractions justified by demonstrated responsibilities?

## References

- [PEP 8](https://peps.python.org/pep-0008/).
- [Python typing documentation](https://docs.python.org/3/library/typing.html).
- [Python data model](https://docs.python.org/3/reference/datamodel.html).
- [Python built-in exceptions](https://docs.python.org/3/library/exceptions.html).
