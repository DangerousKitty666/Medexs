# Medexs UK 0.274

[Download APK](https://github.com/DangerousKitty666/Medexs/releases/download/v0.274/Medexs-0.274.apk) · [Release and Android Studio project](https://github.com/DangerousKitty666/Medexs/releases/tag/v0.274)

## Changes

- Reworked spacing and controls throughout the job screens. Section navigation wraps, and wide tables adapt into labelled records when needed, without horizontal scrolling. Supply and extract terminals now use clear entry cards with compact operating-mode tables. Noise and other wide tables adapt to the available width.
- The room list above the system builder is always expanded. Removed the HTM reference from the Design basis & room schedule guidance below the builder.
- Room names, volumes, primary supply and extract design flows are shared by the room list, builder and balancing. The balancing summary compares measured terminal flow with the room's design flow. Room selection opens the same room in the builder; its inspector shows measured supply/extract totals. Signed differential-pressure readings continue to feed the layout.
- Test instruments are selected within each test instead of Job details: 1 m, 2 m, entrainment, supply, extract, room pressure, ductwork, noise, filter checks and AHU pressure testing. Each selection keeps its own instrument/calibration snapshot. Required tests check calibration across the full service date range. PDFs show the instruments beside the relevant test.
- Earlier job-wide instrument records are retained, with explicit buttons to assign those saved instruments to individual tests. Existing noise-meter assignments are retained. Instrument choices are not guessed for older jobs.
- Added ALL summaries for supply and extract, following the terminal summaries in the supplied examples. Blank fields calculate the total of included terminals; an engineer can enter a separate overall design, previous or measured value and clear it to restore the calculated sum. ALL is never added again to room airflow or air-change totals. PDF summaries identify entered overall values.

## Install and shared jobs

Android 8.0 or newer. Version **0.274**, build **15**, signed with the existing certificate. Install over the current app to keep saved jobs and equipment. The in-app **Check for updates** button can download this release and open the Android installer.

Update all tablets that share jobs to 0.274 so every engineer can use the new per-test instrument selections and ALL summaries. When editing an older job, assign its saved instruments to the appropriate tests before completing the report. Existing PDF files are unchanged.

PDF storage: **Internal storage / Download / Medexs / Reports** on Android 10+, with a private app copy. **Save a copy** on the home screen exports to another location. Company sync continues to share jobs and equipment; PDFs remain local.

Use **Medexs-0.274-Android-Studio.zip** for the complete project. GitHub's automatic Source code archives contain repository documentation only. Signing keys, credentials, local machine settings and real job data are excluded.

## Verification

- Full app-screen visual review in tablet portrait and landscape, including job templates, equipment, home, library and sync. Tested screens have no horizontal form scrolling; balancing also checked at 600 px width.
- Per-test instrument isolation, legacy assignment, full-date calibration checks, room design/volume/name links, pressure updates, ALL sums and manual overrides, incomplete readings, exclusion from totals, door interlock, read-only values and persistence.
- Touch regression checks for room movement, resizing, panning, cancellation, undo/redo and saved geometry.
- Signed APK installed over the existing version on an Android 13 tablet emulator. Both CAD viewers passed file loading, menus, rotation and repeated reopening. Room gestures, snake keypad entry, hidden system keyboard, saved-job reopening, status persistence and PDF viewer rotation passed.
- Native UCV, AHU and positive/negative pressure PDFs generated and visually inspected, including per-test instruments and ALL summaries.
- Release assembly and Android lint passed: zero errors, 11 existing warnings.

Physical Samsung tablet acceptance remains to be checked on the device. Cloud permissions and the sync protocol are unchanged.