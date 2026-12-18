# CFA L2 Revision
A minimalist personal Level II revision PWA. No accounts, analytics, external fonts or external runtime dependencies.

## Install on iPhone (GitHub Pages)
1. Unzip `CFA-L2-Revision.zip` on your computer. Create a new **public** GitHub repository, e.g. `cfa-l2-revision` (the free GitHub Pages option requires a public repository). Upload the files inside the ZIP to the repository root, including `index.html`, `sw.js`, `manifest.webmanifest`, the three PNG icons, `LICENSE`, and all JS/CSS files. Do not upload a ZIP by itself. Commit changes.
2. In the repository's Settings > Pages, select Deploy from a branch, `main`, `/ (root)`, then Save. GitHub will display your published HTTPS link when deployment succeeds.
3. Open the HTTPS link in Safari on the iPhone. Tap Share > Add to Home Screen; enable Open as Web App if offered. Tap Add. Open the new app while connected to the internet. Wait until it displays **Offline ready** (if necessary, close and reopen while connected).
4. Enable aeroplane mode, turn Wi-Fi off, close and reopen the app from its icon, and complete a quiz. Reopen again to check progress is retained. If that fails, reopen online and check the offline status and deployment files.
5. Export progress periodically in Settings. Your browser may clear its local data; the backup is the recovery method. No personal results are published to GitHub: they stay in local storage on the device unless you export them.

## Features
- 1,095 original Level II Finch questions: 87 conceptual and 1,008 numeric variants from 21 families.
- 21 original multiple-choice formula recall questions derived from the same calculation families.
- Multiple topic selection, random sampling across question families and answer order. Repeated numerical families only occur once all eligible families have had a chance to appear. This makes the mixed quiz more conceptual than uniform random sampling from 1,095 variants.
- Custom quantities, quick fire, formula recall, review mistakes, pause/resume, progress and JSON backup/restore.
- System light/dark theme. No spaced-repetition scheduler, confidence tracker or gamification.

## Updating later
`bank.js` holds original question records; `formulas.js` holds new formula questions. Keep existing IDs stable to preserve saved progress. The expected record shape is `{id, topic, family, q, choices:[correct,wrong1,wrong2], full, numeric, formula?}`. Update the bank count labels if adding questions and change the cache version in both `sw.js` and `app.js` on each release. Back up progress before upgrades; keep the same URL to retain local storage.

## Testing and attribution
Phone-sized Chromium UI tests passed using inline assets and simulated local storage persistence: mixed topics, three-option questions, scoring, explanation, resume, mistake retry, formula recall, quick fire, custom count, backup/restore. The sandbox blocked both HTTP and file navigation, so live service-worker caching, native browser storage and iPhone Safari remain unverified; test after hosting. Source question text is preserved but not independently audited against the complete 2027 curriculum. This is not an official CFA Institute or Kaplan product.

Based on Finch CFA Practice by Finch contributors (MIT licence); original licence included. The interface and formula recall questions are customised for personal revision.
