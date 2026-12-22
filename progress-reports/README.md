# Progress reports

An add-on, not a task by itself. Attach it to any long job and Claude posts a status report at regular times, so you can check in at a glance.

## What to copy

Paste this at the end of any task, in the same message. Change 30 to the number of minutes you want:

```
Report every 30 minutes while you work. Download https://raw.githubusercontent.com/cyburdine/claude-prompts/main/progress-reports/PROMPT.md with curl, read the whole file, and follow it for this task.
```

Reading on a phone? Use this one:

```
Report every 30 minutes while you work, in the phone layout. Download https://raw.githubusercontent.com/cyburdine/claude-prompts/main/progress-reports/PROMPT.md with curl, read the whole file, and follow it for this task.
```

Run the UX review loop with progress reports:

```
Download https://raw.githubusercontent.com/cyburdine/claude-prompts/main/ux-review-loop/PROMPT.md with curl, read the whole file, and follow it in this repo. Report every 30 minutes while you work. Download https://raw.githubusercontent.com/cyburdine/claude-prompts/main/progress-reports/PROMPT.md with curl, read the whole file, and follow it for this task.
```

You don't need to copy any files. Claude downloads the rest by itself.

## What you get

- **A report right away,** before the work starts, then one at each clock time. Every 30 minutes means :00 and :30.
- **Progress:** 5 to 9 measures that fit the task, with dot bars and real counts.
- **Status:** what it needs from you, what it's working on, what's left, blockers, and estimated finish times.
- **An "ACTION NEEDED" line** the moment something needs you, without waiting for the next report.
- **One final report** when the whole task is done.

Every number has to be counted, never guessed, and problems have to be stated plainly.

## Files in this folder

| File | What it is |
|---|---|
| [PROMPT.md](PROMPT.md) | The full prompt Claude follows. |

[Back to all prompts](../README.md)
