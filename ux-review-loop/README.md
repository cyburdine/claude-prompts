# UX review loop

Run it in an app's repo after a burst of feature work. It finds what's hard to use, fixes it, grades the result, and hands you a page to grade it yourself. You repeat it until every important task earns an A, or for 5 runs at most.

## What to copy

Open a Claude session in your project's repo and paste this:

```
Download https://raw.githubusercontent.com/cyburdine/claude-prompts/main/ux-review-loop/PROMPT.md with curl, read the whole file, and follow it in this repo.
```

To switch over a project that is already running an older copy of the loop (paste once):

```
My UX review loop now lives at https://github.com/cyburdine/claude-prompts/tree/main/ux-review-loop. Download https://raw.githubusercontent.com/cyburdine/claude-prompts/main/ux-review-loop/PROMPT.md with curl and read the whole file.

Right now, only redo the grading page for the current run, following Step 4. Do not start a new round, re-grade anything, or change the state or backlog. Back up the old page and any answers I already gave first.

Show me the new page once, tell me how to open it, and wait for my approval.

After I approve, replace any copy of the loop's instructions saved in this repo with a note to download and follow that PROMPT.md at the start of every run.
```

You don't need to copy any files. Claude downloads the rest by itself.

## What happens in a run

1. **Finds the platforms** the app ships on: web, iPhone and iPad, Android, and Mac.
2. **Sets up, the first time only.** It lists every task a customer does, ranks them by how often they happen, and saves starting screenshots. It also records a shared design system and grades a few best-in-class products to set the bar.
3. **Applies your last grades.** Your grades replace the panel's, your change requests go to the front of the line, and the graders adjust to your taste.
4. **Runs up to three rounds.** Each round takes the ten weakest tasks that matter most. A review panel of UX, design and marketing experts, made-up users and a skeptic walks through the real app. They also try clumsy use like double-clicks and refreshing halfway, check that saved data sticks, and look for promised features that are missing or broken. A separate team builds the fixes, then three fresh graders score them. If a round makes things worse, it is undone.
5. **Gives you the grading page.** You see one screenshot at a time, before and after, and agree or give your own grade. You can ask for changes, and you answer any decisions it left for you.

## How it grades

Each task gets a grade from A+ to F on each platform, based on twelve things: finishing without help, effort, clarity, guidance, error recovery, looks, wording, accessibility, speed, screen sizes, native feel, and working the same on every platform. A task can't get an A until the skeptic fails to find a reason against it.

## What it changes in your repo

- Works on its own branch and opens one pull request at the end. It never pushes to the main branch or deploys.
- Uses test data only, never production or real customer accounts.
- Keeps its notes, screenshots and grades in a `ux-review/` folder, and its to-do list in GitHub Issues.
- Stops starting new rounds after about 3 hours unless you give it a different budget.

## When it's done

It stops at whichever comes first:

- **The goal:** every task people do at least weekly, or the 20 most common if that's fewer, holds an A or better for two runs in a row on every platform. There also can't be any gaps between platforms you haven't approved, or stuck tasks waiting on your decision.
- **The limit:** 5 runs. It then writes a final report and asks what to do with anything still short of an A.

To keep going after that, tell it to start a new cycle or add one more run.

## Files in this folder

| File | What it is |
|---|---|
| [PROMPT.md](PROMPT.md) | The full prompt Claude follows. |
| [review-template.html](review-template.html) | The locked grading page. Each run downloads it and fills in only its data. |

[Back to all prompts](../README.md)
