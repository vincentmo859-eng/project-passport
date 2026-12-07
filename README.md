# PROJECT PASSPORT — China Edition

Collect moments, not just destinations.

## Deploy (free static hosting)
1. Extract this ZIP. Create a GitHub repository named `project-passport`.
2. Upload the files inside the extracted folder into the repository root. Commit them. Do not upload backup JSON or personal media.
3. In repository Settings > Pages choose Deploy from a branch, main, / (root), and Save. GitHub Pages availability depends on your repository visibility and plan.
4. Open the published HTTPS URL shown in Pages settings. Create a trip. Wait until the sidebar says Offline ready. Reload once, then test with airplane mode before travel.
5. On iPad or iPhone, open the published URL in Safari, tap Share > Add to Home Screen (enable Open as Web App if offered), and open the installed app while online. Confirm Offline ready there too. Create/import your data in that installed instance. On Mac, use Safari or Chrome.

Do not simply double-click index.html for offline installation: service workers require HTTPS or localhost. For local development, run `python3 -m http.server 8000` in this folder, then visit http://localhost:8000.

## Features and limitations
- All trip records and original media blobs reside in IndexedDB; only theme and selected trip use localStorage. There is no analytics or network API. GitHub receives code only if you upload code only. The static hosting provider may log page requests.
- Storage is browser-managed and not guaranteed permanent. Browser clearing, private browsing, OS eviction, and changing the domain can remove or isolate data. Home Screen web apps may have separate storage from Safari. Export backups to Files frequently. Backups are unencrypted JSON with base64 media; very large videos may exceed memory or storage limits. Restore replaces all data after confirmation. Test backup and restore with a small test trip first.
- Photo compression is optional JPEG conversion, may strip metadata and transparency; unsupported files are kept as originals. Video is not transcoded. Playback depends on browser codecs.
- The map uses original coarse schematic continent polygons, not precise geographic boundaries. Coordinates are manual and routes are straight lines, not navigation directions. The recap uses recorded dates and entries; subjective awards are editable selections or explicitly labeled proxies. Exported cards are PNG text cards, not video edits. Time capsules are date-gated in the interface, not encrypted. Reminders are in-app only. Documentary presentation is manual, with fullscreen where supported; it does not render a movie. Soundtrack is a manual catalog, not music playback.
- No hard entry count limit is imposed, but available browser storage limits the archive. No actual passport or identity documents are requested.
- JavaScript syntax checked; full Safari/iPad and real-world offline installation testing not performed. Verify before relying on it abroad.
