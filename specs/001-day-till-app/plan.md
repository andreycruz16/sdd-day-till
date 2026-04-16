# Implementation Plan: Day Till Core App - Countdown Management

**Branch**: `001-day-till-app` | **Date**: 2026-04-16 | **Spec**: [specs/001-day-till-app/spec.md](spec.md)
**Input**: Feature specification from `/specs/001-day-till-app/spec.md`

## Summary

Day Till is a personal countdown app for tracking birthdays and general events with offline-first architecture and deterministic local persistence. Users create events locally on device, set configurable reminders, filter by event type, customize appearance and visibility, and optionally use Smart Add to auto-extract event data from text or images. The app is built in Flutter for iOS and Android with Riverpod state management, Hive local persistence, and native notifications. Smart Add is optional and always requires explicit user review before saving drafts. All core functionality (event CRUD, countdown display, filtering, reminders, settings) is completely offline; network access is used only for the optional Smart Add feature.

## Technical Context

**Language/Version**: Dart 3.x with Flutter 3.10+
**Primary Dependencies**: Riverpod (state management), Hive (local NoSQL persistence), flutter_local_notifications (native reminders), http (Smart Add API calls), image_picker + file_selector (image/file input), flutter_test (unit/integration testing)
**Storage**: Hive boxes for events, reminders, settings (local device only, no sync)
**Testing**: flutter_test for unit/widget tests, integration tests for user flows (create event → save → persist → restart → verify)
**Target Platform**: iOS 12.0+ and Android API 21+ via Flutter (single codebase)
**Project Type**: Mobile app (iOS + Android)
**Performance Goals**: <15 seconds from app launch to saved event; countdown display updates within 1 second of time passage; home screen renders 100+ events at 60 fps; <16ms frame time per frame; reminder delivery within 2 minutes of configured time on 95% of triggers
**Constraints**: <50 MB local storage for 500 events; offline-capable for all core features; deterministic reminder behavior; no backend dependency; no accounts or cloud sync
**Scale/Scope**: Support up to 500 events per device; mix of birthdays (with/without birth year) and general events; configurable reminders with 6 lead time options; 3 filter states; dark mode support; optional Smart Add with image processing timeout of 10 seconds

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Principle I: Product Scope Defense
✅ **PASS**: The plan is scoped exclusively to personal countdown tracking for birthdays and general events. No social features, cloud sync, accounts, tags, or custom filtering beyond the three required states (All/Birthdays/Events). Feature-based folder structure isolates core countdown concerns from optional Smart Add. Architecture prevents scope creep by design: core features do not depend on Smart Add; Smart Add is layered separately in `lib/features/smart_add/`.

### Principle II: Offline-First Core Event Tracking
✅ **PASS**: Event creation, editing, deletion, countdown calculation, filtering, reminders, and settings are entirely offline. All CRUD operations use Hive (local persistence). Countdown service calculates next occurrence locally. Reminders trigger via native platform APIs without backend calls. Smart Add is the *only* network-dependent feature, and the plan marks it in a separate feature folder; core event management does not import Smart Add code. Architecture ensures offline capability is non-negotiable.

### Principle III: Mandatory User Review for AI-Assisted Smart Add
✅ **PASS**: The plan includes a dedicated `SmartAddDraft` entity and review flow in `lib/features/smart_add/`. The Smart Add service generates a draft (non-persisted). The review screen (`smart_add_review_screen.dart`) displays the draft with full editing capability. User must explicitly tap "Save Draft as Event" before the draft is persisted; there is no auto-save path. If the user cancels, the draft is discarded. No bypasses to this flow are architecturally possible.

### Principle IV: Deterministic Local Persistence and Reminder Behavior
✅ **PASS**: All data is persisted to Hive, which provides deterministic local storage (key-value, no external dependencies). Reminder calculations use the device system clock (mocked in tests). The `CountdownService` calculates next occurrence using pure datetime logic—no random, floating-point, or non-deterministic operations. Reminder scheduling via `flutter_local_notifications` integrates with platform native schedulers (UserNotifications on iOS, WorkManager on Android), which are deterministic. The plan includes determinism tests (e.g., create event with mock clock, restart app, verify event and reminders identical). No flaky async code or race conditions in core event handling.

### Principle V: Independent User Story Delivery
✅ **PASS**: Feature structure maps to user stories: `lib/features/events/` implements P1 (manual event creation/management, offline-first CRUD); `lib/features/home/` + `lib/features/settings/` implement P2 (countdown visibility, filtering, settings, dark mode, completed-event hiding); `lib/features/smart_add/` implements P3 (optional AI-assisted drafts). Each story is independently testable. P1 is complete before P2/P3 can be tested. P2 does not block P3. A developer can ship P1 alone and the app functions as a basic countdown ledger (Principle V: "ship a complete user story without waiting for unrelated work").

---

## Project Structure

### Documentation (this feature)

```text
specs/001-day-till-app/
├── plan.md                   # This file
├── research.md               # Phase 0 output (research unknowns)
├── data-model.md             # Phase 1 output (entity schemas, relationships)
├── quickstart.md             # Phase 1 output (dev setup, first run)
├── contracts/                # Phase 1 output (if applicable: API contracts)
└── tasks.md                  # Phase 2 output (actionable task list)
```

### Source Code (repository root)

```text
day_till/
├── lib/
│   ├── main.dart                       # App entry point
│   ├── app.dart                        # Root widget, route config, theme
│   ├── theme/
│   │   ├── theme_provider.dart         # Dark mode provider (Riverpod)
│   │   ├── light_theme.dart            # Light theme colors/styles
│   │   └── dark_theme.dart             # Dark theme colors/styles
│   │
│   ├── models/
│   │   ├── event.dart                  # Event entity (birthday/event with optional birth_year)
│   │   ├── event.g.dart                # Hive generated adapter
│   │   ├── reminder.dart               # Reminder config (lead_time, reminder_time, enabled)
│   │   ├── reminder.g.dart             # Hive generated adapter
│   │   ├── settings.dart               # User settings (dark_mode, filter, hide_completed)
│   │   ├── settings.g.dart             # Hive generated adapter
│   │   ├── smart_add_draft.dart        # Smart Add draft (non-persisted intermediate)
│   │   └── countdown_state.dart        # Immutable countdown display state
│   │
│   ├── core/
│   │   ├── services/
│   │   │   ├── countdown_service.dart  # Countdown calculation (next occurrence, age, days remaining)
│   │   │   ├── reminder_service.dart   # Local notification scheduling (platform integration)
│   │   │   └── hive_service.dart       # Hive box initialization and utilities
│   │   │
│   │   ├── providers/
│   │   │   ├── hive_provider.dart      # Riverpod provider for Hive boxes (dependency)
│   │   │   └── system_clock_provider.dart # System clock for determinism (mockable in tests)
│   │   │
│   │   └── repositories/
│   │       ├── event_repository.dart   # Contract: CRUD operations for events
│   │       ├── event_repository_impl.dart # Hive implementation of EventRepository
│   │       ├── reminder_repository.dart   # Contract: CRUD for reminders per event
│   │       ├── reminder_repository_impl.dart # Hive implementation
│   │       ├── settings_repository.dart    # Contract: get/set user settings
│   │       └── settings_repository_impl.dart # Hive implementation
│   │
│   ├── features/
│   │
│   │   ├── events/
│   │   │   ├── domain/
│   │   │   │   └── event_use_cases.dart # Business logic: validate event, calculate age, etc.
│   │   │   │
│   │   │   ├── providers/
│   │   │   │   ├── event_list_provider.dart # Riverpod: reactive list of all events
│   │   │   │   ├── event_provider.dart      # Riverpod: fetch/create/update/delete event
│   │   │   │   └── event_form_provider.dart # Riverpod: form state (title, date, type, birth_year)
│   │   │   │
│   │   │   ├── screens/
│   │   │   │   ├── event_list_screen.dart   # Initial/legacy list view (if navigation uses this)
│   │   │   │   ├── event_form_screen.dart   # Create/edit event form
│   │   │   │   └── event_detail_screen.dart # View event details, edit, delete
│   │   │   │
│   │   │   └── widgets/
│   │       ├── event_card.dart      # Reusable card: title, countdown, actions
│   │       ├── countdown_label.dart # "in 5 days" label
│   │       └── countdown_timer.dart # Live countdown string ("23 hours 42 min remaining")
│   │
│   │   ├── home/
│   │   │   ├── providers/
│   │   │   │   ├── filtered_events_provider.dart # Apply current filter to event list
│   │   │   │   └── sorted_events_provider.dart   # Sort by nearest occurrence
│   │   │   │
│   │   │   ├── screens/
│   │   │   │   └── home_screen.dart # Main screen: event list, filter button, + button
│   │   │   │
│   │   │   └── widgets/
│   │   │       ├── event_list_view.dart  # Scrollable list of events (uses filtered/sorted providers)
│   │   │       ├── empty_state.dart      # "No events yet" message
│   │   │       ├── fab_button.dart       # Floating action button (+ Create)
│   │   │       ├── filter_menu.dart      # Dropdown: All/Birthdays/Events
│   │   │       └── countdown_display.dart # Countdown label + live timer widget
│   │   │
│   │   ├── settings/
│   │   │   ├── providers/
│   │   │   │   ├── settings_provider.dart    # Get/set settings
│   │   │   │   └── dark_mode_provider.dart   # Dark mode preference
│   │   │   │
│   │   │   ├── screens/
│   │   │   │   └── settings_screen.dart # Settings UI: dark mode toggle, hide completed toggle, API key input
│   │   │   │
│   │   │   └── widgets/
│   │   │       ├── dark_mode_toggle.dart
│   │   │       ├── hide_completed_toggle.dart
│   │   │       └── smart_add_api_key_input.dart
│   │   │
│   │   └── smart_add/
│   │       ├── domain/
│   │       │   └── smart_add_use_cases.dart # Parse draft from text or image (AI integration)
│   │       │
│   │       ├── providers/
│   │       │   ├── smart_add_draft_provider.dart # Riverpod: current draft state (non-persisted)
│   │       │   ├── smart_add_service_provider.dart # Riverpod: SmartAddService instance
│   │       │   └── smart_add_analysis_provider.dart # Async provider: triggers AI analysis
│   │       │
│   │       ├── services/
│   │       │   └── smart_add_service.dart # HTTP calls to OpenAI, image processing logic
│   │       │
│   │       ├── screens/
│   │       │   ├── smart_add_input_screen.dart    # Text input + image picker
│   │       │   └── smart_add_review_screen.dart   # Draft display with edit + save/cancel
│   │       │
│   │       └── widgets/
│   │           ├── text_input_field.dart
│   │           ├── image_picker_button.dart
│   │           └── draft_preview.dart
│   │
│   └── generated/
│       └── (generated code: Hive adapters, Riverpod code gen, etc.)
│
├── test/
│   ├── unit/
│   │   ├── models/
│   │   │   ├── event_test.dart             # Test Event entity (equality, serialization)
│   │   │   ├── reminder_test.dart          # Test Reminder entity
│   │   │   └── settings_test.dart          # Test Settings entity
│   │   │
│   │   ├── services/
│   │   │   ├── countdown_service_test.dart # Test next occurrence calc, age calc, days remaining
│   │   │   ├── reminder_service_test.dart  # Test reminder scheduling (mocked platform)
│   │   │   └── hive_service_test.dart      # Test Hive initialization
│   │   │
│   │   ├── core/
│   │   │   ├── event_repository_test.dart  # Unit test EventRepository CRUD (mocked Hive)
│   │   │   ├── reminder_repository_test.dart
│   │   │   └── settings_repository_test.dart
│   │   │
│   │   ├── features/
│   │   │   ├── events/
│   │   │   │   ├── event_use_cases_test.dart
│   │   │   │   └── event_form_provider_test.dart
│   │   │   │
│   │   │   ├── home/
│   │   │   │   ├── filtered_events_provider_test.dart
│   │   │   │   └── sorted_events_provider_test.dart
│   │   │   │
│   │   │   ├── settings/
│   │   │   │   └── settings_provider_test.dart
│   │   │   │
│   │   │   └── smart_add/
│   │   │       ├── smart_add_use_cases_test.dart (mock OpenAI API)
│   │   │       └── smart_add_draft_provider_test.dart
│   │   │
│   │   └── determinism/
│   │       ├── event_persistence_determinism_test.dart # Create event, restart, verify identical
│   │       └── reminder_determinism_test.dart # Schedule reminder, mock clock, verify trigger time
│   │
│   ├── widget/
│   │   ├── event_card_test.dart
│   │   ├── countdown_label_test.dart
│   │   ├── event_form_screen_test.dart
│   │   └── home_screen_test.dart
│   │
│   ├── integration/
│   │   ├── event_creation_workflow_test.dart # Create birthday + general event, persist, restart, verify
│   │   ├── event_editing_workflow_test.dart  # Edit event, verify reminders updated
│   │   ├── filtering_workflow_test.dart      # Filter All/Birthdays/Events, verify display
│   │   ├── countdown_accuracy_test.dart      # Verify countdown updates match system time
│   │   └── smart_add_review_workflow_test.dart # Paste text → draft → review → save/cancel
│   │
│   └── mocks/
│       ├── mock_hive.dart
│       ├── mock_notifications.dart
│       ├── mock_http_client.dart
│       └── mock_system_clock.dart
│
├── pubspec.yaml
│   Dependencies:
│     - flutter: >=3.10.0
│     - riverpod: ^2.x
│     - hooks_riverpod: ^2.x (if using hooks)
│     - hive: ^2.x
│     - hive_flutter: ^1.x
│     - flutter_local_notifications: ^14.x
│     - http: ^1.x
│     - image_picker: ^1.x
│     - file_selector: ^0.9.x
│     - intl: ^0.19.x (date formatting)
│
│   Dev Dependencies:
│     - flutter_test: sdk: flutter
│     - riverpod_generator: ^2.x
│     - hive_generator: ^2.x
│     - build_runner: ^2.x
│     - mockito: ^5.x
│     - bloc_test: ^9.x (optional, for advanced provider testing)
│
├── analysis_options.yaml
│   - Lint rules for Dart/Flutter
│   - null safety: strict
│
├── README.md
│   - Dev setup: Flutter version, IDE plugins, Hive code gen, running tests
│
└── ios/ and android/
    - Platform-specific configs: notification permissions, min OS versions
    - iOS (Xcode): UserNotifications.framework, push capability (for local notifications)
    - Android (Gradle): manifest updates for notification receiver, WorkManager integration
```

### Structure Decision

**Selected**: Single Flutter app with feature-based folder organization.

**Rationale**:
- **Single codebase**: Flutter's cross-platform support (iOS + Android from one codebase) eliminates the need to split into platform-specific projects. Day Till targets iOS 12.0+ and Android API 21+ with shared Dart code.
- **Feature modules**: Core functionality (events, home, settings) is isolated from optional Smart Add (Principle II: offline-first core, Smart Add is separate). Each feature has its own domain, providers (state), screens (UI), and widgets. This organization supports independent user story delivery (Principle V) and makes it straightforward to ship P1 alone.
- **Shared core layer**: Countdown service, reminder service, repositories, and models live in `lib/core/` and are shared by all features. This prevents duplication and ensures deterministic behavior (Principle IV) is implemented once and tested thoroughly.
- **Riverpod for state**: Riverpod's reactive providers make countdown updates, filtering, and reminder state management straightforward and testable. Providers are colocated with features.
- **Hive for persistence**: Hive provides local NoSQL storage with minimal setup, no backend dependency, deterministic read/write semantics, and native support for model serialization (Hive adapters). Aligns with Principle II (offline-first) and Principle IV (deterministic persistence).
- **flutter_local_notifications**: Abstracts platform differences (UserNotifications on iOS, WorkManager on Android) for reminder scheduling. Native integration ensures deterministic trigger timing (Principle IV).
- **Test structure**: Unit tests for business logic (countdown calc, persistence, reminders), widget tests for UI components, integration tests for user workflows, and determinism tests to validate Principle IV. Separate `mocks/` folder for test doubles.

This structure is maintainable for a solo developer or small team (Principle V: "sustainability for small teams") and avoids administrative overhead of multi-project builds, shared libraries, or complex dependency graphs.

---

## Complexity Tracking

> **No violations**: All design decisions align with Day Till Constitution. No exceptions or trade-offs to justify.

| Aspect | Decision | Alignment |
|--------|----------|-----------|
| Offline-first | All CRUD and reminders are local; Smart Add only optional network | Principle II: "Event information and reminders MUST never require backend validation" |
| Persistent state | Hive local storage, no iCloud sync or Android backup auto-sync | Principle II: "MUST NOT use cloud synchronization" |
| Reminder scheduling | Native platform APIs (UserNotifications, WorkManager) | Principle IV: "MUST trigger using the platform's native local notification API" |
| User story organization | Feature modules (events, home, settings, smart_add) map to P1/P2/P3 | Principle V: "Each user story MUST represent a complete, testable slice" |
| Smart Add review | Draft entity is non-persisted; user explicitly taps "Save" to persist | Principle III: "MUST NOT auto-save any Smart Add draft" |
| Countdown calculation | Pure datetime logic, no random/async non-determinism | Principle IV: "MUST NOT rely on system randomness" |
| Testing strategy | Distributed unit/widget/integration tests + determinism tests | Principle IV: "Reminder behavior MUST be testable in unit tests by mocking the system clock" |

---

## Next Steps

1. **Phase 0 (Research)**: Generate `research.md` to document technology-specific decisions (Hive key naming, Riverpod provider patterns, platform-specific notification handling).
2. **Phase 1 (Design)**: Generate `data-model.md` (detailed Event/Reminder/Settings schemas), `contracts/` (if external interfaces exist), and `quickstart.md` (dev setup).
3. **Phase 2 (Tasks)**: Generate `tasks.md` with actionable tasks organized by user story (P1 CRUD setup → P2 home/settings → P3 Smart Add).

**Documentation Status**: ✅ Ready for Phase 0 research.
