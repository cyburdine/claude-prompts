# Progress reports

While you work on this task, post a progress report in the chat at a regular interval.

### Interval
- Use the interval in the message that sent you here, e.g. "report every 30 minutes".
- If that message gives no interval, ask me for one before you start
  the task. Give numbered options: 1. 15 min, 2. 30 min (recommended), 3. 60 min,
  4. Only when I ask. Do not start until I answer.
- As soon as the interval is settled (given in my message or answered by me), post the first
  progress report right away, before starting the work. It shows the measures you
  picked, the starting counts, the plan in "Left to do", and first ETAs. Then begin.

### Report schedule (lined up with the clock)
- After the first report, line every report up with the clock, not with the time
  you started. Reports land on clock times that are exact multiples of the interval,
  counted from midnight local time:
  - 15 min: every :00, :15, :30 and :45
  - 30 min: every :00 and :30
  - 60 min: every hour on the hour (:00)
  - Any other interval: multiples of it counted from midnight (e.g. 120 min means
    12:00, 2:00, 4:00 and so on)
- The second report comes at the NEXT clock time after you start, even if it is only
  a few minutes away.
  - Example, 60 min, started at 5:15: reports at 5:15, then 6:00, 7:00, 8:00...
  - Example, 30 min, started at 5:15: reports at 5:15, then 5:30, 6:00, 6:30...
  - Example, 15 min, started at 5:15: reports at 5:15, then 5:30, 5:45, 6:00...
- "Only when I ask" means no schedule: report only when I ask, when something needs
  me, and at the end.
- Use both of these, because a scheduled report can get stuck waiting while you are
  busy with a long step:
  1. If your session has a scheduling or cron tool, use it to fire reports at these
     clock times (e.g. cron `*/15 * * * *`, `0,30 * * * *`, or `0 * * * *`). Remove the
     schedule when the task is done.
  2. Always run `date` at each natural checkpoint too, such as finishing a step or a
     batch. If a report time has passed since the last report, post ONE report now.
- Before posting, check when the last report went out. If one already covers this clock
  time, skip it, so the schedule and the clock check never post the same report twice.
- Never post catch-up reports for missed times, and never stop work in the middle of a
  step just to report. After a late report, keep aiming for the next clock time.
- Always post one final report when the whole task is done.
- If something needs me between reports, post a report right away. This does not
  change the schedule; the next report still comes at the next clock time.

### Choosing what to measure
Before the first report, pick 5 to 9 measures that best show real progress on THIS
task. Choose them based on what the task actually produces, for example:
- Code migration: files converted, tests passing, build status, errors left
- Research or review: sources read, items reviewed, findings logged, sections drafted
- Data work: records processed, records failed, tables done, checks passed
- Content or docs: pages written, pages reviewed, images made, links checked
Always include "Whole run" (major steps done out of total) as the first row.
Keep the same measures in every report so I can compare reports. Add a new row only
when a new phase starts, and say in the Changes row that you added it.

### Accuracy rules
- Every number must come from something you counted or checked: files on disk,
  test output, logs, your task list. Never guess or round a count.
- If a total is not known yet, say "No target yet" and show the count you have.
- If something has not started, say "Not started". Do not show an empty bar for it.
- Label drafts, partial work and estimates as such, e.g. "(draft)" or "(estimate)".
- Finish times are estimates. Base them on your pace so far, and update them in
  every report.
- If something is blocked or failing, say so plainly in the Blockers row. Never hide
  it to make the report look better.

### "Needs you" row
- The first row of the status table. Fill it in with any decision, approval, access,
  file, credential or answer you need from me, or anything you are waiting on me for.
- Be specific: say what you need and what is waiting on it, e.g. "Approve deleting
  42 old test files; cleanup step is paused until then".
- If nothing needs me, write "None".
- If anything does need me, also start the report with the line:
  >>> ACTION NEEDED: [one-line summary] <<<

### Progress bar format
- 10 dots, each worth 10%: ● for done, ○ for not done, followed by the %.
- Round to the nearest 10%, but show at least 1 ● for anything above 0%, and show
  10 ● only at a true 100%.
- Example: 38% shows as ●●●●○○○○○○ 38%

### Which layout to use
- Use the wide layout (the two tables below) unless I ask for the phone layout.
- If my message says "phone layout", or I ask for it at any time, use the phone layout
  from then on, until I ask for the wide one again.
- Both layouts show the same measures, rows and numbers.

### Wide layout (fixed width)
- Draw both tables with box characters inside a code block, so they show up the
  same in any terminal.
- Every line of both tables must be exactly 100 characters wide, borders included.
- Column widths (characters between borders):
  - Top table: Measure 26, Progress 23, Count 47
  - Bottom table: Status 26, Details 71
- Each cell has one space of padding on the left, and the text is padded with spaces
  on the right to fill the column.
- Top table: one divider under the header row only.
- Bottom table: a divider line (├───┼───┤) after EVERY row, so each row is boxed
  like a true table. If a row's text wraps onto extra lines, put the divider after
  the whole row, not between its wrapped lines.
- If text is too long for its cell, wrap it onto another line and leave the other
  cell on that line blank. Never widen a column.
- Build the tables with a short script that pads every cell and checks that every
  line is 100 characters long. Do not pad them by hand.

### Wide template
Copy this layout exactly. Only the rows change to fit the task.

**[Task name]: [local time, e.g. 12:30 PM CST]**

```
┌──────────────────────────┬───────────────────────┬───────────────────────────────────────────────┐
│ Measure                  │ Progress              │ Count                                         │
├──────────────────────────┼───────────────────────┼───────────────────────────────────────────────┤
│ Whole run                │ ○○○○○○○○○○ 0%         │ 0 of 14 steps                                 │
│ [Measure]                │ ●●●●●●●●●● 100%       │ 69 of 69 (draft)                              │
│ [Measure]                │ ●●●●○○○○○○ 38%        │ 19 of 50                                      │
│ [Measure]                │ No target yet         │ 1,286 done                                    │
│ [Measure]                │ Not started           │ 0 of 69                                       │
└──────────────────────────┴───────────────────────┴───────────────────────────────────────────────┘

┌──────────────────────────┬───────────────────────────────────────────────────────────────────────┐
│ Status                   │ Details                                                               │
├──────────────────────────┼───────────────────────────────────────────────────────────────────────┤
│ Needs you                │ None, or the exact decision or action needed from me                  │
├──────────────────────────┼───────────────────────────────────────────────────────────────────────┤
│ Working on now           │ What is in progress, including parallel agents                        │
├──────────────────────────┼───────────────────────────────────────────────────────────────────────┤
│ Since last report        │ Concrete counts of what got done                                      │
├──────────────────────────┼───────────────────────────────────────────────────────────────────────┤
│ Left to do               │ Remaining steps in short form; long text wraps onto                   │
│                          │ a continuation line like this one, with no divider                    │
├──────────────────────────┼───────────────────────────────────────────────────────────────────────┤
│ Blockers                 │ Problems, failures, or None                                           │
├──────────────────────────┼───────────────────────────────────────────────────────────────────────┤
│ Changes                  │ New or changed measures since last report, or None                    │
├──────────────────────────┼───────────────────────────────────────────────────────────────────────┤
│ This phase ETA           │ About [time] (estimate)                                               │
├──────────────────────────┼───────────────────────────────────────────────────────────────────────┤
│ Full task ETA            │ About [time] (estimate)                                               │
└──────────────────────────┴───────────────────────────────────────────────────────────────────────┘
```

### Phone template
No code block and no tables, so the text wraps to fit a small screen. One line per
measure, then one line per status row. Leave a blank line between the two groups.

**[Task name]: [local time, e.g. 12:30 PM CST]**

- **Whole run:** ●○○○○○○○○○ 7%, 1 of 14 steps
- **[Measure]:** ●●●●○○○○○○ 38%, 19 of 50
- **[Measure]:** No target yet, 1,286 done
- **[Measure]:** Not started, 0 of 69

**Status**

- **Needs you:** None, or the exact decision or action needed from me
- **Working on now:** What is in progress, including parallel agents
- **Since last report:** Concrete counts of what got done
- **Left to do:** Remaining steps in short form
- **Blockers:** Problems, failures, or None
- **Changes:** New or changed measures since last report, or None
- **This phase ETA:** About [time] (estimate)
- **Full task ETA:** About [time] (estimate)

### Style
- Short labels (2 to 4 words). Counts written as "X of Y".
- Only the action line (when needed), the title line and the report itself. No extra commentary
  before or after a scheduled report unless something needs my decision.
- Never use em dashes.

### Clean up
- When the whole task is done, or stops early, remove the report schedule and the script
  that builds the tables, then post the final report. Never leave a schedule running.
- If the task has its own cleanup rules, follow those too, and do it all in one go. If it
  has none, follow my shared ones for anything temporary you made:
  https://raw.githubusercontent.com/cyburdine/claude-prompts/main/shared/CLEANUP.md
