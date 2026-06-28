# Trapper Keeper
### A daily planner skill

A Claude Skill that turns a scattered morning ("what's actually on my plate today?") into a single integrated view: calendar + open tasks from email and chat/tickets, automatic detection of what's already done, a clear pick for what to tackle first, and a persistent interactive checklist.

## Why this exists

Most "what do I have today" answers from an AI assistant just list calendar events and maybe unread emails. That's not actually useful, because it doesn't tell you what's already handled, what's genuinely urgent versus just present, or what to do in the gaps between meetings. This skill is built to answer the real question: *given everything on my plate, what should I actually do, in what order, starting right now.*

## How it works

### 1. Data gathering
Pulls from three sources in parallel:
- **Calendar** — events and free/busy blocks for the requested time window
- **Email** — unread and recent inbox items, filtered toward action-oriented messages (subject-line heuristics, plus always reading the full body of project-management and issue-tracker notifications, since their subject lines are usually too vague to act on)
- **Internal chat/ticket search** — direct mentions, assigned tickets, and action-item-shaped messages, including a targeted @-mention search, since people often just tag someone in a message without using words like "action item"

A triage step filters out newsletters and digest noise early, so the rest of the pipeline isn't wasting effort on non-actionable email.

### 2. Completion detection
This is the part that makes the output trustworthy rather than just exhaustive. Before presenting a task list, the skill checks whether each task is actually still open:

- **Signal A (requester follow-up)**: searches for the *requester's* messages about the same topic — a thank-you, a "this looks good," or a phase-2 ask that presupposes the original work is done. This is the strongest signal, because it comes from the person who'd know.
- **Signal B (deliverable exists)**: searches shared docs/drive for a document matching the task, created or edited by the user after the task was assigned.

The two signals combine into a status: ✅ Done, 🔄 In Progress, or ⏳ Open. The skill is deliberately biased toward showing a task as open when signals are ambiguous — a false "still open" is just a redundant reminder, but a false "done" means something real gets dropped.

A specific nuance worth calling out: a **phase-2 request reads as evidence the original task is finished**, not as proof it's still open. If someone asks for a first version and later asks for "a few more additions," that means version one shipped — the new ask is a separate task.

### 3. Integrated timeline
Rather than showing "your calendar" and "your tasks" as two disconnected lists, the skill weaves them together: it finds the open gaps between meetings (30+ minutes) and recommends which tasks to tackle in which gap, based on urgency, how much effort the task needs versus how much time is available, and grouping related tasks near related meetings where it makes sense.

### 4. Eat the Frog
After the full task list is built, the skill picks exactly one task — the one the user is most likely avoiding — and gives it special treatment.

**The logic:**
- If anything has a hard deadline within 24 hours and isn't done yet, *that* is automatically the frog. Urgency overrides everything else. This isn't really about avoidance at that point, it's about not missing something time-critical.
- Absent a hard deadline, the skill looks for avoidance signals instead: something mentioned more than once without resolution, something overdue or deferred from a previous day, something high-stakes with no action taken yet, or something tedious and easy to keep pushing off.

**Why it matters:** naming the avoided task isn't enough on its own — most people already know which task they're avoiding, and just naming it can add pressure without reducing friction. So the skill also generates a fully scripted first five minutes: 3–5 concrete physical steps (open this specific link, read this specific section, start typing), including a decision point if the next step depends on something. The goal is that there's no decision left to make after clicking the first link — that's usually where avoidance actually starts.

There's exactly one frog per day. If nothing clearly qualifies, the skill skips this section rather than forcing a pick.

### 5. The interactive checklist artifact
The skill always closes by generating a `.jsx` artifact — a real, interactive checklist, not just a formatted text summary.

**How it's built:** the skill reads a template (`references/checklist-artifact.md`) that contains a complete React component, with one placeholder object (`DEFAULT_DATA`) left empty. The skill populates that object with the real meetings, tasks, and completed items gathered in the steps above, and saves the result as a `.jsx` file. The component itself — styling, checkbox logic, the frog callout, the day-by-day tabs for multi-day plans — is never modified; only the data changes.

**Why a real artifact instead of a list:** a static list gets stale the moment you check something off mentally. An interactive checklist with working checkboxes (persisted via storage, so state survives a page reload) gives an actual record of progress through the day, and the frog task gets its own visually distinct callout so it doesn't just blend into the rest of the list.

**Why it resets each time:** asking "plan my day" again regenerates the artifact with fresh data, which intentionally overwrites the stored checkbox state. A new plan should reflect a new read of what's actually outstanding, not carry forward stale checkmarks from a list that's no longer accurate.

## What's in this repo

```
SKILL.md                          → the full skill definition (Anthropic Skills format)
references/checklist-artifact.md  → the React component template the skill populates and renders
```

## Adapting this for your own tools

The skill is written generically (calendar / email / an internal-search connector) so it isn't tied to one company's specific tools. If your team uses different sources — a different ticketing system, a different chat tool — the data-gathering steps in `SKILL.md` are the place to adjust query syntax and source labels; the completion-detection logic, the frog logic, and the artifact template shouldn't need to change.
