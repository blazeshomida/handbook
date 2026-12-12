# Python Docstring Standard

## Purpose

Use docstrings to expose Python API contracts in source, editor hovers, and generated reference documentation.

Use [code documentation](documentation.md) to decide what needs documentation, [naming](naming.md) for semantic vocabulary, and [Python](python.md) for language conventions. This standard owns docstring syntax and organization.

## Format

- Use triple double quotes and a concise summary ending with a period.
- For functions and methods, prefer an imperative summary. Describe classes and properties as the things they represent.
- Separate extended prose from the summary with a blank line.
- Use compact Google-style section headings with four-space indentation for structured entries.
- Follow an existing project's compatible docstring format where it has an explicit standard or documentation tooling requirement.

A one-line docstring is sufficient when it states the complete useful contract. Do not require empty sections or repeat information already clear from the signature.

## Markdown Content

Apply [the Markdown conventions](documentation.md#markdown-in-documentation)
within docstrings, including the bodies of Google-style sections. Keep the
structured section names and entry indentation; Markdown is content, not a
replacement for the structured API contract. Use short, focused paragraphs and
choose lists, tables, blockquotes, mathematics and code where they communicate
the contract more clearly.

Keep Google-style argument, attribute and exception labels in their ordinary
source form (`name: Description.`). A supporting reference renderer should
present these entries as lists with code-formatted labels, including continuation
content. Use inline code for identifiers and literals in prose. Use language-tagged
fences for multiline examples, or Python doctest syntax when examples are
intended to run through doctest. Use tables where a compact schema, comparison
or state matrix improves readability. Keep tables and fenced blocks consistently
indented within their enclosing section, with blank lines around block content.

Use source-resolvable API links when the project's generator supports them.
Otherwise use ordinary Markdown links or inline code; do not invent unresolved
references. Verify the supported Markdown dialect in generated documentation.
A docstring containing Markdown remains a Python string, not an executable
example or proof of rendering support. Prefer raw docstrings when mathematical
notation contains backslashes; otherwise escape Python string literals correctly.
Use math delimiters only where the project's documentation renderer supports them.

## Sections

Include only sections that add meaningful information. Use this order for sections that apply.

| Section | Purpose |
| --- | --- |
| Args | Parameter meaning, units, restrictions, and defaults |
| Attributes | Public fields with non-obvious semantics |
| Returns | Result meaning, variants, absence, or ordering |
| Yields | Meaning of each generated value |
| Raises | Caller-visible exceptions and triggering conditions |
| Notes | Guarantees, timing, mutation, mathematical definitions, or compatibility |
| Examples | Minimal representative calls and expected results |
| References | Authoritative specifications or literature |
| See Also | Related public APIs |

Use prose before sections when it communicates the contract more clearly. Do not duplicate types from annotations unless a documentation tool needs them or the annotation does not convey the full meaning.

Document public definitions at their source rather than duplicating docstrings at re-export sites. Generated references should use source signatures and docstrings as the primary input.

## Failure Contracts

Make consequential failures discoverable without reading the implementation.

- In `Raises:`, name each relevant exception type and the condition that causes it.
- Document explicitly supported validation failures, not every incidental exception from a private implementation detail.
- In `Returns:` or `Yields:`, explain expected absence, rejected decisions, undefined results, and partial success when they do not raise.
- In prose or `Notes:`, state atomicity, partial effects, retry safety, reversibility, and resource cleanup when applicable.
- Distinguish caller preconditions from validated errors and implementation invariants. Do not promise an exception for an unsupported use unless that failure behavior is part of the contract.
- Do not present a domain failure as a software error simply because the outcome is undesirable.

## Example

```python
def fraction(part: int, total: int) -> float:
    """Return the fraction of a nonnegative whole represented by `part`.

    Args:
        part: Count between zero and `total`, inclusive.
        total: Positive count of the whole population.

    Returns:
        A floating-point ratio between zero and one, inclusive.

    Raises:
        ValueError: If total is nonpositive or part is outside the valid range.

    Examples:
        >>> fraction(3, 4)
        0.75
    """
    if total <= 0 or not 0 <= part <= total:
        raise ValueError("Expected 0 <= part <= total and total > 0")
    return part / total
```

Use examples that can run with their stated setup. Include imports or fixture setup when needed. Do not make examples the only source of important constraints.

## Reference Documentation

For a public library, expose the actual qualified name and signature, parameter semantics, return contract, applicable errors, and links to related operations. Add mathematical definitions, initialization conventions, information availability, and compatibility notes where relevant.

Use established external references to define behavior when compatibility is intentional. State divergences and verification status instead of implying parity from similar names.

Prefer one canonical behavioral specification when detailed semantics exceed a docstring. Link to it rather than copying lengthy definitions or test traces into source.

## Review Checklist

- Can a caller use the API correctly without reading its implementation?
- Are consequential errors and non-exception outcomes distinguishable?
- Are units, restrictions, and state changes documented when relevant?
- Do examples agree with the signature and contract?
- Does the docstring avoid redundant types and empty sections?
- Are code identifiers, lists, tables, caveats, formulas, examples and links formatted for the supported documentation renderer?
- Can a reader scan the contract without working through unnecessarily dense paragraphs?

## References

- [PEP 257](https://peps.python.org/pep-0257/): Python docstring conventions.
- [Google Python style guide](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings): structured section syntax.
- [Rustdoc writing guide](https://doc.rust-lang.org/rustdoc/how-to-write-documentation.html): Markdown-based API documentation.
- [Rust API documentation guidelines](https://rust-lang.github.io/api-guidelines/documentation.html): explicit failure and behavioral considerations.
- [TradingView Pine Script built-ins](https://www.tradingview.com/pine-script-docs/language/built-ins/): precise reference signatures and argument contracts.
