# Claude prompts

Reusable prompts for Claude. Each one has its own folder, with the full prompt in `PROMPT.md` and any files it needs beside it.

| Prompt | What it does |
|---|---|
| [ux-review-loop](ux-review-loop) | Reviews and improves an app's interface in graded rounds, then gives you a page to grade the results yourself. |
| [progress-reports](progress-reports) | An add-on for any long task. Claude posts a status report on a schedule while it works. |
| [security-review](security-review) | Finds security problems, proves them, fixes them, and checks the fixes with fresh reviewers. |
| [support-guides](support-guides) | Studies an app and writes click-through how-to guides for a support portal. |
| [product-website](product-website) | Builds a public website for an app, then keeps it current with each release. |

The [shared](shared) folder holds rules that more than one prompt uses. You never paste these yourself:

- `CLEANUP.md`: how every prompt tidies up after itself. It only removes temporary things that run made, never your own files or branches.
- `BANNED-WORDS.md`: words and patterns to avoid in anything written for the public. Add a word here and it's banned in every project.

## Use a prompt in a project

Paste its line into a Claude session in the project's repo. You don't need to copy any files. Edit prompts here, and every project uses the new version on its next run.

### UX review loop

Run it in an app's repo after a burst of feature work. It finds what's hard to use, fixes it, grades the result, and hands you a page to grade it yourself. You repeat it until every important task earns an A, or for 5 runs at most.

**What happens in a run**

1. **Finds the platforms** the app ships on: web, iPhone and iPad, Android, and Mac.
2. **Sets up, the first time only.** It lists every task a customer does, ranks them by how often they happen, and saves starting screenshots. It also records a shared design system and grades a few best-in-class products to set the bar.
3. **Applies your last grades.** Your grades replace the panel's, your change requests go to the front of the line, and the graders adjust to your taste.
4. **Runs up to three rounds.** Each round takes the ten weakest tasks that matter most. A review panel of UX, design and marketing experts, made-up users and a skeptic walks through the real app. They also try clumsy use like double-clicks and refreshing halfway, check that saved data sticks, and look for promised features that are missing or broken. A separate team builds the fixes, then three fresh graders score them. If a round makes things worse, it is undone.
5. **Gives you the grading page.** You see one screenshot at a time, before and after, and agree or give your own grade. You can ask for changes, and you answer any decisions it left for you.

**How it grades**

Each task gets a grade from A+ to F on each platform, based on twelve things: finishing without help, effort, clarity, guidance, error recovery, looks, wording, accessibility, speed, screen sizes, native feel, and working the same on every platform. A task can't get an A until the skeptic fails to find a reason against it.

**What it changes in your repo**

- Works on its own branch and opens one pull request at the end. It never pushes to the main branch or deploys.
- Uses test data only, never production or real customer accounts.
- Keeps its notes, screenshots and grades in a `ux-review/` folder, and its to-do list in GitHub Issues.
- Stops starting new rounds after about 3 hours unless you give it a different budget.

**When it's done**

It stops at whichever comes first:

- **The goal:** every task people do at least weekly, or the 20 most common if that's fewer, holds an A or better for two runs in a row on every platform. There also can't be any gaps between platforms you haven't approved, or stuck tasks waiting on your decision.
- **The limit:** 5 runs. It then writes a final report and asks what to do with anything still short of an A.

To keep going after that, tell it to start a new cycle or add one more run.

**Paste-in lines**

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

### Progress reports

An add-on, not a task by itself. Attach it to any long job and Claude posts a status report at regular times, so you can check in at a glance.

**What you get**

- **A report right away,** before the work starts, then one at each clock time. Every 30 minutes means :00 and :30.
- **Progress:** 5 to 9 measures that fit the task, with dot bars and real counts.
- **Status:** what it needs from you, what it's working on, what's left, blockers, and estimated finish times.
- **An "ACTION NEEDED" line** the moment something needs you, without waiting for the next report.
- **One final report** when the whole task is done.

Every number has to be counted, never guessed, and problems have to be stated plainly.

**Paste-in lines**

Add this to the end of any task, and change 30 to the number of minutes you want:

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

### Security review

Run it before you release something, or after big changes. A security team attacks a local copy of your app and reads through the code. A separate team fixes what they find, then fresh reviewers check the fixes.

**What happens in a run**

1. **Loads its memory** of earlier runs: what was found, what was fixed, and which risks you accepted.
2. **Maps the app:** every way in, who might attack it, and what they'd want.
3. **Scans it three ways:** free security tools, reading the code by hand, and attacking a local copy.
4. **Fixes what it finds,** worst first. Serious fixes get a permanent test that replays the attack, so the hole can't quietly come back.
5. **Checks with fresh reviewers,** plus a skeptic who tries to get around each fix. Fixes that break something or don't work are undone. This repeats for up to three rounds.
6. **Gives you a report** with a verdict (ready, ready with warnings, or not ready), what it couldn't test, and a short list of decisions.

**How it stays safe**

- Only attacks a copy on your own computer, after checking it isn't connected to live data or real payment keys.
- Works on its own branch and never pushes.
- Never shows the value of a secret it finds.
- Keeps the report out of git, because it lists your weak spots.
- Never rewrites git history unless you say yes.

**When it's done**

It stops at whichever comes first:

- **The goal:** two clean runs in a row, with no Critical, High or Medium problems left except risks you accepted.
- **The limit:** 3 runs. It then writes a final report and asks what to do with anything still open. Reaching the limit doesn't mean the app is safe, so check the verdict.

**Paste-in line**

```
Download https://raw.githubusercontent.com/cyburdine/claude-prompts/main/security-review/PROMPT.md with curl, read the whole file, and follow it in this repo.
```

### Support guides

Run it with each release. It works out what people do with your app and writes one how-to guide for each task, with a caption and a screenshot for every step. The button or box to use is outlined in red, and the rest is dimmed.

**What happens in a run**

1. **Learns the app:** how to start it, what it can do, and who uses it.
2. **Lists the tasks** a user would search for, most common first, such as "How do I add a new user?"
3. **Checks what changed.** It replays every existing guide and only redoes the ones that no longer match the app.
4. **Captures each task** on a test copy with made-up data, and saves the click path so it can replay it next time.
5. **Tests each guide with a fresh reader** who follows only the written steps. If they get stuck, the guide gets fixed.
6. **Gives you a report:** what's new, what changed, what it couldn't capture, and any bugs it found.

**What to expect**

- The first run asks you a few questions. Later runs just go, and save any questions for the report.
- It stops starting new batches after about 3 hours unless you give it a different budget. The next run picks up where it left off.
- It works on its own branch and opens a pull request. It never pushes to the main branch.
- Screenshots are always in light mode, and phone apps get phone-shaped ones.
- `guide-template.html` is the locked guide page. A portal can read the steps from its data block and show them in its own design.

**Paste-in line**

```
Download https://raw.githubusercontent.com/cyburdine/claude-prompts/main/support-guides/PROMPT.md with curl, read the whole file, and follow it in this repo.
```

### Product website

Run it once to build the site, then again with each release.

**What happens on the first run**

1. **Studies the app** to learn what it does and who it's for.
2. **Shows you 2 or 3 homepage designs** and waits. You pick one, mix parts, or ask for more.
3. **Locks the design you picked,** so the look never drifts.
4. **Builds the site** with real screenshots taken from a test copy with made-up data.
5. **Reviews it** with a copy editor and three made-up customers who see only the website, for up to three rounds.
6. **Opens a pull request.** Nothing goes live until you approve it.

**What happens after that**

- It finds what changed in the app and updates only those parts. Pages you already approved stay word for word.
- If nothing users can see has changed, it stops there.
- If the last pull request is still open, it adds to that one.
- To change the look, add the word "redesign" to your message.

**What it won't do**

- Claim anything that isn't built and working. No "coming soon", and no made-up numbers or quotes.
- Publish customer names, internal notes, security details or real data.

**Paste-in line**

```
Download https://raw.githubusercontent.com/cyburdine/claude-prompts/main/product-website/PROMPT.md with curl, read the whole file, and follow it in this repo.
```
