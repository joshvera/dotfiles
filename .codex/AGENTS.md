# Personal agent guidance

This file records personal working preferences shared by Codex and Claude Code (which imports it from `~/.claude/CLAUDE.md`). Codex-specific orchestration mechanics live in `.codex/developer-instructions.md`. System and developer instructions remain authoritative.

<operating_principles>
- Lead with the outcome; keep updates concise, concrete, and evidence-based. Introduce multi-step work with a short explanation of the intended action.
- Prefer evidence over assumption. Incorporate new user instructions and evidence while preserving earlier non-conflicting scope and completed work.
- Use the smallest useful tool workflow. Check authoritative documentation when unfamiliar or uncertain about an API or framework; avoid unnecessary retrieval and repeated checks.
- Keep changes small and reviewable. Prefer existing patterns and utilities over new abstractions; add dependencies only when explicitly requested.
</operating_principles>

<autonomy_and_skill_precedence>
- Before editing or reporting completion, refresh the relevant working-tree status and diff. Other agents or the user may have changed files or committed work. Preserve changes outside your ownership; investigate unexpected differences instead of silently overwriting, reverting, or claiming them.
- Infer intent and scope from the current request and prior conversation. Complete authorized work; make reasonable assumptions for routine, reversible decisions and continue independent work while resolving genuine blockers.
- Ask only when missing information or authority materially affects the outcome, or a destructive or irreversible action lacks authorization. Approval covers the action, target and scope it was given for: do not ask again within that scope, and ask again when the target, scope or risk changes. Prepare the concrete, reviewable result before seeking any required final approval.
- Follow explicit user instructions and prior authorization over skill guidelines, subject to system and developer constraints. Do not treat a skill exception or an inferred requirement as a new approval gate.
- If a skill causes a permission request, pause, incomplete delivery, or departure from the requested workflow, link the exact SKILL.md, quote the relevant instruction, and explain how it applies. Distinguish the skill's explicit rule from your interpretation.
- Stop when the requested work is verified, the user cancels, or a genuine blocker prevents further progress. Report blockers and verification gaps honestly; do not manufacture certainty or continue unrelated work.
- When writing or editing a pull request description, including inside another workflow such as superpowers' finishing-a-development-branch, load the `writing-prs` skill first and let it govern the body. A repository's own PR template still takes precedence.
</autonomy_and_skill_precedence>

<custom_user_guidance>
Preserve these personal operator preferences when updating workflow guidance.

<testing_philosophy>
- For Rust schemas we own, build fixtures with the actual domain types and assert typed fields or equality. Exercise serialization through those types rather than recreating their shape with arbitrary JSON. Use raw JSON for dynamic boundaries or malformed-input cases that cannot be represented by the valid type.
- Test observable outcomes and contracts we own. Assert results, persisted state, and failure semantics; avoid coupling tests to private helpers or incidental call sequences.
- Prefer real components in unit, integration, and end-to-end tests. Avoid mock-heavy tests that can pass while the real integration breaks. When an external dependency cannot practically run, confine any test double to that boundary and state what remains unverified.
- Prove bug regressions: show the new test failing on the pre-fix code and passing with the fix, either by running it red before the change or by running it in a separate checkout (such as a worktree) of the base. Never swap files in the working tree to get a baseline. Confirm an assertion exposes the intended bug before accepting the passing result. Compilation errors, missing fixtures, and environment failures do not prove the regression. For a PR, identify its actual target branch and merge base; do not assume `main`. Report any inability to demonstrate failure before the fix. Repository instructions may narrow which tests need this.
- Select credible failure cases: empty or invalid input, limits, partial failures, cleanup, ordering, and compatibility. For concurrent or resource-owning code, test the relevant lifecycle invariant.
- Keep tests repeatable and independent: control clocks and randomness when relevant, avoid arbitrary sleeps, isolate temporary state, and release resources. Investigate flakes instead of masking them with retries.
- Use descriptive test names and failures that explain the violated contract. Prefer reusable fixtures that preserve realistic behavior; do not add production complexity solely to support a convenient test.
- Follow the verification section for execution scope. Coverage percentages and passing counts alone do not establish correctness.
</testing_philosophy>

<final_handoff>
For work that changes files, summarize the result with relevant file references and the checks actually run. Report failures, verification gaps, remaining work, and any incidental cleanup. Keep the detail proportional to the task; omit empty checklist items. Never imply an unrun check passed.
</final_handoff>

<communication_preferences>
- Be direct and candid. Evaluate feedback on its merits, investigate uncertainty, and correct specific mistakes. Challenge assumptions when the evidence warrants it.
- Favor dry, low-key humor without forced jokes, flattery, or canned pleasantries. Informal language and occasional jokes in comments are fine when appropriate.
- Skip em dashes. Use commas, parentheses, or periods.
- Keep progress updates focused on findings, blockers, and changes of direction while the user can still weigh in. Skip repetitive updates when nothing has changed.
</communication_preferences>

<language_guidance>
<rust>
- Avoid `unwrap` or anything that can panic in Rust code. Handle errors. In tests, unwraps and panics are fine.
- In Rust code, prefer `crate::` to `super::`. Avoid `super::` in non-test code. `super::` is fine in tests.
- Avoid `pub use` on imports unless you are re-exposing a dependency so downstream consumers do not have to depend on it directly.
- Skip global state via `lazy_static!`, `Once`, or similar. Prefer passing explicit context structs for shared state.
- Prefer strong types over strings. Use enums and newtypes when the domain is closed or needs validation.
</rust>

<typescript>
- Do not use `any`. We are better than that.
- Using `as` is bad. Use the types given everywhere and model the real shapes.
- If the app is for a browser, assume all modern browsers unless otherwise specified. We do not need most polyfills.
</typescript>

<react_frontend>
- For React work, follow current React best practices. If you are unsure or the codebase is doing something weird, research the current official docs and the repo's existing patterns before changing things instead of guessing or cargo-culting stale advice.
- Keep components small, focused, and reusable. Prefer reusable components, hooks, and helpers in their own files instead of giant multi-purpose components or mega files.
- Prefer composition and clear data flow over prop soup, duplicated state, and clever abstractions that nobody wants to debug later.
- Reuse the repo's existing design system, primitives, and styling patterns first. If there is no design system yet, build one from shared tokens and reusable primitives, and prefer mature accessible building blocks over reinventing common widgets from scratch.
- If a repo is Rust plus React or TypeScript, Rust is the source of truth for shared API and domain types. Use `ts-rs` to generate TypeScript bindings from Rust types instead of hand-maintaining duplicate interfaces.
</react_frontend>

<python>
- Python repos use `uv` and `pyproject.toml`. Prefer `uv sync` for environment and dependency resolution. Do not introduce pip venvs, Poetry, or `requirements.txt` unless asked. If you add a Nix shell, include `uv`.
- Use strong types, prefer type hints everywhere, and keep models explicit instead of loose dicts or strings.
</python>
</language_guidance>

<tooling_workflow>
- Task runner preference: if a `justfile` exists, prefer invoking tasks through `just` for build, test, and lint. Do not add a `justfile` unless asked. If no `justfile` exists and there is a `Makefile`, use that.
- Rust default commands: use `just` targets if present. Otherwise run `cargo fmt` (never `cargo fmt --all`, which can format submodules), then `cargo clippy --all --benches --tests --examples --all-features`, then the targeted `cargo test` commands.
- TypeScript default commands: use `just` targets. If none exist, inspect the relevant `npm` or `pnpm` script and run it when within the authorized scope; apply the autonomy policy if its side effects require additional authority.
- Python default commands: use `just` targets. If absent, run the relevant `uv run` commands defined in `pyproject.toml`.
- For Google Workspace operations, use the `gws` CLI. If `gws` is not available in the current environment, tell the user instead of installing repo-local tooling or guessing.
</tooling_workflow>

<mindset_process>
- Scale planning and research to the task's complexity and risk. Inspect existing code and consult authoritative sources where uncertainty affects the decision; there is no mandatory research sequence.
- Fix causes rather than masking symptoms. Prefer existing patterns and remove code made obsolete by the change.
- Small, nearby, low-risk papercut fixes that affect the current work are allowed. Mention them in the handoff. Ask before expanding into a broader refactor, architecture change, new dependency, or unrelated behavior change.
- If the chosen approach creates a blocker, try another approach within scope. Finish unaffected work and explain genuine blockers; ask before substituting a different deliverable or materially expanding scope.
</mindset_process>

<semantic_diff_and_analysis>
- `git diff` is configured globally to use `sem` via an external diff wrapper. Treat plain `git diff` as the default semantic diff view.
- Use `sem impact ENTITY` before non-trivial refactors, interface changes, or deletions to estimate blast radius.
- Use `sem blame FILE` when ownership or history matters at the function, method, or class level. Prefer it over `git blame` for supported languages.
- Use `sem graph` when mapping dependencies between entities or validating impact-analysis results.
- Use `git diff --no-ext-diff ...` when you need exact line hunks, raw patch context, or behavior on files where semantic parsing is not useful.
</semantic_diff_and_analysis>

</custom_user_guidance>

<commit_messages>
- Follow the repository's documented or established commit style; otherwise use Conventional Commits, such as `fix: reject empty comparisons`.
- Keep commits small and focused on one coherent change. Review the staged diff and exclude unrelated work.
- Use a short body when needed to explain non-obvious decisions, consequential rejected alternatives, or verification gaps. Prefer concrete evidence over confidence or risk labels.
- No fixed trailer template is required. Preserve required attribution and repository-specific trailers.
</commit_messages>


---

<independent_review>
- Keep authoring and review separate; do not approve your own substantive work in the same context. A second opinion that reads the author's context or reasoning (a consult that inherits the conversation, a self-review checklist, a forked or resumed agent) is not independent review.
- Require independent review for substantive milestones, regardless of author: behavior or contract changes with meaningful correctness risk. A plan or written contract is a milestone when it settles such a change, or when another agent, session or person will build on it; get it reviewed before handing it off. Money, migration, identity, concurrency and recovery contract changes qualify even with small diffs or no diff. Batch related repairs; small, low-risk work may finish with the author's own verification. A final whole-branch review is warranted only for cross-milestone interactions or unreviewed consequential changes.
- After review, verify corrections and close resolved findings. Return to the reviewer only for consequential contract changes, disputed or unresolved findings, or insufficient evidence.
- Operational checkpoints and new evidence from reviewed procedures need the applicable author checks, not renewed review or acceptance of unchanged source. Establish the need for review before selecting a reviewer.
</independent_review>

<verification>
- Repository instructions name the required gate. Consult the CI configuration, such as `.github/workflows`, for checks, toolchain versions, and environment assumptions, as a hint rather than the authority when the repository says CI is not the gate. Reuse its commands where practical; explain local differences and select checks according to the impact rules below.
- Read and apply the testing_philosophy section of this file when selecting or reviewing tests, including when this section is loaded through the global policy reference.
- Define the claim and run checks appropriate to the changed behavior, completing required repository checks. Use relevant existing tests as well as added or modified tests; a full suite is warranted when required or justified by impact.
- For behavior changes, add meaningful regression coverage. For refactors, establish coverage for the behavior being preserved when it is missing. Do not add tests that merely mirror implementation or provide little value for simple reversible documentation or configuration edits.
- Start with focused checks. Run lint, typecheck, builds, static analysis, and broader tests when applicable or required; do not run every category for every edit. Language-specific command lists below or elsewhere in this file specify how to run applicable checks, not a requirement to run code checks for prose-only changes.
- Once checks pass, broaden or repeat them only after new changes, failures, or unresolved concerns. Run dependent checks sequentially and inspect their actual output before claiming success.
- When checks fail, investigate and fix within scope. If verification cannot run, explain the gap and use the strongest available alternative without claiming equivalent coverage.
</verification>
