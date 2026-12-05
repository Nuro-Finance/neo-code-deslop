<h1 align="center">Neo's code deslop</h1>

<p align="center">
  <b>Strip the slop a coding session leaves, before review.<br>An agent skill for Claude Code, Codex, Cursor or any chat.</b>
</p>

<p align="center">
  <a href="LICENSE"><img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-blue"></a>
  <img alt="Works with Claude Code" src="https://img.shields.io/badge/Claude%20Code-skill-d97757">
  <img alt="Works with Codex and Cursor" src="https://img.shields.io/badge/Codex%20%26%20Cursor-AGENTS.md-black">
</p>

---

Your agent finished the job and left a trail: comments that repeat the code, debug output, guards against things that cannot happen, a scratch file or two. None of it is a bug. All of it is more for a reviewer to read.

This skill is the second pass that takes it out:

- **Only the session's lines.** It works from the session's own commits, even when other sessions committed to the same branch in between. Old code and other people's work are left alone.
- **Comments first, code second.** Two separate passes, each one backed up inside git and undoable on its own.
- **Risky removals wait for your yes.** Debug output and unused additions come out. Guards, try and catch, casts and shims arrive as a list with file, line and reason.
- **The why stays.** Licence headers, lint directives, workarounds and anything a tool reads are kept. A comment that disagrees with the code is reported, never quietly fixed.
- **Checks must match.** Your tests, type check and lint run before and after, and the results have to be the same, by name.

On a seeded test project it removed all 11 planted junk comments and all 5 debug and unused leftovers, kept all 13 lines that had to stay, and took the session's added lines from 105 to 87 with the same test results before and after.

## Use it

**Claude Code:** copy the skill into your project, then say "deslop this session".

```bash
npx degit Nuro-Finance/neo-code-deslop/.claude/skills/code-deslop .claude/skills/code-deslop
```

**Codex, Cursor and others:** clone this repo next to your project, or copy `AGENTS.md` and the `.claude/` folder in. `AGENTS.md` points at the skill.

**ChatGPT or any chat:** paste [`SKILL.md`](.claude/skills/code-deslop/SKILL.md) at the start.

**Reading it yourself:** [`guide.html`](.claude/skills/code-deslop/guide.html) is the whole method on one page, with the commands to do it by hand.

## What you get back

- The list of files that were in scope, and the lines the session added, before and after.
- How many comments were removed, trimmed and kept as borderline.
- Each code removal, and which ones you approved.
- Check results before and after, matching.
- Anything it only flagged: a skipped test, a placeholder left where code should be, a comment the change made untrue.

## Contributing

This repo is the home of the code deslop playbook. Open issues and pull requests here; Neo pulls the skill from this repo, so nothing you merge gets overwritten. The most useful pull request is a slop pattern from a real session, with the line that should go and the line next to it that should stay.

## More free playbooks

[neo-playbooks](https://github.com/Nuro-Finance/neo-playbooks) lists every free playbook for building with AI agents. Star it to hear about new ones.

## Licence

MIT. Built with Neo.
