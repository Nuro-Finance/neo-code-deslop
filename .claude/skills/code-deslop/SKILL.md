---
name: code-deslop
description: Use when a coding session has just finished and its changes need cleaning before review or commit, leaving a smaller diff with junk comments, debug leftovers and needless guards gone and every check still passing.
---

# Neo's code deslop

Go back over what one coding session changed and take out what a careful author would not have left: comments that narrate the code or date themselves, debug output, guards against things that cannot happen, stray files. Most cleanups go wrong in two ways: they sweep the whole repository, or they delete a comment or a check that had a reason. This one stays inside the session's own diff, runs comments and code as separate passes, and proves each pass with the project's checks. A seeded test: 11 of 11 planted junk comments out, all 13 must-keep lines kept.

## Before you start

- **Ask.** Which work to clean: this session, a branch or one file. Make the edits, or only list them.
- **Needs.** Read and write access to the project's files, a shell with git, and the project's checks (tests, type check, lint) where it has them.
- **Set up.** Nothing to install. No git: say so and work on the files the person names. No checks at all: say behaviour is unproven and run the comment pass only.
- **By hand.** The person runs the scope commands in [runbook.md](references/runbook.md) and pastes the diff. Reply with each edit as file, line and reason; they apply it and paste the check output.

## Pick the mode

- **Full pass.** Steps 1 to 7.
- **Comments only.** Steps 1 to 4, then 7.
- **Report only.** Steps 1 to 3, then list every finding with file, line and reason. No edits.
- **Stop it next time.** Step 8 alone, after any pass.

The project's conventions always win. [guide.html](guide.html) is the guide for a person.

## Steps

1. **Scope the session.** List the files the session changed, with the commands in [runbook.md](references/runbook.md): since its starting commit, or its own commits alone when other sessions committed in between, plus uncommitted and new files. Drop deleted, generated, vendored, minified, lock and snapshot files.
   Gate: the file list and its added-line count are shown; removed lines do not count. Nothing changed means ask for a path; never sweep the repository.
2. **Record the baseline.** Run the project's checks and save the results, failures included. A check the project lacks is recorded as `none`; never add one. Take the `start` snapshot: a backup ref holding the files as they stand, new ones included.
   Gate: baseline results and the backup ref are written down.
3. **Learn each file's voice.** Read small files whole; in a long one, read each session hunk with its enclosing block and sample the other comments. Read the project's agent instructions. Slop is what differs from the file around it, so a style the file already had stays.
4. **Comment pass.** Judge each comment the session added or changed against [slop-list.md](references/slop-list.md). Delete, or trim to the one useful sentence. Change no code. Read the comments beside each session change too, and flag any it made untrue.
   Gate: the diff from the `start` to the `comments` snapshot holds only comment and blank-line changes, and the files still parse.
5. **Code pass.** Remove the sure things: debug output, imports and helpers the session added and nothing uses. List the judgment calls (guards, try and catch, casts, shims) with file, line and reason; apply only those the person approves.
   Gate: the checks give the same results as the baseline.
6. **Leftover files.** List scratch scripts, notes, reports and backup copies the session created. Ask before deleting any. Flag tests the session skipped, deleted or loosened; do not repair them here.
7. **Report.** Give added lines before and after, comments removed and trimmed, code removals, borderline items kept and what is flagged. Show the diff. Ask before committing, and commit the cleanup on its own, so it reverts alone. Nothing to clean is a valid result. Then offer to delete this run's backup refs.
8. **Stop it next time.** Offer up to three lines for the project's agent instructions, taken from what this pass found. Add them only after a yes.

## Core rules

- **Only the session's lines.** Old comments and old code belong to someone else's decision. Cleaning them buries the real change in the review.
- **Judge the value, not the author.** Length, keywords and "sounds like AI" are not reasons. A comment goes when it states nothing the code does not, and helps nobody who missed the change.
- **Keep what a tool reads.** Licence headers, lint and type suppressions, build tags, doc tags and docstrings look like comments and are machinery. Deleting them breaks builds.
- **A guard at a trust boundary is not slop.** Checks on user input, network data and money are often deliberate and fail closed. Propose; never apply unasked.
- **A comment that contradicts the code gets reported.** One of the two is wrong, and guessing which hides a bug.
- **Never add.** A cleanup that writes new comments, renames or refactors is a second coding session. Suggest those separately.
- **No auto-formatter.** It rewrites lines the session never touched and drowns the cleanup.

## Check before handing over

- [ ] The scope list is shown, and every edited file is on it.
- [ ] Baseline and final check results are shown and match.
- [ ] The comment pass diff holds only comment and blank-line changes.
- [ ] Added lines before and after come from the runbook's count commands.
- [ ] Every code removal beyond debug output and unused additions has a yes.
- [ ] Borderline items kept, contradictions and weakened tests are listed.
- [ ] Backup refs are named with the restore command, or deleted after a yes.

## References

- [runbook.md](references/runbook.md): scope, baseline, snapshot, check, restore and clean-up commands.
- [slop-list.md](references/slop-list.md): what to remove, keep, propose and flag, with examples.
