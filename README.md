# ai-dev-guide

Personal experience: rules, practices and tips for AI-assisted development.

---

# Rules

- [1. Two Git users: personal and AI](#1-two-git-users-personal-and-ai)
- [2. Plan complex tasks; keep commits and PRs small](#2-plan-complex-tasks-keep-commits-and-prs-small)
- [3. Prefer statically typed languages](#3-prefer-statically-typed-languages)
- [4. Use an ORM; avoid raw SQL when possible](#4-use-an-orm-avoid-raw-sql-when-possible)
- [5. Set up CI/CD from day one](#5-set-up-cicd-from-day-one-tests-and-coverage)
- [6. Automated code review](#6-automated-code-review-eg-github--claude-solid-gof-simplicity)
- [7. Provide examples of good practices](#7-provide-examples-of-good-practices)
- [8. Keep necessary docs in context](#8-keep-necessary-docs-in-context)
- [9. Use AI for prototypes and unknown tech](#9-use-ai-for-prototypes-and-unknown-tech-then-plan-a-rewrite)
- [10. Derive types instead of duplicating](#10-derive-types-instead-of-duplicating-lean-on-the-compiler)
- [11. Large changes: small steps, frequent commits](#11-large-changes-small-steps-frequent-commits-squash-later)
- [12. Instructions for AI](#12-instructions-for-ai-dont-break-anything-stay-on-the-branch-topic)
- [13. Keep tests light; design DI for testability](#13-keep-tests-light-design-di-for-testability)
- [14. Strict linter and types](#14-strict-linter-and-types-fix-the-cause-dont-bypass)
- [15. Know Git well](#15-know-git-well)

## 1. Two Git users: personal and AI

- **Personal user** — your usual `user.name` / `user.email` for commits where you made most of the changes.
- **AI user** — a separate `user.name` / `user.email` for commits where AI made most of the changes.

Commit as the AI user if you don't fully understand the diff or most of the changes came from AI; otherwise commit as yourself. That way the history clearly shows what came from a human vs AI.

**Why:** Distinguish human vs AI edits, including for pre-commit checks.

### Scenario: files off-limits to AI commits

You can add a marker at the top of a file (e.g. a comment) meaning "no AI commits in this file". Pre-commit checks: if the commit touches such files and the commit author is the AI user, the commit is blocked.

**Example marker at the top of a file:**

```
// AI_COMMIT_FORBIDDEN — commits from AI user in this file are not allowed
```

Pre-commit: when `git config user.email` equals the AI user email and any staged file contains this marker — exit 1.

## 2. Plan complex tasks; keep commits and PRs small

If the task is non-trivial, plan before coding — use **expensive / capable AI models** for planning: scratch space (e.g. `.temp/plan.md`), outline options, block diagrams, solution sketches, compare approaches. Then pick the **simplest** option and implement it step by step using **simpler / cheaper models** (or yourself). The goal is not to lose understanding.

**Size limits:** Per commit — no more than ~500 lines added or changed. Per PR — small enough that a colleague can review without a headache. Beyond that you lose control: review quality drops, rollback is painful, and the mental model slips. Split the work into smaller commits and PRs.

## 3. Prefer statically typed languages

Avoid dynamically typed languages (e.g. JavaScript, Python) when you have a choice. Use statically typed languages (TypeScript, Go, Rust, Java, C#, etc.) so the compiler and tooling catch more errors before runtime.

## 4. Use an ORM; avoid raw SQL when possible

Use an ORM for database access. Prefer ORM APIs over raw queries — you get type safety, less SQL injection surface, and easier refactors. Resort to raw queries only when the ORM cannot express the operation or performance requires it.

## 5. Set up CI/CD from day one: tests and coverage

Configure CI/CD as early as possible so every push/PR runs tests and (where feasible) enforces coverage. Tests are the main safety net: they catch regressions, document behaviour, and give confidence when changing code. Without them, refactors and AI-generated changes are much riskier.

## 6. Automated code review (e.g. GitHub + Claude): SOLID, GoF, simplicity

When you can afford it, set up automated code review (e.g. GitHub with Claude) and give it clear instructions on how code should look.

**Review criteria:**

- **SOLID** — check that code respects Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion.
- **GoF (Gang of Four)** — use classic design patterns where they fit; avoid misusing or over-applying them.
- **Prefer simple over clever** — favour straightforward solutions over complex or "smart" ones. Simple code is easier to review, test, and change.
- **Pure or easily testable methods** — where possible, keep methods pure (same input → same output, no hidden state/side effects) or at least easy to unit test. Inject dependencies; avoid hard-coded globals and heavy side effects inside logic.
- **Readable and maintainable** — each method should be understandable by a human and maintainable long term. If a human can't quickly grasp what it does, simplify or split it.

## 7. Provide examples of good practices

Keep reference examples of what "good" looks like in your repo or docs: sample modules, services, tests, or PRs that follow your rules (SOLID, simple methods, testability, naming). When you ask AI or teammates to match the bar, point to these examples so there is a clear target to aim for.

## 8. Keep necessary docs in context

Put everything the AI (and you) need into context:

- **Project documentation** — architecture, conventions, README, ADRs, API contracts. Attach or link the relevant docs when starting a task or onboarding.
- **Third-party and integration docs** — for every external service or library you integrate (payments, auth, queues, APIs), provide or reference the official docs (or your internal integration notes). That reduces wrong assumptions and outdated usage.

## 9. Use AI for prototypes and unknown tech; then plan a rewrite

**When to use AI:** Prototypes, spikes, or when you're dealing with an unfamiliar technology. Use AI to get something working and to learn how it works.

**After you understand it:** Add a backlog item: "Rewrite this — AI output is verbose and adds unnecessary code." AI tends to over-explain and add extra layers. Once you've learned the approach, plan to replace it with minimal, essential code.

**Refactor only when it matters:** Do the rewrite and leave only the minimal necessary code only if that code is important (production path, long-term maintenance). Throwaway or one-off scripts can stay as-is.

## 10. Derive types instead of duplicating; lean on the compiler

Use types and interfaces correctly: prefer **deriving** new types from existing ones with `Omit`, `Partial`, `Pick`, `Exclude`, `Extract`, etc., instead of defining new interfaces from scratch. Duplicate definitions drift over time and get out of sync; derived types stay aligned automatically.

AI often gets types wrong or invents parallel shapes. If you build a type layer from a single source of truth (entities, DTOs, API contracts) and derive the rest, the compiler catches mismatches. Let the type system do the work.

## 11. Large changes: small steps, frequent commits, squash later

For big refactors or feature work, split into small steps and commit after each step. You get a clear history, easy rollback, and simpler code review. Before merging (e.g. into main), squash the branch into fewer commits if you want a cleaner history.

## 12. Instructions for AI: don't break anything; stay on the branch topic

Tell the AI (in project rules or per-task instructions):

- **Do not break existing behaviour** — changes must not break current functionality or tests. If something must change in a breaking way, that's an explicit decision, not a side effect.
- **Work only on the current branch scope** — do not change unrelated code, "improve" other areas, or refactor outside the task. Stick to the topic of the branch or ticket.

## 13. Keep tests light; design DI for testability

**Tests:** Avoid bootstrapping the whole application just to run a single test (e.g. only to get to arrange before act). Keep test setup minimal: unit tests should depend on as little as possible; use mocks and small fixtures. If you need the full app, that's an integration/e2e test — use those sparingly and keep the majority of tests fast and isolated.

**DI (Dependency Injection):** Design so the app is easy to test. Prefer injecting **abstractions** (interfaces, abstract classes) rather than concrete implementations. Then in tests you can substitute mocks or stubs without starting the real services. In typed languages, dependency-on-interface plus a small number of well-chosen generic boundaries (e.g. `Repository<T>`) keeps both production and test code clear; the main idea is "depend on abstractions, swap in tests," not "use generics everywhere."

## 14. Strict linter and types; fix the cause, don't bypass

Configure the linter (and type checker) strictly — don't relax rules "so the code compiles." If AI (or you) keeps hitting type or lint errors and can't fix them quickly, **don't work around them**: no `any`, no `@ts-ignore`, no disabling the rule for that line. Spend the time to fix the underlying issue: wrong types, missing abstractions, or actual design problems. Bypasses accumulate and hide real bugs; fixing the root cause keeps the codebase honest and easier to change later.

## 15. Know Git well

Get solid with Git: fix bad commits (amend, rebase -i), resolve merge conflicts, revert or cherry-pick when needed, and keep your branch in sync with others without overwriting their work. If you don't, you'll either break history, lose changes, or mess up someone else's code. Invest time in learning Git properly — it pays off in every team and every PR.
