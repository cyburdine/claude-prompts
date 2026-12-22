# Security review

Run it before you release something, or after big changes. A security team attacks a local copy of your app and reads through the code. A separate team fixes what they find, then fresh reviewers check the fixes.

## What to copy

Open a Claude session in your project's repo and paste this:

```
Download https://raw.githubusercontent.com/cyburdine/claude-prompts/main/security-review/PROMPT.md with curl, read the whole file, and follow it in this repo.
```

You don't need to copy any files. Claude downloads the rest by itself.

## What happens in a run

1. **Loads its memory** of earlier runs: what was found, what was fixed, and which risks you accepted.
2. **Maps the app:** every way in, who might attack it, and what they'd want.
3. **Scans it three ways:** free security tools, reading the code by hand, and attacking a local copy.
4. **Fixes what it finds,** worst first. Serious fixes get a permanent test that replays the attack, so the hole can't quietly come back.
5. **Checks with fresh reviewers,** plus a skeptic who tries to get around each fix. Fixes that break something or don't work are undone. This repeats for up to three rounds.
6. **Gives you a report** with a verdict (ready, ready with warnings, or not ready), what it couldn't test, and a short list of decisions.

## How it stays safe

- Only attacks a copy on your own computer, after checking it isn't connected to live data or real payment keys.
- Works on its own branch and never pushes.
- Never shows the value of a secret it finds.
- Keeps the report out of git, because it lists your weak spots.
- Never rewrites git history unless you say yes.

## When it's done

It stops at whichever comes first:

- **The goal:** two clean runs in a row, with no Critical, High or Medium problems left except risks you accepted.
- **The limit:** 3 runs. It then writes a final report and asks what to do with anything still open. Reaching the limit doesn't mean the app is safe, so check the verdict.

## Files in this folder

| File | What it is |
|---|---|
| [PROMPT.md](PROMPT.md) | The full prompt Claude follows. |

[Back to all prompts](../README.md)
