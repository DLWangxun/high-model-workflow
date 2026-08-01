---
name: high-model-workflow
description: "Orchestrate a software change from one-question-at-a-time clarification through OpenSpec planning, optional deep-module design, user-confirmed TDD seams, GPT-5.6 Sol implementation, verification, two-axis review, approval-gated commit, and OpenSpec archival. Use when a requirement must be delivered with OpenSpec as the sole formal source of truth and with explicit human gates before specification, coding, and finalization."
---

# High Model Workflow

Drive one change through a guarded state machine. Keep OpenSpec as the only formal requirements source, use Matt Pocock skills for their focused disciplines, and reserve implementation for one GPT-5.6 Sol child agent.

## Preserve these invariants

- Treat the active OpenSpec change root, normally `openspec/changes/<change>/`, as the sole formal source for requirements, design, tasks, and acceptance criteria after it exists.
- Use `CONTEXT.md` only for shared business terminology. Never put feature requirements in it. Respect `CONTEXT-MAP.md` and multiple domain contexts when present.
- Create an ADR only when a decision is simultaneously hard to reverse, surprising in outcome, and subject to a real tradeoff. Keep all other design conclusions in the OpenSpec design artifact.
- Use a handoff only as optional, temporary context transport across windows, primary agents, or lost context. Store it in the operating system temporary directory. Never make it a requirements source.
- Never create `requirements.md`, a standalone spec, or another parallel requirements artifact. Never use Matt's `to-spec`.
- Never silently skip a dependency, user gate, failed check, specification conflict, or unavailable model.
- Never let an implementation agent change requirements, broaden scope, commit, push, or archive.

## Follow and recover the state machine

Use exactly this progression:

`environment-check → grilling → requirements-confirmed → openspec-created → design-confirmed → test-seams-confirmed → implementing → verifying → awaiting-approval → archived`

Derive the current state from durable artifacts and explicit user confirmations; do not trust a remembered label alone.

- Before an OpenSpec change exists, recover from the current conversation, domain `CONTEXT.md` files, relevant ADRs, and only if necessary a temporary handoff.
- After an OpenSpec change exists, recover requirements and task state from the change root reported by OpenSpec. Do not overwrite confirmed OpenSpec content from chat memory.
- Treat new user input as either a revision to the active change or a separate change. Investigate and ask one decision question if the choice is not inferable.
- Treat `design-confirmed` as an orchestration decision that the OpenSpec design is sufficient and coherent. It is not an extra mandatory user gate; ask the user only when a real design decision belongs to them.

## 1. Check the environment

1. Confirm that the current directory is the intended target project. Inspect repository roots, project markers, configuration, and the user's request. If it is ambiguous, stop and ask one question with a recommended answer before writing anything.
2. Detect capabilities by skill name and frontmatter, not by machine-specific paths. Use the active skill catalog when possible; otherwise ask the installed skill manager for its resolved files and read the selected `SKILL.md` completely before following it. This fallback is required for user-invoked skills that are intentionally absent from automatic model invocation. Require these Matt skills:
   - `grill-with-docs`
   - `handoff`
   - `codebase-design`
   - `implement`
   - `tdd`
   - `code-review`
3. Also require the transitive skills used by `grill-with-docs`: `grilling` and `domain-modeling`.
4. Detect the OpenSpec CLI and inspect its help/version. Detect project-generated OpenSpec skills dynamically by their frontmatter capabilities, including explore, propose, apply/update, and archive. Resolve them from the target project's OpenSpec/Codex configuration, read each selected skill completely before use, and follow it directly when a newly generated skill is not yet present in the active catalog. Do not assume generated names or a fixed installation location.

### Bootstrap missing dependencies automatically

Perform bootstrap during the first workflow invocation; copying a skill cannot itself run an installer.

- If OpenSpec is missing, announce the install, find an available Node package manager, and install the current `@fission-ai/openspec` CLI globally. Re-run the version/help check. If Node tooling or installation permission is unavailable, stop with the failed command, reason, and a concrete manual installation command.
- If Matt skills are missing, announce the install and use the available skills manager. If needed, run the current `skills` CLI through `npx`. Search the registry for each missing capability, dynamically resolve the package whose published owner/metadata identifies Matt Pocock, and install only the missing skills globally for Codex without overwriting existing skill directories. Include the two transitive skills above. Never embed a repository URL or guess among ambiguous sources.
- After any install, re-scan names and frontmatter. If a skill is not callable through the active catalog but its manager resolves a readable `SKILL.md`, load and follow that file directly. Stop with a restart or repair instruction only when the required skill cannot be resolved or read; do not invent substitute behavior.
- Preserve valid existing installations. If an existing dependency is incompatible or malformed, inspect it, report the mismatch, and use its manager's safe update operation only when that operation preserves user-owned changes. Otherwise stop with recovery instructions.

If the target project is not initialized for OpenSpec, run `openspec init --tools codex` in that project during this stage. Re-scan and completely read the generated OpenSpec skills needed for this run. Continue through their documented capabilities even if catalog refresh requires a later restart; stop only on initialization, discovery, or read failure.

Discover the project's typecheck, focused-test, and full-test commands from project files, task runners, CI configuration, and local instructions. Do not assume a language, package manager, or test framework. Record unresolved commands as blockers before implementation.

## 2. Clarify with `grill-with-docs`

Invoke `$grill-with-docs`; let it use `$grilling` and `$domain-modeling`.

- Ask exactly one user question per turn and include a recommended answer.
- Investigate facts available in code, configuration, history, or project files instead of asking the user.
- Leave product choices, tradeoffs, and other decisions to the user.
- Maintain domain terminology in the appropriate `CONTEXT.md` as understanding develops. Let `$domain-modeling` create it only when needed and respect `CONTEXT-MAP.md`.
- Apply all three ADR criteria before creating an ADR. Never record concrete feature requirements in domain context or ADRs.
- Continue until the user explicitly confirms that shared understanding has been reached.

This confirmation is mandatory. Before it, remain in `grilling` and create no OpenSpec change. After it, enter the OpenSpec stage automatically; never ask the user to say “run OpenSpec.”

## 3. Create and freeze the sole formal specification

Stay in the same primary agent and context when possible. Summarize the confirmed conversation directly, cite domain context and relevant ADR paths, then invoke the dynamically discovered OpenSpec explore and propose capabilities automatically.

Use `$handoff` only when switching windows, primary agents, or context is necessary:

- Save the handoff in the operating system temporary directory.
- Carry only confirmed conclusions not already stored elsewhere.
- Cite `CONTEXT.md`, ADR, or OpenSpec paths instead of copying their contents.
- Stop treating the handoff as a requirements input as soon as OpenSpec artifacts exist.

Resolve artifact names and paths from OpenSpec status/instructions rather than assuming a schema. For the normal spec-driven schema, ensure proposal, specs, design, and tasks are complete. Make requirements and acceptance criteria observable and keep implementation choices in design.

Establish the specification freeze:

1. Compare every confirmed requirement and decision with the OpenSpec artifacts.
2. Check contradictions, omissions, scope additions, acceptance criteria, design consistency, and task coverage.
3. Correct the OpenSpec artifacts before implementation when they conflict with the confirmed understanding.
4. Run the current CLI's strict change validation and artifact-status checks. Treat this as OpenSpec verification even if the installed CLI calls the command `validate` rather than `verify`.
5. Freeze scope when coverage is complete. From this point, require an explicit change revision for any requirement change; never let implementation mutate it informally.

Do not add another confirmation gate here. Ask the user only when reconciliation exposes a new decision.

## 4. Judge whether deep-module design is needed

Invoke `$codebase-design` when any of these conditions holds:

- One business behavior is scattered across multiple entry points.
- Callers must coordinate several internal steps.
- A module interface is complex.
- The change involves complex transactions, external dependencies, or multiple adapters.
- The requirement would otherwise cause repeated edits in many places.

Keep an existing cohesive interface stable and change its implementation. If logic is scattered, first gather the business goal behind an appropriate module interface. Do not force abstraction onto simple CRUD or one-off logic.

Write every material design conclusion back to the active OpenSpec design artifact using its current instructions. Create no parallel design document. Revalidate coherence and advance to `design-confirmed` when the design is sufficient.

## 5. Confirm the TDD test seams

Before writing any test or implementation code, present:

1. The public interfaces to test.
2. Key behavior scenarios and their OpenSpec acceptance criteria.
3. Private methods, internal collaborators, and implementation details that will not be tested directly.

Ask one confirmation question and include the recommended answer. This is a mandatory user gate. Do not write tests, implementation code, or spawn the implementation agent until the user explicitly confirms the seams.

Record the confirmed test package for delegation without creating a new requirements document. If it changes requirements, revise and re-freeze OpenSpec first.

## 6. Delegate implementation to GPT-5.6 Sol

After seam confirmation, capture a review baseline and the complete pre-existing worktree state. Then explicitly create one child agent with model `gpt-5.6-sol` and high-or-greater reasoning suited to the implementation complexity.

- Stop and report if that exact model is unavailable. Never silently downgrade.
- Permit only one code-writing agent in a shared workspace. Do not write code concurrently from the primary agent.
- Use isolated worktrees for genuinely independent parallel work; otherwise keep implementation serial.

Give Sol a complete work package containing:

- The OpenSpec-reported change root and the tasks to complete.
- The confirmed public test interfaces and behavior scenarios.
- The acceptance criteria.
- Allowed and forbidden modification scopes.
- Discovered typecheck, focused-test, and full-test commands.
- Applicable domain `CONTEXT.md` and ADR paths.
- The captured baseline and existing unrelated worktree changes to preserve.
- An instruction to stop and return to the primary agent on any specification conflict.

Require Sol to invoke `$implement` and `$tdd`, with these controlling instructions:

1. Work in vertical slices: one failing public-interface test, the minimum implementation to pass, then the next behavior.
2. Never batch all tests before implementation.
3. Never test private methods or internal collaborators directly.
4. Add no speculative behavior outside OpenSpec.
5. Run typechecking and the relevant focused test regularly, then the full suite once at the end.
6. Update OpenSpec task checkboxes only for work actually completed, without changing requirements.
7. Do not commit or push. This rule overrides any default commit instruction in `$implement`.

## 7. Verify and review from the primary agent

After Sol returns, enter `verifying` and run all of the following:

1. Run OpenSpec status plus the installed CLI's strict change validation.
2. Run the discovered typecheck command, focused tests where useful, and the full test command.
3. Invoke `$code-review` with the active OpenSpec change explicitly supplied as the Spec source and with the captured baseline as the fixed point.
4. Review both Standards and Spec axes separately. Check completed tasks, public-interface coverage, implementation-coupled tests, unrelated changes, and specification drift.

Include committed, staged, unstaged, and untracked implementation changes in review scope. If the installed `$code-review` supports only committed `HEAD` ranges, retain its two-axis method but supply a captured combined baseline-to-worktree diff to its reviewers. Never create a temporary commit merely to satisfy review tooling.

On failure:

1. Send only concrete findings back to the same Sol agent.
2. Instruct Sol to fix only those findings and preserve the frozen specification.
3. Re-run relevant tests, typecheck, OpenSpec verification, the full suite when affected, and `$code-review`.
4. Repeat until all checks pass or a real user decision blocks progress.

Do not repair code from the primary agent while Sol owns implementation.

## 8. Report, then wait before commit and archive

When verification passes, enter `awaiting-approval` and report:

- Completed OpenSpec tasks.
- Main code changes.
- Focused and full test results.
- Typecheck result.
- OpenSpec verification result.
- Separate Standards and Spec review results.
- Remaining risks.
- The exact commit and archive operations proposed.

Ask one final approval question with a recommended answer. Do not commit, push, sync, or archive before explicit user approval.

After approval, perform only the approved operations. Commit intentionally, never push unless separately requested, then invoke the dynamically discovered OpenSpec archive capability for the selected change. Do not use non-interactive archive confirmation to bypass the workflow's user gate. Verify the archive result and enter `archived`.

If the user approves only part of the proposal, perform only that part and report the resulting state.
