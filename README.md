# Medexs UK 0.272

Offline Android tablet tools for UCV re-verification, AHU service, pressure testing, shared jobs, equipment records and CAD viewing.

[Download the installable APK](https://github.com/DangerousKitty666/Medexs/releases/download/v0.272/Medexs-0.272.apk) · [Release and Android Studio project](https://github.com/DangerousKitty666/Medexs/releases/tag/v0.272)

## Changes in this update

- Reviewed the app in portrait and landscape. Form spacing, inputs, buttons and dropdowns now use shared styling. Menus open within the app, with a search field for longer lists. The Android touch-release behaviour has been checked so opening a dropdown does not immediately dismiss it.
- Service engineers are selected in a dropdown with checkboxes. Add a custom engineer by name; it is selected immediately and remains available on the tablet. Engineers recorded in synced jobs also appear in the available list.
- Removed the named example hospital/report from entrainment guidance and generated report text. Paired challenge positions, zones, limits and editable test points remain.
- Wider, larger 1 m/2 m number pad. Grid and keypad inputs do not invoke the Android keyboard. Previous/Next keep the reading sequence; entering a new value after selecting a cell replaces its old value. A physical keyboard is supported too.
- Job tiles open the saved job for viewing. Both View job and Edit job buttons remain visible. Pending sync is orange, synced is green, and conflicts are red. PDFs remain listed under Service jobs and are no longer repeated on the Sync screen.

## Room system layout

The system builder now includes eight editable starting layouts based on **HTM 03-01 Part A, Appendix 7**. Cases 1–4 represent the current standard arrangements; cases 5–8 are clearly labelled historical examples for existing-system evaluation. Historical room volumes are left blank for site measurement.

Add or duplicate rooms, move and resize blocks, connect two rooms, choose doors/pressure stabilisers/transfer grilles/ducts/open passages, set airflow direction and record design transfer flow. Select a room to edit its name, volume, physical dimensions, nominal pressure, air-change target and primary supply/extract design figures. There are zoom, expand, undo and redo controls. The schematic block size is separate from measured room dimensions.

The room budget shows incoming/outgoing transfers, the flow needed for the entered air-change target, minimum primary flow for that target, and the unallocated balance of entered flows. Door-protection requirements still need engineering assessment. These figures are design guidance, not a compliance certificate or a calculation of leakage from pressure.

The same room IDs are used in balancing and differential-pressure measurements. Measured room pressures remain derived from signed differences relative to a chosen zero-pressure reference; they are separate from nominal design pressures. The PDF includes the layout, room schedule, connections and measured pressure information.

## Duct traverse record

- Rectangular and circular cross-section diagrams show numbered test positions. Select a point to find its reading.
- Direct velocity entry in m/s, matching a handwritten traverse sheet, or pitot velocity-pressure entry in Pa.
- Rectangular row/column grids with row totals, mean velocity, duct area, flow in m³/s, l/s and m³/h, and comparison with entered design flow.
- Editable grid size and circular equal-area rings sampled on perpendicular diameters. Confirm point layout and test-plane suitability for the site. Changing an existing recorded grid requires confirmation.
- Pitot calculations continue to average individual point velocities, rather than taking the square root of average pressure. Missing readings do not become zero.
- The generated PDF includes the cross-section diagram and readings. Existing pitot records remain supported.

## HTM review

The supplied HTM was reviewed for the eight room arrangements and theatre testing conditions. Velocity and entrainment sections now include concise setup guidance and records for the diffuser, doors, lights and test-area checks. Velocity recording includes averaging interval, halfway temperature/humidity and theatre-panel/setup notes. Design values in starting layouts require review against actual room volumes and door protection; UCV primary fresh air is distinguished from recirculated canopy air.

The previously requested **at least 20% footprint overlap** rule is retained. There is no mat-layout chooser. The app/report continue to identify it as the project rule, distinct from the 80% wording in HTM Part A §12.53. Existing canopy limits, acceptance thresholds, scope controls and engineer review remain in place.

## Sync and storage

Press Sync to share active and completed jobs, job photos/captions and recorded instrument details through **Medexs UK Android App / Jobs**. Equipment uses **Equipment register**. Sign in with the company Microsoft account on each tablet. Concurrent offline changes remain available for explicit conflict review. Generated PDFs stay local and can be regenerated from a downloaded job.

PDF copies are normally saved to **Internal storage / Download / Medexs / Reports** on Android 10+, with an additional private app copy. “Save a copy” can export to another location. Sync does not upload the PDF list.

## Installation and project

Android 8.0 or newer. Version **0.272**, build **13**, using the existing signing certificate. Install over the current app to retain jobs, instruments, photos and sign-in state. Uninstalling removes private app data.

Download **Medexs-0.272-Android-Studio.zip** for the complete project. GitHub's automatic Source code archives contain repository documentation only. Signing keys, credentials, local machine settings and real user job records are excluded. Java 17/21 and Android SDK 35 are used for development.

## Verification

Portrait/landscape browser checks cover all job sections, equipment views/editing, the reference library, home and sync screens. Functional checks cover custom engineer selection, readonly viewing, menus, layout movement/persistence/dimensions/undo, eight layout presets, duct calculations, geometry boundaries, survey combinations, calibration date range, final issue, completion and keypad navigation.

The installed Android 13 emulator checks cover both CAD viewers with real test files, rotation and repeated reopening; the velocity keyboard suppression and dropdown touch interaction; generated reports; PDF orientation/rotation; and local storage. Generated PDF content and rendered pages are inspected. Android assembly and lint complete with zero lint errors. The Windows Java archive-close issue occurs after compilation; fresh classes are verified before assembly and testing of the installed APK.

Physical Samsung tablet acceptance remains to be checked on the device. The company sync protocol and permissions are unchanged in this update; no new live company sign-in is required for these UI changes.
