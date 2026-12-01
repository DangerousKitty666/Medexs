# Medexs UK 0.271

Offline Android tablet tools for UCV re-verification, AHU service, pressure testing, equipment records and CAD viewing.

[Download the APK](https://github.com/DangerousKitty666/Medexs/releases/download/v0.271/Medexs-0.271.apk) · [Release assets and Android Studio project](https://github.com/DangerousKitty666/Medexs/releases/tag/v0.271)

## Job recording and handover

- Select multiple engineers and record a service start/end date. Instrument calibration is checked across the complete date range.
- Choose both theatre-suite and AHU/plantroom surveys in the same job. Each has separate answers, scoring and PDF sections.
- Job scope controls filter replacement, AHU cleaning, balancing, ductwork testing, noise, 1 m/2 m velocity and entrainment sections. Per-section report-inclusion switches have been removed.
- The Medexs logo returns home. List-add buttons are below their lists. Jobs still open for viewing, with an explicit Edit action.
- Finish a reviewed job from Review & report. Active and completed jobs have separate home sections; either can be synchronised and continued by another engineer.

## Canopy tests

- Canopy configuration is in System description. Custom rectangular dimensions are centred on the fixed 280 mm grid. There is no mat-layout selector.
- A square is included when at least **20%** of its area is inside the footprint; smaller overlaps are excluded. The app and PDF identify included squares. The supplied mat covers 3.36 × 3.36 m; layouts outside that coverage or unable to contain the minimum inner zone need engineer assessment before final issue.
- Square velocity grids, a right-hand keypad, Previous/Next navigation, start/end temperatures and prominent warnings for values above 2 m/s. High readings require a verification note for final issue. Quadrant results use the actual included cells.
- Entrainment uses the Conquest TH5 pattern: eight outer readings, four inner readings and a centre reading, with paired challenge locations and target percentages. Suggested points adapt to the canopy; existing readings are retained. Points can be placed on grid lines/intersections and rows added, moved or deleted.
- The requested 20% inclusion rule is documented as a project rule, distinct from the 80% wording in HTM 03-01 Part A §12.53. The engineer reviews geometry, conditions and acceptance before final issue.

## System, balancing and equipment

- Select standard rooms or add custom rooms once; the same list is used in balancing and the system builder.
- Arrange room blocks, connect doors, ducts, transfer paths and pressure stabilisers, and indicate air direction. Linked differential pressures derive room pressures from a selected reference; missing links and inconsistent loops are identified.
- Confirm all doors closed before entering balancing measurements. Supply/extract totals appear at the bottom, and both operating-mode pressure calculations update independently.
- Rectangular/circular pitot traverse tables include editable point positions, equal-area point generation, density/coefficient, point velocities and volume flow. Flow uses the mean of individual velocities, not the square root of averaged pressures. Confirm the measurement method for the site.
- Compact noise rows and editable/deletable calibration history. Existing job instrument snapshots remain unchanged when the register changes.
- PDFs use the existing Medexs report styling and show the selected scope, dates, engineers, survey assessments, system/pressure information and test results.
- The PDF viewer recognises document orientation, offers left/right rotation and a device-orientation option, and retains search, scrolling, pinch zoom and the 90% dimmer.

## Company sync

Press Sync to share **active and completed jobs**, original job photos/captions and recorded instrument details through the company's **Medexs UK Android App / Jobs** folder. Equipment continues to use **Equipment register**. Sign in with the company Microsoft account on each tablet. Update all participating tablets to 0.271 for job handover.

Concurrent offline changes are preserved for explicit review; no automatic last-writer overwrite is used. Deletions are shared on the next Sync. Earlier cloud revisions remain stored. Generated PDFs remain local and can be regenerated from a downloaded job; existing shared PDFs are left in place.

The real company Jobs folder was verified on 1 December 2026, including upload, download and completion-update checks. The fictional test file was removed. Cross-tablet merge/conflict behaviour was tested with two isolated stores using the production Android sync engine and a simulated cloud.

## Installation, storage and verification

Android 8.0+, version 0.271, build 12, existing signing certificate. Install over the existing app to keep records; uninstalling removes private data and sign-in state. PDFs normally copy to **Internal storage / Download / Medexs / Reports** on Android 10+, with a private app copy. Save a copy supports another chosen location.

Download **Medexs-0.271-Android-Studio.zip** for the complete project. GitHub's automatic Source code archives contain repository documentation only. Signing keys, local settings, credentials and user job records are excluded. Java 17/21 and Android SDK 35.

Browser checks cover scope, survey combinations, 20% boundary cases, date-range calibration, final issue/completion, keypad navigation, custom-canopy entrainment, pressure calculations, pitot flow and read-only views. Android 13 emulator checks cover both CAD viewers, files, measurement menus, repeated reopen/rotation, all report templates, final PDF generation, portrait/landscape recognition and manual PDF rotation. Generated PDF content and rendered layouts were inspected. Assembly and lint pass with zero lint errors. The known Windows Java archive-close error occurs after compilation; fresh compiled classes were verified, assembled and tested in the installed APK. Physical Samsung tablet acceptance remains to be checked on the device.
