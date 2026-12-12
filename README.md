# Volleyball Stats — Offline PWA prototype (Stage 1)

This is the first offline phone-app prototype. It is a Progressive Web App (PWA), not an App Store / Play Store package.

## Included in Stage 1
- Installable app shell for iPhone and Android browsers.
- Offline launch after the app has been opened online once and installed.
- IndexedDB local storage for roster, event/match metadata, set lineups, plays, scores and substitution history.
- Immediate local writes for each stat entry; no Google Sheets request is made during play entry.
- Undo for the latest play in the selected set.
- Local JSON backup export.
- CSV roster import (export the `Roster` tab from Google Sheets as CSV; expected columns: `Player #`, `Player Name`, `Active`).

## Not yet included
- Google Sheets synchronization and shared-team download/handoff. That is Stage 2 and must be implemented before using this as the live team record.
- Cross-phone transfer of unsynced match data. Keep the recording phone until the event is finished and the future Sync step confirms upload.

## Hosting requirements
Host the contents of this folder at the root of an HTTPS static site. GitHub Pages is suitable. Do not open `index.html` as a local file; service workers require HTTPS (or localhost).

## Install
- iPhone: open the HTTPS site in Safari, tap Share, then Add to Home Screen.
- Android: open the HTTPS site in Chrome, use Install app / Add to Home screen.
- Launch the installed icon once while online so the service worker can cache the app shell. Then test airplane mode.

## Clean test
The app's IndexedDB starts empty on each new browser/device. Import the existing roster CSV. No historical match records are imported. The existing Google Sheet is not modified by this prototype.

## Important
This is a test build. Do not use it as the sole official record until Stage 2 sync, backup/restore, and multi-device handoff have been completed and tested.
