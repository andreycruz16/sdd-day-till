# Day Till Constitution

## Core Principles

### I. Product Scope Defense
Every feature addition MUST align with the defined Day Till product scope: personal countdown tracking for birthdays and general events with local reminders and filtering. MUST reject features that expand beyond this scope (e.g., social sharing, cloud sync, tags/categories beyond All/Birthdays/Events filter). Scope creep is the primary threat to maintainability for small teams. When a request sits outside scope, document it as out-of-scope and explain what core purpose would be harmed by adding it. Prioritize the slim, focused feature set over an expanding featureless kitchen sink.

### II. Offline-First Core Event Tracking
The event creation, editing, deletion, and countdown calculation workflows MUST operate completely offline with zero dependency on network connectivity or backend services. All countdown data MUST be stored locally on device using the platform's native persistence (SharedPreferences on Android, UserDefaults on iOS, or equivalent). Event information and reminders MUST never require backend validation, synchronization, or round-trips. Smart Add is the only feature allowed to depend on network calls, and it MUST be marked as optional/beta in the UI and MUST never break core functionality if the network is unavailable.

### III. Mandatory User Review for AI-Assisted Smart Add
Every draft event created by Smart Add (AI extraction from pasted text or images) MUST be reviewed and explicitly approved by the user before being saved to the local database. MUST NOT auto-save any Smart Add draft. The approval screen MUST allow full editing of all fields before commit. MUST display the confidence or source of extracted data if available. Smart Add MUST degrade gracefully: if the AI extraction fails or is ambiguous, the user sees a message and can manually create the event instead. The user always owns the final state of their data.

### IV. Deterministic Local Persistence and Reminder Behavior
All event data, settings (dark mode, filters, reminder preferences), and reminder schedules MUST be deterministically persisted and reproducible. MUST NOT rely on system randomness, non-deterministic floating-point arithmetic, or external timing for reminder triggering. Reminder behavior MUST be testable in unit tests by mocking the system clock. If a device is restarted, all settings and events MUST be exactly as they were before restart. If a reminder is configured for a specific time, it MUST trigger at that exact time or indicate why it cannot (e.g., user disabled notifications). Flaky reminder behavior is a loss of user trust.

### V. Independent User Story Delivery
All implementation work MUST be organized into independently deliverable user stories. Each user story MUST represent a complete, testable, and valuable slice of functionality that can be implemented, tested, and demonstrated on its own. Within a single story, tasks MUST be sequenced to allow parallel development when possible. Stories MUST be ordered by priority so that lower-priority stories do not block higher-priority releases. A solo developer or tiny team MUST be able to ship a complete user story without waiting for unrelated work to land first.

## Product And Technical Constraints

**Supported Event Types**: MUST support exactly two event types: birthday and general event. MUST store birthdays with optional birth year (supports partial dates like "March 15" for unknown year). MUST NOT add new event types without explicit scope expansion decision.

**Local Data Format**: MUST persist events and settings using the platform's native database layer (e.g., SharedPreferences, UserDefaults, SQLite, or equivalent). MUST NOT use cloud synchronization, network backends, or third-party sync services. MUST NOT require user accounts or authentication. Event data becomes user property the moment it is saved.

**Reminder System**: Reminders MUST be configurable with a lead time (e.g., "remind me 1 week before") and a specific time of day (e.g., "at 9:00 AM"). MUST trigger using the platform's native local notification API. MUST degrade gracefully if the user has disabled notifications at the OS level (silent failure, no error spam). MUST persist reminder schedules across app updates and device restarts.

**UI Filtering**: The home list MUST support exactly three filter states: All (all events), Birthdays (birthdays only), Events (general events only). MUST NOT add tag-based or custom filtering. Users can optionally hide completed/past events from the view. Filter state MUST persist in local settings.

**Dark Mode**: MUST support native dark mode following platform conventions (follows system settings on iOS, responds to system theme on Android or equivalent). MUST NOT expose a separate theme toggle unless platform conventions require it. Dark mode preference MUST persist.

**Performance and Scale**: MUST efficiently handle up to 500 events on a mid-range device without noticeable lag. MUST render the home list in under 500ms on a 5-year-old device. Smart Add image processing MUST timeout after 10 seconds; if the device cannot process in time, the user falls back to manual entry.

**Platform Target**: MUST be built in Flutter to support both iOS and Android from a single codebase. MUST target iOS 12.0+ and Android API level 21+ for broad device coverage.

## Workflow And Quality Gates

**User Story Organization**: All features MUST be modeled as independent, priority-ordered user stories in the specification. Each story MUST include acceptance criteria and independent test scenarios. MUST NOT begin implementation of a lower-priority story that blocks a higher-priority story's merge.

**Code Review Requirement**: All code changes MUST be reviewed before merge. Reviewer MUST verify: (1) code aligns with at least one Core Principle, (2) all tests pass, (3) no new tech debt without documented justification, (4) no scope creep. Changes touching reminder or persistence logic require extra scrutiny for determinism.

**Test Gates**:
- Unit tests MUST cover all business logic for event CRUD, reminder calculations, and filter logic.
- Integration tests MUST verify end-to-end user workflows: create event → set reminder → trigger reminder.
- Smart Add changes MUST include tests for: successful extraction, failed extraction fallback, ambiguous input handling, user edit during review.

**Determinism Validation**: Any change to persistence or reminder logic MUST include a determinism test: (1) create test data, (2) mock system time/state, (3) restart simulator/device, (4) verify data and reminders identical. Flaky tests MUST be triaged immediately; flakiness is not acceptable.

**Breaking Changes and Versioning**: Event data schema changes MUST include a migration strategy. MUST NOT ship a migration that silently drops user data. If a schema change is required, include a visible migration message or data preservation logic. Semantic versioning MUST be followed: MAJOR for backwards-incompatible changes, MINOR for new features, PATCH for bug fixes.

## Governance

**Constitution as Law**: This constitution is the single source of truth for Day Till's governance. All feature decisions, architecture choices, and code reviews MUST reference this constitution for justification. If a practice contradicts the constitution, the constitution wins; the practice must change.

**Amendment Process**: Changes to this constitution MUST be explicit, documented pull requests. MUST include: (1) which principle(s) changed and why, (2) impact on current work, (3) version bump rationale. MUST be reviewed and approved before merge. Major principle shifts MUST include a retroactive impact review of recent merged code.

**Priority and Trade-offs**: If a tradeoff emerges (e.g., performance vs. scope), decision MUST be justified in writing against the Core Principles. Offline-first and user review for Smart Add are non-negotiable. Scope creep must always be rejected unless an explicit constitution amendment passes first.

**Compliance Verification**: Code review MUST check compliance with at least one Core Principle per PR. Architecture decisions MUST reference which principle(s) they serve. If a new thing cannot map to a principle, it should not be built.

**Solo/Small Team Sustainability**: All processes (testing, review, documentation, branching) MUST be light enough for a solo developer or 2-person team to execute without administrative overhead. If a process requires >15 minutes of ceremony per commit, it is too heavy and must be simplified. Sustainability is more important than perfect process.

---

**Version**: 1.0.0 | **Ratified**: 2026-04-16 | **Last Amended**: 2026-04-16
