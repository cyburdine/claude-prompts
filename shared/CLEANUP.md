# Shared cleanup

Every prompt in this repo follows this at the end of its run. It clears away temporary things the run made, and nothing else. The prompt that sent you here says what to remove and what to keep. If the two disagree, keep the thing and tell me.

## The one rule

**Only remove what this run made and wrote down.** If you aren't sure who made something, leave it and list it. Leaving clutter behind is fine. Deleting something real is not.

## Keep a list from the start

As soon as you create something temporary, write it down in a file called `cleanup-list.md` in the prompt's own work folder. Keep that file out of git by adding it to `.git/info/exclude`. For each item, note what it is, where it is, and how to remove it:

- **Running programs:** app servers, databases, browsers, emulators and simulators, with the process ID, port and exact command
- **Containers, volumes and networks,** by exact name or ID
- **Temporary files and folders,** by full path
- **Git worktrees and branches** this run created
- **Test accounts and sample data** in a local or test copy
- **Scheduled tasks and reminders** this run set up
- **Changed settings,** with the old value, so you can put it back
- **Tools you installed,** with how you installed them

If something was already running or already existed before the run, it doesn't go on the list, even if you used it.

## When to clean up

- At the end of every run, after the report is written and the work is committed.
- Also when a run stops early: out of time, blocked, or failed.
- At the start of a run, check for a `cleanup-list.md` left by an interrupted one. If you're resuming that run, keep using what's on it. If not, clean up what's still there first.
- If something has to stay until I answer, such as a page I'm still using, leave it running, tell me, and finish the cleanup after I'm done.

## How to clean up

1. **Go through the list one item at a time.** Before removing each one, check that it's still the same thing. A process ID can be reused, so compare the command and port first.
2. **Running programs:** stop them by process ID. Never stop programs by name with `pkill` or `killall`. Check that the port is closed. Shut down only simulators and emulators this run started, and don't erase or delete devices.
3. **Containers:** remove them by exact name or ID. Never use `docker system prune` or anything that removes "all unused" things.
4. **Files:** delete by exact path. No wildcards on folders you didn't create. Never use `git clean`, `git reset --hard` or `git checkout .` to tidy up.
5. **Worktrees:** remove a worktree only if it has no uncommitted changes. Never force it.
6. **Branches:** delete a local branch only if this run made it and it's fully merged. Never delete a remote branch or an unmerged one. List those for me.
7. **Test data:** reset only local or test copies.
8. **Settings:** put back the old values.
9. **Sensitive leftovers go first:** raw scanner output, files holding secret values, logs with tokens, and saved sign-ins. Check that they're gone.
10. **Installed tools:** leave them, and mention them once. Other work may use them now.

If a removal fails or needs a permission you don't have, don't work around it. Leave it and tell me.

## Always keep

- Reports, state files, run logs, grades and decisions
- Everything the prompt lists as its output
- Screenshots and evidence from this run
- Backups
- Anything uncommitted that this run didn't make
- Anything I'm still reviewing

**Older runs pile up.** Don't delete them on your own. If the work folder holds more than 3 past runs or is over 500 MB, tell me how big it is and which old screenshots could go, and wait for my yes. Always keep the reports.

## Check, then report

Check that every item on the list is gone or accounted for, that `git status` shows nothing unexpected, and that the app's own files are unchanged. Then delete `cleanup-list.md`, unless something on it is still waiting.

Add a short "Cleanup" section to the end of the run's report and chat summary: what was removed, what was left and why, and anything that needs my yes. If there was nothing to clean up, say that in one line.
