---
name: trapper-keeper
description: >
  Use this skill whenever the user asks about their schedule, tasks, or what they need to do.
  Trigger phrases include: "what's on my plate", "plan my day", "what do I have today",
  "what should I work on", "what's my schedule", "map out my week", "what meetings do I have",
  "what tasks are pending", "catch me up", or any similar request about the user's agenda,
  calendar, or to-dos — even if phrased casually. Always use this skill when the user wants
  a combined view of their schedule and outstanding work.
compatibility: "Requires Google Calendar, Gmail, and an internal-search connector (e.g., Glean) MCP connector"
---

# Trapper Keeper
### (a daily planner skill)

Helps the user understand what's on their plate by combining calendar events, email action items, and internal chat/ticket activity into a unified schedule + task list — with automatic completion detection so tasks that are already done don't clutter the plan.

---

## Step 1: Determine the time window

If the user didn't specify a time range, ask: "How far ahead should I look? Just today, tomorrow too, or the rest of the week?"

Use today's actual date to anchor all queries. If the user says "today", look from now until end of day. If "this week", look through the end of the current work week (Friday).

---

## Step 2: Gather data in parallel

Run all three data sources concurrently:

### A. Calendar
- Call the calendar tool's "list events" function for the specified time range
- Also call a "find free time" function if available, to identify open blocks
- Note: capture event title, time, duration, attendees, and any description/agenda

### B. Email — action items
Search for emails likely to contain tasks or follow-ups:
- Query 1: `is:unread` — unread emails that may need action
- Query 2: `label:inbox after:3d` — recent inbox items (last 3 days)
- Query 3: `subject:(action required OR follow up OR deadline OR due OR please OR request)` — explicitly action-oriented emails
- Query 4: notifications from your team's project-management tool (e.g., a Monday.com, Asana, or similar notification address), filtered to recent inbox items. These are often a major source of deadlines (reviews, approvals, status changes) and should always be checked.
- Query 5: notifications from your team's issue tracker (e.g., a Jira notification address), filtered to recent inbox items. These are often a significant source of review/compliance-style tasks. Like project-management notifications, always read the full message — the subject line often only shows a ticket ID, while the body contains the actual ask, who mentioned you, and what action is needed.
- For each promising email, note: sender, subject, what action is needed, and any deadline mentioned

**Triage rules — skip noise early:**
- Deprioritize or skip emails matching newsletter/alert patterns (newsletter senders, automated digest senders, a promotions category/label, and similar recurring digests). These are informational, not actionable.
- Do NOT read the full body of newsletters unless the user specifically asks about them.
- Focus triage effort on: project-management tool notifications, direct emails from individuals, and internal senders with clear asks.

**Project-management and issue-tracker emails — always read the body:**
- Notification subjects from these tools are often truncated or vague. Always open the full message to extract: requester name, due date, owner, link to files, and the relevant description/comments. This is essential for understanding what the task actually is.
- Issue-tracker notification subjects often only show the ticket ID and action type. Always open the full message to extract: who mentioned/assigned the user, the ticket summary, what they're asking, and the ticket link. These tickets often represent substantive review work (compliance reviews, risk assessments, approvals) that require real effort, not just acknowledgment.

### C. Internal search tool (chat, tickets, and mentions)

**Chat queries:**
- Search with queries like: `"action item" for:me`, `"@[user's name]"`, `"todo"`, `"follow up"`, `"can you"`, `"please"`
- If you don't know the user's name/handle, search for general recent action items: `action items this week`
- Also try: `assigned to me` or `mentioned me`
- **Targeted @-mention query**: Run a search specifically for the user's first name, filtered to chat messages from the past 3–5 days, sorted by recency. This catches direct asks, DMs, and tags that generic keyword searches miss. People asking for things often just tag the user in a message — these are some of the most important tasks and they don't necessarily contain words like "action item."

**Issue-tracker queries (always run):**
- Search with an app filter for your issue tracker and the user's name, filtered to the past 2 weeks. This surfaces all tickets assigned to the user or where the user is mentioned/commented, including tickets that may not have triggered a recent email notification.
- Also search with the issue-tracker filter and the user's name in the query, filtered to recent updates, to catch tickets where the user was @-mentioned in a comment.
- For each open/unresolved ticket assigned to the user, extract: ticket ID, summary, project, status, reporter, and what action is needed. Present these in the Task List under a 🎫 heading.
- Note common recurring ticket types for this user's role (e.g., specific review categories), if known, so they can be recognized quickly — but treat any open ticket assigned to or mentioning the user as relevant by default.
- Extract from all sources: what the task is, who asked, which channel/thread/ticket it's from, and any deadline

---

## Step 2.5: Completion check

Before presenting tasks, check whether each one has already been completed. This avoids cluttering the plan with stale work. For each task surfaced in Step 2, run one or both of the following checks:

### Signal A: Requester follow-up (chat)

Search chat for the **requester's** (not the user's) messages about the same topic, looking for language that treats the work as received or done. This is the strongest signal.

**What to search for:** The requester's name + key topic words from the original task, filtered to messages *after* the task was assigned.

**Positive signals (requester side):**
- Thanking the user for the deliverable ("thank you for putting this together", "thanks, this is great")
- Building on the work ("I spent time going through it", "I made a pared-down version", "I've shared this with [someone]")
- Asking a phase-2 follow-up that presupposes the original ask is done ("can you add a few more to my version", "one more question about the data you pulled")
- Confirming receipt ("got it", "received", "looks good")

**Positive signals (user side — weaker, use as supporting evidence only):**
- "will do" / "sounds good" / "on it" followed by a requester acknowledgment
- Sharing a link to a doc or deliverable in the thread
- "done" / "sent" / "submitted" / "finished" — but ONLY if the context makes it clear which task this refers to. Ambiguous completion words on their own are NOT reliable.

**Not a completion signal:**
- The user saying "I'll work on this shortly" or "let me look into it" (intent, not completion)
- Generic acknowledgments like "got it" from the user (receipt of assignment, not delivery)
- The user discussing the topic in a separate thread without a deliverable handoff

### Signal B: Document deliverable

Search shared drive/docs storage for documents matching the task description (key topic words). Look for:
- A document that was **created or last edited by the user** after the task was assigned
- The document title or content matching the task subject matter
- Evidence that the requester has also accessed or copied the document (e.g., a separate version by the requester appearing in the drive)

### How to combine signals

| Signal A (Requester follow-up) | Signal B (Doc exists) | Status |
|---|---|---|
| Requester treats work as done | Doc exists, edited after assignment | ✅ Done |
| Requester treats work as done | No doc found | ✅ Done |
| No requester follow-up | Doc exists, recently edited | 🔄 In Progress |
| Requester sent a phase-2 ask | Doc may or may not exist | ✅ Original done → new task is the phase-2 ask |
| No signals found | No doc found | ⏳ Open |

### Important nuances

- **Phase-2 requests are new tasks, not evidence the original is still open.** If someone asks "can you pull a list" and later says "can you add a few more to my pared-down version," the original task is done. The revision request is a separate, new task. Present only the new ask.
- **Project-management status notifications are direct signals.** If a notification shows a status change (e.g., from "awaiting review" to "closed" or "approved"), treat that as ✅ Done. If it still says "awaiting your review," it's ⏳ Open.
- **Don't over-search.** Run 1–2 targeted queries per task, not exhaustive searches. If no signal is found quickly, leave it as ⏳ Open — false negatives (showing a done task as open) are much less harmful than false positives (hiding something that's actually still pending).
- **Emoji reactions on chat messages** (e.g., ✅, 👍, ✔️) on the original request message from the user can count as a completion signal if the context supports it.

---

## Step 3: Synthesize and present

Combine everything into a single **integrated timeline** — not two separate sections. The output should read like a plan for the day, with tasks slotted into available focus blocks alongside calendar events.

### 📅 Schedule + Tasks (integrated)

Walk through the day chronologically. For each time block:

**Calendar events**: Show time, duration, title, key attendees, and purpose/agenda if available.

**Focus blocks** (gaps ≥ 30 min between meetings): For each focus block, recommend which open tasks to tackle in that block. Assign tasks to blocks based on:
- **Urgency**: Hard deadlines today or tomorrow go in the earliest available block.
- **Effort**: Match task size to block size. Quick approvals (5–10 min) can fill short gaps; deep analysis needs the longest uninterrupted block.
- **Context**: Group related tasks near related meetings when possible.
- Format: Show the time range of the focus block, then list the recommended tasks with a brief note on what to do.

**Example format:**
> 🟢 **10:30 AM – 12:00 PM — Focus Block (1.5 hours)**
> 1. 📝 Review pending document — due today, quick approval
> 2. 🎫 Ticket #1234 — mentioned by reporter, needs input
>
> 📅 **12:00 – 1:00 PM — Team Sync** (8 attendees)
> Working session on current priorities.
>
> 🟡 **1:00 – 1:30 PM — Short Focus Block (30 min)**
> 3. 💬 Reply to colleague re: open question — quick chat response

### ✅ Task List (reference)

After the integrated timeline, include a flat reference list of all tasks for easy scanning. For each task:
- What needs to be done (in plain language)
- Source: 📧 Email / 💬 Chat / 🎫 Ticket
- Who it's from
- Deadline or urgency signal (if any)
- **Status tag**: ✅ Done / 🔄 In Progress / ⏳ Open

**Display rules:**
- **✅ Done tasks**: Show in a separate "Completed" section at the bottom, dimmed/brief — just the task name and "✅ Done" so the user gets credit for what they've knocked out. No action details needed.
- **🔄 In Progress tasks**: Show in the main task list with a note about what's left (e.g., "Original list done — requester asked for a few additions to their version").
- **⏳ Open tasks**: Show in the main task list with full details.

---

## Step 3.5: 🐸 Eat the Frog

After presenting the full task list, identify the single task the user is most likely avoiding. **Only consider ⏳ Open and 🔄 In Progress tasks** — never pick a ✅ Done task as the frog.

**Hard-deadline override**: If any task has a hard deadline within 24 hours and is not yet complete, it is automatically the frog, regardless of other signals. Hard deadlines include: project-management due dates, externally imposed deadlines that cannot be moved, and any other time-sensitive commitments. This takes absolute priority — avoidance-based frog logic only applies when no hard deadline is imminent.

Look for these signals (when no hard deadline is imminent):
- Mentioned in chat or email more than once without resolution (e.g., "I'll do this soon", "need to log these")
- Overdue or explicitly deferred from a previous day
- High-stakes but no action taken (a named mention, a due date looming, a tagged comment)
- Something operational and tedious — logging, replying to a specific person, filling out a form

Present the frog clearly:

> 🐸 **Your frog today**: [task name]
> [1 sentence on why this is the frog — e.g., "You've mentioned this for two days and it's still not done."]
>
> ⏱️ **Estimated time**: [t-shirt size — see below]
>
> **First 5 minutes:**
> 1. [Concrete micro-step 1 — e.g., "Open the ticket and read the task details"]
> 2. [Concrete micro-step 2 — e.g., "Open the linked doc and skim what's being asked"]
> 3. [Concrete micro-step 3 — e.g., "Check if the upstream dependency is done (search the related thread)"]
> 4. [Concrete micro-step 4 — e.g., "If ready, start drafting your response or deliverable"]
> 5. [Concrete micro-step 5 OR decision point — e.g., "If blocked, send a follow-up message and move to the next task"]
>
> 📅 **Best time to do it**: [Point to a specific free block already identified in the schedule]

**Micro-plan rules:**
- Generate 3–5 sequential, concrete steps specific to the frog task. These should be physical actions (open a link, read a section, write a sentence, send a reply), not mental actions ("think about," "consider").
- The first step should always be opening a specific link — the relevant ticket, file, doc, chat thread, or email. Include the actual link.
- Include a decision point if the next action depends on something (e.g., "If the input you need is ready → do X. If not → do Y and move on"). This removes the ambiguity that causes deferral.
- The goal is to make the first 5 minutes completely scripted so the user doesn't have to decide what to do after clicking the link.

**Task-type templates for micro-plans:**

Use these as starting patterns, then customize based on what you know about the specific task:

- **Review / approval task**:
  1. Open the linked doc or asset
  2. Scan for the relevant red flags for this type of review
  3. If clean: approve in the relevant tool and move on
  4. If issues found: leave a comment tagging the requester
- **Chat response / quick question**:
  1. Open the chat thread (link)
  2. Reread the ask and any replies since you last looked
  3. Draft your response — start typing, even if rough
  4. Send
- **Research / analysis task**:
  1. Open the source document
  2. Find the specific section flagged
  3. Read just that section — don't boil the ocean
  4. Start typing notes on the key implication
  5. Share initial thoughts with the person who asked
- **Ticket-based review (compliance, risk, or similar structured review)**:
  1. Open the ticket (link) — read the description and any recent comments
  2. If a linked doc exists (assessment, report, etc.): open it and skim the scope
  3. Identify what's being asked of you specifically — sign-off, input, or just an update
  4. If you can provide input now: add your comments/sign-off directly in the ticket or linked doc
  5. If you need more info: reply in the ticket tagging the reporter with your specific question

**Estimated time to complete:**

Provide a rough time estimate for the frog based on task type. This helps the user decide whether it fits in the current block or should wait. Use these ranges as defaults, then adjust based on what you know:

| Task type | If ready to go | If blocked / needs input first |
|---|---|---|
| Review / approval | ~5–10 min | ~15 min (if issues to flag) |
| Chat response / quick question | ~5–10 min | — |
| Research / analysis | ~30–60 min | — |
| Ticket-based structured review | ~15–30 min | ~5 min (reply asking for clarification) |

Keep the frog section short and direct. One frog only — do not list multiple. If no clear frog emerges, skip this section.

---

## Step 4: Offer a suggestion

End with a short (2–3 sentence) recommendation: what to tackle first, any scheduling conflicts to be aware of, or whether the day looks manageable. Keep it practical, not generic.

---

## Step 5: Generate the interactive checklist artifact

**This step is required.** After presenting the text summary and suggestion, always generate a React checklist artifact so the user has a persistent, interactive view of their day.

### How to generate the artifact

1. Read the artifact template at `references/checklist-artifact.md` (in this skill's directory).
2. Copy the full React component code from the template.
3. Replace the `DEFAULT_DATA` object with real data gathered from Steps 1 through 3.5. The template's reference section explains exactly how to map calendar events, tasks, and completed items into the data structure.
4. Save the artifact as a `.jsx` file to the outputs location and present it to the user.

### Key rules

- **Only replace the data object.** Do not modify the component logic, styling, storage key, or any other part of the code. The template is the source of truth for presentation and behavior.
- **Fresh data on each run.** The artifact always writes fresh data to storage on mount. This means each time the user says "plan my day", the old checklist is replaced with an updated one. Checkbox state persists within a session but resets on the next plan.
- **Frog flag.** Set `frog: true` on exactly one task (the one from Step 3.5). All others should omit `frog` or set it to `false`.
- **Links matter.** Include every link you found: video-call links on meetings, doc/slide/ticket links on tasks. These are the main way the user navigates from the checklist to their actual work.
- **Multi-day support.** If the user asked for more than one day, include multiple date keys in `days`. The artifact renders day tabs automatically.
- **Frog subtitle.** If you want to customize the frog card's helper text (the line below the task name), you can add a `frogNote` field to the day object and update the template accordingly. Otherwise, leave the default "Highest priority. Tackle this first." text.

---

## Notes & edge cases

- **If the internal search tool returns no results**: Note that no chat action items were found and suggest the user check directly if needed.
- **If calendar is empty**: Mention this and lean into the task list.
- **If email has many unread messages**: Summarize patterns rather than listing every email. Focus on the ones with clear action signals.
- **Timezone**: Use the timezone implied by calendar events. If ambiguous, ask.
- **Sensitive content**: Don't reproduce full email bodies. Summarize the action needed.
- **Completion check adds latency**: The completion check step adds 1–3 additional queries per task. To keep this manageable, batch-check only the top ~8 most significant tasks rather than every minor email. Leave low-signal items (newsletters, FYIs) unchecked.
- **When in doubt, show the task**: If the completion check is ambiguous, show the task as ⏳ Open. It's better to remind the user of something they already did than to hide something they haven't.
- **External sender = potential action item**: Any direct email to the user from an external, non-newsletter sender should be treated as a likely action item and surfaced in the task list, unless it's clearly informational.
