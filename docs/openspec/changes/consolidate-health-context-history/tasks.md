## 1. History export

- [x] 1.1 Test and implement the single Markdown history, local-date ordering,
  repeat export, and protection of final rows.
- [x] 1.2 Preserve readable coaching text and paired, timed blood pressure
  readings, including multiple readings and distinct gap states.
- [x] 1.3 Use history rows for seven-day recovery and yesterday's final export.

## 2. Migration and verification

- [x] 2.1 Verify historical v1 and v2 parsing with synthetic snapshots,
  including a latest copy that overlaps a dated snapshot.
- [x] 2.2 Verify the installed app can update the selected Drive history
  with automatic synchronization paused. A manual export preserved the file
  identity and prior rows. Each blood pressure pair and timestamp matched
  the on-device readings.
- [x] 2.3 Verify the migrated history in Drive against the represented dates,
  confirm the original files remain recoverable, and keep sync paused.
- [ ] 2.4 Verify that ChatGPT Health can retrieve a specific date and report
  its available coach and measurement context.
- [x] 2.5 Update the Android and pipeline user guides for the history contract.
