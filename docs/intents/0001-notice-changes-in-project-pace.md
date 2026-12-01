# Notice changes in a project's Pace in time to act

## Problem

People who steer a project can't see whether its Pace is rising, falling, or steady. They notice slowdowns too late to act, for example by unblocking work or cutting scope.

Today's statistics show current totals, the percentage of tasks that are Done, and a short list of recently updated tasks. None of these shows how Pace changes over time. Backlog.md also doesn't record when a task became Done. It records when the task was created and last updated, but later changes, such as a new comment, replace the last-updated date.

## Proposed outcome

People who steer a project can see whether its Pace is rising, falling, or steady over the most recent 30 days, including today, so they can spot a slowdown while they can still act on it. The CLI and the web UI both show how many tasks across the whole project became Done on each of those days:

- **Every day has a count**, including zero when no tasks became Done. Days run from midnight to midnight UTC for everyone, and today's count covers only the day so far.
- **Each task counts once, on the day it most recently became Done.** Later edits don't move it. A task created as Done counts on the day it's created.
- **Only tasks that are currently Done count.** Past counts can drop when a task is reopened, deleted, or moved back to drafts.
- **Changing which status is last doesn't set or change the day a task counts on.** Tasks that become Done because of the change don't all count on that day. Tasks that already have a day keep it, so if the change is undone, they count on their original days again.
- **Tasks with no known day use an estimate**: their last-updated date, or their creation date if they don't have one. This covers tasks that became Done before this change, because the last status changed, or without their day being recorded. Edits made with a version that includes this change don't move the estimate. Wrong estimates can create false rises or drops, so people can tell which daily counts include estimates.
- **The counts follow the same rules as the live total of Done tasks** for which tasks are included and which are Done. When branch checking is on, they include tasks that are Done on branches that haven't been merged. If copies of a task became Done on different days, its day comes from the copy the live statistics use, so it can change when someone switches branches.
- **The counts are current when someone opens the statistics.** They don't need to update while the statistics stay open.

This outcome has two limits:

- Comparing these 30 days with an earlier period isn't covered. A Pace that is lower than before but steady throughout the 30 days won't show up as a drop.
- The counts are reliable only when tasks are changed through a version of Backlog.md that includes this change, including in an editor opened from it. After a direct file edit or a change made with an older version, a task may count on the wrong day. For example, a task that's reopened and marked Done again could keep its earlier day.

## Affected users and systems

- **People who steer a project, such as maintainers and leads**: they can see changes in the whole project's Pace, whether people or agents do the work.
- **People and agents who mark tasks Done**: their work is counted, but how they work doesn't change.
- **CLI and web UI**: their statistics gain the daily counts, including in both the interactive and plain-text versions of the CLI's project overview.
- **TUI and MCP**: tasks marked Done through them count the same way as those marked Done in the CLI or web UI.
- **Exported site**: its current statistics stay as they are, without the daily counts. It leaves out some tasks and can become out of date, so the counts could show a false slowdown.

## Constraints

- **One shared capability**: the counts must be part of the shared product model and the CLI, not just the web UI, and must mean the same in every interface that shows them (manifesto).
- **No extra work**: marking a task Done must not need any new manual steps, and upgrading must not require anyone to change existing task files by hand (user's decision).
- **No Git required**: any solution must work in projects that don't use Git (manifesto and README).
- **Local only**: any solution must work without an account, a hosted service, or telemetry (manifesto).
- **Readable files**: any new task information must be stored in human-readable Markdown (manifesto).
- **No agent required**: people must be able to use the counts without an AI agent (manifesto).
- **Compatible JSON output**: in version 1 of the CLI's JSON output, documented fields must keep their current meaning. For example, the last-updated date can't become the date a task became Done (CLI documentation).
- **Existing use of the last-updated date**: average task age, cleanup, and the order of tasks in the web board's last column and the Markdown board export must keep using this date as they do now. As a result, average task age and the daily counts can use different days for the same task (user's decision).
- **Load time**: the web UI's statistics page must load in under 3 seconds for projects with up to 1,000 tasks (BACK-223, confirmed by the user as still applying).

## Open questions

- How can Backlog.md know which day each task became Done? Affects whether each task counts on the right day, even after later edits. The design stage can answer.
- How can an estimated day stay the same when a task is edited? Affects whether editing older tasks can create a false burst. The design stage can answer.
- How can people tell which daily counts include estimates? Affects whether they know which rises and drops might not be real. The design stage can answer.
- How can changes in Pace stay clear when daily counts jump around and many days are zero? Affects whether people can tell a real change in Pace from normal daily variation. The design stage can answer.
- How can people tell that today's count is incomplete? Affects whether a low count early in the day is mistaken for a slowdown. The design stage can answer.
- How can people tell that days use UTC? Affects whether a task that counts on a different date from their local one looks like a mistake. The design stage can answer.
