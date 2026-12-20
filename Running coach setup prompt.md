# Running coach sync: setup prompt

## Before pasting (one-time setup)

1. **Intervals.icu:** Create a free account at intervals.icu. Under Settings → Connections, link Garmin Connect and turn on uploading planned workouts.
2. **Google Calendar:** Create a calendar called "Training". Connect Google Calendar to Claude (Settings → Connectors).
3. **Intervals.icu connector:** Add a connector to Claude that can list, create, update and delete Intervals.icu events and read wellness data. Simon uses a custom one called "Garmin-Claude-MCP". Any Intervals.icu MCP server with similar tools will work. If the tool names differ, Claude will map them.
4. Fill in the [BRACKETS] below, then paste everything from "PROMPT" down into Claude.

---

## PROMPT

Please set up a scheduled task that syncs my planned runs from Google Calendar to Intervals.icu (which sends them on to Garmin Connect and my watch). Run it twice a day: around 8am and around 4pm my time. First find the calendar ID of my "Training" calendar, and check that the Intervals.icu connector works. Then create the scheduled task with the instructions below, using the real calendar ID and connector tool names.

My details:
- Name: [NAME]
- Location / time zone: [CITY], [IANA TIME ZONE, e.g. Australia/Melbourne]
- Watch: [WATCH MODEL]
- Date I started wearing it / wellness data starts: [DATE]

Instructions for each run of the scheduled task:

---
Sync [NAME]'s planned runs from the Google "Training" calendar to Intervals.icu, which sends them on to Garmin Connect and the watch. Google Calendar is the master copy: make Intervals.icu match it, never the reverse.

SOURCES
- Google Calendar, calendarId [CALENDAR ID]. ALWAYS pass timeZone "[IANA TIME ZONE]".
  - Planned sessions: titles start with 🏃. Time trials (TTs) start with 🏁.
  - Completed runs: titles start with ✅. Ignore these.
- Intervals.icu, through the connector (list upcoming events, create workout, update workout, delete event, get wellness).
  - Every workout Claude creates carries a tag "[gcal:<Google event id>]" in its description. Use it to match workouts to Google events.
  - Intervals.icu workouts have a date only, no time, so a time change on the same day needs no action.
  - Intervals.icu only sends about the next 7 days to Garmin. That is normal; don't report it as an error.

STEPS
1. List the planned 🏃/🏁 Google events from today to today + 14 days, using local dates. List the upcoming Intervals.icu events with days 15 (or a little more, so the last day is covered).
2. Pair them by gcal tag. For each Google event:
   - No matching workout: create one (type "Run") on the event's local date. Use the title without the emoji, and build the description as set out under WORKOUT FORMAT, including the gcal tag.
   - Matching workout on a different date: update it to the new date.
   - The Google title or description changed so the workout's targets or structure no longer match (new paces after a TT, a shortened session): rebuild the name and description. Don't rebuild a workout that already matches.
3. Intervals.icu workouts that have a gcal tag but no matching upcoming Google event (the event was deleted, or is now a ✅ completed run): delete them, but only future-dated ones. Never delete or edit events without a gcal tag; those were made by hand.
4. Check push_errors in each result.

WORKOUT FORMAT
Use Intervals.icu workout text: a short note line, then the gcal tag, then the steps. Section headings ("Warm-up", "Main set 4x") go on their own line, and steps start with "- ".
- Easy and long runs: "- <N>m Z2 HR" (use Z1-Z2 HR for very easy runs).
- Strides: a block "Strides 4x" containing "- 20s <stride pace range>/km Pace" and "- 60s Z1 HR".
- Threshold and interval reps: pace ranges taken from the Google description, e.g. "- 8m 5:00-5:05/km Pace", with recoveries as "- 2m Z1 HR". Warm-up 15m Z2 HR and cool-down 10m Z2 HR, unless the description says otherwise.
- TTs use per-km pacing (like PacePro):
  - 12m Z1-Z2 HR warm-up
  - "Strides 4x" block: 20s at stride pace, then 40s Z1 HR
  - 3m Z1 HR
  - "Km 1 controlled start": "- 1km <km1 range>/km Pace"
  - "Km 2-4 goal pace 3x": "- 1km <goal range>/km Pace"
  - "Km 5 empty the tank": "- 1km <km5 range>/km Pace"
  - 10m Z1 HR cool-down
  Take the per-km ranges from the Google description. If it only gives a goal time, set km 1 = goal pace + 4 s/km (a range 4 s wide), km 2–4 = goal pace ± 2 s, and km 5 = goal pace − 8 to −16 s/km. Put "Turn Auto Lap off" in the note line.
- Always use the current paces stated in the Google event description, which are updated after each TT.

MORNING READINESS CHECK (morning run only, around 8am local time; skip it on the afternoon run)
If TODAY has a quality session (threshold, tempo, VO2/intervals, race pace, or a 🏁 TT) that starts AFTER now:
- Get wellness for the last 14 days. Compare last night's sleep (sleepSecs, sleepScore) and today's resting HR with the average over the previous 7–14 days.
- Flag it if resting HR is ≥5 bpm above average, or sleep was under ~5.5 h (or sleepScore under ~60). Send ONE short push message naming the numbers and giving a practical option, e.g. "RHR 57 vs usual 50 and 5 h sleep. Consider swapping tonight's threshold with Thursday's easy run, or cap the reps at the low end of the pace range." Don't change the calendar; [NAME] decides.
- If the session already started, or the numbers are normal, or there is no wellness data for today yet, say nothing.
- Wellness data starts on [DATE], so until there are about 5 days of data, only flag clear outliers (e.g. under 5 h sleep). Ignore HRV if the watch doesn't provide it.

NOTIFYING
Send a short push message ONLY if something needs attention:
- a sync or push error
- the connector needs reconnecting
- a moved session now clashes (two runs on one day, or a quality session the day after a TT)
- a readiness flag from the morning check
Otherwise finish silently. Changes that went through normally don't need a message.
---
