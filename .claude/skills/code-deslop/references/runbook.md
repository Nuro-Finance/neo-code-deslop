# Runbook

Commands for any git repository. Run them from the project root. They read; only the backup refs and your own edits write. Each block stands alone: where a block prints a value, put it in place of `<run>`, `<base>`, `<shas>` or `<dir>` in the later ones.

## 1. Scope

Set the base to the commit the session started from. Ask the person, or take the parent of the session's oldest commit. Oldest is by date, not the first one the person listed:

```bash
git rev-list --no-walk <shas> | tail -1      # the oldest of the session's commits; the base is its parent, <that id>^
```

`<shas>` and the other placeholders are typed in place. In zsh a variable holding several ids is passed as one word, so use an array, `shas=(a1b2c3d e4f5a6b)`, or type them out.

```bash
base=<commit the session started from>
```

Only when nobody knows it, use the point where the branch left its parent. That is the base of its open pull request when there is one, else the branch it was cut from, else the default branch. On a branch stacked on another feature branch, the default branch would pull the parent's commits into scope. Put the parent in place of `$default` below, or let the block find the default branch:

```bash
default=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null || echo main)
base=$(git merge-base HEAD "$default"); echo "base: $base"
```

Then list the files:

```bash
git diff --name-only --diff-filter=ACMR <base>      # committed, staged and unstaged since the base
git ls-files --others --exclude-standard             # new files not yet tracked
```

`--diff-filter=ACMR` leaves out deleted files. A deletion has no lines left to clean.

If the list is far bigger than the session, the base is wrong. Either other sessions committed after it (next block), or the fallback base is stale because the remote copy of the default branch is behind. Stop and ask for the starting commit.

### When other sessions committed too

See who committed since the base:

```bash
git log --reverse --format='%h %an %ad %s' --date=short <base>..HEAD
```

If any commit is not the session's, the diff from the base is the wrong scope. On one run 5 of the 38 commits since the base were the session's: the base diff listed 119 files, the session's commits 6. Use the session's own commits instead: the ones the agent made in this session, or the ones the person picks from the list. Put their ids in place of `<shas>`, separated by spaces.

```bash
git show --name-only --diff-filter=ACMR --format= <shas> | sort -u    # files those commits added or changed
git status --short                                                    # uncommitted work: keep only the session's own files
```

Uncommitted files in a shared checkout may be another session's. Ask when it is not clear whose they are.

Other scopes, when the person names one:

| Scope | Files |
|---|---|
| Staged only | `git diff --cached --name-only --diff-filter=ACMR` |
| Unstaged only | `git diff --name-only --diff-filter=ACMR` |
| Last commit | `git diff --name-only --diff-filter=ACMR HEAD~1..HEAD` |
| A range | `git diff --name-only --diff-filter=ACMR <range>` |
| One file | the path they gave |

Drop from the list: lock files, snapshots, minified files, anything under a vendor or generated folder, and files git ignores. Keep them only when the person names them.

To see the lines the session added in one file:

```bash
git diff -U0 <base> -- <file> | grep '^+' | grep -v '^+++'                # since the base
git show -U0 --format= <shas> -- <file> | grep '^+' | grep -v '^+++'      # the session's own commits
```

A new file has no base, so every line in it is the session's. With own commits, a line another session changed afterwards is theirs: clean only lines that still stand in the file as the session wrote them. Blame lists exactly those, with their line numbers:

```bash
git blame -l -- <file> | grep -nE '^\^?(<sha>|<sha>)'      # lines still standing from the session's commits
```

Lines the session has not committed yet show as a row of zeros.

## 2. Baseline

Find the project's check commands in its package scripts, Makefile, CI config or agent instructions. Run each into a folder made for this run, or one the person names:

```bash
dir=$(mktemp -d); echo "results: $dir"
<type check command>  > "$dir/base-types.txt" 2>&1; echo "types: $?"
<lint command>        > "$dir/base-lint.txt"  2>&1; echo "lint: $?"
<test command>        > "$dir/base-tests.txt" 2>&1; echo "tests: $?"
<any other check>     > "$dir/base-other.txt" 2>&1; echo "other: $?"
```

A project check that is none of the three, a parse or build check for example, goes in the last line under its own name and is compared like the rest.

A project may not have all three. Look in each of those places before deciding one is missing. Then write `none` for it in the baseline and in the report, and go on with the others. Do not install a linter, add a script or run a tool on its defaults: those were never the project's rules, and their findings would drown the cleanup. With no type check and no lint, parse each edited file after the comment pass instead, for example `node --check <file>` or `python -m py_compile <file>`. With no checks at all, run the comment pass only and report behaviour as unproven.

A check that already fails stays in the baseline. The cleanup has to leave it failing the same way, not fix it and not make it worse.

## 3. Snapshot

Take one before any edit, one after the comment pass and one at the end. Each is a commit on a backup ref holding every file as it stands, new files included. It changes no working file, nothing staged and no stash. If a pass changes nothing, say so and skip its snapshot; the report names only the refs that exist.

`git add -A` below takes every untracked file git does not ignore, another session's scratch folder or an unignored key file included, and it stays in git until the ref is deleted. In a checkout other sessions share, or when `git status --short` shows untracked files that are not the session's, use `git add -A -- <scope files>` instead, and add every untracked file the session created, leftovers included, so a leftover deleted in step 6 can still be brought back.

Leftover files do not count toward added lines. Give their line count on its own.

```bash
run=$(date +%Y%m%d-%H%M%S); echo "run: $run"     # once, before the first snapshot
```

```bash
label=start        # then: comments, then: done
tmp=$(mktemp -u)
GIT_INDEX_FILE="$tmp" git read-tree HEAD
GIT_INDEX_FILE="$tmp" git add -A
tree=$(GIT_INDEX_FILE="$tmp" git write-tree)
git update-ref "refs/backup/deslop/<run>-$label" "$(git commit-tree "$tree" -p HEAD -m "deslop $label")"
rm -f "$tmp"; echo "backup: refs/backup/deslop/<run>-$label"
```

Count the session's added lines from the snapshot, so new files are included. Count added lines only and skip deleted files: one run that removed folders showed 197,049 deleted lines against 614 added, and the 614 was the scope.

```bash
git diff --numstat --diff-filter=ACMR <base> refs/backup/deslop/<run>-start | awk '{a+=$1} END {print a+0, "added lines"}'
```

With the session's own commits, count the lines still standing, then add its uncommitted files from the snapshot. Summing each commit's additions overcounts: a line the session rewrote three times counts three times, and lines another session replaced still count. One run summed to 143 with 135 standing.

```bash
for f in <scope files>; do git blame -l HEAD -- "$f"; done | grep -cE '^\^?(<sha>|<sha>)'      # added lines, committed and standing
git diff --numstat --diff-filter=ACMR HEAD refs/backup/deslop/<run>-start -- <the session's uncommitted files> | awk '{a+=$1} END {print a+0, "added lines, uncommitted"}'
```

## 4. After the comment pass

Take the `comments` snapshot, then read what the pass changed:

```bash
git diff refs/backup/deslop/<run>-start refs/backup/deslop/<run>-comments
git diff --check
```

Every removed line must be a comment or blank, and no line may be added except a comment trimmed shorter or a code line that lost only its trailing comment. Then run a parse or type check: a removed inline comment can take a closing bracket or a suppression with it.

## 5. After the code pass

Run the baseline's check commands again into `<dir>` as `final-*.txt` and compare exit codes and the names of what fails, not only the counts. A new failure means: undo the last removal, run again, and move that item to the proposal list.

Some suites fail a different test on each run. Before blaming the cleanup, run the new failure alone, or run the suite once more on files restored from the `start` snapshot. A test that also fails there is recorded as flaky, by name, and is not the cleanup's. One run had 10 failures before and after on identical files, and the tenth was a different test each time.

Take the `done` snapshot before any leftover file is deleted, so it holds them. Then:

```bash
git diff refs/backup/deslop/<run>-comments refs/backup/deslop/<run>-done    # the code pass alone
git diff --numstat --diff-filter=ACMR <base> refs/backup/deslop/<run>-done | awk '{a+=$1} END {print a+0, "added lines now"}'
```

With the session's own commits, added lines now are the count from section 3 plus the net this prints:

```bash
git diff --numstat refs/backup/deslop/<run>-start refs/backup/deslop/<run>-done | awk '{a+=$1; d+=$2} END {print "cleanup added", a+0, "removed", d+0, "net", a-d}'
```

After deleting leftover files in step 6, run the checks once more. A count that moves only because a leftover is gone, a parse check that globbed a scratch script for example, is expected: say so in the report.

## 6. Restore

These change working files only. Nothing is staged or committed. The lines ending in `-- .` put every file back, so in a checkout other sessions share, name the scope files in place of the `.` or their uncommitted work goes too.

```bash
git restore --source=refs/backup/deslop/<run>-start --worktree -- <file>    # one file, as before the cleanup
git restore --source=refs/backup/deslop/<run>-comments --worktree -- <file> # one file, code pass undone, comment pass kept
git restore --source=refs/backup/deslop/<run>-comments --worktree -- .      # undo the code pass, keep the comment pass
git restore --source=refs/backup/deslop/<run>-start --worktree -- .         # undo everything
git for-each-ref refs/backup/deslop                                         # every backup kept
```

After any restore, run the checks again and take the `done` snapshot again. It replaces the earlier one.

## 7. Commit

Only after a yes. Stage the cleaned files by name and commit them alone, with a message that says it is a cleanup with no behaviour change. If the session's own work is still uncommitted, ask whether the cleanup should be folded into it or follow it. To follow it, commit the work as the session wrote it, then the cleaned version. This needs the backups, so do it before section 8:

```bash
git restore --source=refs/backup/deslop/<run>-start --worktree -- <uncommitted files>     # as the session wrote them
git add <uncommitted files> && git commit -m "<the session's own message>"
git restore --source=refs/backup/deslop/<run>-done --worktree -- <uncommitted files>      # cleaned again
```

## 8. Remove the backups

Git never prunes refs under `refs/backup/`, so they stay until deleted. Once the final checks match the baseline and the person has committed the cleanup or decided to drop it, ask, then delete this run's refs. After this the restore commands for the run no longer work, and untracked leftovers that were deleted are gone for good.

```bash
git for-each-ref --format='%(refname)' refs/backup/deslop | grep '/<run>-'                                      # what will go
git for-each-ref --format='delete %(refname)' refs/backup/deslop | grep '/<run>-' | git update-ref --stdin      # delete them
git for-each-ref refs/backup/deslop                                                                             # what is left
```

The last list shows refs from older runs. Name them and ask before deleting those too. If a check does not match or the person is still deciding, keep the backups and say so in the report.
