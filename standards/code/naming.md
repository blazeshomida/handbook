# Naming Standard

## Purpose

Use names to communicate domain meaning, grammatical role, and caller-visible behavior.

This standard owns language-independent naming decisions. Language-specific casing and syntax belong to the applicable code standard. Project glossaries own domain definitions; [code documentation](documentation.md) owns the details that a name cannot express.

## Vocabulary

- Prefer established terminology from the relevant domain, standards, literature, and widely used libraries.
- Use the same term for the same meaning within a context. Distinguish meanings that differ in units, scope, ownership, timing, or behavior.
- Match established external APIs when compatibility is intentional. Document meaningful differences instead of borrowing a name that implies unsupported behavior.
- Prefer a concise name when the surrounding namespace or type supplies context. Qualify it when several meanings are plausible.
- Avoid vague suffixes such as `Manager`, `Handler`, `Helper`, and `Util` unless they identify a specific responsibility.
- Use conventional mathematical names and notation where readers expect them; explain unfamiliar symbols rather than replacing recognizable formulas with verbose names.

## Grammatical Roles

| Role | Naming form | Examples |
| --- | --- | --- |
| Entity or value | Noun or noun phrase | Account, Price, Order |
| Collection | Plural or collective noun | orders, Ledger |
| Operation | Verb or verb phrase | submit, settle, read_file |
| Measurement or mathematical function | Established noun or symbol | mean, variance, drawdown |
| Predicate | Question or condition | is_empty, has_access, can_withdraw |
| Event | Completed occurrence | OrderFilled, PaymentSettled |
| Status | Condition or participle | ACTIVE, FILLED, EXPIRED |
| Performing component | Agent noun when useful | Parser, Estimator, Solver |

These are semantic defaults, not a requirement to create a class for each role or force every callable to begin with a verb. Use the spelling and casing of the target language.

Distinguish intent, occurrence, and condition. Requesting an operation does not establish that it succeeded. A rejected request and a completed event have different meanings.

## Operation Vocabulary

Prefer established verbs when their contracts match.

| Verb | Expected meaning |
| --- | --- |
| get | Retrieve an existing value; document absence |
| find | Search for a matching value; document absence |
| parse | Interpret a representation according to a format |
| validate | Check correctness against a contract |
| resolve | Determine an applicable value or definition from context |
| calculate | Compute a quantity |
| estimate | Infer a quantity under stated assumptions |
| assess | Determine satisfaction of criteria |
| select | Choose among alternatives |
| record | Preserve an observation or occurrence |
| apply | Carry out an effect or transition |
| reconcile | Compare and establish agreement between records |

Do not imply that an assessment authorizes an action or that a recorded observation changes the underlying system.

Make mutation, I/O, expense, and failure expectations clear through the API and its documentation. Prefer familiar collection and conversion conventions from the target language. For example, distinguish an inexpensive view from a materialized conversion when it matters; do not mechanically import Rust ownership conventions into other languages.

## Qualifiers

Use qualifiers to distinguish real semantic differences, not to compensate for missing domain boundaries.

- Identify the unit or basis when the name or type would otherwise be ambiguous.
- Distinguish occurrence, availability, observation, recording, and effective time when these differ.
- Distinguish actual, estimated, hypothetical, and reconciled values where relevant.
- Use positive predicate names when practical. Do not use an eligibility predicate to imply an action was accepted.
- Use singular names for individual values and plural or collective names for collections.

## Review Checklist

- Does the name express the concept rather than an implementation detail?
- Is the terminology established or defined in the project's vocabulary?
- Do similar names imply similar behavior?
- Can the reader distinguish an action, event, state, and measurement?
- Are scope, units, timing, ownership, and side effects clear where consequential?
- Is the name idiomatic in the target language?

## References

- [Rust API naming guidelines](https://rust-lang.github.io/api-guidelines/naming.html): predictable operation and conversion terminology.
- [Rust standard library](https://doc.rust-lang.org/std/): established collection and accessor conventions.
- [PEP 8 naming conventions](https://peps.python.org/pep-0008/#naming-conventions): Python-specific spelling and casing.
