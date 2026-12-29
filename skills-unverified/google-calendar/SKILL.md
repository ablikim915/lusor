---
name: google-calendar
description: Use Google Calendar on Android to find events, inspect weekly occurrences, preview time zone or location edits, discard and verify changes, or find a 60-minute slot next workweek.
keywords: [calendar, availability, meeting, scheduling, search, recurrence, time zone, location]
platform: android
app_package: com.google.android.calendar
author: towtu
---

# Google Calendar

Open Google Calendar, then open `Show Calendar List and Settings drawer` to choose `Schedule view`, `Day view`, `Week view`, or `Month view`. Month cells report dates and item counts, not busy intervals. On one tested occupied date, tapping its month cell showed a dated header and event descriptions with titles and time ranges. Normalize spacing when reading times and discard account suffixes. Do not disclose private event details. Do not assume this view establishes complete coverage.

Tapping an empty date can open an editor with `Add title`, `Cancel`, and `Save`. Cancel only a blank editor you just opened by mistake, then verify the prior date count. Do not cancel or alter an existing draft. Stop at sign-in and do not enter credentials or bypass account controls.

## Control and privacy

Read the current screen. Match one intended control by its role and label. Use its current ref and sequence, or a unique live selector. Refresh after transitions and overlays. A label may come from an accessibility description rather than text. If a text match fails, inspect again and use the button ref. An old ref can now mean something else. On stale refs during safe navigation, inspect and resolve once. Never retry Save. If a previous screen persists, wait and read again before repeating a tap. Stop on ambiguity.

Use only the requested calendar. Stop for explicit approval before changing account visibility, granting permissions, saving, sending, deleting, inviting, or changing recurrence scope. Do not include account identifiers or unrelated entries in reports. A skip option in phone number discovery need not skip sign-in.

## Find an event or a specific occurrence

* From the calendar toolbar tap Search. Check the focused search field, enter the title and press Enter. Read the full snapshot. Associate each result with its preceding date heading. Match calendar, time and location before opening. Verify notes in details. Repeated titles and locations can belong to different dates.
* If results are empty, recheck the submitted query after loading. Verify the intended source in the drawer. If missing, inspect Settings, Manage accounts, Non-Google accounts. A local source can be present on the device but off here. Ask before enabling the exact trusted source. Check the drawer and known dates again. Never infer free time from an empty search.
* For a known nearby date, prefer Month view. Swipe left for the next month and verify the date range, including the year near January. Ignore duplicate spillover dates. Open an occupied date and inspect its dated day rows. Check the event title, source and interval, then open details. Confirm the recurrence rule and requested occurrence date, not just its ordinal in search results. Account for exceptions.
* If tapping an empty cell opens a blank creation sheet, use its Cancel button. Back may only hide the keyboard. Recheck the current view after closing details. Back from Day can return to Month. Jump to Today resets the displayed range.

## Preview edits without committing

Confirm the target in details before Edit. In the sheet, read the foreground title, dates and repeat row. A background label starting with New event can appear even when editing. Never infer the target from that label.

* For a time zone change, tap the current zone, enter a city and match both the region and zone in the result. Read the local date and time fields again. They can retain wall time while the underlying summary uses device time. In the clock, select the minute header when the hour is correct. Check AM or PM and select the desired minute. Use the clock's OK only to close that picker. Verify both dates and both times in the sheet. Moving the start may move the end across midnight automatically.
* For a location preview, open the current location. Dismiss an unexpected location request with Back without granting access. Confirm focus, clear the existing query, type the intended label and press Enter for literal text. Verify the draft instead of accepting a suggested business. If a scope prompt appears, stop before choosing. If none appears, do not press Save to discover it. A draft alone cannot prove a single occurrence would be changed.
* For an explicitly disposable preview, tap Cancel, check the discard prompt, then Discard only your changes. Reserve steps to find the original again. If back in Month, reopen the occupied date and verify the original time or location in the dated event row. If unclear, reopen details. Do not treat dismissal as proof.

## Meeting availability

For a requested meeting, use the device's local time zone. Establish complete availability across all relevant calendars and expanded recurring occurrences for each day examined, including busy intervals within 30 minutes of its boundaries. A sync-off banner or local-only view cannot establish remote availability. A disappearing banner does not establish that sync was restored. If coverage is incomplete or uncertain, stop and explain what is missing. A strictly local fixture exercise is permitted only with explicit authorization and must be labeled local-only. Treat explicitly free events as free. Include busy intervals crossing day boundaries and merge overlaps.

Scan Monday through Friday chronologically. Reuse a current snapshot where safe. The earliest fully covered day with a qualifying slot suffices once all earlier days are excluded. Find the earliest 60-minute interval within 09:00 to 17:00, excluding 12:00 to 13:00 and the 30 minutes before and after each busy interval. Report that no slot exists only after all five days have complete coverage. Show the proposed title, calendar, local date and time and obtain explicit approval before creating anything. Do not invite people or alter sync settings without separate authorization.

After approval, reread the same covered scope and its boundary intervals and check for an existing matching event. If availability changed, a duplicate exists, coverage is incomplete, or the result is ambiguous, stop and ask for a new decision. Use Android ACTION_INSERT to prefill the approved draft. Inspect its title, date, time, time zone and calendar before saving. Confirm `Does not repeat` and no guests. Stop if any field differs from the approved details. Save at most once. After a save, reread and verify the title, date, time and calendar, and confirm the matching event appears exactly once. If the save outcome is uncertain, inspect before any further action. Never blindly save again.
