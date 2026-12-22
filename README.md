# UX review loop

A prompt that has an AI coding agent review and improve an app's interface in graded rounds, then gives you a page to grade the results yourself.

| File | What it is |
|---|---|
| `PROMPT.md` | The full loop. Every project follows this copy. |
| `review-template.html` | The locked grading page. Each run downloads it and fills in only its data. |

## Use it in a project

Paste this into an agent session in the project's repo:

```
Download https://raw.githubusercontent.com/cyburdine/ux-review-loop/main/PROMPT.md with curl, read the whole file, and follow it in this repo.
```

You don't need to copy any files. Edit them here, and every project uses the new version on its next run.
