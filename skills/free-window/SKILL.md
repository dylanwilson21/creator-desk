---
name: free-window
description: Find a realistic window for a task after setup, travel and buffer time. Provide an optional lock screen widget specification.
---

# Work backwards from the next commitment

Use a list of free intervals in local time. Ask for the activity length, overhead before and after, and any buffer. If using a calendar, first ask permission for the minimum read-only availability needed. If unavailable, ask for free times only. Never change events.

For each unexpired opening, start at the later of now or the opening. Subtract outbound travel, return travel, cleanup and buffer from minutes left. Floor at zero. Keep only windows that fit the requested activity. Report the earliest fit, latest departure, finish time and remaining margin. Never silently shorten the requested activity. If none fit, state the largest usable gap. Account for time zones and tentative events. Ask when unclear.

Example: 30 minutes of training, 10 minutes each way, 10 to clean up. A 45-minute gap leaves 15. A 70-minute gap leaves 40. For 3:00–4:10 pm, leave by 3:10 pm and finish cleanup by 4:10 pm.

If the user requests a lock screen concept, provide a compact specification for a compatible Claude app. Show only the next qualifying free window and the latest departure. Include the last refresh time. On stale or unavailable data, show “check calendar.” Keep event titles, names and locations off screen. Use the app's supported permissions, with the user reviewing any connection. Manual intervals are a fallback. Never claim a live widget was built or tested without verification.
