---
description: "Actionable task list for Day Till Core App implementation"
---

# Tasks: Day Till Core App - Countdown Management

**Input**: Design documents from `specs/001-day-till-app/`  
**Prerequisites**: plan.md (required), spec.md (required for user stories)

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story. Each phase represents a complete, independently deliverable increment.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

---

## Phase 1: Setup (Shared Infrastructure & Project Initialization)

**Purpose**: Project initialization, dependency setup, and shared infrastructure

- [ ] T001 Initialize Flutter project structure with pubspec.yaml configuration in `pubspec.yaml` (dependencies: riverpod, hive, flutter_local_notifications, http, image_picker, file_selector, intl)

- [ ] T002 [P] Create project root files: `analysis_options.yaml` (linting, null safety strict), `.gitignore`, `README.md` (setup instructions)

- [ ] T003 [P] Create app entry configuration in `lib/main.dart` with Flutter app initialization

- [ ] T004 [P] Create root app widget in `lib/app.dart` with route configuration and theme provider injection

- [ ] T005 [P] Create theme directory structure and configure light theme in `lib/theme/light_theme.dart` (colors, text styles, component themes)

- [ ] T006 [P] Create dark theme in `lib/theme/dark_theme.dart` with equivalent dark-mode colors and styles

- [ ] T007 [P] Create theme provider in `lib/theme/theme_provider.dart` using Riverpod to manage dark mode state

- [ ] T008 Create Hive initialization service in `lib/core/hive/hive_service.dart` (box initialization for events, reminders, settings; adapter registration)

- [ ] T009 [P] Create Riverpod provider for Hive boxes in `lib/core/providers/hive_provider.dart` (lazy initialization, dependency injection)

- [ ] T010 [P] Create system clock provider in `lib/core/providers/system_clock_provider.dart` (for deterministic testing via mocking)

- [ ] T011 [P] Create mocks folder structure in `test/mocks/` with mock Hive, notifications, HTTP client, and system clock

- [ ] T012 Configure Flutter local notifications in `lib/core/notifications/local_notification_service.dart` (platform-specific initialization for iOS + Android)

---

## Phase 2: Foundational (Core Domain Models & Repository Contracts)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T013 Create event type enum in `lib/features/events/domain/entities/event_type.dart` (Birthday, Event)

- [ ] T014 [P] Create event entity in `lib/features/events/domain/entities/event.dart` (id, title, eventDate, eventType, birthYear, createdAt, updatedAt; equality, immutability)

- [ ] T015 [P] Create reminder option enum in `lib/features/events/domain/entities/reminder_option.dart` (day_of, 1_day_before, 3_days_before, 1_week_before, 2_weeks_before, 1_month_before)

- [ ] T016 [P] Create reminder entity in `lib/features/events/domain/entities/reminder.dart` (id, eventId, enabled, leadTime, reminderTime HH:MM, platformNotificationId)

- [ ] T017 [P] Create settings entity in `lib/features/events/domain/entities/settings.dart` (darkModeEnabled, currentFilter: all|birthdays|events, hideCompletedEvents, openaiApiKey, defaultReminderTime)

- [ ] T018 [P] Create countdown state entity in `lib/features/events/domain/entities/countdown_state.dart` (immutable: event, nextOccurrence, daysRemaining, ageAtOccurrence, countdownLabel, countdownString)

- [ ] T019 Create event repository contract in `lib/features/events/domain/repositories/event_repository.dart` (abstract: create, read, update, delete, getAll operations)

- [ ] T020 [P] Create reminder repository contract in `lib/features/events/domain/repositories/reminder_repository.dart` (abstract: CRUD operations per event)

- [ ] T021 [P] Create settings repository contract in `lib/features/events/domain/repositories/settings_repository.dart` (abstract: get, set, update individual settings)

- [ ] T022 Create countdown service in `lib/features/events/domain/services/countdown_service.dart` (next occurrence calculation for birthdays with/without year, general events; age calculation; days remaining; countdown label + string formatting; pure datetime logic, no randomness)

- [ ] T023 [P] Create event model (Hive-serializable) in `lib/features/events/data/models/event_model.dart` with `@HiveType()` decorator and field adapters

- [ ] T024 [P] Create reminder model (Hive-serializable) in `lib/features/events/data/models/reminder_model.dart`

- [ ] T025 [P] Create settings model (Hive-serializable) in `lib/features/events/data/models/settings_model.dart`

- [ ] T026 Create Hive event repository implementation in `lib/features/events/data/repositories/event_repository_hive.dart` (implements EventRepository; uses Hive boxes for persistence)

- [ ] T027 [P] Create Hive reminder repository implementation in `lib/features/events/data/repositories/reminder_repository_hive.dart`

- [ ] T028 [P] Create Hive settings repository implementation in `lib/features/events/data/repositories/settings_repository_hive.dart`

- [ ] T029 Create unit tests for countdown service in `test/features/events/domain/services/countdown_service_test.dart` (test next occurrence, age, days remaining, edge cases: leap day, partial dates, past events)

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Manual Event Creation and Management (Priority: P1) 🎯 MVP

**Goal**: Users can create, edit, and delete countdown items (birthdays with/without birth year, general events) with full offline persistence and local reminder configuration.

**Independent Test**: User can launch the app, create a birthday (with and without birth year) and a general event, edit both events, delete both, and verify all changes persist across app restart. Reminders can be configured per event with lead time and reminder time options.

### Tests for User Story 1 (Validation Layer)

- [ ] T030 Create unit test for event repository persistence in `test/features/events/data/event_repository_hive_test.dart` (test create, read, update, delete operations; verify deterministic persist/retrieve cycles)

- [ ] T031 [P] Create widget test for event form screen in `test/features/events/presentation/widgets/event_form_screen_test.dart` (test form field validation, type dropdown, birth year field visibility)

- [ ] T032 [P] Create widget test for event card in `test/features/events/presentation/widgets/event_card_test.dart` (test countdown label rendering, actions)

### Implementation for User Story 1

- [ ] T033 Create event list provider in `lib/features/events/presentation/providers/event_list_provider.dart` using Riverpod (reactive list of all events, refresh when events change)

- [ ] T034 [P] Create event form provider in `lib/features/events/presentation/providers/event_form_provider.dart` using StateNotifierProvider (form state: title, date, type, birth_year; validation; create/update logic)

- [ ] T035 [P] Create reminder configuration provider in `lib/features/events/presentation/providers/reminder_provider.dart` (CRUD for reminders per event; lead time and time selection)

- [ ] T036 Create event list screen in `lib/features/events/presentation/screens/event_list_screen.dart` (displays all events, edit/delete actions, empty state)

- [ ] T037 [P] Create event form screen in `lib/features/events/presentation/screens/event_form_screen.dart` (create/edit form with title, date picker, type dropdown, birth year field, reminder configuration)

- [ ] T038 [P] Create event card widget in `lib/features/events/presentation/widgets/event_card.dart` (displays event title, type label, date, edit/delete buttons)

- [ ] T039 [P] Create countdown label widget in `lib/features/events/presentation/widgets/countdown_label.dart` (renders "in N days" or "today" or "yesterday")

- [ ] T040 Create event deletion confirmation dialog in `lib/features/events/presentation/widgets/delete_confirmation_dialog.dart` (shows title, delete/cancel buttons, persists deletion)

- [ ] T041 Create integration test for event creation workflow in `test/integration/event_creation_workflow_test.dart` (create birthday with/without birth year, create general event, verify persistence, restart app, verify data intact)

- [ ] T042 [P] Create integration test for event editing workflow in `test/integration/event_editing_workflow_test.dart` (edit event title/date/type, verify changes persist, verify reminders update)

- [ ] T043 [P] Create integration test for event deletion workflow in `test/integration/event_deletion_workflow_test.dart` (delete event with confirmation, verify removal, verify reminders canceled)

- [ ] T044 Create determinism test for event persistence in `test/determinism/event_persistence_determinism_test.dart` (create event with mock clock, force app restart simulation, verify event identical)

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently. App functions as basic countdown ledger with CRUD and reminders.

---

## Phase 4: User Story 2 - Countdown Visibility, Filtering, and Settings (Priority: P2)

**Goal**: Users see their events on the home screen with accurate countdowns, sorted by nearest date; can filter by All/Birthdays/Events; can enable dark mode and hide completed events; all settings persist.

**Independent Test**: User creates 5 events (mix of birthdays and general), views the home screen, verifies sort order and countdown accuracy, changes filter to "Birthdays" and verifies only birthdays appear, toggles dark mode and hides past events, verifies all settings persist across restart. Home screen is fully functional without Smart Add.

### Tests for User Story 2

- [ ] T045 Create unit test for countdown display calculation in `test/features/home/domain/services/countdown_display_service_test.dart` (test next occurrence sorting, countdown label generation, countdown string formatting with units)

- [ ] T046 [P] Create provider test for filtered events in `test/features/home/presentation/providers/filtered_events_provider_test.dart` (test All/Birthdays/Events filter logic)

- [ ] T047 [P] Create provider test for sorted events in `test/features/home/presentation/providers/sorted_events_provider_test.dart` (test sorting by nearest occurrence, birthday next-year fallback)

- [ ] T048 [P] Create widget test for home screen in `test/features/home/presentation/widgets/home_screen_test.dart` (test filter button, event list, empty state, countdown display)

- [ ] T049 [P] Create provider test for settings in `test/features/settings/presentation/providers/settings_provider_test.dart` (test get/set dark mode, filter, hide_completed)

### Implementation for User Story 2

- [ ] T050 Create home screen entry point in `lib/features/home/presentation/screens/home_screen.dart` (main screen: event list, filter dropdown, FAB, empty state)

- [ ] T051 [P] Create filtered events provider in `lib/features/home/presentation/providers/filtered_events_provider.dart` (apply current filter: All/Birthdays/Events)

- [ ] T052 [P] Create sorted events provider in `lib/features/home/presentation/providers/sorted_events_provider.dart` (sort events by nearest occurrence using countdown service)

- [ ] T053 [P] Create countdown display service in `lib/features/home/domain/services/countdown_display_service.dart` (generate countdown label: "in N days", "today", "tomorrow"; countdown string: "HH:MM:SS remaining")

- [ ] T054 Create event list view widget in `lib/features/home/presentation/widgets/event_list_view.dart` (scrollable list of sorted/filtered events using event_card widget)

- [ ] T055 [P] Create empty state widget in `lib/features/home/presentation/widgets/empty_state.dart` (displays "No events yet. Tap + to add your first countdown.")

- [ ] T056 [P] Create filter menu widget in `lib/features/home/presentation/widgets/filter_menu.dart` (dropdown: All/Birthdays/Events; saves selection to settings)

- [ ] T057 [P] Create countdown display widget in `lib/features/home/presentation/widgets/countdown_display.dart` (renders countdown_label + live countdown_timer side-by-side)

- [ ] T058 Create live countdown timer widget in `lib/features/home/presentation/widgets/countdown_timer.dart` (updates countdown string in real-time, updates every 1 second, deterministic)

- [ ] T059 Create FAB button widget in `lib/features/home/presentation/widgets/fab_button.dart` (+ button, navigates to event form screen)

- [ ] T060 Create settings screen in `lib/features/settings/presentation/screens/settings_screen.dart` (dark mode toggle, hide completed toggle, default reminder time selector, Smart Add API key input)

- [ ] T061 [P] Create settings provider in `lib/features/settings/presentation/providers/settings_provider.dart` using Riverpod (get/set settings, persist to repository)

- [ ] T062 [P] Create dark mode toggle widget in `lib/features/settings/presentation/widgets/dark_mode_toggle.dart` (switch, saves to settings, applies theme globally)

- [ ] T063 [P] Create hide completed toggle widget in `lib/features/settings/presentation/widgets/hide_completed_toggle.dart` (switch, saves to settings, filters home list)

- [ ] T064 Create integration test for filtering workflow in `test/integration/filtering_workflow_test.dart` (create mix of birthdays/events, filter All/Birthdays/Events, verify correct events display)

- [ ] T065 [P] Create integration test for countdown accuracy in `test/integration/countdown_accuracy_test.dart` (verify countdown label matches days remaining, verify countdown string updates every 1 second)

- [ ] T066 [P] Create integration test for dark mode workflow in `test/integration/dark_mode_workflow_test.dart` (toggle dark mode, verify UI updates, verify setting persists across restart)

- [ ] T067 [P] Create determinism test for reminder triggering in `test/determinism/reminder_determinism_test.dart` (schedule reminder for time T, mock clock to T, verify notification triggers, mock restart, verify reminder still scheduled)

**Checkpoint**: User Story 2 complete. Home screen fully functional with sorting, filtering, countdown display, dark mode, hide completed events. App is ready for deployment of P1+P2.

---

## Phase 5: User Story 3 - Smart Add: AI-Assisted Draft Generation with Mandatory Review (Priority: P3)

**Goal**: Users can optionally configure an OpenAI API key and use Smart Add to extract event information from pasted text or images. Every draft requires manual review and editing before saving.

**Independent Test**: User sets OpenAI API key in settings, uses Smart Add to paste text ("Sarah's birthday is March 15, 1990"), reviews the generated draft event, edits the title, and explicitly saves it. User also tests Smart Add with an image, reviews, and cancels. User tests with ambiguous input, sees fallback message, and manually creates the event.

### Tests for User Story 3

- [ ] T068 Create unit test for Smart Add service in `test/features/smart_add/data/openai_event_draft_service_test.dart` (mock HTTP client; test successful extraction, failed extraction fallback, timeout handling, invalid API key handling)

- [ ] T069 [P] Create provider test for Smart Add draft in `test/features/smart_add/presentation/providers/smart_add_provider_test.dart` (test draft state management, save/cancel operations, editing)

- [ ] T070 [P] Create widget test for Smart Add input screen in `test/features/smart_add/presentation/widgets/smart_add_input_screen_test.dart` (test text input, image picker integration)

- [ ] T071 [P] Create widget test for Smart Add review screen in `test/features/smart_add/presentation/widgets/smart_add_review_screen_test.dart` (test draft display, edit fields, save/cancel buttons)

### Implementation for User Story 3

- [ ] T072 Create event draft entity in `lib/features/smart_add/domain/entities/event_draft.dart` (non-persisted: title, eventDate, eventType, birthYear, extractionSource, confidence)

- [ ] T073 [P] Create Smart Add service in `lib/features/smart_add/data/openai_event_draft_service.dart` (HTTP calls to OpenAI API; text prompt engineering; image processing; timeout 10 seconds; error handling)

- [ ] T074 [P] Create Smart Add API key validation in `lib/features/smart_add/data/smart_add_config.dart` (validate API key format, test connectivity, handle invalid key gracefully)

- [ ] T075 Create Smart Add provider in `lib/features/smart_add/presentation/providers/smart_add_provider.dart` using Riverpod (draft state, create draft from text, create draft from image, save draft as event, cancel draft)

- [ ] T076 [P] Create Smart Add analysis async provider in `lib/features/smart_add/presentation/providers/smart_add_analysis_provider.dart` (async provider for AI analysis with loading/error/data states)

- [ ] T077 Create Smart Add input screen in `lib/features/smart_add/presentation/screens/smart_add_input_screen.dart` (text input field, image picker button, analyze button, navigation to review screen)

- [ ] T078 [P] Create Smart Add review screen in `lib/features/smart_add/presentation/screens/smart_add_review_screen.dart` (displays draft with full edit capability for title, date, type, birth year; mandatory save/cancel buttons; NEVER auto-save)

- [ ] T079 [P] Create text input field widget in `lib/features/smart_add/presentation/widgets/text_input_field.dart` (pastes text, validates format, triggers analysis)

- [ ] T080 [P] Create image picker button widget in `lib/features/smart_add/presentation/widgets/image_picker_button.dart` (picker from camera/gallery, passes to Smart Add service)

- [ ] T081 [P] Create draft preview widget in `lib/features/smart_add/presentation/widgets/draft_preview.dart` (displays extracted data with confidence, allows inline editing)

- [ ] T082 Create Smart Add API key input widget in `lib/features/settings/presentation/widgets/smart_add_api_key_input.dart` (input field, validation feedback, test connectivity button, save to settings securely)

- [ ] T083 Create integration test for Smart Add text workflow in `test/integration/smart_add_text_workflow_test.dart` (paste text, review draft, edit title, save as event, verify event in list)

- [ ] T084 [P] Create integration test for Smart Add image workflow in `test/integration/smart_add_image_workflow_test.dart` (select image, review draft, verify extraction, cancel without saving, verify draft discarded)

- [ ] T085 [P] Create integration test for Smart Add ambiguous input in `test/integration/smart_add_ambiguous_input_test.dart` (paste malformed text, verify fallback message, allow manual creation)

- [ ] T086 [P] Create integration test for Smart Add offline behavior in `test/integration/smart_add_offline_test.dart` (attempt Smart Add without network, verify graceful error, core app still functional)

**Checkpoint**: User Story 3 complete. Smart Add is fully functional with mandatory review gate enforcing Principle III (user review before save).

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Performance optimization, accessibility, documentation, and final verification

- [ ] T087 Optimize countdown timer update frequency in `lib/features/home/presentation/widgets/countdown_timer.dart` (update only when seconds/minutes/hours actually change, not every millisecond; target <16ms frame time)

- [ ] T088 [P] Add scroll performance optimization to event list in `lib/features/home/presentation/widgets/event_list_view.dart` (lazy loading, if needed; profile with 100+ events)

- [ ] T089 [P] Add accessibility labels to all UI elements (event cards, buttons, filters, form fields) for screen reader support

- [ ] T090 [P] Add error handling and logging throughout core services (countdown, reminders, persistence, Smart Add) for debugging

- [ ] T091 Create app icon and splash screen assets in `assets/` directory (follow Flutter conventions for multiple DPI)

- [ ] T092 [P] Create README.md with dev setup instructions (Flutter version, dependencies, Hive code gen, running tests, platform-specific setup)

- [ ] T093 [P] Document Smart Add API key security practices (no logging, secure storage, timeout handling)

- [ ] T094 Create CI/CD workflow file `.github/workflows/flutter.yml` (run tests, build APK/IPA on commits)

- [ ] T095 Create performance profile test in `test/performance/home_screen_performance_test.dart` (profile rendering 100+ events, target <16ms frame time)

- [ ] T096 [P] Create accessibility audit checklist (verify all text sizes, colors, touch targets meet WCAG guidelines)

- [ ] T097 Create end-to-end test covering all three user stories in `test/e2e/full_app_workflow_test.dart` (create events → filter → set reminders → dark mode → Smart Add → verify all persist)

- [ ] T098 Final code review and lint cleanup (ensure all files pass analysis_options rules, no unused imports, consistent naming)

**Checkpoint**: App is production-ready, well-tested, performant, accessible, and documented.

---

## Dependencies & Execution Order

### User Story Dependency Graph

```
US1 (Events CRUD)
  ↓ [MUST complete before US2/US3]
US2 (Home Screen, Filtering, Settings)
  ↓ [MUST complete before US3, but US3 does not block US2]
US3 (Smart Add)
  ↓ [Fully independent, does not block shipping]
Polish & Cross-Cutting
```

### Parallel Execution Examples

**Phase 1 (Setup)**: Tasks T002, T003, T004, T005, T006, T007, T011 can all run in parallel (different files, no dependencies).

**Phase 2 (Foundation)**: Tasks T013, T014, T015, T016, T017, T018 (entity definitions) can run in parallel. Tasks T023, T024, T025 (models) can run in parallel. Tasks T019, T020, T021 (contracts) can run in parallel.

**Phase 3 (US1)**: Once foundation is complete, Tasks T030, T031, T032 (tests) can run in parallel with T033, T034, T035, T036, T037, T038, T039 (implementation). Task T041, T042, T043 (integration tests) require T036, T037, T038 to complete first.

**Phase 4 (US2)**: Tasks T045, T046, T047, T048, T049 (tests) can run in parallel. Tasks T050, T051, T052, T053, T054, T055, T056, T057, T058, T059, T060, T061, T062, T063 (implementation) can run in parallel once foundation from Phase 2 is complete.

**Phase 5 (US3)**: Tasks T068, T069, T070, T071 (tests) can run in parallel. Tasks T072, T073, T074, T075, T076, T077, T078, T079, T080, T081, T082 (implementation) can run in parallel.

---

## Success Criteria Verification

Upon task completion, verify:

1. ✅ All events (birthdays with/without birth year, general events) persist locally across app restart (US1, T044)
2. ✅ Reminders trigger within 2 minutes of scheduled time on 95% of test runs (US1, T067)
3. ✅ Home screen renders 100+ events at 60 fps with <16ms frame time (US2, T095)
4. ✅ Countdown labels and strings update within 1 second of time passage (US2, T065)
5. ✅ All filter states (All/Birthdays/Events) display correct event subsets (US2, T064)
6. ✅ Dark mode persists across restart and covers 100% of UI (US2, T066)
7. ✅ Smart Add drafts always require user review before saving; no auto-save paths exist (US3, T084)
8. ✅ Smart Add with ambiguous input shows fallback message instead of corrupting data (US3, T085)
9. ✅ Core app functionality (events, reminders, filtering) works completely offline (US1, US2; no network requirement)
10. ✅ All integration tests pass, demonstrating independent user story delivery (T041, T064, T083)

---

**Document Metadata**

- **Input Description**: Day Till spec (user stories P1/P2/P3) + plan (architecture, dependencies, folder structure).
- **Task Status**: Ready for implementation. Phase 1 (Setup) can begin immediately.
- **Next Steps**: Begin Phase 1 setup tasks in parallel. Phase 2 foundation follows. Phase 3-5 user stories execute in sequence as blockers clear. Phase 6 polish runs continuously as quality gates.
