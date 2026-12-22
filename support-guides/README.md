# Support guides

Run it with each release. It works out what people do with your app and writes one how-to guide for each task, with a caption and a screenshot for every step. The button or box to use is outlined in red, and the rest is dimmed.

## What to copy

Open a Claude session in your project's repo and paste this:

```
Download https://raw.githubusercontent.com/cyburdine/claude-prompts/main/support-guides/PROMPT.md with curl, read the whole file, and follow it in this repo.
```

You don't need to copy any files. Claude downloads the rest by itself.

## What happens in a run

1. **Learns the app:** how to start it, what it can do, and who uses it.
2. **Lists the tasks** a user would search for, most common first, such as "How do I add a new user?"
3. **Checks what changed.** It replays every existing guide and only redoes the ones that no longer match the app.
4. **Captures each task** on a test copy with made-up data, and saves the click path so it can replay it next time.
5. **Tests each guide with a fresh reader** who follows only the written steps. If they get stuck, the guide gets fixed.
6. **Gives you a report:** what's new, what changed, what it couldn't capture, and any bugs it found.

## What to expect

- The first run asks you a few questions. Later runs just go, and save any questions for the report.
- It stops starting new batches after about 3 hours unless you give it a different budget. The next run picks up where it left off.
- It works on its own branch and opens a pull request. It never pushes to the main branch.
- Screenshots are always in light mode, and phone apps get phone-shaped ones.
- `guide-template.html` is the locked guide page. A portal can read the steps from its data block and show them in its own design.

## Files in this folder

| File | What it is |
|---|---|
| [PROMPT.md](PROMPT.md) | The full prompt Claude follows. |
| [guide-template.html](guide-template.html) | The locked guide page. Each guide is a copy with its own steps filled in. |

[Back to all prompts](../README.md)
