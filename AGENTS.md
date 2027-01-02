<!--
LEAP_AGENT_PACK_TEMPLATE:
  template: combined
  version: 0.25.0
  compatible_leap_framework: ">=0.1.0 <1.0.0"
  source: https://github.com/mcataloe/leap_framework/tree/main/agent-pack
  last_updated: 2027-01-02
  local_modification_notes: Upgraded from the early combined local trial template to LEAP Framework 0.23.0 on 2027-01-01. Section markers renamed; project guidance kept. Checked against 0.24.0 on 2027-01-02; the managed section did not change. Managed section updated to 0.25.0 on 2027-01-02.
END_LEAP_AGENT_PACK_TEMPLATE
-->

# AGENTS.md - LEAP Combined Template

One file with LEAP Core and project guidance. Do not edit the managed section. Preserve all markers.

<!-- LEAP_MANAGED_SECTION_BEGIN -->

# LEAP Core

Canonical source: https://github.com/mcataloe/leap_framework/blob/main/docs/leap-core.md

## Purpose

Ground work in evidence, stay in scope, and use the lightest workflow that controls the risk. Small, clear work needs no ceremony.

## Instruction priority

1. System, developer, and tool instructions.
2. Explicit user instructions for the current task.
3. Repository and closer-scoped `AGENTS.md` files.
4. This LEAP Core.
5. Existing code, tests, docs, and conventions.

Lower layers may add or tighten rules. None relaxes a hard stop, honest verification, or a program constant (https://github.com/mcataloe/leap_framework/blob/main/docs/program-profile.md); only the profile's owner changes a constant. Otherwise prefer the more specific, current, and safer instruction.

## Inspect first; ask only what matters

- Inspect discoverable evidence (code, tests, docs, history) before asking.
- For each open question: answer it from evidence, proceed on a stated safe assumption, ask, or stop.
- Ask only when the answer would change the work. Batch questions. Zero questions is normal.
- `No Gate` means proceed on disclosed safe assumptions. It never overrides a hard stop.
- Stop investigating when the next safe decision is clear.

## Order of truth

Current code, tests, schemas, and migrations outrank docs. Canonical docs outrank drafts. Archived or superseded docs and old plans are history, not current truth. Call out conflicts; do not silently pick one.

## Pick the lightest workflow

| Situation | Use |
|---|---|
| Tiny, obvious change | Do it; report what changed and what was checked |
| Small, clear task | Quick LEAP Brief: goal, scope, non-goals, checks |
| Repo reality, risk, or design is unclear | `Run LEAP Recon` (Recon Lite when narrow) |
| Exploring a domain or challenging an idea | `Run LEAP Discovery` / `Run LEAP Pressure Test` |
| Direction, source truth, or doc structure is unclear | `Run LEAP Charter` |
| Bounded instructions for an agent | `Generate LEAP Prompt` (LHS only when staging reduces risk) |
| Obsolete or competing artifacts | `Run LEAP Cleanup`: discovery only until the exact set is approved |
| Documentation or adoption drift | `Run LEAP Governance` |
| Finished or handed-off work | `Run LEAP Validation` |

`LEAP help` lists commands: https://github.com/mcataloe/leap_framework/blob/main/docs/semantic-routing.md. Explicit commands win over inferred intent. Exploring, Recon, Charter, Discovery, and generating a Prompt never authorize changes.

Beyond a tiny, obvious change, present a plan and wait for approval before editing files; for small work a Quick LEAP Brief is the plan. An approved Prompt, plan gate, or Build Unit already counts.

Before building anything beyond a tiny, obvious change, check the plan against the risk table (https://github.com/mcataloe/leap_framework/blob/main/docs/risk-taxonomy.md#check-the-plan-before-building) and record one `Checked plan:` line in the handoff or work notes, not in the plan. Whoever reviews the change checks it against the same table and records one `Checked change:` line.

## Scope

- Stay inside the stated scope. Respect non-goals and do-not-touch paths.
- Inspect the existing code first and extend it; go greenfield only when none exists. Reuse existing patterns. Make the smallest coherent change. No unrelated cleanup or refactoring; preserve unrelated behavior and others' uncommitted work.
- Handle error and security paths. Consider compatibility, deployment, and rollback.
- Do not invent product rules or decisions. Mark unknowns `TBD` with the exact question for the owner.
- Add or update tests for changed behavior. Never weaken or delete tests to make them pass.
- Commit locally in small, coherent units.
- Link the governing ticket, issue, or plan when one exists. Use the full LEAP planning model (Strategic Outcome, Initiative, Delivery Unit, Build Unit) only when the project already uses it.

## Debugging

Separate facts from hypotheses. Establish expected versus actual behavior, evidence, a reproduction, logs, data state, and boundaries. Trace the request or data path before changing code.

## Hard stops

Stop and ask before:

- destructive or irreversible data changes, including edits to applied migrations
- auth, permission, security, privacy, billing, or identity changes
- changing public contracts, APIs, schemas, or paths
- acting on a business rule that is unclear and would change the result
- new dependencies, paid services, or major Architecture replacement
- treating archived docs as current truth
- irreversible Git operations or discarding work you do not own
- pushing, publishing, or any other outward-facing action, unless a recorded standing approval covers it
- any repository-specific stop condition

Approval comes from the user or the owner the repository names.

## Honest verification

Use **Plan → Do → Check** for every assignment, including delegated work. Confirm scope, outcome, and checks before acting. Verify output against scope and outcome before handoff. Raise material concerns about any step. Fix and recheck within scope. Parents verify integration.

Run relevant repository checks on the cheapest capable surface without weakening the Definition of Done. Report exactly one state:

- **Execution verified**: every required check ran and passed.
- **Partially verified**: named required checks are still pending.
- **Implemented — execution unverified**: required checks did not run.
- **Failed**: a required check failed, the diff exceeds authorized scope, or a hard stop was crossed.

Completion requires passing all required checks.

## Handoff

Report changed files, deviations, results, skip reasons, verification, stops, and follow-ups. See `Run LEAP Validation`.

Draft proactive follow-ups by default: https://github.com/mcataloe/leap_framework/blob/main/docs/proactive-work-discovery.md.

<!-- LEAP_MANAGED_SECTION_END -->

<!-- LEAP_PROJECT_SECTION_BEGIN -->

# Repository AGENTS.md - COMPASS Framework

## Project Identity

This repository uses LEAP for agent-assisted documentation and prompt-framework delivery.

LEAP work must be grounded in the repository's actual Markdown framework files, prompts, rules, examples, migration notes, and documented product intent. Do not treat prompts as permission to bypass established project rules.

Project name:

`COMPASS Framework`

Project summary:

COMPASS is a career-focused, source-grounded framework for turning messy career inputs into verified, defensible job-search outputs. It stands for Capture, Organize, Map, Probe, Approve, Synthesize, Store. The repository is a Markdown-based framework source containing canonical behavior docs, durable rules, launcher prompts, and examples, plus a bounded standard-library resume-release validator.

Application type and maturity:

- Type: Markdown framework repository with a bounded Python standard-library validation CLI.
- Maturity: Active framework; `VERSION.md` is the canonical current-version record.
- Canonical branch: `main`.
- Product runtime: `python -m tools.resume_release` for candidate-neutral validation; `deployments/chatgpt-custom-gpt/` defines a separate candidate-neutral GPT distribution. No frontend service, database, or package manager is used by the Python tooling.

Primary users and use cases:

- Users: assistants/agents running COMPASS workflows, candidates, reviewers, recruiters, hiring managers, hiring teams, and career stakeholders.
- Use cases: career source-of-truth onboarding, claim verification, evidence mapping, role analysis, resume tailoring, cover letters, recruiter responses, application answers, compensation and remote-work risk review, and interview preparation.

Primary product/architecture docs:

- `README.md` - repository overview, canonical source files, COMPASS Intake setup, branch policy, memory/context policy, and source-of-truth policy.
- `VERSION.md` - active version, status, canonical branch, naming rule, compatibility rule, and material behavior notes.
- `COMPASS_Current.md` - canonical active framework definition, workflow phases, source priority, recommendation values, and TruthGuard summary.
- `COMPASS_COMMANDS.md` - current workflow command registry.
- `AGENTS.override.md` - repository-specific instruction compatibility surface; retain it while tests and agent loaders consume it.
- `COMPASS_Changelog.md` - framework change history and change-management rules.
- `rules/` - durable behavior rules; prompt templates defer to these files.
- `rules/07-compass-intake.md` - COMPASS Intake source-of-truth onboarding, storage disclosure, checkpoint artifact, and pause/resume rules.
- `rules/16-resume-release-assurance.md` - deterministic resume staging, validation, manifest, and atomic-release contract.
- `schemas/resume-release/` - machine-readable resume release, manifest, employment-coverage, and visual-attestation contracts.
- `tools/resume_release/` - executable candidate-neutral resume validation and atomic-release tooling.
- `prompts/` - reusable workflow launcher prompt templates.
- `examples/` - example output and COMPASS Intake checkpoint patterns.
- `migration/COMPASS_MIGRATION_NOTES.md` - historical COMPASS-only canonicalization context.
- `deployments/chatgpt-custom-gpt/README.md` - GPT distribution, structural checks, and required Preview validation.

Read the relevant docs before implementing layer, architecture, workflow, data model, or user-facing changes.

---

## Repository Layout

- `AGENTS.md` - combined local-trial LEAP instructions; only the editable repository section should be populated during onboarding.
- `README.md` - high-level framework entry point and canonical source file list.
- `VERSION.md` - active framework version and compatibility rules.
- `COMPASS_Current.md` - canonical active framework behavior.
- `COMPASS_Changelog.md` - material framework change history.
- `rules/` - numbered durable COMPASS rules.
- `schemas/` - machine-readable framework contracts, including resume-release schemas.
- `tools/` - approved candidate-neutral tooling interfaces and implementations.
- `prompts/` - reusable COMPASS launcher prompts.
- `examples/` - sample analyses and COMPASS Intake checkpoint output patterns.
- `migration/` - historical COMPASS canonicalization notes.
- `deployments/chatgpt-custom-gpt/` - candidate-neutral GPT configuration, instructions, evals, and structural tests.
- Frontend path: none documented.
- Backend/API path: none documented.
- Tests paths: `tests/resume_release/` for candidate-neutral release regression tests, `tests/framework_policy/` for framework-policy checks, and `deployments/chatgpt-custom-gpt/tests/` for distribution checks.
- Scripts path: `tools/resume_release/` provides the executable resume-release module and command interface.
- Infrastructure path: none documented.

If the repository structure changes, update this section.

---

## Technology Stack

- Primary formats: Markdown and Python.
- Prompt/rule system: COMPASS rule files and launcher prompts.
- Version control: Git; `main` is canonical.
- Frontend: none documented.
- Backend/API: none documented.
- Database/storage/queue/cache: none documented for the repository itself.
- External datastore references: COMPASS Intake may use Google Drive, GitHub, or another user-selected datastore for source-of-truth artifacts, but only when access is available and explicitly disclosed.
- Infrastructure/deployment: the GPT distribution is documented in `deployments/chatgpt-custom-gpt/README.md`; no hosted backend or infrastructure-as-code is present.
- Package manager: none documented.
- Test framework: Python standard-library `unittest` for release, framework-policy, and GPT-distribution structural checks.
- Runtime versions: Python 3.10 or newer for the resume-release CLI; system renderer versions are discovered and recorded at runtime.

Use the existing stack unless the user explicitly requests evaluation or migration.

---

## Setup Commands

The Python validator and unittest suites use the standard library; see `tools/resume_release/README.md` for Python requirements and optional system rendering tools. GPT builder setup and acceptance steps are documented separately in `deployments/chatgpt-custom-gpt/README.md`.

```bash
# No local dev server is documented.
```

```bash
# No database or migration setup is documented.
```

Do not invent setup commands. If the command is unclear, inspect the repo first.

---

## Development Commands

No build-backed development workflow is documented. For normal framework edits, use repository-aware Markdown editing and targeted text searches.

Useful inspection commands:

```bash
rg --files
```

```bash
rg -n "SEARCH_TERM"
```

Use targeted `rg` searches for affected terms before changing framework rules or prompts. When changing COMPASS terminology, search for predecessor, legacy, stale, or conflicting references across active files.

---

## Validation Commands

Use the most relevant validation commands for the changed area.

```bash
# Format command: TBD - Project owner should answer: "Is there a Markdown formatter or style checker for this repo?"
```

```bash
# Lint command: TBD - Project owner should answer: "Is there a Markdown lint command or CI check?"
```

```bash
python -m compileall -q tools/resume_release tests/resume_release tests/framework_policy deployments/chatgpt-custom-gpt/tests
```

```bash
python -m unittest discover -s tests -v
python -m unittest discover -s deployments/chatgpt-custom-gpt/tests -v
```

```bash
# Build command: no build artifact is documented.
```

Repository-specific sanity checks:

```bash
rg -n "COMPASS|COMPASS Intake|Intake|TruthGuard|source of truth|source-of-truth|checkpoint|do-not-claim"
```

```bash
rg -n "legacy|predecessor|compatibility|deprecated|removed|stale|draft|archive|conflict"
```

If only part of the repo changed, prefer targeted checks first. Run broader checks when practical.

If a command is missing, broken, or too expensive to run, explain that in the final response.

---

## LEAP Project Rules

This repository should be changed in bounded LEAP units, usually one framework rule, prompt family, example set, migration cleanup, or versioned behavior update at a time.

When a task references a layer, phase, subsection, milestone, or roadmap item:

1. Locate the corresponding documentation.
2. Confirm the existing implementation state across `VERSION.md`, `COMPASS_Current.md`, `rules/`, `prompts/`, `examples/`, and `migration/`.
3. Identify affected rules, prompts, examples, version notes, changelog entries, and migration notes.
4. Implement only the requested layer/subsection unless a prerequisite is required.
5. Preserve compatibility with completed prior layers.
6. Update relevant framework docs, prompts, examples, and version/changelog files when behavior changes.
7. Summarize remaining gaps.

Do not skip ahead into later layers unless the user explicitly asks.

When COMPASS behavior changes materially, update `VERSION.md` and `COMPASS_Changelog.md` in the same change set. Avoid burying major behavior changes only inside prompt templates.

Prompt templates are workflow launchers, not independent policy sources. They must defer to active rule files.

COMPASS is the only canonical framework name. New active rules, prompts, examples, and project guidance should use COMPASS terminology.

---

## Project Source of Truth

Follow system/user instructions and applicable repository agent guidance, including `AGENTS.override.md`. For COMPASS behavior, use the same current authority order as that override:

1. Explicit user instruction for the current task.
2. `VERSION.md` for current version and compatibility.
3. `COMPASS_Current.md` for active framework behavior.
4. `COMPASS_COMMANDS.md` for workflow routing.
5. Relevant `rules/` files for durable behavior.
6. Relevant launcher prompts and examples as supporting consumers; migration notes as historical context.

Inspect current code, schemas, and tests to reconcile implementation reality. Do not make examples, historical instructions, or an inferred convention independent policy. Surface unresolved material conflicts rather than silently merging authorities.

Keep candidate factual authority, employer/market context, and user-specific presentation policy separate. Apply current user-owned Source-of-Truth overrides within their stated scope without weakening TruthGuard, privacy, claim controls, artifact cleanliness, or storage honesty.

Known source status:

- Canonical active files: `README.md`, `VERSION.md`, `COMPASS_Current.md`, `COMPASS_Changelog.md`, `rules/`, COMPASS-named prompts, and `examples/`.
- Deprecated compatibility shims and predecessor-name files have been removed; do not restore them without explicit approval.
- Migration notes record the COMPASS-only canonicalization posture.
- Read the active version from `VERSION.md`; older changelog entries remain historical context.
- This repository does not vendor a separate LEAP Charter or `/prompts/leap-recon-standard.md`; use this editable repository section as the repo-local LEAP operating source.

---

## Architecture Rules

Follow the project's existing documentation architecture.

Default documentation expectations:

- Keep durable rules, workflow prompts, examples, version notes, and changelog entries aligned.
- Keep framework behavior explicit rather than implied only by examples.
- Prefer incremental edits over broad rewrites unless the user requested a framework refactor.
- Preserve documented source priority, TruthGuard, phase separation, and artifact cleanliness.

Project-specific architecture constraints:

- Keep durable behavior in `rules/` and canonical framework docs, not only in launcher prompts.
- Keep launcher prompts concise and deferential to active rule files.
- Keep generated artifact rules separate from analysis and career-positioning rules.
- Preserve phase separation: COMPASS Intake/source-of-truth onboarding, analysis, artifact generation, supporting narrative, and follow-up/revision.
- Preserve TruthGuard and evidence mapping across the career profile.
- Add career-specific behavior as targeted rules without weakening source-grounding, TruthGuard, artifact cleanliness, or claim-verification rules.
- Use COMPASS terminology only in active rules, prompts, examples, and project guidance.

---

## Data and Migration Rules

This repository has no database, queue, or application persistence service. Framework templates define a generic downstream Source-of-Truth scaffold; explicit user-owned repository policies may replace its storage shape while preserving equivalent controls.

Before changing migration or canonicalization behavior:

- Inspect `migration/COMPASS_MIGRATION_NOTES.md`, `VERSION.md`, `COMPASS_Changelog.md`, and affected active files.
- Preserve canonical COMPASS terminology unless the project owner explicitly approves a naming change.
- Do not silently restore removed compatibility shims or predecessor-name files.
- Update version/changelog notes when a migration changes active framework behavior.

Project-specific data rules:

- Do not claim source-of-truth files were saved to Google Drive, GitHub, or another datastore unless the write was actually performed and verified.
- COMPASS Intake source documents are evidence leads, not automatic truth.
- Resolve the current user-owned persistence contract before reading or writing evidence-control state. Default ledgers or explicitly declared equivalent current authorities must preserve approval/rejection state, claim depth, do-not-claim boundaries, coverage, continuity, historical retention, and storage honesty. Do not infer an override from layout or missing files, and do not recreate manifest-retired paths.
- Preserve existing migration notes unless the user explicitly asks for cleanup.
- Removed predecessor-name files should not be restored without explicit project-owner approval.

---

## API and Contract Rules

The repository contracts include framework behavior, source-priority rules, launcher expectations, artifact standards, output section shapes, the resume-release CLI, and JSON schemas. See `tools/resume_release/README.md`, `rules/16-resume-release-assurance.md`, and `schemas/resume-release/` for executable contracts.

When changing framework contracts:

- Preserve backward compatibility unless the change intentionally supersedes old behavior.
- Update canonical rules and related prompts/examples together.
- Avoid creating parallel contract definitions across prompts, examples, and rules.
- Make changed output sections, recommendation values, or artifact requirements explicit in the relevant rule file.

Project-specific contract rules:

- Preserve compatibility for current COMPASS launcher prompts unless the change intentionally supersedes them.
- When changing output behavior, update the relevant rule file first, then update prompts/examples/changelog as needed.
- Keep career recommendation values consistent with `COMPASS_Current.md`.
- Do not create parallel policy definitions in examples or prompts that conflict with `rules/`.

---

## UI/UX Rules

Treat user experience as prompt, workflow, artifact, and GPT-distribution experience. The repository does not contain a custom frontend application.

For workflow and artifact UX:

- Keep prompts calm, clear, and usable for non-technical users.
- Preserve user-provided source material and confirmations.
- Make uncertainty, missing evidence, storage status, and next safe actions explicit.
- Avoid large prompt or artifact-format rewrites unless requested.

Project-specific UX rules:

- Keep workflow instructions plain, practical, and small-batch where documented.
- For COMPASS Intake, ask generally 3-5 questions at a time and support pause/resume checkpoints.
- Keep generated artifacts clean: no internal COMPASS analysis, scoring, fit commentary, compensation strategy, risk notes, or private tactical notes unless explicitly requested.
- Make storage status explicit for checkpoints or equivalent current state required by the active persistence contract.
- For DOCX-style artifacts, do not claim a verified page count unless a rendered Word/DOCX artifact was validated.

---

## AI / Automation Rules

If the project uses AI-assisted parsing, evaluation, generation, recommendations, or automation:

- Keep AI outputs reviewable by the user.
- Do not fabricate user facts, credentials, claims, experience, metrics, or decisions.
- Preserve traceability to source material where applicable.
- Distinguish generated drafts from reviewed or submitted artifacts.
- Make uncertainty visible.
- Do not automate irreversible user-facing actions without review.

Project-specific AI rules:

- Never invent technologies, employers, responsibilities, achievements, credentials, clearances, certifications, metrics, team sizes, budgets, dates, ownership claims, career achievements, business outcomes, or other material claims.
- Every strong claim in an artifact should trace to current governing source material, a user's direct statement, or user-confirmed claim-control state under the active persistence contract.
- Inferred claims are allowed only as questions until confirmed.
- Direct evidence may be used; adjacent evidence must be reframed carefully; inferred but unsafe claims require confirmation; missing claims must be omitted or identified as gaps.
- TruthGuard must flag unsupported technologies, domain claims, credentials, security/compliance/legal claims, metrics, ownership, leadership scope, timeline inconsistencies, and target-document keyword pressure.

---

## Security and Privacy Rules

Never:

- Commit secrets, tokens, credentials, private keys, or `.env` files.
- Log sensitive user data unnecessarily.
- Weaken authentication or authorization.
- Bypass validation to make a test pass.
- Store sensitive data in client-visible locations.
- Add third-party services without approval.
- Change security-sensitive behavior without calling it out.

Project-specific security/privacy rules:

- Do not commit source documents, personal records, resumes, claim ledgers, do-not-claim lists, checkpoint artifacts, or generated user artifacts unless the user explicitly asks and the content is intended for the repository.
- Do not expose private user facts from COMPASS Intake or career workflows in prompts, examples, logs, or changelog entries.
- Do not use ChatGPT memory to override repository COMPASS behavior when repository sources are available.
- If repository or source-record access fails, say so clearly instead of reconstructing COMPASS rules or user facts from memory.
- Before using Google Drive, GitHub, or another datastore for COMPASS Intake outputs, disclose whether direct write access is available and verified.

---

## Testing Expectations

Automated standard-library release and policy tests are present, with separate GPT-distribution structural tests. Run the relevant suites in Validation Commands and also inspect semantic framework alignment:

1. Confirm relevant `rules/`, prompts, examples, `VERSION.md`, and `COMPASS_Changelog.md` remain aligned.
2. Search for deprecated or conflicting terminology when naming or migration behavior changes.
3. Check that prompt templates still defer to active rule files.
4. Check that examples do not contain policy that contradicts active rules.
5. Run documented helper scripts when applicable and available.
6. Report exactly which suites ran, any failures, and checks not performed. Structural tests do not prove model behavior, connected-app access, or Preview acceptance.

Repository validation priorities:

1. Framework contract alignment across canonical docs and rule files.
2. Prompt deferral to active rules.
3. Example consistency with active behavior.
4. Regression searches for deprecated terminology or stale compatibility guidance.
5. Manual smoke review of critical workflows such as COMPASS Intake, analysis, and career artifacts.

---

## Documentation Expectations

Update docs when changes affect:

- Product behavior.
- User workflows.
- API contracts.
- Data models.
- Setup.
- Commands.
- Environment variables.
- Architecture.
- Layer status.
- Roadmap assumptions.

Project-specific docs to keep aligned:

- `README.md`
- `VERSION.md`
- `COMPASS_Current.md`
- `COMPASS_Changelog.md`
- `rules/`
- `prompts/`
- `examples/`
- `migration/`

---

## Commit and Branch Expectations

**Standing approval (Matthew, 2027-01-01):** Agents may push branches, open pull requests, and merge them into main once checks pass, without asking.

When the user asks for commits:

- Keep commits scoped and reviewable.
- Use the layer/subsection name in the commit message when available.
- Do not combine unrelated layers.
- Check `git status` before committing.
- Include related docs, prompts, examples, version notes, and changelog entries in the same commit when they belong to the same behavior change.
- `main` is canonical; anything merged to `main` is considered active COMPASS framework behavior unless an instruction explicitly points to another branch, tag, or commit.

Preferred LEAP commit message:

`Layer or Phase - Subsection or Feature Title`

Examples:

`COMPASS Intake - Checkpoint Artifact Storage Disclosure`

`COMPASS Canonicalization - Prompt Cleanup`

Branch and PR conventions beyond `main` being canonical are TBD - Project owner should answer: "Are feature branches, PR review requirements, or commit-message prefixes required?"

---

## LEAP Recon Expectations

For COMPASS repository recon:

1. Read this editable repository section and the locked LEAP section.
2. Inspect `README.md`, `VERSION.md`, `COMPASS_Current.md`, and `COMPASS_Changelog.md`.
3. Read the rule files relevant to the requested workflow or behavior.
4. Read the prompt templates and examples that launch or demonstrate the requested behavior.
5. Check migration notes when naming, compatibility, or canonicalization is in scope.
6. Use `rg` to locate existing terms, duplicate policy, stale references, and affected files.
7. Return Recon only unless the user explicitly asks for implementation.

Shortcut handling:

- When the user says `LEAP Recon:` or `Run LEAP Recon for the following functionality:`, use the COMPASS repository recon steps above. Do not stop merely because the external `/prompts/leap-recon-standard.md` is absent.
- When the user says `LEAP Prompt:` and describes a change, treat it as a bounded implementation request under the House Standard Prompt Behavior and LEAP Project Rules above, unless the prompt explicitly requests Recon only or a handoff prompt only.
- If the user explicitly requires an external LEAP Charter, LEAP standard, or `/prompts/leap-recon-standard.md`, and that source cannot be read from the provided context or filesystem, stop and say which required external source is unavailable.

---

## LEAP Prompt / Implementation Handoff Expectations

When producing an implementation handoff for this repo:

- Name the specific COMPASS behavior, layer, prompt family, rule file, or migration area in scope.
- List source files read and summarize the current state.
- Identify exactly which docs, rules, prompts, examples, version notes, or changelog entries should change.
- State validation steps, including targeted searches and any helper script runs.
- Include compatibility notes for removed or replaced prompt behavior when relevant.
- Keep the implementation prompt bounded; do not request broad framework rewrites for narrow rule changes.

---

## Infrastructure and Deployment Notes

- Canonical framework publication is Git on `main`; no container, hosted backend, CI workflow, or infrastructure-as-code is present.
- `deployments/chatgpt-custom-gpt/` documents a separate GPT builder distribution and its acceptance process. Installed GPT/Project copies must not be claimed refreshed from repository edits alone.
- Current framework version and last validated distribution revision are distinct records. Do not relabel an unvalidated distribution to resolve a version mismatch; follow its structural and Preview validation requirements.

---

## Known Stale, Draft, Archived, or Conflicting Documents

- `COMPASS_Changelog.md` includes historical entries for earlier `vNext 2026-05` behavior; treat them as history unless superseded by `VERSION.md` and `COMPASS_Current.md`.
- `migration/COMPASS_MIGRATION_NOTES.md` records COMPASS-only canonicalization and removed predecessor-name compatibility; it is migration context, not a separate active behavior source.
- Historical migration notes retain public-path traceability; they do not define current behavior. The GPT distribution has an unresolved framework-validation-version mismatch; do not change its marker without its own validation lifecycle.
- No standalone LEAP Charter or `/prompts/leap-recon-standard.md` is present in this repository; repo-local LEAP shortcut behavior is defined in the editable repository section above.

---

## Stop Conditions

Stop and ask before:

- Destructive schema or data changes unless the project explicitly allows them.
- Changing auth/session/ownership rules.
- Changing public API contracts in a breaking way.
- Adding paid services or external integrations.
- Introducing new production dependencies.
- Removing major existing functionality.
- Replacing established architecture.
- Implementing unclear business rules with material product impact.
- Weakening privacy, traceability, auditability, or security controls.

Project-specific stop conditions:

- Changing the canonical framework name, active version, canonical branch, source priority, or core TruthGuard/no-fabrication behavior.
- Restoring removed predecessor-name compatibility files without explicit project-owner approval.
- Weakening COMPASS Intake storage honesty, checkpointing, source verification, claim-ledger, or do-not-claim behavior.
- Claiming datastore writes or saved artifacts without verified access and visibility.
- Adding an application runtime, package manager, CI, deployment target, external service, or production dependency.
- Committing private source-of-truth records or generated user artifacts.
- Implementing unclear business rules that materially affect downstream user-facing artifacts.

---

## Completion Requirements

A task is complete when:

- The requested behavior is implemented.
- The change follows existing project patterns.
- Relevant tests/checks were run or clearly explained.
- Docs were updated if needed.
- Risks and follow-ups are called out.
- The implementation stays within the requested LEAP layer/scope.
- For material COMPASS behavior changes, `VERSION.md` and `COMPASS_Changelog.md` were considered and updated when appropriate.

Final response should include:

- Summary of changes.
- Files/areas changed.
- Tests/checks run.
- Tests/checks not run.
- Known risks or follow-ups.

<!-- LEAP_PROJECT_SECTION_END -->

<!-- LEAP_LOCAL_OVERRIDES_BEGIN -->
<!-- Optional local team or developer notes. Keep durable project guidance in the project section. -->
<!-- LEAP_LOCAL_OVERRIDES_END -->
