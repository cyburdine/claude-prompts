# Claude prompts

Reusable prompts for Claude. Each one has its own folder, with the full prompt in `PROMPT.md` and any files it needs beside it.

| Prompt | What it does |
|---|---|
| [ux-review-loop](ux-review-loop) | Reviews and improves an app's interface in graded rounds, then gives you a page to grade the results yourself. |

## Use a prompt in a project

Paste its line into a Claude session in the project's repo. You don't need to copy any files. Edit prompts here, and every project uses the new version on its next run.

### UX review loop

Start a run:

```
Download https://raw.githubusercontent.com/cyburdine/claude-prompts/main/ux-review-loop/PROMPT.md with curl, read the whole file, and follow it in this repo.
```

Switch over a project that is already running an older copy of the loop (paste once):

```
My UX review loop now lives at https://github.com/cyburdine/claude-prompts/tree/main/ux-review-loop. Download https://raw.githubusercontent.com/cyburdine/claude-prompts/main/ux-review-loop/PROMPT.md with curl and read the whole file.

Right now, only redo the grading page for the current run, following Step 4. Do not start a new round, re-grade anything, or change the state or backlog. Back up the old page and any answers I already gave first.

Show me the new page once, tell me how to open it, and wait for my approval.

After I approve, replace any copy of the loop's instructions saved in this repo with a note to download and follow that PROMPT.md at the start of every run.
```
