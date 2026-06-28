# Checklist Artifact Template

This file contains the React artifact template for the daily planner checklist. After gathering and synthesizing all data (calendar, email, internal search), generate a `.jsx` artifact using this template with the real data populated.

## How to populate the data

The artifact uses a `DEFAULT_DATA` object with this structure:

```
{
  days: {
    "YYYY-MM-DD": {
      label: "Weekday, Month Day",        // e.g. "Monday, April 13"
      meetings: [
        {
          time: "12:30 – 1:00 PM",         // Time range string
          title: "Meeting title",
          subtitle: "Attendees or agenda summary",
          link: "https://meet.google.com/..." // Optional join link from calendar event
        }
      ],
      tasks: [
        {
          id: "t1",                         // Unique ID, use t1, t2, t3...
          text: "Task description",         // Clear, actionable description
          source: "slack",                  // One of: "slack", "monday", "email", "jira"
          from: "Person Name",             // Who assigned or requested it
          due: "EOD today",                // Deadline string. Use "overdue" in the string for past-due items
          done: false,                     // Always false for open tasks
          link: "https://...",             // Optional link to the doc/ticket/thread
          frog: true                       // Set true ONLY on the single "eat the frog" task
        }
      ],
      completed: [
        {
          id: "c1",                         // Unique ID, use c1, c2, c3...
          text: "Completed task name",
          note: "Brief note on how/when it was completed"
        }
      ]
    }
  }
}
```

### Mapping rules

- **meetings**: One entry per calendar event from the calendar tool's "list events" call. Include the video-call link if present. Use the event title as `title` and format attendees or agenda as `subtitle`.
- **tasks**: One entry per open (⏳) or in-progress (🔄) task from Steps 2 and 2.5 of the main skill. Map the `source` field based on where the task was found (chat mentions → "slack", project-management notifications → "monday", email action items → "email", issue-tracker tickets → "jira" — adjust these labels to match whatever tools are actually in use). Include the `link` to the relevant doc, ticket, thread, or asset whenever available.
- **completed**: One entry per task identified as ✅ Done in Step 2.5. Include a brief `note` explaining the completion signal (e.g., "Approved in project tool", "Submitted Friday").
- **frog**: Set `frog: true` on exactly one task, the one identified in Step 3.5 (Eat the Frog) of the main skill. All other tasks should have `frog: false` or omit the field.
- **due strings**: Use "EOD today" for same-day deadlines, "Apr 15" style for future dates, and include "(overdue)" for past-due items so the UI highlights them in red.
- **Multi-day plans**: If the user asked for multiple days (e.g., "plan my week"), include multiple keys in `days`. Each key is a date string like "2026-04-14".

### Storage key

The artifact uses the storage key `"daily-checklist-v2"`. This persists checkbox state across sessions. When the user asks to "plan my day" again, the artifact is regenerated with fresh data, which replaces the stored state. This is intentional: a new plan means new data.

---

## Full artifact code

Generate a `.jsx` file using the code below. Replace the `DEFAULT_DATA` object with real data gathered from the user's calendar, email, and chat/ticket sources. Do NOT change the component logic, styling, or storage mechanism. Only replace the data.

```jsx
import { useState, useEffect, useCallback } from "react";

const STORAGE_KEY = "daily-checklist-v2";

const DEFAULT_DATA = {
  // === REPLACE THIS OBJECT WITH REAL DATA ===
  days: {}
};

const sourceIcons = { slack: "\u{1F4AC}", monday: "\u{1F4CB}", email: "\u{1F4E7}", jira: "\u{1F3AB}" };
const sourceColors = { slack: "#4A154B", monday: "#FF3D57", email: "#1A73E8", jira: "#0052CC" };

export default function DailyChecklist() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [activeDay, setActiveDay] = useState(null);
  const [showCompleted, setShowCompleted] = useState(false);

  useEffect(() => {
    (async () => {
      try {
        setData(DEFAULT_DATA);
        await window.storage.set(STORAGE_KEY, JSON.stringify(DEFAULT_DATA));
      } catch {
        setData(DEFAULT_DATA);
      }
      const dayKeys = Object.keys(DEFAULT_DATA.days);
      if (dayKeys.length > 0) setActiveDay(dayKeys[0]);
      setLoading(false);
    })();
  }, []);

  const toggleTask = useCallback(async (dayKey, taskId) => {
    setData(prev => {
      const next = JSON.parse(JSON.stringify(prev));
      const task = next.days[dayKey].tasks.find(t => t.id === taskId);
      if (task) task.done = !task.done;
      try { window.storage.set(STORAGE_KEY, JSON.stringify(next)); } catch {}
      return next;
    });
  }, []);

  const resetDay = useCallback(async (dayKey) => {
    setData(prev => {
      const next = JSON.parse(JSON.stringify(prev));
      next.days[dayKey].tasks.forEach(t => t.done = false);
      try { window.storage.set(STORAGE_KEY, JSON.stringify(next)); } catch {}
      return next;
    });
  }, []);

  if (loading) return <div style={{ display: "flex", alignItems: "center", justifyContent: "center", height: "100vh", fontFamily: "'DM Sans', sans-serif", color: "#94A3B8" }}>Loading your checklist...</div>;
  if (!data || !activeDay) return null;

  const day = data.days[activeDay];
  if (!day) return <div style={{ padding: 40, fontFamily: "'DM Sans', sans-serif" }}>No plan found for this day.</div>;

  const dayKeys = Object.keys(data.days);
  const openTasks = day.tasks.filter(t => !t.done);
  const doneTasks = day.tasks.filter(t => t.done);
  const totalTasks = day.tasks.length;
  const progress = totalTasks > 0 ? (doneTasks.length / totalTasks) * 100 : 0;
  const frog = openTasks.find(t => t.frog);

  return (
    <div style={{ minHeight: "100vh", fontFamily: "'DM Sans', sans-serif", background: "linear-gradient(165deg, #0F172A 0%, #1E293B 100%)", color: "#E2E8F0", padding: "24px 16px" }}>
      <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet" />

      <div style={{ maxWidth: 640, margin: "0 auto" }}>
        {/* Day tabs (only if multi-day) */}
        {dayKeys.length > 1 && (
          <div style={{ display: "flex", gap: 8, marginBottom: 16, overflowX: "auto" }}>
            {dayKeys.map(dk => (
              <button key={dk} onClick={() => setActiveDay(dk)} style={{
                fontSize: 12, fontFamily: "'DM Mono', monospace", padding: "6px 14px", borderRadius: 8, cursor: "pointer", whiteSpace: "nowrap",
                background: dk === activeDay ? "#334155" : "transparent",
                color: dk === activeDay ? "#E2E8F0" : "#64748B",
                border: dk === activeDay ? "1px solid #475569" : "1px solid #1E293B",
              }}>{data.days[dk].label}</button>
            ))}
          </div>
        )}

        <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between", marginBottom: 8 }}>
          <div style={{ fontSize: 11, fontFamily: "'DM Mono', monospace", color: "#64748B", letterSpacing: "0.1em", textTransform: "uppercase" }}>Daily Checklist</div>
          <button onClick={() => resetDay(activeDay)} style={{ fontSize: 11, fontFamily: "'DM Mono', monospace", color: "#475569", background: "none", border: "1px solid #334155", borderRadius: 6, padding: "4px 10px", cursor: "pointer" }}>Reset</button>
        </div>
        <h1 style={{ fontSize: 28, fontWeight: 700, margin: "0 0 16px", letterSpacing: "-0.02em" }}>{day.label}</h1>

        {/* Progress */}
        <div style={{ background: "#1E293B", border: "1px solid #334155", borderRadius: 12, padding: "16px 20px", marginBottom: 24 }}>
          <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 10 }}>
            <span style={{ fontSize: 13, color: "#94A3B8" }}>{doneTasks.length} of {totalTasks} tasks checked off</span>
            <span style={{ fontSize: 13, fontFamily: "'DM Mono', monospace", color: progress === 100 ? "#34D399" : "#F59E0B" }}>{Math.round(progress)}%</span>
          </div>
          <div style={{ height: 6, background: "#0F172A", borderRadius: 3, overflow: "hidden" }}>
            <div style={{ height: "100%", width: `${progress}%`, background: progress === 100 ? "linear-gradient(90deg, #34D399, #10B981)" : "linear-gradient(90deg, #F59E0B, #F97316)", borderRadius: 3, transition: "width 0.4s cubic-bezier(0.4, 0, 0.2, 1)" }} />
          </div>
        </div>

        {/* Frog */}
        {frog && !frog.done && (
          <div style={{ background: "linear-gradient(135deg, #064E3B 0%, #065F46 100%)", border: "1px solid #047857", borderRadius: 12, padding: "16px 20px", marginBottom: 24 }}>
            <div style={{ fontSize: 12, fontFamily: "'DM Mono', monospace", color: "#6EE7B7", marginBottom: 6 }}>{"\u{1F438}"} EAT THE FROG</div>
            <div style={{ fontSize: 15, fontWeight: 600, color: "#ECFDF5" }}>{frog.text}</div>
            <div style={{ fontSize: 12, color: "#A7F3D0", marginTop: 4 }}>Highest priority. Tackle this first.</div>
          </div>
        )}

        {/* Meetings */}
        <div style={{ marginBottom: 28 }}>
          <div style={{ fontSize: 11, fontFamily: "'DM Mono', monospace", color: "#64748B", letterSpacing: "0.1em", textTransform: "uppercase", marginBottom: 12 }}>Meetings</div>
          {day.meetings.map((m, i) => (
            <div key={i} style={{ display: "flex", gap: 14, marginBottom: 12, padding: "12px 16px", background: "#1E293B", border: "1px solid #334155", borderRadius: 10 }}>
              <div style={{ minWidth: 100, fontSize: 12, fontFamily: "'DM Mono', monospace", color: "#94A3B8", paddingTop: 2 }}>{m.time}</div>
              <div>
                <div style={{ fontSize: 14, fontWeight: 600 }}>{m.title}</div>
                <div style={{ fontSize: 12, color: "#64748B", marginTop: 2 }}>{m.subtitle}</div>
                {m.link && <a href={m.link} target="_blank" rel="noreferrer" style={{ fontSize: 11, color: "#38BDF8", textDecoration: "none", marginTop: 4, display: "inline-block" }}>Join {"\u{2192}"}</a>}
              </div>
            </div>
          ))}
        </div>

        {/* Open tasks */}
        <div style={{ marginBottom: 28 }}>
          <div style={{ fontSize: 11, fontFamily: "'DM Mono', monospace", color: "#64748B", letterSpacing: "0.1em", textTransform: "uppercase", marginBottom: 12 }}>Tasks ({openTasks.length} open)</div>
          {openTasks.map(task => (
            <TaskRow key={task.id} task={task} onToggle={() => toggleTask(activeDay, task.id)} />
          ))}
          {doneTasks.length > 0 && doneTasks.map(task => (
            <TaskRow key={task.id} task={task} onToggle={() => toggleTask(activeDay, task.id)} />
          ))}
        </div>

        {/* Pre-completed */}
        {day.completed && day.completed.length > 0 && (
          <div>
            <button onClick={() => setShowCompleted(!showCompleted)} style={{ fontSize: 11, fontFamily: "'DM Mono', monospace", color: "#475569", background: "none", border: "none", cursor: "pointer", padding: 0, marginBottom: 12 }}>
              {showCompleted ? "\u{25BC}" : "\u{25B6}"} Already done before today ({day.completed.length})
            </button>
            {showCompleted && day.completed.map(c => (
              <div key={c.id} style={{ padding: "8px 16px", marginBottom: 6, borderRadius: 8, background: "#0F172A", opacity: 0.5 }}>
                <div style={{ fontSize: 13, textDecoration: "line-through", color: "#475569" }}>{c.text}</div>
                <div style={{ fontSize: 11, color: "#334155" }}>{c.note}</div>
              </div>
            ))}
          </div>
        )}

        {/* Footer */}
        <div style={{ marginTop: 40, paddingTop: 20, borderTop: "1px solid #1E293B", textAlign: "center" }}>
          <div style={{ fontSize: 11, fontFamily: "'DM Mono', monospace", color: "#334155" }}>Ask Claude to "plan my day" to refresh this checklist</div>
        </div>
      </div>
    </div>
  );
}

function TaskRow({ task, onToggle }) {
  const src = task.source || "email";
  return (
    <div
      onClick={onToggle}
      style={{
        display: "flex", alignItems: "flex-start", gap: 12, padding: "12px 16px", marginBottom: 6,
        background: task.done ? "#0F172A" : "#1E293B",
        border: task.frog && !task.done ? "1px solid #047857" : "1px solid #334155",
        borderRadius: 10, cursor: "pointer", transition: "all 0.2s", opacity: task.done ? 0.5 : 1,
        userSelect: "none",
      }}
    >
      <div style={{
        width: 20, height: 20, minWidth: 20, borderRadius: 6, marginTop: 1,
        border: task.done ? "2px solid #34D399" : "2px solid #475569",
        background: task.done ? "#34D399" : "transparent",
        display: "flex", alignItems: "center", justifyContent: "center",
        transition: "all 0.2s",
      }}>
        {task.done && <span style={{ color: "#0F172A", fontSize: 12, fontWeight: 700, lineHeight: 1 }}>{"\u{2713}"}</span>}
      </div>

      <div style={{ flex: 1 }}>
        <div style={{ fontSize: 14, fontWeight: 500, textDecoration: task.done ? "line-through" : "none", color: task.done ? "#475569" : "#E2E8F0", lineHeight: 1.4 }}>
          {task.text}
        </div>
        <div style={{ display: "flex", flexWrap: "wrap", gap: 8, marginTop: 6, alignItems: "center" }}>
          <span style={{ fontSize: 10, fontFamily: "'DM Mono', monospace", padding: "2px 6px", borderRadius: 4, background: sourceColors[src] + "22", color: sourceColors[src] === "#4A154B" ? "#C084FC" : sourceColors[src] === "#FF3D57" ? "#FB7185" : sourceColors[src] === "#0052CC" ? "#60A5FA" : "#60A5FA" }}>
            {sourceIcons[src]} {src}
          </span>
          {task.from && <span style={{ fontSize: 11, color: "#64748B" }}>{task.from}</span>}
          {task.due && (
            <span style={{
              fontSize: 10, fontFamily: "'DM Mono', monospace", padding: "2px 6px", borderRadius: 4,
              background: task.due.includes("overdue") ? "#7F1D1D" : task.due.includes("EOD") ? "#78350F" : "#1E293B",
              color: task.due.includes("overdue") ? "#FCA5A5" : task.due.includes("EOD") ? "#FCD34D" : "#94A3B8",
            }}>
              {task.due}
            </span>
          )}
        </div>
        {task.link && (
          <a href={task.link} target="_blank" rel="noreferrer" onClick={e => e.stopPropagation()} style={{ fontSize: 11, color: "#38BDF8", textDecoration: "none", marginTop: 6, display: "inline-block" }}>
            Open {"\u{2192}"}
          </a>
        )}
      </div>
    </div>
  );
}
```
