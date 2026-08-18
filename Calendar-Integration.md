# Calendar Integration

## Agenda

The Calendar route loads the authenticated user's tasks, excludes completed items from the active agenda, and sorts remaining tasks by deadline. Each entry shows its date, time, progress, type, overdue state, and calendar actions.

## Event timing

A task deadline is used as the event end time. The start time is calculated from the task's estimated hours, constrained to a practical range. If no estimate is present, the event defaults to one hour.

Task deadlines are stored as ISO timestamps. Date/time inputs are interpreted in the user's local timezone and converted to ISO form before submission.

## Phone and ICS export

The client generates an RFC-style iCalendar document containing:

- Stable task-derived UID
- Creation timestamp
- UTC start and end values
- Escaped title and description
- Task metadata
- A 30-minute display reminder

On compatible mobile browsers, the app uses the Web Share API to offer the `.ics` file to installed apps. If file sharing is unsupported, it downloads the file, which mobile operating systems can open with a calendar application.

The Calendar page can also export the entire active agenda as one `.ics` file.

## Google Calendar

Google export opens the Google Calendar template endpoint with URL-encoded title, UTC date range, and task details. The user reviews and saves the event in Google Calendar.

## Microsoft Outlook

Outlook export opens the Outlook calendar compose deep link with ISO start/end timestamps, subject, and body. The user reviews and saves the event in Outlook.

## Privacy

Calendar files and provider URLs are generated in the browser. The application does not send calendar credentials to the backend and does not request direct write access to a user's Google or Microsoft account.
