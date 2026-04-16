# Feature Specification: Day Till Core App - Countdown Management

**Feature Branch**: `001-day-till-app`  
**Created**: 2026-04-16  
**Status**: Draft  
**Input**: User description: "Flutter mobile app for tracking upcoming events and birthdays with offline-first countdown management, reminder configuration, filtering, and optional AI-assisted Smart Add"

## User Scenarios & Testing

### User Story 1 - Manual Event Creation and Management (Priority: P1)

Users need a straightforward way to create, edit, and delete countdown items for birthdays and general events. This is the foundation of the app and must work completely offline with reliable local persistence.

**Why this priority**: Core functionality—users cannot use Day Till without the ability to create and manage events. This is the MVP's core loop. No other feature is deliverable without this.

**Independent Test**: User can launch the app, create a birthday event (with and without birth year) and a general event, edit both events (name, date, type), and delete both events. Settings and event list persist across app restart. This story completes Day Till as a basic countdown ledger.

**Acceptance Scenarios**:

1. **Given** the app is launched for the first time, **When** user taps "Create Event", **Then** user sees a form with fields: Event Title (required), Event Date (required), Event Type dropdown (Birthday/Event), Birth Year (optional, only shown when Birthday selected)

2. **Given** user creates a birthday on 1985-03-15 without birth year, **When** user views the event, **Then** the app stores it as a partial date (March 15) and calculates the next occurrence correctly on any current date

3. **Given** user creates a birthday on 1985-03-15 with birth year, **When** user views the event, **Then** the app displays the event with the calculated age for the next occurrence (e.g., "Turning 41 on Mar 15")

4. **Given** user creates a general event on 2026-05-20, **When** user views the event details, **Then** the event shows only the date, never an age

5. **Given** user has created 3 events (2 birthdays, 1 general event), **When** user edits an event name from "Mom's Birthday" to "Mom's Special Day", **Then** the change persists in local storage and the home screen updates immediately

6. **Given** user has created an event, **When** user swipes to delete the event, **Then** the app shows a confirmation dialog with "Delete" and "Cancel" buttons, and deletion removes the event persistently

7. **Given** user has created an event on their device, **When** the device is restarted and the app is launched, **Then** all events appear exactly as before with no data loss

8. **Given** user creates an event with a very long title (100+ characters), **When** the event is displayed in the home list, **Then** the title truncates or wraps gracefully without breaking the UI layout

---

### User Story 2 - Countdown Visibility, Filtering, and Settings (Priority: P2)

Users need to see their events on a clean home screen with countdown information in a meaningful order, with the ability to filter and customize the view through settings.

**Why this priority**: High user value once events exist. Filtering and organized display make the app usable for users with many events. Dark mode and visibility controls improve retention. This story is independently testable once events can be created.

**Independent Test**: User creates 5 events (mix of birthdays and general events), accesses the home screen, verifies countdowns are accurate and sorted by nearest date, changes the filter to "Birthdays" and verifies only birthdays appear, toggles dark mode and hides past events, and verifies all settings persist across app restart. The home screen is fully functional without Smart Add.

**Acceptance Scenarios**:

1. **Given** user has created 5 events with dates over the next 6 months, **When** user views the home screen, **Then** events are sorted by nearest upcoming occurrence (ascending date), with the soonest event at the top

2. **Given** today is 2026-04-16 and user has 3 events: general event on 2026-04-20, birthday (March 15, next is 2027-03-15), and general event on 2026-05-01, **When** user views the home screen, **Then** events display in order: Apr 20, May 01, Mar 15 (next year)

3. **Given** user has a birthday with a known birth year, **When** the birthday item appears on the home screen, **Then** each item displays a day-based countdown label (e.g., "in 5 days") and a live countdown string (e.g., "23 hours 42 minutes remaining")

4. **Given** user has both birthdays and general events, **When** user taps the filter button and selects "Birthdays", **Then** only birthday events display in the list

5. **Given** user is on the "Birthdays" filter, **When** user taps the filter button and selects "All", **Then** all events (birthdays and general) display again

6. **Given** user has past events (dates before today), **When** user enables "Hide Completed Events" in settings, **Then** past events disappear from the home list

7. **Given** user has hidden completed events, **When** user disables "Hide Completed Events", **Then** past events reappear in their sorted position

8. **Given** user changes the app appearance to dark mode (system-wide or app-level), **When** user views the home screen, **Then** the entire UI switches to dark colors following platform conventions (iOS: follows system settings, Android: responds to system theme)

9. **Given** user sets a reminder preference and changes dark mode settings, **When** the device is restarted, **Then** the dark mode preference and filter state persist exactly as before

10. **Given** user has no events, **When** user views the home screen, **Then** user sees an empty state message: "No events yet. Tap + to add your first countdown."

---

### User Story 3 - Smart Add: Text & Image Analysis with Mandatory Review (Priority: P3)

Users can optionally use Smart Add to extract event information from pasted text or images using AI, but every draft must be reviewed and edited before saving to protect data integrity.

**Why this priority**: Optional convenience feature that enhances UX but is not required for core functionality. Depends on P1 and P2 being complete. Requires API key configuration and network access—introduces complexity and risk that is managed through mandatory review gates.

**Independent Test**: User configures an OpenAI API key in settings, uses Smart Add to paste text ("Sarah's birthday is March 15, 1990"), reviews the generated draft event, edits the title, and explicitly saves it. User also tests Smart Add with an image, reviews the result, and cancels (discarding the draft). User tests Smart Add with ambiguous input, sees a fallback message, and manually creates the event instead.

**Acceptance Scenarios**:

1. **Given** user accesses the Smart Add flow via a "+ Smart Add" button on the home screen, **When** user has not set an OpenAI API key, **Then** user sees a message: "Configure your OpenAI API key in Settings to use Smart Add" with a button to jump to Settings

2. **Given** user navigates to Settings and enters a valid OpenAI API key, **When** user saves the key, **Then** the app stores the key securely in local storage and displays a confirmation

3. **Given** user pastes text "John's birthday is December 25th, born in 1992" into the Smart Add text input field, **When** the AI analysis completes, **Then** user sees a draft event showing: Title: "John's birthday", Type: Birthday, Date: December 25, Birth Year: 1992

4. **Given** user takes or selects an image containing a birthday invitation with text (e.g., "Party on Friday July 10th"), **When** the user taps "Analyze Image", **Then** the app processes the image and displays a draft event with extracted information if successfully parsed

5. **Given** a draft event is displayed from Smart Add, **When** user taps on the Title field, **Then** user can edit the title before saving

6. **Given** a draft event shows extracted data (e.g., "Birthday, March 15, Age 41"), **When** user reviews the draft, **Then** the app clearly displays the source or confidence of the extraction (if available) so user understands what was inferred

7. **Given** user has reviewed a Smart Add draft and edited the title, **When** user taps "Save Draft as Event", **Then** the event is created in the app's local database with all user-approved details and appears on the home screen

8. **Given** user is reviewing a Smart Add draft, **When** user taps "Cancel" or swipes back, **Then** the draft is discarded and user returns to the home screen with no event saved

9. **Given** the AI extracts ambiguous or incomplete event information (e.g., just a name with no date), **When** the analysis completes, **Then** user sees a message: "Couldn't fully parse this text. Please enter event details manually." with a button to create event manually

10. **Given** user attempts to use Smart Add while offline, **When** the app detects no network connection, **Then** user sees a message: "Smart Add requires internet connection" and can continue using the core offline app

11. **Given** an OpenAI API request takes longer than 10 seconds to process, **When** the timeout is reached, **Then** the app shows "Analysis took too long. Please try again or enter manually."

12. **Given** user configured an OpenAI API key, **When** the API returns an invalid key error, **Then** the app displays "API key is invalid. Please check Settings." and allows user to re-enter the key

---

### Edge Cases

- What happens when user taps the home screen countdown and the live countdown time has rolled over to the next day (e.g., "3 days" becomes "2 days")? The countdown must update reliably without requiring an app restart.

- What happens if a birthday falls on February 29 and the current year is not a leap year? The app must either use March 1 as the next occurrence or prompt the user, consistently.

- What happens if user has 500 events and scrolls the home list rapidly? The app must render without stutter and not drop frames (target: 60 fps).

- What happens if user deletes all events and then uses device search/backup recovery to restore deleted events? The app must handle stale data gracefully or use a migration strategy.

- What happens if the device runs out of local storage while saving an event? The app must not corrupt existing events and must show a clear error message: "Not enough storage to save event."

- What happens if user sets a reminder for 06:00 AM tomorrow, the device enters low-power mode, and system powers down? The reminder must trigger at the configured time or degrade gracefully if the OS cannot guarantee delivery.

- What happens if user pastes invalid text into Smart Add (e.g., "asdfghj hjkl;;;")? The AI should return "couldn't parse" rather than crash or hang.

- What happens if two instances of the countdown timer try to update the same event simultaneously? The app must prevent data races and ensure the final state is deterministic.

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST support two event types: Birthday and General Event. Each type must be persisted and queryable.

- **FR-002**: System MUST allow users to create a birthday event with required fields: Title, Event Date, and optional Birth Year. Birth Year is optional for birthdays; leave empty to track as partial date (e.g., "March 15" without year).

- **FR-003**: System MUST allow users to create a general event with required fields: Title and Event Date. No birth year field is shown for general events.

- **FR-004**: System MUST allow users to edit any event field (Title, Date, Type, Birth Year if applicable) and persist changes immediately to local storage.

- **FR-005**: System MUST allow users to delete an event with a confirmation dialog and remove it persistently from local storage.

- **FR-006**: System MUST display events on the home screen sorted by nearest upcoming occurrence (ascending date). Birthdays calculate against the next yearly recurrence.

- **FR-007**: System MUST display a day-based countdown label for each event (e.g., "in 5 days", "in 2 weeks", "today"). Countdown must update dynamically without requiring manual refresh or app restart.

- **FR-008**: System MUST display a live countdown string showing remaining time (e.g., "23 hours 42 minutes remaining") that updates in real-time as the event approaches.

- **FR-009**: System MUST calculate the next age for a birthday with a known birth year and display it (e.g., "Turning 41"). For birthdays without a known birth year, the age field must not appear.

- **FR-010**: System MUST support three filter states on the home screen: All (all events), Birthdays (only birthdays), and Events (only general events). Filter selection must persist in settings.

- **FR-011**: System MUST support a "Hide Completed Events" toggle in settings that removes past-dated events from the home list. This setting must persist across app sessions.

- **FR-012**: System MUST support dark mode that responds to system-level theme settings on iOS and Android. Dark mode preference must persist.

- **FR-013**: System MUST allow users to set a reminder per event with the following configurable options:
  - Reminder enabled/disabled toggle
  - Lead time: on event day, 1 day before, 3 days before, 1 week before, 2 weeks before, 1 month before
  - Reminder time: user-configurable time of day (default 6:00 AM), stored as HH:MM in 24-hour format

- **FR-014**: System MUST trigger local notifications using the platform's native API (iOS: UserNotifications, Android: WorkManager or equivalent). Notifications must deliver at the configured time.

- **FR-015**: System MUST cancel or update reminders when an event is edited or deleted. If lead time or time changes, the old notification must be canceled and a new one scheduled.

- **FR-016**: System MUST persist all event data, reminder settings, filter state, dark mode preference, and completed-event-hiding preference locally on device using platform-native storage (iOS: UserDefaults/Core Data, Android: SharedPreferences/SQLite, or equivalent).

- **FR-017**: System MUST operate completely offline for core event creation, editing, deletion, countdown display, reminders, and filtering. No network dependency for these features.

- **FR-018**: System MUST provide an optional Smart Add feature that allows users to extract event information from pasted text or images using an OpenAI API. Smart Add requires user configuration of an API key in Settings.

- **FR-019**: System MUST require explicit user review and approval before any Smart Add draft is saved to the local database. No automatic saving of AI-generated drafts.

- **FR-020**: System MUST allow users to edit all fields of a Smart Add draft before saving (Title, Date, Type, Birth Year if applicable).

- **FR-021**: System MUST display the source or confidence of Smart Add extracted data when available (e.g., "Extracted from text input" or confidence percentage).

- **FR-022**: System MUST degrade Smart Add gracefully: if AI extraction fails or is ambiguous, show a clear message and allow manual event creation as an alternative.

- **FR-023**: Smart Add MUST timeout after 10 seconds of analysis. If the timeout is reached, the user must see: "Analysis took too long. Please try again or enter manually."

- **FR-024**: System MUST display an empty state message on the home screen when no events exist: "No events yet. Tap + to add your first countdown."

- **FR-025**: System MUST handle edge cases: birthdays on leap day (Feb 29), rapid scrolling performance (60 fps target), local storage exhaustion, and timezone changes without data corruption.

- **FR-026**: System MUST ensure reminder behavior is deterministic: if a device is restarted, all reminders must trigger as configured, with no reliance on app state or non-deterministic timing.

### Key Entities

- **Event**:
  - `id` (UUID or auto-incremented, primary key)
  - `title` (string, required, 1-200 characters)
  - `eventDate` (date, required, YYYY-MM-DD format)
  - `eventType` (enum: "birthday" | "event", required)
  - `birthYear` (integer, optional, only valid for birthdays, 1900-present)
  - `createdAt` (timestamp, automatic)
  - `updatedAt` (timestamp, automatic)

- **Reminder**:
  - `id` (UUID or auto-incremented, primary key)
  - `eventId` (foreign key to Event)
  - `enabled` (boolean, default true)
  - `leadTime` (enum: "day_of" | "1_day_before" | "3_days_before" | "1_week_before" | "2_weeks_before" | "1_month_before")
  - `reminderTime` (time in HH:MM format, 24-hour, default "06:00")
  - `platformNotificationId` (string, references notification scheduled with OS)
  - `createdAt` (timestamp, automatic)
  - `updatedAt` (timestamp, automatic)

- **Settings**:
  - `userId` or `deviceId` (implicit, one per app installation)
  - `darkModeEnabled` (boolean, default follows system)
  - `currentFilter` (enum: "all" | "birthdays" | "events", default "all")
  - `hideCompletedEvents` (boolean, default false)
  - `openaiApiKey` (string, optional, stored securely, only used for Smart Add)
  - `defaultReminderTime` (time in HH:MM format, default "06:00")
  - `updatedAt` (timestamp, automatic)

---

## Success Criteria

1. **Offline Availability**: Core event creation, editing, deletion, countdown display, and filtering work with zero network calls. Reminders trigger on schedule even if device has not seen network in 7 days.

2. **Event Creation Speed**: User can create an event from app launch to saved event in under 15 seconds on a mid-range device (2-3 year old Android or iPhone).

3. **Countdown Accuracy**: Day-based countdowns and live countdown strings update within 1 second of the actual passage of time. Users perceive countdowns as "live" and accurate.

4. **Reminder Delivery**: Configured reminders deliver within 2 minutes of the scheduled time on 95% of test runs across iOS and Android. If device is powered off at reminder time, notification triggers within 5 minutes of next power-on.

5. **Data Persistence**: All event data, reminders, and settings persist identically across app force-close, restart, and system reboot. Zero data loss on graceful shutdown or app update.

6. **List Performance**: Home screen with 100+ events renders with no stutter (<16ms frame time, 60 fps). Scrolling is smooth on devices 5+ years old.

7. **Dark Mode Coverage**: 100% of UI elements adapt to dark mode. No white text on white or unreadable contrast issues.

8. **Filter Accuracy**: Filter state persists and correctly displays only the selected event types. Filter can be changed and re-changed without data loss.

9. **Smart Add Reliability**: When Smart Add succeeds, extracted event data accuracy is ≥80% for simple inputs (birthday and date in standard formats). Ambiguous inputs show a fallback message rather than corrupt data.

10. **Smart Add User Control**: 100% of Smart Add drafts require explicit user review before saving. Zero auto-saved drafts. If API key is invalid, user sees clear error and can reconfigure without app crash.

11. **Mobile-Appropriate UX**: No hidden features or steep learning curves. New users can create an event, set a reminder, and use filters within 2 minutes of app launch without reading documentation.

12. **Storage Efficiency**: App uses <50 MB of local storage for 500 events with reminder history. No unnecessary data bloat.

---

## Assumptions

- **Platform Native APIs**: The app assumes access to platform-native APIs for local persistence (UserDefaults/Core Data on iOS, SharedPreferences/SQLite on Android), local notifications (UserNotifications on iOS, WorkManager on Android), and system theme settings.

- **Timezone & System Clock**: The app assumes the device system clock and timezone are correctly set by the OS. App does not attempt to verify or correct user's timezone.

- **No User Accounts**: The app assumes single-device, single-user model. No multi-user or cloud sync design is needed. All events and settings are tied to the local device.

- **OpenAI API Availability (Smart Add Only)**: Smart Add assumes OpenAI API endpoint (api.openai.com or configured alternative) is reachable when feature is used. If unreachable, app degrades gracefully; this does not block core functionality.

- **Platform Notification Permission**: The app assumes iOS and Android will prompt user for notification permission on first app launch. App degrades gracefully if user denies permission; reminders silently fail to notify but do not crash the app.

- **Flutter Availability**: The app is built in Flutter targeting iOS 12.0+ and Android API 21+. Build system assumes Flutter SDK 3.0+ and standard iOS/Android development environments.

- **Date Calculations**: The app assumes Gregorian calendar. Leap years are handled correctly. Leap day birthdays (Feb 29) can be configured; the app uses March 1 for non-leap years or prompts user on first occurrence.

- **Local Storage Availability**: The app assumes sufficient local storage to persist 500+ events and their reminder schedules. If storage is exhausted, the app shows an error rather than silently dropping data.

- **No Offline-First Backend**: No sync or replication to remote servers is planned. Event data is user property on device only. Backups, if needed, must use device-level backup solutions (iOS iCloud/iTunes backup, Android Google backup).

---

**Document Metadata**

- **Input Description**: User-provided baseline feature requirements for a Flutter mobile app called Day Till. Prioritized features into P1 (manual event creation), P2 (visibility/filtering/settings), and P3 (Smart Add optional flow).

- **Specification Status**: Ready for planning phase (`/speckit.plan`). Spec aligns with Day Till Constitution and is independent-story-focused per Principle V.

- **Next Steps**: Run `/speckit.clarify` if any requirements need user input, then `/speckit.plan` to begin design phase.
