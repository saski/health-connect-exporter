# Seamless Health Tracking

This repository exists to make personal health tracking automatic,
trustworthy, and useful in conversations in the ChatGPT Health project. The
primary outcome is current, traceable context for discussing health state and
trends. Building a custom Android app is a candidate means and may also provide
useful device-native workflows, but it is not the product goal.

The first change validates the lowest-maintenance path that can:

- collect the intended daily indicators without routine interaction;
- preserve source and freshness information;
- detect gaps and source conflicts instead of failing silently;
- make current activity, sleep, health-indicator, body, and available nutrition
  context retrievable from ChatGPT Health;
- keep sensitive data on the device until an explicit export is enabled; and
- remain simple enough to operate as a personal system.

Planning and decision records live under `openspec/`. No health measurements,
credentials, API keys, or device exports belong in this repository.

## Current status

The Android companion has passed a physical-device foreground-read smoke test,
an end-to-end real-data export check, and a clean local Android Studio build.
Previous-day background export and a ChatGPT Health read were verified with the
earlier per-day export format. The current contract uses one Markdown history
in the `Health context` Drive folder, with one updatable row per local date,
newest first. The history includes the coach's review and paired blood pressure
readings when available. The [OpenSpec change](docs/openspec/changes/consolidate-health-context-history/)
tracks migration and verification of the new format. The app has no Internet
permission, OAuth credentials, or broad Drive access.

## Repository map

This repository, **Health Context Pipeline**, owns the cross-platform tracking
outcome, validation evidence, history format, and conversational path.
The Android companion, [**Health Context Android**](https://github.com/saski/health-context-android),
owns the on-device Health Connect availability reader and is synchronized
through GitHub. Android Studio is its primary build and device-install
environment; AI Studio is optional for experiments. Neither repository is a
copy of the other.

Android reports daily availability locally and can update the history only
after an explicit folder choice. The pipeline defines how that file becomes
usable in ChatGPT Health. The app writes through the selected document provider.
Its optional daily worker reads the authorized activity, workout, sleep, body,
nutrition and indicator domains and updates yesterday's row. The summary
includes exercise sessions and excludes GPS routes.

For the everyday workflow and how to read the history, see the
[Spanish user guide](docs/guia-de-uso.md).
