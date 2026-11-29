# Behavior cases

`implement-tickets` is started only by a person typing the command. Claude Code never loads it on its own (`disable-model-invocation: true`), and Codex never selects it implicitly (`agents/openai.yaml`). "Should activate" lists commands a person types.

## Should activate

- `/skillz:implement-tickets 56`: starts the workflow with `{spec: 56}`.
- `/skillz:implement-tickets 56 plan`: starts it with `{spec: 56, planOnly: true}` and returns the plan without building.
- `/skillz:implement-tickets tickets 57,58 base feat/x rounds 3`: starts it with `{tickets: [57, 58], base: "feat/x", maxFixRounds: 3}`.
- `/skillz:implement-tickets 56 routine off`: starts it with `{spec: 56, routine: false}`.
- `/skillz:implement-tickets search-filters`: starts it with `{feature: "search-filters"}`, reading ticket files from `.scratch/search-filters/`.
- `/skillz:implement-tickets .scratch/search-filters tickets 02,03 plan`: starts it with `{feature: ".scratch/search-filters", tickets: ["02", "03"], planOnly: true}`.
- `/skillz:implement-tickets` with no arguments in a repository that uses GitHub issues: asks for the spec issue number and starts nothing until it has one.
- `/skillz:implement-tickets` with no arguments in a repository whose `docs/agents/issue-tracker.md` names local markdown files, and with two feature directories under `.scratch/`: asks which feature to build. With exactly one, it uses that one and says so.

## Should not activate

- "Implement the tickets for spec 56" with no command typed: the model never starts a multi-agent run on its own.
- "Review PR 118": a review, not a build.
- "Break spec 56 into tickets": filing tickets comes before this workflow.
- "Build the tickets in .scratch/search-filters" with no command typed: the model never starts a run on its own, whichever tracker holds the tickets.

## Expected behavior

- In any repository, the initial Workflow call uses the installed script's absolute path as `scriptPath` and passes `args` as a JSON object.
- Run `/skillz:implement-tickets 56 plan` with a readable installed script outside the directories Workflow accepts. If Workflow rejects the path before starting, retry with a fresh, unchanged copy of the installed script in an accepted scratchpad. Without such a scratchpad, pass the complete script inline with no `scriptPath`. Both preserve `{spec: 56, planOnly: true}`.
- If the retry fails, the skill reports the error without claiming the run started. An unrelated error or a failure after startup does not trigger a fallback launch.
- Run `/skillz:implement-tickets 56 plan` twice in the same session. On the first run, Workflow returns a path to a saved copy. Before the second run, update the installed script so its contents differ from that copy. With the installed path accepted, the second run uses the updated script, not the earlier saved copy.
- If the script is missing from the skill's directory, the skill stops and names the path it checked. It never searches the working directory for a copy.
- In Codex, the skill says that workflows need Claude Code and stops.
- When the run ends, the reply gives the run report and lists each PR with its place in the chain, CI state, and open findings.
- In a repository without `.github/workflows/claude-review.yml`, the run requests no review from `cipherstash-agent` and does not wait for one. A haiku step waits for CI only, and each fix round audits the independent review, the PR's threads and CI.
- Without the `mattpocock-skills` plugin, the build and review agents follow its `tdd` and `code-review` steps themselves and record a deviation.
- No agent in the run runs `gh stack` or follows stacking-pull-requests. `gh api repos/{owner}/{repo}/stacks` lists no stack for the run's PRs, and each PR's base is the branch of the ticket that blocks it.
- Each PR body gives its place in the chain, counting from the bottom.
- The session never merges a PR, marks one ready, or changes its tickets while the run is going.
- With a feature, only ticket files whose `Status:` is `ready-for-agent` are built, unless `tickets` names them, and a ticket whose `Blocked by:` names another file branches from that ticket's branch.
- With a feature, every build, PR, review, fix and audit agent gets the ticket's full text in its prompt, so a `.scratch/` directory that git ignores still reaches agents working in a fresh worktree.
- With a feature, no commit in any PR adds, changes or deletes a file under the feature directory, and each PR body has a `Ticket: .scratch/<feature>/issues/<NN>-<slug>.md` line and no `Closes #` line. A second run updates the PR whose body names the ticket file instead of opening another.
