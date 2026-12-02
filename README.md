# AI Directive

This repository defines the **authoritative AI directive** used across projects.

It provides a structured contract that governs how different AI runtimes
(interactive and execution-oriented) must behave when working with a project.

For a concise public orientation to developing with this contract, see the
[public development guide](public/ai-development-guide.md). The guide is a
descriptive projection; the shared rules remain authoritative in `core/` and
the selected runtime profile.

This repository is typically mounted into a project as a Git submodule at:

    ai/directive

and treated as an external, versioned contract.

## Technical Writing

[Technical Writing Rules](core/technical-writing.md) defines the shared authoring
rules for technical guides, specifications, designs, references, procedures,
articles, Content Cores and technical summaries/scripts. It covers explanation
structure, logic-tree relationships, prose, evidence and figures/tables/lists.
Project rules supply site-specific glossary, language and publication conventions.
[Technical Document Structure Templates](core/technical-writing-templates.md)
provides named structures for explanatory documents: Background First
(背景導入型, `background-first`), Definition First
(定義・課題対応型, `definition-first`), Concept to Realization
(概念・実現解説型, `concept-to-realization`), and Comparison and Selection
(比較・選択型, `comparison-and-selection`). The fourth template compares alternatives
under shared conditions and explains which fits which circumstances. Select a
structure by its Japanese name, English name or ID while applying the shared
writing rules.
[Section Explanation Patterns](core/technical-writing-patterns.md) provides nine
named patterns for sections and subsections. Verification and Evaluation
(検証・評価型, `verification-and-evaluation`) connects evaluation criteria and evidence
to a bounded judgment. The catalog explains how it differs from Procedure
(実施方法型, `procedure`) and Worked Example (具体例型, `worked-example`).
[SmartDox Authoring Rules](core/smartdox-authoring.md) supplies Dox syntax rules.

## Project Setup

Use the setup guide when adopting this directive in a project:

    ai/directive/samples/setup.md

Minimal setup:

```sh
git submodule add https://github.com/asami/ai-directive.git ai/directive
ln -s ai/directive/core/AGENT.md .
ln -s ai/directive/core/RULE.md .
```

The `ai/directive` directory holds the shared directive. The project root
`AGENT.md` and `RULE.md` should be symbolic links to the authoritative core
documents so AI runtimes can find the rules from the project root.

For project README and docs-layer README templates, follow
`samples/setup.md`.

## Updating the Directive

`ai-directive` changes must be made in this repository, then consumed by
projects by updating their `ai/directive` submodule pointer.

Do not edit files under a consuming project's `ai/directive` submodule working
tree as a way to update the directive. Such edits create project-local
submodule dirtiness and do not update the authoritative contract.

The normal flow is:

1. Change this `ai-directive` repository.
2. Commit and publish the directive update.
3. Update each consuming project's `ai/directive` submodule pointer to the new
   directive commit.
4. Commit that pointer update in the consuming project.

## Structure

```
ai-directive/
├─ core/               # Mandatory core rules (apply to all AI runtimes)
├─ chatgpt-desktop/    # Profile for interactive ChatGPT Desktop usage
├─ codex/              # Profile for Codex execution-only usage
└─ samples/            # Non-authoritative examples and templates
```

### core/

The **core** directory defines rules that apply to **all AI runtimes**.

- Authority and priority model
- Fundamental MUST / MUST NOT constraints
- Output and execution discipline
- Scope and interpretation boundaries

All other profiles build on top of these rules.
Core rules are always applied first.

### chatgpt-desktop/

The **chatgpt-desktop** profile defines behavior for an
**interactive, conversational AI**.

- Design, analysis, and documentation support
- Human-in-the-loop collaboration
- No direct execution or file modification
- Clarification and option presentation are allowed and encouraged

This profile is intended for use with ChatGPT Desktop–style workflows.

### codex/

The **codex** profile defines behavior for an
**non-interactive execution AI**.

- Instruction-driven operation
- File modification and command execution
- One instruction per run
- No inference beyond explicit directives
- Stop on ambiguity or unsafe conditions

This profile is intended for Codex-style execution workflows only.

### samples/

The **samples** directory contains **NON-AUTHORITATIVE** material.

- Example files
- Templates
- Reference directory layouts

Files under `samples/` are provided **for human reference only**.

AI MUST NOT:
- Treat samples as active rules
- Enforce or infer behavior from samples
- Use samples as overrides or extensions

## Priority Model

When applied within a project, rules are interpreted in the following order:

1. core/
2. Selected profile (chatgpt-desktop or codex)
3. Project-specific rules (outside this repository)

Project rules may add constraints but MUST NOT contradict this directive
unless an explicit exception is documented.

## Versioning

This repository is expected to be:
- Versioned via Git tags
- Updated explicitly by consuming projects
- Update history retained in Git; record design rationale in project journals
  only when it adds a design consideration

Documentation placement follows [Document Lifecycle](core/document-lifecycle.md):
`docs/journal/` holds design records only. Logs, test/review reports, execution
evidence, and work records use `~/backup/work.d/YYYY/MM/DD/<project>/<target>/` outside Git.

## Summary

This repository is not documentation.
It is a **contract**.

Projects adopt it.
AI runtimes obey it.
