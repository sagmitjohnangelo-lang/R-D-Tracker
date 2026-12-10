# R&D Task Tracker: project notes

Summary of the build conversation, for reference. Last updated: 10/12/2026.

**Live app:** https://claude.ai/artifact/51BG8qSC6SZv6za9RTALbM (shared with the Allied Pumps organisation)
**Source:** `index.html` in this repository (single file)

## What it does

| Area | Features |
|---|---|
| Dashboard | Progress bar; Overdue, Due soon and Urgent lanes; Chase today (waiting on + follow-up date); other open tasks |
| All tasks | Search, Show (open / all / by status), Group by (urgency, project, status); quick edits for priority, status and progress; delete with undo |
| Task editor | Dated update log, notes, waiting on, follow-up date, progress slider, hide from dashboard |
| Weekly report | Built from task data; copy, refine with Claude, or save to Outlook Drafts |
| Excel | Export (.xlsx, same columns as original tracker plus extras); import (.xlsx/.xlsm/.csv) with preview and undo |
| Claude panel | Reads and updates tasks; searches Outlook mail, calendar and Teams; drafts emails (never sends); styled after Claude's default theme |
| Sharing | Owner's tracker is always published as a read-only Shared view with the same filters; Share button copies the link |
| Per-user trackers | Each person gets a private tracker (Contributor access or higher); Viewers can only view the owner's tracker |
| Look and feel | Brand colours, right-hand nav rail, dark/light toggle (saved per user), page transitions with sliding nav highlight |

## Key decisions

- Flags follow the original workbook: Overdue, Due Soon (7-day window, adjustable), On Track, No Due Date.
- Urgency order: flag, then priority, then due date.
- Smartsheet tasks removed; Source and Sort filters removed.
- Progress values for imported Task Tracker rows were estimated (In Progress 50%, On Hold 25%, Completed 100%).
- Task data is never stored in the page code; it lives in the artifact's private per-user storage.
- Claude may only create Outlook drafts, never send (AI policy Doc 11009 v.3).
- The Claude panel departs from Allied Pumps brand styling at the user's request; the rest of the app follows the brand.

## Access levels (set in the claude.ai Share menu)

| Level | View owner's tracker | Own private tracker |
|---|---|---|
| Viewer | Yes | No |
| Contributor (recommended) | Yes | Yes |
| Editor | Yes | Yes, plus can change the page and sharing (avoid) |

## Backups

- Code: this repository.
- Tasks: use **Export Excel** in the app.
- Earlier versions of the app are kept on claude.ai.

## Page transition code

See `index.html`: CSS block starting `/* page transitions: ... */` and the JavaScript functions `movePill`, `staggerIn` and the `hashchange` handler. Uses the browser View Transitions API with a CSS fallback, and respects reduced-motion settings.
