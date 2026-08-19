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

## Google Calendar (default)

Google Calendar is the first/default manual action. It opens the Google Calendar template endpoint with URL-encoded title, UTC date range, and task details so the user can review and save one event.

Google-linked users can separately opt into automatic synchronization from Account Settings. This explicit consent requests only Calendar event access and is not added to normal Google sign-in. Automatic updates use an encrypted server-side refresh credential, DynamoDB task streams, deterministic owned event IDs, and scheduled reconciliation. See [Google Calendar Synchronization](Google-Calendar-Synchronization).

## Microsoft Outlook

Outlook export opens the Outlook calendar compose deep link with ISO start/end timestamps, subject, and body. The user reviews and saves the event in Outlook.

## Privacy

Manual ICS, Google template, and Outlook links are generated in the browser and require no provider credential. Automatic Google Calendar access is optional and separate: refresh credentials are encrypted in an isolated backend table, access tokens exist only in Lambda memory, and APIs return safe status only. The worker verifies private ownership markers before modifying or deleting an event and never touches unrelated Calendar entries.
