# Functional testing

Run it in an app's repo as part of your build loop. It lists everything the app is supposed to do, runs the real app, tries all of it, and logs what's broken as GitHub issues. It never changes the app's code.

Use it on private repos. The issues can describe weak spots in the app.

## What to copy

Open a Claude session in your project's repo and paste this:

```
Download https://raw.githubusercontent.com/cyburdine/claude-prompts/main/functional-testing/PROMPT.md with curl, read the whole file, and follow it in this repo.
```

You don't need to copy any files. Paste the same thing every time you want another run.

## What happens in a run

1. **Sets up a safe copy.** It uses test accounts, made-up data and sandbox keys. Emails and payments are caught, not sent. Anything it can't make safe is skipped and listed.
2. **Installs the app from your docs.** It follows them word for word. If a step is wrong, it corrects the doc. If there are no docs, it writes them.
3. **Lists every function,** with what should happen for each one. One agent works from the code. A second agent, who never sees the code, checks the list against the app, README and support site.
4. **Compares the list with the real app.** If the list has 100 things and the app has 107, the 7 new ones are flagged, added and tested. Anything that disappeared is flagged too.
5. **Tests everything,** starting with what changed. It checks that saved data survives a restart, tries junk in every field, and drops the network partway through. Failures are tried three times to rule out flukes.
6. **Reports and logs bugs.** Things that used to work and don't now go at the top. Each bug becomes an issue with steps and proof. Later runs comment on it, and close it once it works.

It works on web, iPhone and iPad, Android and desktop apps, plus APIs, MCP servers, command line tools and background services.

## What the results mean

| Result | Meaning |
|---|---|
| Verified | It did what it should, with proof. |
| Ran clean | Nothing broke, but there was nothing to check the answer against. |
| Failed | It broke all three times. |
| Flaky | It broke some of the time. |
| Missing | It was on the list, but it isn't in the app. |
| Skipped for safety | It couldn't be tested without touching something real. |
| Not tested | It couldn't run here, or time ran out. |

## What it changes in your repo

- Corrects or writes the install docs, and lists every change in the report.
- Keeps its list, reports and evidence in a `functional-test/` folder.
- Opens one pull request per run with those two things. It never pushes to the main branch or deploys. Merge it to keep the list current.
- Opens, updates and closes its own GitHub issues.

## When it's done

Each run is one pass through the list. It stops when everything has a result, or after about 3 hours unless you give it a different budget. Anything it didn't reach goes first next time.

Expect the first run to be the longest and messiest, because it builds the list, the docs and the first batch of issues all at once.

## Files in this folder

| File | What it is |
|---|---|
| [PROMPT.md](PROMPT.md) | The full prompt Claude follows. |

[Back to all prompts](../README.md)
