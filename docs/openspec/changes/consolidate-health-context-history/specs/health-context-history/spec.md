## ADDED Requirements

### Requirement: One Markdown history

The Android app SHALL write the daily context to
`health-context-history.md` in the user-selected document folder. The
artifact SHALL be a Markdown table with exactly one row per represented local
calendar date, ordered by date descending. Re-exporting the same date SHALL
replace its row idempotently. An incoming provisional row SHALL NOT replace a
final row for the same date.

#### Scenario: An older date is finalized twice

- **GIVEN** the history contains a provisional date and a newer date
- **WHEN** the app exports the older date as final twice
- **THEN** the history contains one final row for the older date
- **AND** the newer date remains first and is unchanged.

#### Scenario: A stale provisional result arrives

- **GIVEN** a date already has a final row
- **WHEN** a provisional result is exported for the same date
- **THEN** the final row remains unchanged.

### Requirement: Readable daily evidence

Each row SHALL summarize the available daily health domains and preserve
relevant data gaps. The row SHALL include the coach's conclusion,
interpretation, and recommendation when available. It SHALL preserve each
recorded blood pressure reading as a systolic and diastolic pair in mmHg with
its recorded time when available. It SHALL distinguish a missing measurement
from Health Connect access denied and SHALL NOT infer a zero value for either.

#### Scenario: Two readings on one date

- **GIVEN** Health Connect provides two timed blood pressure readings on the
  same local date
- **WHEN** the date is exported
- **THEN** its row contains both pairs, each with its own time and units
- **AND** the coach's available review remains readable.

#### Scenario: Reading permission is missing

- **GIVEN** Health Connect denies access to blood pressure records
- **WHEN** a daily row is exported
- **THEN** the blood pressure gap identifies the missing permission
- **AND** the row contains no inferred reading.

### Requirement: History-based recovery

When automatic export is enabled, the morning worker SHALL use the history
to find dates needing a final row within the previous seven local calendar
days. It SHALL finalize yesterday and preserve dates outside the recovery
window.

#### Scenario: The past week's history has a gap

- **GIVEN** automatic export is enabled and a recent past date lacks a final row
- **WHEN** the morning worker runs
- **THEN** it attempts recovery for that date and finalizes yesterday
- **AND** it preserves older rows.

### Requirement: Recoverable migration

Migration SHALL consolidate the dates represented in the existing dated and
latest Markdown snapshots while honoring final-row precedence. Migration SHALL
preserve the original snapshot contents in a recoverable form. The history
and recoverable originals SHALL be verified in Drive before the cutover is
reported as complete. Automatic synchronization SHALL remain paused
throughout migration.

#### Scenario: A latest copy overlaps a dated archive

- **GIVEN** a dated snapshot and the latest copy represent the same local date
- **WHEN** migration builds the history
- **THEN** the date appears once and a final snapshot takes precedence
- **AND** both original contents remain recoverable.

#### Scenario: Drive has not shown the migrated history yet

- **GIVEN** the history was written locally
- **WHEN** its contents or the recoverable originals remain unverified in Drive
- **THEN** the external verification remains pending
- **AND** automatic synchronization remains paused.
