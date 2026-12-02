# Document Lifecycle

This rule defines how the various documentation layers interrelate. Each layer carries a distinct semantic weight and intended use:

- **Phase** records current engineering work state, scope, checklist status, and handoff position. It is a work-management layer, not a design or specification layer.
- **Notes** capture exploratory thinking, provisional analysis, and hypotheses. They carry no binding force and may change or be discarded freely; they are explicitly non-normative.
- **Design** records decisions that must remain stable and defines the intended boundaries, responsibilities, and invariants of a feature or subsystem.
- **Spec** elaborates the behavior that the implementation must satisfy; it references rules, examples, and testable properties.
- **Journal** records design considerations and rationale: the problem, alternatives, reasons for a decision, and tradeoffs. It does not alter behavior.

## Lifecycle Model

Promotion follows the sequence **notes → design → spec**:

- an idea may start in notes
- mature into a design statement
- and finally be codified as a spec

At each hand-off the material should be reviewed for completeness, clarity,
and alignment with upstream rules.

`Phase` is not part of the promotion chain.
It exists in parallel as the current execution ledger for engineering work.

`Journal` is also outside the promotion chain.
It preserves the reasoning behind a design, but does not define behavior by itself.

## Layer Semantics

### Phase

- answers "where are we now?" and "what is next?"
- may record open / in-progress / closed status
- may hold checklists, handoff references, and current work boundaries
- must remain thin
- must not become a design note, reasoning log, or speculative proposal

### Notes

- exploratory only
- non-normative
- may be discarded or replaced freely

### Design

- stable design intent
- responsibilities, invariants, and boundaries
- not a work log

### Spec

- authoritative behavior contract
- implementation-facing requirements and testable properties

### Journal

- design records only: problems, alternatives considered, decision premises,
  reasons for the selected design, rejected alternatives, and tradeoffs
- may be dated to preserve the evolution of design reasoning
- may reference the related design, note, or specification without duplicating it
- MUST NOT contain work logs, implementation chronology, command output,
  test/review reports, execution evidence, status reports, or operational handoffs
- must not introduce new normative behavior on its own

## Placement Rule

- Put current work tracking, phase status, and resumability information in `docs/phase`
- Put exploratory thinking and provisional analysis in `docs/notes`
- Put stable design intent in `docs/design`
- Put authoritative behavior contracts in `docs/spec`
- Put design considerations and rationale in `docs/journal`; all non-design uses
  of this directory are prohibited
- Put retained logs and execution records in `~/backup/work.d/YYYY/MM/DD/<project>/<target>/`,
  following the convention below

## Local Log and Execution Record Convention

The retained local destination for logs is
`~/backup/work.d/YYYY/MM/DD/<project>/<target>/`.
Resolve the date from the workstation's local calendar date when recording the
material. Both `<project>` and `<target>` are required: use the project name and
the actual phase, task, or work target respectively. Additional subdirectories
MAY separate records within that target.

This convention covers work logs, source-change chronology, command logs,
stdout/stderr, test and review reports, diagnostic dumps, and execution evidence.
These records MUST remain outside Git-managed documentation and MUST NOT be
saved, appended, or embedded in `docs/journal`, including as summaries of a run.
Renaming an execution report as a design record does not change its role.

Tool-owned records MUST retain the paths required by execution, continuation,
or retained Session and evidence references. Preserve those bindings after
completion for as long as the references are needed. Inspection copies can be
kept under the dated backup directory. This placement rule does not authorize
moving or deleting referenced Session, Journal, or Evidence data, or changing
product runtime storage.

Current work status and resumability belong in the existing Phase or workflow
records. Those records MAY refer to the local log location; they do not become
copies of the execution reports.

The restriction on non-design use does not prohibit reading or writing genuine
design records in `docs/journal`. It also does not authorize deleting existing
design history or rewriting Git history as an automatic cleanup.

## Interpretation Rule

Because notes are exploratory, they remain unbounded and do not impose
requirements on implementation.

Because phase documents are operational ledgers, they do not become design or
spec authority merely by being current.

Because journal entries record design reasoning, they do not impose new
requirements unless the same content is promoted into design or spec.

No portion of this rule describes executable code or implementation-level
steps; it only governs documentation placement and expectations.
