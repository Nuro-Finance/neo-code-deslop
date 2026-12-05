# Slop list

What to remove, what to keep, and how to decide. Applies to lines the session added or changed. The project's own conventions come first: look for them in its agent instructions, contributing guide or style guide. Where those say nothing, the file's own style is the convention.

## The test for a comment

Ask in order. Stop at the first yes and keep the comment.

1. Does a tool read it? That means a build, lint, type or doc-generation step gives a different result without it. Showing up on hover in an editor does not count.
2. Does it state a fact the code cannot express: a reason, a limit, a unit, an order that matters?
3. Would it help a maintainer who never saw this change?

Words that describe the change or the day it was made fail question 3: `now`, `today's`, `new`, `old`, `earlier`, `previously`, `no longer`, `for now`. Cut the time words and keep the lasting fact. A trim only deletes words; when the fact cannot stand without writing new ones, delete the comment. The same words about the program itself are fine: `// the new parser` goes, `// a new run starts from the picker` stays.

Count by comment, not by line: a block of adjacent comment lines is one, and a trailing comment taken off a code line is one removed.

Three noes: delete. Part useful: trim to that part. Unsure: keep it and list it as borderline. Contradicts the code: change nothing and report it.

## Comments to remove

| Kind | Example |
|---|---|
| Narration of the next line | `// increment the counter` above `count++` |
| Step labels that repeat the structure | `// Step 2: validate input` above `validate(input)` |
| Change narration | `// now uses the new helper`, `// fixed per review`, `// removed old logic` |
| Wording tied to the day it was written | `// today's name for the queue`, `// an earlier version kept this in memory`, `// the new parser` |
| The same fact twice | one sentence repeated on a type's field and on each component it passes through; keep it once, on the declaration that owns it |
| Signature echo | a doc block that lists `@param name the name` and nothing else |
| Tutorial on ordinary syntax | `// map over the array and return a new one` |
| Banners in a short file | `// ======== HELPERS ========` |
| Closing-brace labels | `} // end if` |
| Commented-out code | the old version left above the new one; version control has it |
| Filler and hedging | `// robust error handling`, `// safely parse` with no stated contract, `// should work for most cases` |
| Empty blocks | `/** */`, a bare `//` |
| Emoji and cheerleading | `// ✅ done!` |

## Comments to keep

- Licence and copyright headers, shebangs, generated-file markers, build tags.
- Lint, type, coverage and formatter directives, with their reason. One for a tool the project does not run stays too, listed as borderline.
- Doc tags and structured annotations a tool consumes; docstrings in languages that expose them at runtime.
- Public API documentation the project requires: units, errors, side effects, ownership, thread safety.
- Why a non-obvious choice was made; workarounds, with the bug they work around.
- Security, performance, protocol and business-rule notes.
- Links to an issue, spec or upstream bug that backs a current decision.
- Explanations of a hard regex, formula, algorithm or wire format.
- History a maintainer needs, pinned to a version or date: `// before 2.0 this was a string; stored rows may still hold one`.
- A to-do or fix-me note that says what and when. A vague one is flagged, not deleted.
- Section comments that help navigation in a long config or declarative file.

## Code: remove without asking

Only when the session added it and the checks agree, and only after the proof below.

- Debug output: `console.log`, `print`, `dbg!`, dump calls, temporary timers.
- Imports, variables, parameters and helpers the session added that nothing uses.
- A variable that only renames another one line later.
- Imports placed inside a function when the file keeps them at the top; move them up.

## Proving something is unused

A passing type check is not proof. On one clean-up it missed three kinds of use: a script that loaded a source file by path, tests that bundled a file and read its exports by name, and a test that wrote an import into a generated file. Two of those would have broken silently.

1. Search every file for the name, tests, scripts, styles, config and files not yet committed included: `git grep -n --untracked -- '<name>'`.
2. Search for the file's own name wherever code is loaded by path: dynamic imports and loaders, spawn and fork targets, package scripts, a config's `main`, HTML script tags, launch configs. In that clean-up 8 of 15 files a scanner called unused were entry points started this way.
3. Treat a scanner's list as candidates and count the symbols yourself. One scan flagged 643: 17 were dead, 56 were false positives, and 517 were used inside their own file.
4. Something used only inside its own file stays; dropping its `export` is a proposal. So is removing something the session exported that nothing uses yet: it may be the public surface, or unfinished.
5. Read the diff of each removal. A doc comment that goes with a deleted symbol can be the only explanation of the module; keep it and say so.
6. A removal can orphan what it used. Compare the unused warnings before and after, for example from `tsc --noUnusedLocals`, and remove only the new ones.
7. Run the full tests afterwards, not only the type check. Tests are what caught the bundled exports.

## Code: propose, apply after a yes

List each with file, line, what it is and why it looks unneeded.

| Kind | Looks unneeded when | Keep when |
|---|---|---|
| Null or type guard | the caller is internal and already validated | input comes from a user, the network, a file or another service, or the type checker needs it to narrow |
| Try and catch | it only logs and rethrows, or swallows the error, and the rest of the file does not do this. Leave the statement inside as written | the failure is expected and handled with a real fallback |
| Cast to `any`, loose assertion, non-null `!` | it hides a type error the session introduced | the type system truly cannot express it, and a comment says so |
| Suppression with no reason | it was added to quiet a new warning | it names the rule and the reason |
| Duplicate helper | the project already has one that does the same | behaviour differs in a way that matters |
| Compatibility shim, fallback, feature flag, re-export or `_old` variable kept for a removed path | nobody asked for the old path to keep working | a caller still depends on it |
| Extra validation | a layer above already rejects the value | this is the layer that owns the rule |
| New abstraction for one use | one caller, no second in sight | the project's pattern requires it |
| Docstring or type annotation on code the task did not change | the rest of the file has none | the project requires them |
| Style declaration that never applies | a more specific rule the session also wrote always overrides it | the element can appear outside that rule's reach |
| Class name, selector or config key with nothing behind it | the search finds no rule, no match and no reader | a script or test looks it up by name |
| Nesting an early return would flatten | the session wrote the whole block and the file returns early elsewhere | the file nests this way throughout |

## Flag only

Never repair these in a cleanup. They are findings for the person. Where an item is also on a removal list, flag wins: an unused placeholder value is flagged, not deleted.

- Tests the session skipped, deleted or loosened.
- A comment that disagrees with the code beside it, whoever wrote it. Check the comments just above and below each session change: an older one the change made untrue is the session's doing even though the line is not.
- Hard-coded secrets, addresses or personal paths.
- A file the session changed that has nothing to do with the task, or a feature or option nobody asked for.
- A placeholder standing in for real work: an empty body, `// ... rest unchanged`, a stub to-do, a value like `YOUR_API_KEY`. Deleting the comment would hide the gap.
- An import of a file, name or package that does not exist or is missing from the manifest.
- Slop in lines the session did not write. Report it and leave it.
- Anything else that looks like a bug: one line each, marked unverified.

## Leftover files

Created by the session, not part of the product: scratch scripts, one-off test harnesses, notes and summary reports, `.bak` and `.orig` copies, saved output. List them with sizes and ask before deleting. Before a file goes, run step 2 of "Proving something is unused" on its name. If a note holds something worth keeping, say so.

## Report shape

```
Scope: <n> files, base <short id> or commits <short ids>
Added lines: <before> -> <after> (removed lines and deleted files not counted)
Comments: <n> removed, <n> trimmed, <n> kept as borderline
Code: <n> removed (debug, unused), <n> proposed, <n> approved and applied
Flagged: <list>
Checks: types <same | same, n failing | differs: what | none>, lint <...>, tests <...>, other <name: ...>, flaky <names>
Leftover files: <n> listed, <n> deleted after a yes, <lines> lines
Backups: refs/backup/deslop/<run>-start, -comments, -done, <kept or deleted>
```

Fill every number from a command's output. A pass that finds nothing to remove is a valid result: hand over the report, the borderline list and the flags, and say there is no diff.
