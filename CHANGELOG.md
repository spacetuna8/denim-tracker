# Changelog

## denim-v45 — 2026-12-14

Added
- Pair status: edit a pair to mark it Wearing, Retired or Sold. Retired and sold pairs leave the Rack (a link below the list opens the Ledger) but keep all their history in the Ledger, the calendar and the totals, tagged Retired / Sold. They never show as wash due.
- Stored as an optional `status` field (`"retired"` or `"sold"`). Pairs you're wearing have no field, so existing data and older backups import exactly as before.

## denim-v44 — 2026-12-14

Fixes
- Service worker: on update it now deletes only its own old caches (`denim-…`). Before, it also deleted GymTracker's offline copy, which shares cache storage on spacetuna8.github.io, so GymTracker could fail to open without signal.
- Photos of deleted pairs, or of pairs replaced by an import, no longer stay in storage for good. They are removed at launch, except while unreadable saved data is on the phone, and never if a kept copy of your data (pre-import or pre-update) still points to them.
- If the saved data can't be read, the app now says so instead of showing an empty rack. Ledger › Data & backup can export the unreadable copy as a text file, or remove it.
- Editing a pair asks before saving a purchase date that is after the first logged wear or wash.
- Calendar › Year: month rows are 44 px tall, easier to tap.

Other
- `.gitignore` is active (it had been uploaded under the name `download`).
- Code tidy-up with no change in behaviour: duplicate CSS and unused icon classes removed, ticket codes removed from comments, one helper for reading the pairs list, and the vibration call removed (iPhone Safari has no vibration API).

## denim-v43 — 2026-12-14

Fixes
- Price accepts `CHF 320` again (lost in a later upload), plus `320 CHF` and `320.–`.
- Text fields no longer make Safari zoom in when iOS Text Size is set smaller than the default.

Changed
- Log another day: starts at yesterday. If the picked date is already logged, the button reads − Wear / − Wash and removes exactly that date (with Undo). The picked date stays while you're on the pair.
- The Rack and the photo strip show small thumbnails (made once, in the background) instead of full-size photos. Less memory, smoother scrolling with many photos. Backups are unchanged.

Docs
- README: correct update steps (only `CACHE` in `sw.js` needs bumping) and how to avoid uploading an older copy over newer code.

## denim-v42 — 2026-12-14

Fixes
- Adding a photo after the app sat in the background works again. The reconnect from v41 had been lost in a later upload, so it failed with "Photo storage is full". That message now only appears when storage really is full.

Added
- Backup reminder: Ledger › Data & backup shows when you last exported a JSON backup and whether iOS has protected the app's storage. If the last backup is more than 14 days old, a reminder with a BACK UP button appears at launch (at most once a week).

## denim-v41 — 2026-11-17

Fixes
- Price field accepts a Swiss comma (`320,50`), `1'200` and `CHF 320`. An unreadable price no longer saves as empty and wipes the stored price; the form asks for a valid number instead.
- Adding a photo after the app sat in the background: when iOS has dropped the IndexedDB connection, the app reconnects instead of storing a full-size copy in localStorage (which filled storage and made "Wear today" fail). If IndexedDB is really unavailable, the fallback copy is kept small (640 px).
- Update reload no longer interrupts the photo viewer, a confirm dialog, an Undo/Save toast, or a running photo add, export or import. It waits until they're done.
- Export JSON builds the file photo by photo instead of as one giant string, so large backups don't run the iPhone out of memory. The file content is unchanged and imports as before.
- Service worker: with bad signal the app opens from the cache after 3 s instead of waiting for the network to time out; a GitHub Pages error page (e.g. 404 during a deploy) no longer replaces the app; installing a new version always stores the new `index.html`, not a copy from the HTTP cache.

Added
- Version label in Ledger › Data & backup (matches `CACHE` in `sw.js`).

Other
- Icons recompressed losslessly (512 px: 586 → 410 KB, 180 px: 74 → 52 KB, pixel-identical). `icon-512.png` is also declared as a maskable icon (Android; no change on iPhone).
