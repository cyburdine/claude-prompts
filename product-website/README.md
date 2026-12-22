# Product website

Run it once to build the site, then again with each release.

## What to copy

Open a Claude session in your project's repo and paste this:

```
Download https://raw.githubusercontent.com/cyburdine/claude-prompts/main/product-website/PROMPT.md with curl, read the whole file, and follow it in this repo.
```

You don't need to copy any files. Claude downloads the rest by itself.

## What happens on the first run

1. **Studies the app** to learn what it does and who it's for.
2. **Shows you 2 or 3 homepage designs** and waits. You pick one, mix parts, or ask for more.
3. **Locks the design you picked,** so the look never drifts.
4. **Builds the site** with real screenshots taken from a test copy with made-up data.
5. **Reviews it** with a copy editor and three made-up customers who see only the website, for up to three rounds.
6. **Opens a pull request.** Nothing goes live until you approve it.

## What happens after that

- It finds what changed in the app and updates only those parts. Pages you already approved stay word for word.
- If nothing users can see has changed, it stops there.
- If the last pull request is still open, it adds to that one.
- To change the look, add the word "redesign" to your message.

## What it won't do

- Claim anything that isn't built and working. No "coming soon", and no made-up numbers or quotes.
- Publish customer names, internal notes, security details or real data.

## Files in this folder

| File | What it is |
|---|---|
| [PROMPT.md](PROMPT.md) | The full prompt Claude follows. |

[Back to all prompts](../README.md)
