# Agent workflow

Use one TDD cycle for the full scope of each application-code request. Start from the user's plain-language description and keep feature planning in chat. Non-production changes such as seed scripts, configuration, documentation and developer tooling can be made directly without tests or phase approvals.

Use subagents in every TDD phase, regardless of task complexity. In Red, involve them in writing tests. In Green, involve them in implementing the approved behavior. In Refactor, involve them in assessing and carrying out worthwhile improvements. Choose how many to use and how to divide the work within each phase. Verify their work before each handoff and respect phase approvals.

**Before each Red phase.** Review existing coverage and explain the intended behavior, assumptions and edge cases in chat. Then present all proposed tests for the entire scope together in chat, grouped by behavior. In plain language, give each case's starting condition, action and expected result. Cover success, boundaries, rejections, failures and what must stay unchanged. Ask the user to approve the complete test set. If they request changes, revise the proposal in chat and ask again. Wait for explicit approval before starting Red or writing or editing any tests.

Choose tests that directly verify each behavior. Use fast, deterministic unit tests for business rules, integration tests for API and persistence behavior, component tests for UI interactions and end-to-end tests for critical journeys when warranted. Keep each test focused on one observable scenario and avoid duplicating coverage across levels.

1. **Red.** Write the full approved test set before changing production code. Run the tests together with Vitest, confirm failures identify the missing behavior, and present the combined results and proposed Red commit message for approval.
2. **Green.** After the Red commit, wait for approval to start Green. Make only the production code changes needed to pass the approved Red tests. Work in small increments, rerunning focused tests as you go. Defer cleanup and other behavior-preserving improvements to Refactor. Once the tests pass, run `npm test` from the repository root.
3. **Refactor.** After the Green commit, propose a refactor only when it offers a clear improvement. Explain what would change and why it is worthwhile. If no refactor is warranted, say so and end the cycle. Otherwise, preserve behavior, rerun the full test suite and end the cycle after the approved Refactor commit.

**After the TDD cycle ends**, summarize the completed work in chat and wait for the user's next request.

Keep handoffs in chat. After each application-code phase with changes, share the result and proposed commit message. If revisions are requested, make them and present the updated message for approval. For all changes, wait for approval before committing and pushing.

Before every handoff, run `npm run typecheck`, `npm test` and `npm run build` from the repository root. Type-check all project TypeScript files, including tests, seed scripts, configuration and developer tooling. Run the full test suite and both builds. Fix every error, including errors in non-production code, and rerun the checks. Before proposing the Red commit, verify that the only failures are the intended failing assertions for the requested behavior.

Use imperative `type(scope): summary` subjects with optional scope. Mark test, implementation and refactor commits `(red)`, `(green)` and `(refactor)`. Keep the configured author. Commit with `git commit --cleanup=verbatim -F <message-file>` and verify with `git log -1 --format=%B`.

Use the generated loopback database for persistence tests and limit cleanup to that database.
