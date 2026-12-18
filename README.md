# bassman — development preview 0.1
This is the first increment, not the final 39-feature application. Approved React/TypeScript stack remains the target; this dependency-free preview is temporary due to ISS-001. No feature story has yet met full acceptance.

## Run
Requires Node 22 for tests and Python 3 for static hosting. From this directory:
```sh
npm test
npm start
```
Open http://localhost:8080 on the development machine. For iPad install, deploy the directory to an HTTPS static host (e.g. GitHub Pages), open the URL in Safari, Share > Add to Home Screen. Offline cache is provided but has not been browser-verified. Do not use as a sole gig reference until tested. Local records use localStorage in preview, not approved IndexedDB; export preview JSON before migrating (restore/migration not implemented).

## Live preview deployment (ADR-005)
The `develop` branch preview is deployed via GitHub Pages at **https://gsmisra.github.io/bassman-app/**. The repository was made public to allow this (see ADR-005); no secrets or unlicensed media are committed. To install on iPad: open that URL in Safari, tap Share, then "Add to Home Screen". This is the same unreviewed preview described above — install/offline/audio behaviour on a physical iPad has not yet been verified (ISS-002 tracks the still-open automated-browser-test blocker); report any issues found during manual iPad testing to docs/issues/.

## Implemented preview
Hybrid navigation; walnut/maple; 4/5/6-string standard tuning fretboard, 12 keys, 14 scales, 10 chord qualities, note/degree labels, handedness, full/position view, next/previous and octave audio, label hiding, clickable fifths list (enharmonic C# for Db), basic 4/4 metronome; simple local practice/song/setup notes and JSON export. Solo/Technique modules visibly pending. No tuner, recorder, generator, MIDI, backing audio, full CRUD or IndexedDB yet. Custom tuning and full scale library remain pending. Audio, responsiveness, offline and iPad compatibility unverified.

## Engineering documentation
Read AGENTS.md first. docs/PRD.md is approved scope; docs/TECHNICAL-DESIGN.md is detailed design; docs/BACKLOG.md contains 39 user stories and acceptance criteria; docs/DELIVERY-PLAN.md sequences implementation; docs/design-decisions/ contains ADRs; docs/issues/ contains known issues and fixes. docs/TEST-REPORT.md records evidence.
