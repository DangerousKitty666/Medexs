# Medexs UK 0.273

[Download APK](https://github.com/DangerousKitty666/Medexs/releases/download/v0.273/Medexs-0.273.apk) · [Release and Android Studio project](https://github.com/DangerousKitty666/Medexs/releases/tag/v0.273)

## Changes

- Fixed room dragging on Android: the touched tile stays in place in the page while moving, with pointer capture held until the gesture finishes. Added separate Move rooms and Pan canvas tools, larger resize targets, movement arrows, exact block coordinates/size, and Fit all. A cancelled drag restores its original position. Each completed drag is one undo step; selecting a tile preserves redo history. Expanded mode and inspector scroll position survive property edits.
- The room builder appears only in System description. Balancing retains its supply, extract and differential-pressure tables and their shared room links.
- 1 m and 2 m keypad navigation follows a snake route: A1 to A12, B12 to B1, C1 to C12, and so on. Smaller/custom canopies start at their first included row and alternate direction, skipping excluded cells. Previous reverses the same route. The keypad shows the next cell and position in the sequence; Android's keyboard remains hidden.
- All test diagrams use the supplied 3.2 mat's A1-L12 labels. The DWG confirms 12 by 12 squares at 280 mm, giving a 3.36 m grid span. The 20% footprint inclusion rule remains. Existing readings and entrainment positions are relabelled by physical position without changing values, locations, zones or calculations. Generated PDFs use the same labels.
- Removed Saved PDFs from each job's Review & report screen. Saved PDFs remain accessible on the Service jobs home screen.
- Added separate colour-coded report progress: **Report in process** (blue), **Report complete** (green), and **Handed over** (purple). Select it in Review & report. It appears on the job tile and inside the job, independently of the orange/green sync badge. Completed and handed-over reports appear under Completed jobs. Finishing or handing over uses the existing review checks; reopening returns the report to in-process status.

## Install and shared jobs

Android 8.0 or newer. Version **0.273**, build **14**, signed with the existing certificate. Install over the current app to keep records.

**Update all tablets sharing jobs to v0.273 before editing the new A1-L12 records.** Earlier app versions use the old cell names. Existing saved PDF files are not changed. Active/completed jobs, attachments and report status continue to use the existing company job sync; PDFs remain local.

PDF storage: **Internal storage / Download / Medexs / Reports** on Android 10+, with a private app copy. Save a copy on the home screen exports to another location.

Use **Medexs-0.273-Android-Studio.zip** for the full project. GitHub's automatic Source code archives contain repository documentation only. Signing keys, credentials, local machine settings and real job data are excluded.

## Verification

- Touch-input browser tests in portrait and landscape: dragging, resizing, panning, cancellation, undo/redo, precise movement, room connections, expanded view and saved positions.
- Twelve combinations of canopy size and test height; complete Next/Previous traversal; A12 to B12 turns; excluded cells skipped. Legacy relabelling verified for every cell, preserving coordinates and results, and verified as safe to repeat.
- Report status changes and persistence, completion checks, independent sync badges, and removal of the PDF list only from Review & report.
- Installed signed APK on an Android 13 tablet emulator: real finger gestures, both orientations, keyboard suppression, reopening saved jobs, native status persistence and PDF generation. Generated 1 m, 2 m and entrainment PDF diagrams inspected.
- Assembly completed; lint: zero errors, 11 existing warnings. The local Windows Java archive-close issue occurs after compilation; fresh class output was verified before final assembly and installed-APK testing.

Physical Samsung tablet acceptance remains to be checked on the device. Cloud permissions and the sync protocol are unchanged.
