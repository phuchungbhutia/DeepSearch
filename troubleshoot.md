# Troubleshooting — DeepSearch

Every problem hit while building/running DeepSearch, with cause and the fix that shipped (or, where marked OPEN, the known blocker that remains). Read this before debugging — most traps are environment-specific and repeat.

## 1. 3. Build & typecheck
### 3.1 README and other text files were UTF-16LE, rendering as `��# DeepSearch` on GitHub
- **Problem:** `README.md` (and the pattern extends to files saved by the same editor workflow) was encoded UTF-16LE with a BOM, so GitHub/raw views showed spaced-out garbled text instead of Markdown.
- **Cause:** Files saved from a Windows editor defaulting to UTF-16 (`Unicode` encoding).
- **Fix:** README rewritten as UTF-8 documents in this pass (contents regenerated from the actual tree). Keep new text files UTF-8; if an editor defaults to UTF-16, change its encoding setting.

### 3.2 `index2.html` linked `styles.css`, but the file is `style.css` (404, unstyled page)
- **Problem:** The advanced page's stylesheet link pointed at a nonexistent plural filename while the repo ships `style.css`, so `index2.html` rendered unstyled.
- **Cause:** Rename in one place only (link or file) during an earlier edit.
- **Fix:** Link corrected to `style.css` to match the committed file.

## 2. 2. Dependencies
### 2.1 No lockfile: `npm ci` impossible and installs non-reproducible
- **Problem:** `package.json` declared express/axios/cors ranges but no `package-lock.json` was committed, so CI could not use `npm ci` and every install could resolve different transitive versions.
- **Cause:** Lockfile was never generated/committed (it was also one careless `.gitignore` away from being excluded).
- **Fix:** Generated `package-lock.json` with npm (`npm install --package-lock-only`) and committed it; verified it is not git-ignored and that `npm ci` passes in a fresh clone.

## 3. 4. Runtime
### 4.1 Hardcoded `localhost:3000` proxy URL/port in three files
- **Problem:** `script.js` fixed `this.proxyUrl = 'http://localhost:3000/api/search'`, and both servers hardcoded `PORT = 3000`, so the stack could not run on another port or behind the Pages deployment without editing source.
- **Cause:** Local-development values committed as constants.
- **Fix:** Servers use `process.env.PORT || 3000`; the UI defaults to the same localhost URL but can be overridden with `window.DEEPSEARCH_PROXY_URL` before `script.js` loads. Note the Pages site is static-only — search still needs the Node proxy.

### 4.2 `server/ftp-scanner.js` is an empty (0-byte) placeholder
- **Problem:** The FTP-scanning feature referenced by older page copy has no implementation file content; anything importing it gets an empty module.
- **Cause:** Stub committed ahead of implementation.
- **Fix:** Left in place and documented as a stub in the README file/script reference rather than pretending it scans FTP servers.

## 4. 7. Publishing & repo
### 7.1 Truncated LICENSE and placeholder API keys in committed code
- **Problem:** `LICENSE` ended mid-sentence at 882 bytes (GitHub: 'Other'), and `script.js` contains `YOUR_GOOGLE_API_KEY`/`YOUR_SEARCH_ENGINE_ID` placeholders. The placeholders are correct practice (no real key is committed) but must be replaced locally to search.
- **Cause:** License pasted incompletely; placeholders left without explanation.
- **Fix:** License replaced with the complete standard MIT text (`Copyright (c) 2026 phuchungbhutia`); README/Troubleshooting now state plainly that the placeholders are intentional and where to supply your own key.

### 7.1 Wrong active `gh` account on a multi-account machine
- **Problem:** `gh auth status` showed the owner account `phuchungbhutia` with `Active account: false` (another account was active), so pushes could have gone to the wrong identity or failed with 403.
- **Cause:** This machine has more than one logged-in GitHub account; `gh` only uses the active one.
- **Fix:** `gh auth switch --user phuchungbhutia`, then confirm with `gh auth status` (owner = Active: true) and `gh api user --jq .login` before any push.

---
*Last updated 2026-12-12 alongside the repository audit/fix pass (manifests, license, CI lint, templated README, fresh-clone verification). Add an entry whenever a problem costs more than 15 minutes to diagnose.*
