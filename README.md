# Medexs UK 0.275

[Download APK](https://github.com/DangerousKitty666/Medexs/releases/download/v0.275/Medexs-0.275.apk) · [Release and Android Studio project](https://github.com/DangerousKitty666/Medexs/releases/tag/v0.275)

## Changes

- Added a phone layout with a compact navigation menu, job-section picker, readable form fields, full-width photo captions and tables that become labelled records. Velocity grids fit the available width, with the larger keypad below them on phones. Android distinguishes phones from tablets; the established tablet navigation and layout remain in place.
- Added an Air changes table in Balancing and the PDF report, based on the relationships in the St Albans Theatre 4 validation report. It shares room volumes, design targets, included terminal readings and operating modes with the system builder and balancing records. Select supply or extract for each room. The table shows previous and current AC/h, measured flow, required design flow, percentage of target and a colour-coded comparison.
- Air changes are calculated as flow in l/s × 3.6 ÷ room volume in m³. Supply and extract are never added together. Main-duct/ALL totals, design transfer air and canopy recirculation are excluded from measured room airflow. Missing readings or invalid volumes leave the result incomplete. Target comparison is not an overall compliance decision; the engineer records limitations and acceptance.
- Fixed blank-looking numeric values being treated as zero. Fixed zero pressure-test leakage values disappearing from the form. Pressure graphs ignore links to rooms that no longer exist.
- Layout undo history is reset after unrelated balancing edits, preventing an older layout snapshot from restoring outdated measurements. Replacing a system layout also clears its old ALL overrides; undo still restores the replaced layout and its readings together.
- Reviewed phone and tablet spacing, forms, terminal tables, room summaries, survey screens, equipment, job tiles, photo records and menus. Popups stay within the visible screen, including when a phone keyboard opens.
- Phone CAD controls wrap to fit. Phone PDF secondary controls are grouped under Tools, including rotation, orientation, contents and dimmer. Tablet viewer controls remain as before.

## Install and storage

Android 8.0 or newer. Version **0.275**, build **16**, signed with the existing certificate. Install over the current app to retain saved jobs, equipment and local settings. The in-app **Check for updates** button downloads the APK and opens Android's installer; Android requires confirmation to install.

Update devices sharing jobs to the same version so all engineers can use the new air-change flow-basis field. Existing PDF files are unchanged; generate a new PDF to include the Air changes table. Job and equipment sync continue to work manually with the company account.

PDF storage on Android 10+: **Internal storage / Download / Medexs / Reports**, with a private app copy. Use **Save a copy** from the home screen to export elsewhere. PDFs remain local; jobs and equipment are shared through Sync.

Use **Medexs-0.275-Android-Studio.zip** for the complete project. GitHub's automatic Source code archives contain repository documentation only. Signing keys, credentials, local machine settings and real job records are excluded.

## Verification

- Calculation checks against St Albans values: theatre 1157 l/s ÷ 159 m³ × 3.6 = 26.196 AC/h; dirty utility extract 107 l/s ÷ 11 m³ × 3.6 = 35.018 AC/h. UI and native PDF calculations checked independently.
- Linked edits, supply/extract selection, incomplete/zero data, prevention of double-counting, read-only persistence, undo protection, replacement-layout totals and valid pressure links tested.
- Visual checks at 320, 360, 390, 412, 800, 844 and 1280 px widths, including portrait and landscape. All tested job screens fit without horizontal page scrolling. Populated AHU and positive/negative pressure records include passing/failing results, zero readings and photo captions.
- Signed APK tested on Android 13 with phone and tablet display configurations. Both CAD viewers load files, preserve models during rotation and reopen repeatedly. Room touch movement, resize, undo/redo, pan, snake-entry keypad, offline storage, report statuses and PDF orientation controls tested.
- UCV, AHU and positive/negative pressure PDFs generated and visually reviewed. Job and equipment sync engines tested using isolated stores and a simulated cloud, including conflicts, attachments, retries, deletions and persistence. No live company records were uploaded by these checks.
- Release build and Android lint passed with zero errors and 11 existing warnings.

Physical Samsung device acceptance remains to be checked on a phone/tablet. Automated checks do not guarantee the absence of all faults.