## Why

The user needs to review multiple days of health context from one place. A
stable history makes each day easy to find and keeps the coach's review and
blood pressure readings alongside the other daily evidence.

## What Changes

- **BREAKING** Replace the dated exports and the latest alias with
  `health-context-history.md` in the same selected folder.
- Merge exports by local date, retaining one row per date with the newest dates
  first and giving final rows precedence over provisional rows.
- Preserve paired and timed blood pressure readings and distinguish missing
  observations from missing permissions.
- Migrate existing snapshots, keep their original contents recoverable, and
  verify the history in Drive while automatic synchronization stays paused.

## Capabilities

### New Capabilities

- `health-context-history` covers the Markdown history, row replacement, coach
  content, blood pressure coverage, and migration verification.

## Impact

The Android exporter and seven-day recovery path use the consolidated history.
Drive and ChatGPT Health consumers switch to the new stable filename. The
existing selected-folder grant, manual export, and optional morning schedule
remain the operating surface. The same Markdown and Drive setup is sufficient;
the change requires no new backend, spreadsheet, or background access grant.
