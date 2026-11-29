# Due

**Turn a course outline into calendar deadlines with reminders.**

Due reads a course outline (syllabus) PDF, finds every graded deadline, and gives you a calendar file with an event and reminders for each one. Import it once into Google Calendar, Apple Calendar or Outlook, and your calendar warns you before things are due.

**Live:** [penntools.org/tools/due](https://penntools.org/tools/due), part of [PennTools](https://github.com/whartonAIclub/penn-tools), the Wharton AI Club's suite of tools for Penn students. Sign in with a Penn Google account to use it.

![Due's review step: deadlines found in a sample outline, with one needing attention and two to confirm](docs/screenshot.jpg)

## Why

Every deadline is on Canvas, but Canvas doesn't put deadlines on your calendar. On a day you think nothing is due, you don't open Canvas, and that's when an assignment gets missed. Due puts the whole term's deadlines where you already look, with reminders, in about a minute.

## How it works

1. **Upload** a course outline PDF. An AI model reads it and returns the course details and graded deadlines as structured data, checked against a schema. Reading an outline costs about a cent.
2. **Confirm the course details:** class days and times, and the first day of classes.
3. **Review the deadlines.** Outlines often say "due in Week 5" or "due at class" rather than giving a date. Due turns those into real dates and times:
   - A deadline given only as a week gets that week's first class, the earliest it's likely due, so a wrong guess reminds you early rather than late. It's highlighted with **Please confirm**, next to the outline's own wording and the week's dates.
   - Graded work that repeats, such as weekly reflection papers, is listed once and becomes one event per date, skipping breaks.
   - Anything Due can't work out is flagged for you to fix before downloading.
4. **Download** an `.ics` file with the reminders you pick, plus instructions for each calendar app.

## What's interesting under the hood

- **Calendar files built from scratch**, following the iCalendar standard (RFC 5545): line folding by bytes, text escaping, a Philadelphia time zone definition, all-day events that don't block your calendar, and reminders built into each event.
- **Behaviour tested against real calendars.** Google Calendar can't remind after an event starts, so a timed deadline is a short event *ending* at its due time, with reminders counted back from its start. Google also rejects a whole file if any event is already in the calendar, so each event's ID is stable across downloads: built from the course, its term and the deadline, never from its position in the list.
- **Date logic that handles real terms:** weeks that start mid-week (Penn terms begin on a Wednesday), deadlines that fall before the first day of classes, and "today" in Philadelphia time whatever the server's time zone.
- **46 automated tests**, including ones that run the AI step against a fake AI: no API keys, no network, no cost.
- **Shipped through code review** in [PR #80](https://github.com/whartonAIclub/penn-tools/pull/80), including a round of fixes from the reviewer's feedback.

**Built with:** TypeScript, React and Next.js, Zod, Vitest, and the PennTools platform's AI API (OpenAI or Anthropic models).

## What's in this repository

This is Due's code and history, copied from the [PennTools monorepo](https://github.com/whartonAIclub/penn-tools) where it runs. It doesn't run on its own: it needs the PennTools platform for sign-in, the AI API and the web app around it. The folders keep their places in the monorepo:

| Folder | What's there |
|---|---|
| [`tools/due/src/`](tools/due/src) | The logic: reading the outline with AI (`outline.ts`), dates and week guessing (`deadlines.ts`, `dates.ts`), repeating deadlines (`recurring.ts`), the calendar file (`ics.ts`), and tests (`__tests__/`) |
| [`tools/due/PLAN.md`](tools/due/PLAN.md) | The product plan: the problem, the MVP and later phases, decisions, and Google Calendar test results |
| [`apps/web/src/app/tools/due/`](apps/web/src/app/tools/due) | The page (`Due.tsx`) and the route that receives the PDF (`read/route.ts`) |

## Credits

Built by **Zia Merchant** in the Wharton AI Club's PennTools workshop, using Claude Code as an AI pair programmer. Kevin Zheng reviewed and merged it into PennTools, and made the last two commits here.
