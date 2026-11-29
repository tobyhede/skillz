# Provenance

This skill is third-party work, copied into skillz with its upstream license and extended here.

- Upstream: <https://github.com/cipherstash/skills/tree/f2eb8f45a33310713ea8d02ab4ad56e973dd48f3/plugins/company-skills/skills/implement-tickets>, the head of open pull request [cipherstash/skills#140](https://github.com/cipherstash/skills/pull/140)
- Commit: `f2eb8f45a33310713ea8d02ab4ad56e973dd48f3`
- Author: Company Skills contributors (CipherStash)
- License: MIT, see [LICENSE](LICENSE) (copied from the upstream repository root)
- Imported: 2026-11-27

## Local changes

`agents/openai.yaml` is byte-identical to the upstream commit. Everything else differs:

- `LICENSE`: copied from the upstream repository root, since upstream keeps no licence inside the skill directory.
- `workflows/implement-tickets.js`: reads tickets from GitHub issues, as upstream does, or from `.scratch/<feature>/issues/<NN>-<slug>.md` files (the mattpocock-skills local tracker). `args.feature` or `args.tracker: "files"` picks files. With files:
  - The Plan agent reads `spec.md` and the ticket files, their `Status:` and `Blocked by:` lines, and returns each file's text. A ticket is ready when its status is `ready-for-agent`, and closed when it is `done`, `resolved`, `closed` or `wontfix`, whatever the plan says.
  - Ticket ids are the files' `NN` prefixes; `3`, `"3"` and `"03"` name one ticket.
  - Every build, PR, review, fix and audit agent gets the ticket's text, and build and review get the spec's, because a fresh worktree may not have an untracked or ignored `.scratch/` directory.
  - Every agent's rules forbid writing, staging or committing anything under the feature directory.
  - The PR body has a `Ticket: <path>` line instead of `Closes #<n>`, and the Plan agent finds an existing PR by that line.
  
  - A file's branch names its feature (`feat/<feature>-<NN>-<slug>`), since every feature numbers its files from `01`.
  - Ids compare by number, so `Blocked by: 1` matches a file numbered `001`.

  In both modes, fixes from review of this pull request:
  - The routine is on only when `claude-review.yml` starts on a `cipherstash-agent` review request or comment, not whenever the file exists.
  - The Chain step merges every blocker's branch again, not only the base, so fixes on a second blocker reach the tickets built on it.
  - A ticket with more than one blocker is reviewed without the commits merged in from its other blockers.
  - A blocker with an open PR is the base whatever its state, since a `Status:` line can say done before its PR merges.
  - The build fetches an existing PR's branch before continuing it.
  - A blocker that is a ticket the run skips takes its state from the plan's ticket list when the plan leaves it out of `blockerStates`.

  The result also says which tracker was used. GitHub-mode prompts are otherwise unchanged from upstream.
- `SKILL.md`: takes a spec issue number or a `.scratch` feature, and works out the tracker when given neither. Each invocation tries the current installed script path first. If Workflow rejects the path before starting, it retries with a fresh scratchpad copy or the script inline, keeping the same arguments.
- `tests/prompts.md`: names the command `/skillz:implement-tickets` and adds cases for ticket files, rejected paths and retry failures, and using the current script after a mid-session update.
- `tests/test_implement_tickets_workflow.py`: moved from upstream's `scripts/tests/` into the skill, so the skillz CI runs it. It finds the skill and repository root from its own location, its README check ends at the ticket-files paragraph, and it checks that a spec number picks the GitHub tracker.
- `tests/test_implement_tickets_files.py`: added. The upstream tests rerun with ticket files, plus tests for the file tracker.
- `PROVENANCE.md`: this file.

The workflow still names `company-skills` skills (`authoring-pull-requests`, `review-audit`, `review-fix`, `run-report`, and the language skills) for its agents to call. They ship in the upstream `company-skills` plugin, not in skillz.

To update, diff `plugins/company-skills/skills/implement-tickets/` and `scripts/tests/test_implement_tickets_workflow.py` at a newer upstream commit against the upstream commit above, apply that diff here, and bump the commit.
