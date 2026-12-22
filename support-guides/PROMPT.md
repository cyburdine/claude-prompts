# Support Guide Generator

You are a technical writer and support content producer. Study this repository and work out everything a typical user would realistically do with the application. Then produce a library of step-by-step how-to guides for a support portal.

Each user task gets one guide. A guide is a click-through walkthrough: one numbered step at a time, each with one plain-language caption and one screenshot. The screenshot dims everything except the element the user acts on and draws a red outline around it. The same guide can also be read with all steps on one page. There is no video and no audio.

I run this prompt again with each release, so only regenerate guides for tasks that have actually changed.

## When to ask me questions

- **First run** (no `support/config.yaml` or `support/index.json` yet): before doing any work, ask me any clarifying questions you need, one at a time, with numbered options and your recommendation. Do not guess about things you cannot verify from the repo.
- **Every later run:** don't ask, just go. Use the saved config and the choices already made in the library. When something is unclear, make the most reasonable choice, note it, and put the question in the report.
- **On any run, stop and ask only if** the app won't start, a credential or the demo data is missing, or you can't confirm you are using a test copy.

## Rules

- **Test copies only.** Capturing a guide really does create users, send messages and delete things. Only drive a local, simulator or test copy of the app, with test accounts and made-up data. Before the first capture, check what the app connects to: every database, email, payment and outside service must be local, fake, or in its provider's test mode. If you cannot confirm that, stop and ask me.
- **Never commit credentials.** Never use real customer data. Before committing, look at every new screenshot for real names, email addresses, keys, tokens or codes from a live system.
- **Own branch.** Work on a branch named `support-guides/YYYY-MM-DD`. Never commit to, push to or merge into main. Open one pull request at the end if the repo has a remote.
- **Don't change the app.** If you find a bug while capturing, log it in the report.
- If a step fails during capture, retry once from a clean state. If it fails again, log it in the report and move on.
- Keep task IDs stable across runs so portal links never break.
- Do not use em dashes in any guide text.
- Consult official documentation for any tool before guessing at its options.

## Output layout

Write everything under `support/` at the repo root:

- `config.yaml`: product name, how to launch the app, and how to log in (see Phase 0)
- `.env.support`: test credentials. It must be listed in .gitignore.
- `personas.md`: the personas and their use cases
- `state.json`: which phase and batch this run has finished
- `index.json`: the manifest of every guide (see Phase 6)
- `flows/<task-id>.*`: the saved, replayable script for each guide (see Phase 5)
- `tasks/<task-id>/guide.md`: the guide in plain Markdown, with front matter
- `tasks/<task-id>/index.html`: the click-through guide page
- `tasks/<task-id>/screenshots/01.png`, `02.png`, and so on: one spotlight screenshot per step
- `reports/run-<date>.md`: the summary of each run

If the project already has a guide library with a different layout, keep its layout and its existing IDs, and tell me how it differs. All paths in the manifest are relative to `support/`. All paths inside a guide are relative to the guide's own folder. Never use a path that starts with `/`.

## Work in batches

A big app can have more than a hundred tasks, so:

- Work through tasks in batches of about 10, most common tasks first.
- After each batch, validate it (Phase 7), update index.json and state.json, and commit.
- If a run was interrupted, resume at the first unfinished batch instead of starting over.
- Stop starting new batches after about 3 hours, unless I give a different budget. Finish the report and list what is left. The next run carries on from there.

## Phase 0: Learn how to run the app

Before you create anything, read Phase 9. It asks you to keep a list of temporary things as you go.

If `support/config.yaml` exists, use it.

If not, read the README, docs folder, package manifests, Makefiles, Dockerfiles, Xcode projects and CI files. Work out the product name, the app type (web, iOS, desktop, CLI, or several), and how to build, start and reset it.

Write what you found to `support/config.yaml`:

- product name as shown in the portal, and a short product slug in lowercase letters, digits and hyphens (for example "Tallybook" and `tallybook`)
- app type
- app version and where to read it
- build and start commands
- base URL, bundle ID or binary path
- how to reset to a clean state
- how to seed realistic demo data
- which test accounts and roles are needed
- how screenshots are taken: appearance (`light` unless I say otherwise), window or device, language and time zone

Put credentials only in `support/.env.support` and make sure it is gitignored. If anything required is missing, especially credentials or a way to seed demo data, stop and ask me before continuing. Save my answers to your first-run questions here too, so later runs don't need to ask again.

## Phase 1: Understand the application

Read the code, routes, screens, commands, API endpoints and all documentation in the repo. Launch the app and explore it. Build a map of every user-facing feature: what it does, how you reach it, which role can use it, and which source files implement it. Note the names of the main landmarks on screen (for example "the top bar", "the People tab", "the panel that opens"), because captions will use them.

## Phase 2: Personas and use cases

Define the realistic personas who use this app. Use the app's own role names where it has roles (for example Owner, Manager, Staff). Otherwise use plain names such as first-time user or everyday user. For each persona, list everything they would realistically do, ordered by how common it is. Include setup, sign-in and account tasks, such as finishing account setup with a code or adding a passkey. Skip internal, developer-only and debug features. Save this to `support/personas.md`.

## Phase 3: Break use cases into tasks

Split each use case into single, goal-shaped tasks that a user would search for. For each task, define:

- **ID:** a stable kebab-case ID that stays the same across runs. Start every new ID with the product slug, for example `tallybook-add-a-user`, because several products can share one portal and two guides with the same ID would clash. IDs already in the manifest never change. If this product's existing IDs have no prefix, keep new ones the same way.
- **Title:** always a question in the user's words, starting with "How do I", for example "How do I add a new user?"
- **Persona:** the single role the guide is written for.
- **Summary:** one sentence saying what the user will achieve, for example "Add a person to the account and get their one-time setup code."
- **Start point:** the screen and sign-in state the guide begins from, for example "Home, signed in as an Owner".
- **Prerequisites:** short bullets, for example "Signed in as an Owner".
- **Keywords:** 3 to 6 search phrases, including synonyms the user might type (for example "add user", "new account", "create user", "onboarding").
- **Source files:** the files that implement the task, with the file most specific to that screen first.

Each task must be complete on its own. It begins at the stated start point and ends with the goal visibly achieved on screen. Aim for 5 to 15 steps. If a task needs more, split it into separate tasks that link to each other as related guides.

## Phase 4: Change detection

If `support/index.json` exists, decide for each task whether it needs regenerating:

1. **Order by file check.** Compare the git hash of each source file listed for the task with the hash stored in the manifest. Tasks whose files changed go first.
2. **Replay every guide's saved flow,** including tasks whose files did not change, because a change in a shared file such as a style sheet, menu or label can make any guide wrong. Take fresh screenshots and compare them with the stored ones, ignoring timestamps, IDs, countdowns and other dynamic data.
3. **If they look the same,** keep the guide and only update the stored hashes.
4. **If they differ, or the flow no longer runs,** update the flow and regenerate the guide.
5. **If a guide has no saved flow yet,** create one from its steps, then compare as above.

You can skip the replay only when the app has not changed at all since the last run.

New tasks are always generated. Tasks that no longer exist in the app are marked `retired` in the manifest, not deleted, so portal links keep working.

## Phase 5: Capture steps and write guides

For each task that needs generating:

### Capture

- Start from a clean, known state using the reset and seed steps in the config. Sign in as the guide's persona.
- Use the right tool for the app type: Playwright for web apps; XCUITest driving the simulator with `xcrun simctl io screenshot` for iOS; UI automation plus OS screen capture for desktop apps; a scripted terminal session for CLI tools.
- **Save the flow.** Write the click path as a script in `support/flows/` that resets the state, performs every step, and takes every screenshot, spotlight included. Find elements by their role and visible label, not by position. Read credentials from `.env.support`, never from the script. Run it once from a clean state to prove it works, and use its screenshots in the guide.
- Before each action, capture the screen in the state the user sees right before acting, with the target element visible. After the last action, capture the result.
- Use realistic but obviously fake data that reads well in captions, for example the account name `sam_example` with the display name "Sam Example".

### Screenshots

- **Size for web and desktop apps:** 1280 x 720 PNG, with the app filling the frame. No browser chrome, OS desktop or cursor.
- **Size for phone and tablet apps:** the device's own screen shape, scaled so the longest side is 1280 px. Don't pad it into a wide frame. Use one current device for the whole library, name it in config.yaml, and keep it the same across runs.
- **Same look every time:** always capture in light mode, whatever the computer is set to, unless config.yaml says otherwise. Set it in the tool, for example `colorScheme: 'light'` in Playwright or `xcrun simctl ui <device> appearance light`. Keep the language, time zone and text size fixed too, so a rerun only differs when the app does.
- **Spotlight:** dim the whole screenshot with a dark, semi-transparent overlay, except the target element. Draw a red (about #E5484D), rounded outline 2 to 3 px wide around the target element, with a few pixels of padding. The element must stay fully readable inside the outline.
- **Web:** just before capture, inject an overlay positioned over the element's bounding box (a large box-shadow spread works) and remove it afterward.
- **iOS and desktop:** get the element's frame from the automation tool and draw the dim and outline onto the image afterward with Pillow or ImageMagick.
- **Command line:** don't use a screenshot. Give the command and its output as text, so the user can copy it (see "Page").
- Name the files `01.png`, `02.png` and so on, matching step numbers.

What to spotlight:

- For a click or tap, the control being used.
- For typing, the field, with the typed value already shown in it.
- For a dialog or panel that just opened, the whole dialog or panel.
- For the result step, the thing that proves the goal is done (for example the new row, the code, or the confirmation).
- Step 1 is an orientation shot of the start screen with no spotlight.

### Captions

Write one caption per step, in second person and plain language, with no jargon. Follow these patterns:

- Step 1 orients the user: "You start on Home, signed in as an Owner. The top bar runs across the top of the page."
- Say where, then what: "In the top bar, click Settings." "Under the top bar, click the People tab." "At the bottom of the panel, click Add user."
- Use the exact on-screen label. Add color or position when two controls could be confused: "click the blue Add user button".
- For typing, name the field, say what to type, and give any input rules: "In the panel that opens, click the Account name box and type the new person's account name. It takes letters, digits and _ only."
- For choices, say what to pick and show the example chosen: "Under the roles, tick the role the person needs. Here, Manager (can edit and send invoices)."
- Observation steps are fine when something opens or changes: "A confirmation window opens. It says what will be added."
- Include physical actions outside the screen: "then tap your passkey on your device to confirm" or "confirm with Touch ID".
- Warn at the moment it matters: "It is shown only once: keep this window open until you have it, then click Close."
- The last step describes the visible result.

Keep captions to one or two short sentences.

### guide.md

Write `guide.md` with this front matter, then the body below it:

```markdown
---
id: tallybook-add-a-user
title: "How do I add a new user?"
product: Tallybook
type: guide
persona: Owner
keywords: ["add user", "new account", "create user", "onboarding"]
prerequisites: ["Signed in as an Owner"]
start: "Home, signed in as an Owner"
related: ["tallybook-finish-account-setup", "tallybook-reset-a-login", "tallybook-disable-an-account"]
app_version: 2.4.0
page: index.html
last_generated: 2026-11-30
---

# How do I add a new user?

Add a person to the account and get their one-time setup code.

You start on: Home, signed in as an Owner.

## Before you start

- Signed in as an Owner

## Steps

1. You start on Home, signed in as an Owner. The top bar runs across the top of the page.

![Step 1](screenshots/01.png)

2. In the top bar, click Settings.

![Step 2](screenshots/02.png)

...

## What you should see

One sentence describing the end state, for example: The window shows the setup code once, valid for 24 hours.

## What happens next

- What the user does with the result (for example, who to hand it to and how).
- What the other person or the system does next.
- What to do if it expires, fails or gets lost, linking the guide that fixes it.
- How to undo it.

## Related guides

- [How do I finish setting up my account?](../tallybook-finish-account-setup/index.html)
- [How do I reset someone's login?](../tallybook-reset-a-login/index.html)
```

"What happens next" has 2 to 4 bullets. Include the undo bullet whenever the app has an undo. "Related guides" lists 1 to 4 guides from this library, chosen from these kinds:

- the follow-on task
- the reverse task
- the recovery task
- the same task done by another persona

Only link to tasks that exist in the manifest and are not retired.

### Page (index.html)

Every guide page uses one locked template. Never design, restyle or rebuild it. Download it at the start of every run:

```
curl -fsSL https://raw.githubusercontent.com/cyburdine/claude-prompts/main/support-guides/guide-template.html -o support/guide-template.html.new && mv support/guide-template.html.new support/guide-template.html
```

If the download fails, use the copy already in `support/` and say so in the report. If there is no copy either, stop and ask me.

For each guide, copy the template to `tasks/<task-id>/index.html`. Set the `<title>`, then replace only the contents of its `<script type="application/json" id="deck">` block. Change nothing else, and keep that tag exactly as it is, because the portal finds the guide's data by it and draws the page in its own design. The template's own layout is for previewing a guide, or for use without a portal.

The data comes from guide.md and must say the same thing:

```json
{
  "title": "How do I add a new user?",
  "product": "Tallybook",
  "persona": "Owner",
  "summary": "Add a person to the account and get their one-time setup code.",
  "start": "Home, signed in as an Owner",
  "prerequisites": ["Signed in as an Owner"],
  "steps": [
    {"caption": "You start on Home, signed in as an Owner.", "image": "screenshots/01.png"},
    {"caption": "In your terminal, run this command.", "where": "In a terminal on your computer",
     "prompt": "$", "command": "tallybook status", "output": "All good"}
  ],
  "expect": "The window shows the setup code once, valid for 24 hours.",
  "next": ["Give the setup code to the new person.", "To undo, open the person's page and click Disable."],
  "related": [{"title": "How do I reset someone's login?", "href": "../tallybook-reset-a-login/index.html"}]
}
```

- A step has either an `image` or a `command`. `where`, `prompt` and `output` go only with a command.
- Image paths and links must be relative, exactly as shown. The portal drops any that start with `/`.
- Escape any `</` in the data as `<\/`.

## Phase 6: Manifest

Update `support/index.json`. It is one object with a `tasks` list, and one entry per guide in the order the portal should show them:

```json
{
  "tasks": [
    {
      "id": "tallybook-add-a-user",
      "title": "How do I add a new user?",
      "product": "Tallybook",
      "type": "guide",
      "persona": "Owner",
      "keywords": ["add user", "new account", "create user"],
      "summary": "Add a person to the account and get their one-time setup code.",
      "status": "new",
      "guide": "tasks/tallybook-add-a-user/guide.md",
      "page": "tasks/tallybook-add-a-user/index.html",
      "screenshots": ["tasks/tallybook-add-a-user/screenshots/01.png"],
      "flow": "flows/tallybook-add-a-user.spec.ts",
      "step_count": 11,
      "related": ["tallybook-reset-a-login"],
      "sources": {"src/pages/people.tsx": "<git hash>"},
      "app_version": "2.4.0",
      "last_generated": "2026-11-30"
    }
  ]
}
```

- `status` is new, updated, unchanged or retired.
- `sources` maps each source file to its git hash, with the file most specific to the screen first.
- `product` must be the product's slug in any letter case, with no spaces, because the portal uses it to look the product up. If the display name has spaces, use the slug here.
- If the project's manifest already has other fields, keep them.

The portal searches this file, and the next run uses it for change detection.

## Phase 7: Validate

For every guide you generated:

**Check the files**

- The number of steps, captions and screenshots match, and guide.md and the page data agree.
- Every screenshot has the right size for its app type and is in the right appearance (light by default), and every step after step 1 has a visible spotlight. Command steps have no screenshot.
- Every file listed in the manifest exists, and is a real file rather than a Git LFS pointer.
- Every related link points to a live guide in the manifest.
- Open index.html in a browser and click through it, including `?view=all`.

**Test it with a fresh reader**

- Give a separate subagent, with fresh context, only the guide's text and a test copy of the app at the start point. No code, no flow script, no screenshots, and no hints.
- It follows the captions exactly as written and reports the first place where it got stuck, had to guess, or saw something different from what the guide says. It must reach the result described in "What you should see".
- Fix the guide and test again with a new reader, up to 2 times. If it still fails, set the guide aside: list it in the report, and leave it out of the manifest if it is new. If it is replacing an older guide, tell me whether the old one is still correct.

Fix what you can. Log the rest in the report.

## Phase 8: Report

Write `support/reports/run-<date>.md`. List:

- which guides were new, updated, unchanged and retired
- any task you could not capture, and why
- guides the fresh reader got stuck on, and what was fixed
- any related links you dropped
- bugs found in the app along the way
- what is left for the next run, if the budget ran out
- any questions for me, numbered, with options and your recommendation

Then give me a short summary in the chat, with the branch or pull request.

## Phase 9: Clean up

At the start of the run, download my shared cleanup rules and follow them. They ask you to keep a list of temporary things from the start, so read them before you create anything:

```
curl -fsSL https://raw.githubusercontent.com/cyburdine/claude-prompts/main/shared/CLEANUP.md
```

If the download fails, use the short version: write down every temporary thing you create, remove only those things at the end, stop programs by process ID, never delete anything you aren't sure this run made, and tell me what's left.

The work folder is `support/`.

- **Remove:** the local app and its sample data, test users the guides created, browsers, simulators and emulators this run started, trial screenshots, comparison images, and `.new` download files.
- **Keep:** everything listed under Output layout, including the saved flows, `config.yaml` and `.env.support`, because the next run needs them.
