# Timebox Planner

A personal day planner for timeboxing: giving each task a fixed block of time in advance, working on it until the block ends, then marking whether it was done.

The whole app is a single HTML (HyperText Markup Language) file, `timeboxplanner.html`. It runs entirely in your web browser, needs no installation or account, and works offline.

> **Please read before use**
>
> - **Browser only.** Your tasks are stored in this browser on this device. Nothing is sent to a server or shared with anyone.
> - **Built with the help of AI** (artificial intelligence).
> - **No formal security testing has taken place.** Use it with caution and avoid entering sensitive or confidential information. If you have concerns about where it is hosted, download the file and open it directly in your browser. Only import backups you have exported yourself; never import a backup provided by a third party.

## Getting started

1. Save `timeboxplanner.html` somewhere permanent on your computer, such as your Documents folder.
2. Double-click the file to open it in your browser. Chrome, Edge, Firefox and Safari are all supported.
3. Bookmark it, and always open it from the same location. Your plan is linked to the file's location and the browser you use, so a copy in a different folder or browser starts empty.

## Planning your day

- **Add a block:** enter a task name, a start time and a length, then select **Add block**.
- **Default length:** new blocks are 20 minutes, for Pomodoro-style working. Quick options are 15, 20, 25, 30 and 45 minutes, 1 hour and 1 hour 30 minutes, or you can type any length from 5 to 600 minutes.
- **Default start time:** if the day is empty, the start time is the current time. Otherwise it is when the last block ends. It updates automatically when you add, delete or move blocks, unless you have changed it yourself.
- **Breaks:** the dashed **Fill to** button adds a "Take a Break" block straight away. It runs from the start time to the next half hour or hour, for example 09:20 to 09:30. If that would be under 5 minutes, it fills to the following half hour. Anything you have typed in the Task box is kept.
- **Reorder:** use ↑ and ↓ to swap a block with its neighbour. Each block keeps its length, the pair still starts and ends at the same times, and any gap between them is kept.
- **Edit or delete:** use the pencil and bin buttons on each block.
- **Other days:** use **Prev**, **Today**, **Next** or the date picker to plan ahead or look back.

The block you are in now is outlined, with the minutes left shown on it. Blocks that overlap are flagged.

## End of the day

- Tick ✓ to mark a block as done (green), or ✕ to mark it as missed (red). Selecting the same button again clears the mark.
- When any tasks are marked missed, a single **Move … missed tasks to [next day]** button appears under the timeline. It copies them to the same times on the next day, labelled "Carried from …".
- Each moved task shows "Moved to …" with an **Undo move** button, so you can take back any task you did not want carried over.
- A missed task that you do not move simply stays red.

The counters at the top of the timeline show the number of blocks, the total planned time, and how many are done and missed.

## Adding your day to a calendar

**Add day to calendar** downloads an `.ics` file. This is the iCalendar format, a standard calendar file that Apple Calendar, Outlook and Google Calendar all accept. Each block becomes an event with a reminder at its start time. Moved tasks are left out.

| Calendar | How to add the file |
|---|---|
| Apple Calendar (Mac) | Double-click the file and choose a calendar. |
| iPhone or iPad | Open the downloaded file and select **Add All**. |
| Outlook on the web or new Outlook | **Add calendar** → **Upload from file**. |
| Classic Outlook for Windows | **File** → **Open & Export** → **Import/Export**. Double-clicking can open it as a separate calendar. |

The calendar file is a one-off copy, so later changes in the planner are not synced. Add the day once your plan is settled. Apple Calendar usually updates events you add again, but Outlook may create duplicates.

If your Outlook account is also set up in Apple Calendar, import the file once into the Outlook calendar and the events will appear in both.

## Backups and moving between machines

- **Export backup** downloads a `.json` (JavaScript Object Notation) file containing all your blocks.
- **Import backup** loads one of these files. Blocks are merged with your current plan: matching blocks are updated and new ones are added. Nothing else is deleted.
- To use the planner on another machine or browser, export on one and import on the other.

Clearing your browser's history or site data will delete your plan, so export a backup now and then.

## Technical notes

- **Data storage:** plans are kept in the browser's local storage under the key `timebox.v1`. Nothing leaves the device.
- **External requests:** none. The logo is embedded in the file, and the logo link to [greatatcyber.uk](https://greatatcyber.uk) opens in a new tab without sending any planner data.
- **Security:** task names are always displayed as plain text, never run as code, and imported backups are checked for the expected structure before they are used. This has not been formally tested; see the warning at the top.
- **Calendar file:** follows the iCalendar standard (RFC 5545, Request for Comments 5545). Times are written as local "floating" times, so events appear at the same clock time in your calendar's time zone.
- **Appearance:** light theme only, styled to match the Great@Cyber Cyber Essentials self-assessment tool.

## Files

| File | Purpose |
|---|---|
| `timeboxplanner.html` | The complete app. |
| `README.md` | This guide. |
