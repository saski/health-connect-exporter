## Context

Earlier Android versions wrote `health-context-YYYY-MM-DD.md` and later versions
also wrote `health-context-latest.md`. Android v1 and early v2 snapshots carry
their date in the heading or filename and lack an explicit stage. Later v2
snapshots include date and stage fields and may include a nightly or morning
coach review. The pipeline's local `build:daily-context` renders a separate
validation format. The synthetic MCP server serves its own fixtures and has no
Drive dependency.

## Decisions

- Use the device's reporting date to key each row in one Markdown table.
  Update the row for the requested date and keep the remaining dates in
  descending order. An incoming provisional row cannot replace a final row.
- Use the existing manual and opt-in automatic paths to write the history.
  The morning worker uses final history dates for bounded seven-day recovery
  and always finalizes yesterday.
- Keep each available coach conclusion, interpretation, and recommendation
  readable in the history. Preserve systolic and diastolic values from the same
  blood pressure observation, in mmHg, and its recorded time if available.
  Preserve every reading available to the importer or current Health Connect
  reader and keep absence distinct from denied access.
- Use the earlier snapshots as migration inputs. Treat the latest copy as a
  candidate for the date in its content and merge it under that date. Retain
  limited historical coverage when a snapshot lacks fields.
- Keep original files recoverable and compare the migrated dates and content
  with the source snapshots in Drive. Keep automatic synchronization paused
  throughout migration. Verify ChatGPT Health access separately from Android
  document-provider success and Drive visibility.

## Relationship to earlier changes

The history replaces the per-day filename requirement in
`export-daily-health-context-to-drive` and
`automate-daily-health-context-export`, the dated archive and latest alias
requirements in `close-seamless-daily-health-loop`, and the date-named
destination in the nightly and morning review changes. Their privacy,
permission, and review behavior requirements still apply.
