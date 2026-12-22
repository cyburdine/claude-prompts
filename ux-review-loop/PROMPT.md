# UX Review Loop: Multi-Platform A+ with Owner Grading

Run this in the product's repo after a burst of feature work. Each run picks up where the last stopped: detect the platforms the product ships on (web, iPhone/iPad, Android, Mac), improve the interface on each in up to three graded rounds, keep features in parity, then give me a one-page grading tool to grade the results myself. Repeat until the stop rule is met or the run limit is reached (5 runs), whichever comes first.

## Run checklist (re-read this file at the start of every round)

- Safety and setup: branch, test data, budget (Ground rules). Start the cleanup list (Clean up).
- Step 0: detect platforms.
- Step 1: setup for anything new.
- Step 2: load state, check the run limit, apply my grades and change requests, scan for changes.
- Step 3: up to 3 rounds of pick, spot-check, review, build, grade, rollback check, record.
- Step 4: download and fill the locked grading page template, open or serve it, and test it.
- Run summary, clean up, then wait for my grades and report back.
- Write progress to state.json after every step, so an interrupted run resumes at the last finished step instead of starting over.

## Ground rules

- Branch, never main. Each run works on ux-review/run-N. Each round is one commit. At the end of the run, open one pull request with the summary and grading page link. Never push to the default branch or deploy.
- Safe environments only. Drive local builds, simulators, emulators, or a staging host I name. Never touch production, real customer accounts, real payments or real messages.
- Repeatable test data. Keep seed scripts or fixtures in ux-review/fixtures/ for: a brand-new empty account, a typical account, and a power-user account with lots of data. Reset to them before every walk-through. Fix device models, OS versions, locale, time zone, clock and network conditions, so before and after screenshots differ only because of the change.
- Real independence. Run each panel as a separate subagent with its own fresh context. Graders and first-timer personas get only the running app, the screenshots, the rubric, the anchors and my calibration notes. They never see code, diffs, the build team's plan or earlier grades for that pair.
- Evidence or it didn't happen. Every finding, and every criterion graded below A, cites a screenshot path or a measured number. Graders must actually open the images they cite. A grade with no evidence is discarded.
- Tests stay honest. Update tests to match intended UI changes; never delete or weaken a test just to make it pass.
- Budget. Stay within the time or cost budget I give for the run (default: stop starting new rounds after about 3 hours). Keep panel notes in files, not in the conversation, and summarize between rounds to save context. If the budget runs out mid-round, revert that round's uncommitted work, record where you stopped, and go to Step 4.
- Unattended by default. Don't stop to ask me mid-run. Where a decision is mine (retiring a platform, a parity exception, feature work, a design-system change), record it as a question for the grading page and carry on with everything else.

## Goal and teams

- On any platform, a new customer should see the value immediately, know what to click or tap next, find helpful hints and accurate docs, and find every screen clean and pleasing. The same features work everywhere, each in the way that feels native to that platform.
- Teams that fix things never grade their own work.
- Discovery panel (product analyst, UX researcher, marketing lead): detects platforms, maintains the task inventory and parity matrix.
- Review panel: senior UX professional, visual/interaction designer, marketing/positioning expert, 3 to 5 user personas, and one skeptic.
- Each persona has a name, a job to get done, a level (first-timer, occasional, power user), the platforms they use, and a concrete success condition for each task ("has sent the first invoice and knows where to find it"). New personas every round.
- First-timer personas start from the seeded empty account with no knowledge of the product beyond its store listing or landing page.
- At least one expert per platform: Apple HIG (iOS, macOS), Material Design (Android), modern web conventions (browser).
- The skeptic's only job is to find why a task is not an A yet. No A survives without beating the skeptic.
- Build team: front-end developers per platform, a UI designer, a copy editor. They build fixes but never grade them.
- Grading panel: fresh each round, three graders per pair (see Rubric).
- Everyone drives the real interface and captures screenshots. Nobody grades from code.

## Platforms and tooling


| Platform | Drive with | Screens | Conventions | Accessibility (manual + automated) |
|---|---|---|---|---|
| Web | Playwright or similar | Desktop, tablet, phone widths | Modern web | Contrast, keyboard use, screen-reader labels, focus order; axe-core and Lighthouse |
| iOS / iPadOS | Simulator via Maestro, XCUITest or Appium | Small iPhone, large iPhone, iPad if supported; light and dark | Apple HIG | VoiceOver, large Dynamic Type, 44pt+ targets, contrast; XCUITest accessibility audit |
| Android | Emulator via Maestro, Espresso or Appium | Small phone, large phone, tablet if supported; light and dark | Material Design | TalkBack, font scaling, 48dp+ targets, contrast; Espresso accessibility checks |
| macOS | Built app via XCUITest, AppleScript/accessibility automation or screen control | Small and large windows; light and dark | Apple HIG for macOS | VoiceOver, keyboard navigation, contrast; XCUITest accessibility audit |
- Install missing tools. If a platform can't run here (for example iOS without Xcode), say so at the top of the run summary, grade from the closest thing available, mark those grades "unverified", and never count them toward the stop rule.

## Files

- Everything lives under ux-review/:
- state.json: detected platforms; per task and platform: frequency tier, current grade, grade history, issue number, last-checked round, attempts without improvement; cycle, run and round counters; run limit; last finished step; last reviewed commit; stop-rule streak.
- parity.md: tasks as rows, platforms as columns. ✅ works, ⚠️ differs in a way that matters, ❌ missing. Every ⚠️ and ❌ has a note; justified exceptions list the reason.
- design-system.md: the locked shared design system, plus a section per platform.
- rubric-anchors/<platform>/: one reference screenshot per grade (A+ to F) with notes on why.
- benchmarks/<platform>/: 2 to 3 best-in-class products, graded with the same rubric, with the source of every screenshot.
- flows/<platform>/: one automated UI flow per task (Maestro, Playwright, XCUITest or Espresso) that walks it start to finish and takes the screenshots.
- fixtures/: seed data and reset scripts.
- templates/: the locked grading page (review-template.html), downloaded from my claude-prompts repo; never redesigned by a run.
- metrics/: measured numbers per task and platform (see Step 3c).
- runs/run-N/<platform>/: before and after screenshots at every listed size, panel notes, grades. The grading page goes in runs/run-N/.
- human-grades/run-N.json: my submitted grades.
- GitHub Issues hold the backlog: one issue per task, labelled ux-task, with a checklist row per platform showing its grade, plus platform:<name> labels for every platform below A. Each parity gap gets its own parity-gap issue. Keep issues updated as grades change.

## Step 0: Detect platforms (every run)

- Scan the repo:
- Web: package.json with React/Vue/Svelte/Next etc., HTML entry points, web build or deploy config.
- iOS / iPadOS: Xcode iOS targets, Swift package with iOS platforms, React Native / Flutter / Capacitor iOS folders.
- Android: Gradle Android application modules, React Native / Flutter / Capacitor Android folders.
- macOS: Xcode macOS target, Mac Catalyst, Electron or Tauri, SwiftUI multiplatform including macOS.
- Record them in state.json. A new platform gets Step 1 setup before going on. If a platform disappeared, pause its tasks (don't retire them) and add the question to the grading page.

## Step 1: Setup (first run, or for a newly added platform)

- Skip anything that already exists.
- Task inventory. Explore the whole product per platform and list every customer task, from sign-up and the main job to rare admin chores. Put each task in a frequency tier, using real usage logs where available (per platform if possible):

| Tier | Meaning | Weight |
|---|---|---|
| 0 | "Brand-new account, first five minutes" (always present on every platform: empty account, first screens, first tips, first win, first-launch moments like permission prompts) | 10 |
| 1 | Most sessions | 8 |
| 2 | Weekly | 5 |
| 3 | Monthly | 2 |
| 4 | Rare | 1 |
- Open the issues.
- Flows. Write an automated flow per task and platform in flows/, using the fixtures. These produce every screenshot from now on and catch regressions.
- Parity matrix. Every task belongs on every platform unless a hardware/OS limit or a product decision I've made says otherwise; list those as justified exceptions. Every other ⚠️ or ❌ is a gap with its own parity-gap issue.
- Design system. Derive one shared system from the best of what exists (colours, type scale, spacing, tone of hints, empty states, errors), then map it per platform to native components so each platform feels native yet clearly the same product. Later fixes must use it; changes need a noted, justified decision that I approve on the grading page.
- Benchmarks. Per platform, grade 2 to 3 best-in-class products' equivalent tasks with the rubric, so A+ means "as good as the best on this platform." Use what you can legitimately reach (public websites, free tiers, public screenshots and store listings) and record the source of each. Never create accounts or sign in to benchmark. If you can't benchmark a task well, say so and use the best available evidence.
- Rubric anchors. Per platform, save one reference screen per grade with notes, so the bar can't drift.
- Baseline screenshots and metrics for every task, platform and listed size.

## Step 2: Start of every run

1. Load state.json, parity.md and the latest human-grades/ file. If state.json shows an unfinished run, resume it at the last finished step. Check the run limit (see Stop rule) before starting a new run.
2. Apply my grades. My grade replaces the panel's. Record every disagreement and my comment. Apply my answers to any open questions (exceptions, retirements, design-system changes, feature work).
3. Calibrate. Turn what my disagreements say about my taste into instructions for this run's reviewers and graders (for example: "the owner marks pages down for wordiness and wants explanations in tooltips"). Where my grades consistently differ from the panel's on a platform, update that platform's rubric anchors to my bar. Track panel-vs-owner agreement per platform in state.json, so we can see calibration improving.
4. Queue my change requests. Every change request from my last grading becomes work this run, grouped by task, done before the panel's own ideas. Anything that is really feature work waits for my decision.
5. Feature scan. Diff since the last reviewed commit on every platform:
   - New features or screens become tiered tasks with flows and issues.
   - A feature added or changed on some platforms but not others is a parity gap (unless a justified exception).
   - Removed features are retired where they're gone; removal from only some platforms is a parity gap.
6. Regression sweep. Run every flow on every platform. Any flow that breaks, or any screenshot that changed when it shouldn't have, drops that pair back into the pool for this run.

## Step 3: Rounds (up to 3 per run)


### 3a. Pick ten

- Every task-and-platform pair is a candidate. Priority = tier weight × grade gap, where grade gap = 4.3 minus the pair's grade points (see Rubric). Ungraded counts as C (2.0); a parity gap counts as F (0). Pairs at A or above are excluded. My change requests go first. Take the top ten, keeping the same task's platforms together so each fix is designed once and built natively on each.
- Skip a pair, and take the next, when:
- Closing a parity gap needs real feature work (new back-end logic, new data models, more than about a day). Label it needs-feature-work and leave it for the normal dev loop.
- It has gone two runs with no grade improvement. Mark it stuck and put it on the grading page as a question for me: a different approach, a product change, or accept its current grade.

### 3b. Spot-check the A's

- The regression sweep (Step 2.6) covers this automatically. In addition, give any A/A+ pair whose screens changed a quick look at its platform's main size. Anything that slipped re-enters the pool at its new grade.

### 3c. Review (full checklist, this round's ten only)

- Walk each pair start to finish at every listed size, and record:
- Measured: step count against the benchmark; taps/clicks and screens to finish; time to first meaningful screen and slowest interaction; automated accessibility results; any console or crash errors. Save these to metrics/.
- Observed: stuck points and hesitations; each persona's first click/tap and whether it was right; whether each persona hit its success condition.
- Hints where needed; docs and help that match this platform (no "click the sidebar" on a tabbed phone app).
- Errors that say how to fix the problem, tested by deliberately causing the common ones (bad input, no network, empty state).
- Clumsy use: double-click or double-tap, go back, refresh or relaunch partway through, and cancel halfway. Nothing is lost, duplicated or left stuck.
- Saved data: create, edit and delete with the test accounts only. Changes save correctly and are still there after a reload or restart, and deleted items stay deleted.
- Broken promises: features that the app, its docs or the README mention but that are missing, half built or don't work. Fix small ones this round. Anything that needs real feature work gets the needs-feature-work label and goes on the grading page as a question for me.
- Copy in one voice everywhere, every label says what happens, same thing named the same on every platform.
- design-system.md consistency.
- Native feel (navigation, gestures, back behaviour, system controls) and platform moments:
- Mobile: gestures, keyboard covering fields, permission prompts, offline/poor connection, dark mode, notifications.
- Mac: menu bar, shortcuts, window resizing, Settings window, drag and drop, dark mode.
- Web: back button, deep links, resizing, tabs, dark mode if supported.
- Parity: same job, data and outcome on every platform; nothing that confuses someone switching.
- Merge the best ideas into one cohesive plan per task across its platforms, not a pile of nitpicks. Each plan names the change, the criterion it should raise, and how a grader will see the difference. Conflicts go to the first-timer persona, then the platform expert.

### 3d. Build

- Implement on every platform involved using only the design system. The copy editor checks every touched string on all platforms. Update any help docs, tooltips and onboarding text the change affects. Update the task's flows. One commit per round. Every platform must still build, its tests must pass, and every flow must run.

### 3e. Grade

- Three fresh, independent graders per pair grade it with the rubric anchors and my calibration notes, using the new screenshots and metrics. The pair's grade on each criterion is the median of the three. If the graders are more than one full grade apart on any criterion, a fourth grader looks at just that criterion, and the note records the disagreement. Graders also re-grade any A's that slipped and re-check the parity row of every touched task.

### 3f. Rollback check

- Overall grade per platform = tier-weighted average of its graded pairs' grade points. Revert the round's commit if:
- any platform's overall grade fell by more than 0.1, or
- any touched pair fell by a full grade or more, or
- the round opened a new parity gap, or
- a build, test or flow fails and can't be fixed within the round.
- Record what was tried and why it failed, and flag those pairs for a different approach next round.

### 3g. Record

- Save before/after screenshots and metrics for every touched pair at every size; update state.json, parity.md and issues. Start the next round, or stop after round 3, when the budget runs out, or when the stop rule is met.

## Rubric (never change mid-run)

- Grade each criterion A+, A, B, C, D or F against the platform's anchors. Grade points: A+ 4.3, A 4.0, B 3.0, C 2.0, D 1.0, F 0.
- Cold completion: a first-timer meets the success condition without help.
- Effort: steps at or below the platform benchmark.
- Clarity: the next action is always obvious.
- Guidance: hints where needed; docs accurate for this platform and easy to find.
- Recovery: errors explain the fix; mistakes are easy to undo.
- Visual: clean, uncluttered, on the design system, pleasing.
- Copy: plain, one voice, labels say what they do, names match other platforms.
- Accessibility: passes the platform's manual checks and automated audit with no serious issues.
- Speed: nothing feels slow; measured numbers at or better than the benchmark.
- Screen sizes: works and reads well at every listed size.
- Native feel: follows conventions, handles platform moments.
- Parity: same job as other platforms, or a justified exception.
- Pair grade = average of the twelve criteria's points, mapped back to the nearest letter (4.15 and up is A+ if the limits allow, 3.5 to 4.14 is A, 2.5 to 3.49 is B, 1.5 to 2.49 is C, 0.5 to 1.49 is D, below 0.5 is F), with limits:
- Any criterion at C or below caps it at B.
- A non-excepted ❌ in the parity matrix is an F.
- A+ needs every criterion at A or above, zero persona hesitations, and a result at or above the best benchmark.
- No A unless the skeptic fails to find a reason it isn't one, with evidence.

## Step 4: Owner grading page (end of every run)

The grading page must look and work exactly the same every run. Never design, restyle or rebuild it. Use the locked template.

### Get the template

Download it at the start of Step 4 of every run, so changes I make reach every project:

```
mkdir -p ux-review/templates
curl -fsSL https://raw.githubusercontent.com/cyburdine/claude-prompts/main/ux-review-loop/review-template.html -o ux-review/templates/review-template.html.new && mv ux-review/templates/review-template.html.new ux-review/templates/review-template.html
```

- If the download fails, use the copy already in ux-review/templates/ and say so in the run summary. If there is no copy either, stop before building the page and ask me. Never write your own.
- Never edit the template in a project. Changes are made only in the claude-prompts repo, and only when I ask.

### Build the page

- Copy the template to runs/run-N/review.html.
- Replace only the contents of its `<script type="application/json" id="review-data">` block with this run's data. Change nothing else in the file. Escape any `</` in the data as `<\/`.
- Use only this run's real grades, notes and screenshots. If something is missing, list it in the run summary. Never invent it.
- Image paths are relative to runs/run-N/ (for example web/s1-after.png).

Data shape:

```json
{
 "run": 1,
 "product": "App name",
 "submit": "submit",
 "platforms": [
  "Web",
  "iOS"
 ],
 "screens": [
  {
   "id": "s1",
   "task": "Task name",
   "page": "Page name",
   "platform": "Web",
   "size": "Desktop 1440",
   "panel": "A",
   "start": "C",
   "skeptic": "One line on why it is not an A yet.",
   "after": "web/s1-after.png",
   "before": "web/s1-before.png",
   "main": true
  }
 ],
 "parity": [
  {
   "task": "Task name",
   "cells": [
    "✅",
    "⚠️"
   ],
   "changed": [
    1
   ],
   "notes": [
    "",
    "Short note"
   ]
  }
 ],
 "exceptions": [
  {
   "id": "x1",
   "task": "Task name",
   "platform": "iOS",
   "reason": "Why it should be an exception."
  }
 ],
 "decisions": [
  {
   "id": "d1",
   "title": "Short question",
   "why": "Context in one or two lines.",
   "options": [
    "Option one",
    "Option two"
   ],
   "recommended": 0
  }
 ]
}
```

- One screen per task, page, platform and size, in this order: task, platform, page, size. Include every screen.
- "start" is the pair's grade at the start of this run, after my last grades were applied.
- "before" is null for a new screen.
- "main" is true on each pair's main screen size (the platform's main size from the tooling table). Above 60 screens, the page shows only main sizes, with a "Show all N sizes" button.
- "cells" and "notes" follow the order of "platforms". "changed" lists the indexes of cells that changed this run.
- "decisions" holds every open question for me: stuck pairs, feature work, platform retirements, design-system changes, and on the last run, what to do with anything still below A (see Stop rule).
- "submit" is the address my answers are posted to (see below). Never add a "sample" field, because it turns off saving.

### Open it and save my answers

- If this project already has a way to serve the page and save my answers, keep using it. Set "submit" to its address. The page sends one JSON POST. If the save method expects something different, make the smallest change on the saving side, never in the page.
- If it has none, do not build a server. Give me the full path to review.html to open directly. Submit will then offer Copy and Download. I will give you the JSON, and you save it as human-grades/run-N.json.
- Before telling me the page is ready, test it in a headless browser: every image loads, nothing scrolls at 1280x720 and 1440x900, T flips before and after, Agree, Disagree and comments work, and Summary is reachable. Confirm it makes no requests to outside sites. Intercept Submit, and use a separate browser profile, so the test saves nothing.

### What my answers contain (human-grades/run-N.json)

- tasks: per task and platform: panel grade, agreed or not, my grade (the lowest I gave any of its screens), my comments.
- screens: every screen-level answer. "skipped": true means I skipped it, which counts as agreeing with the panel. "agreed": null means I never answered it, so keep the panel's grade and do not count it as agreement.
- change_requests: task, page, platform, size, my text, screenshot path.
- exceptions: my yes or no on each proposed parity exception, or null if unanswered.
- decisions: my answer to each open question, or null if unanswered.
- general: the "Anything else?" box.

After I submit, confirm the file was written.

## Run summary

- End every run with:
- Platforms detected, and any that couldn't run.
- Grade movement per task and platform; overall grade per platform.
- Parity gaps closed, opened, and sent to feature work.
- Rollbacks, and stuck pairs.
- New tasks found.
- Panel-vs-owner agreement per platform.
- Time or cost used against the budget.
- Run number out of the limit (for example "Run 3 of 5") and stop-rule streak.
- The pull request, and the grading page URL or file path.
- After I submit, report back:
- Which tasks I agreed with.
- Which I marked down, and why.
- What my change requests turn into next run.
- My answers to the open decisions, and anything still waiting on me.

## Clean up (end of every run)

At the start of the run, download my shared cleanup rules and follow them. They ask you to keep a list of temporary things from the start, so read them before you create anything:

```
curl -fsSL https://raw.githubusercontent.com/cyburdine/claude-prompts/main/shared/CLEANUP.md
```

If the download fails, use the short version: write down every temporary thing you create, remove only those things at the end, stop programs by process ID, never delete anything you aren't sure this run made, and tell me what's left.

The work folder is `ux-review/`.

- **Remove:** app servers, browsers, simulators and emulators this run started, sample data in local copies, trial screenshots, and `.new` download files.
- **Keep:** everything listed under Files, including before and after screenshots, panel notes and grades, plus the run's branch and pull request.

Do this in two parts:

1. **When the grading page is ready:** clean up everything except the page and whatever serves it.
2. **After I submit my grades** and you've confirmed the file was written: stop whatever this run started to serve the page, by its process ID. If the project's own server was already running, leave it alone.

## Stop rule

The loop ends at whichever comes first: the goal or the run limit.

### The goal

- Done when, on every platform, every task in tiers 0 to 2 (or the 20 most frequent, whichever is fewer) holds A or above for two runs in a row, counting my grades where given, and the parity matrix has no open gaps except exceptions I approved, and no pair is marked stuck without my decision. "Unverified" grades never count. Until then, say what's still short on which platform and which tasks lead the next run.

### The run limit

- One review cycle is at most 5 runs, with up to 3 rounds in each. I can change the number in my message, for example "limit 3 runs".
- Count runs in state.json. A run that was interrupted and resumed counts once. In a project that was already using this loop, the runs it has already done count toward the 5.
- After run 5, the cycle ends even if the goal was not reached. Never start another run on your own, and never lower the bar or raise a grade to make the goal look met.
- On the last run, add one question to the grading page for each task still below A on any platform: 1. accept it as it is, 2. fix it in normal development, 3. keep it for another cycle. Mark your recommendation.
- After I submit my grades for the last run, apply them and write ux-review/final-report.md: where every task started and ended on each platform, what is still short and why, open parity gaps, and my decisions. Turn my remaining change requests, and anything I chose to fix in normal development, into GitHub issues. Don't build them.
- If the goal is met early, write the same final report and stop.
- If I start this prompt again after a cycle has ended, or the project had already done 5 or more runs, don't start a run yet. Write the final report if there isn't one, then ask me: 1. start a new cycle (recommended after new feature work), 2. add one more run, 3. leave it finished. If my message already says which, just do it. A new cycle keeps all grades and history, and starts its run count at 1.
