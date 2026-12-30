# Dastavez

Save your reusable form answers and local documents once in your browser. **Dastavez** (`v0.7.0`) is a privacy-first browser extension and companion static web vault that helps prepare uploads (photos, signatures, PDFs) to meet size and dimension limits, then lets you review every field before filling a form.

## Overview & Purpose

Online applications frequently ask for the same personal details, academic/job history, and strictly sized image or PDF uploads. Dastavez stores optional answers and files locally inside your own browser using IndexedDB—with no account, no cloud sync, no analytics, and no remote file-conversion service.

It is strictly user-directed: it never clicks **Submit**, leaves agreement checkboxes to you, and shows you the destination site and suggested values before filling.

## Key Features

- **Reusable Profiles & Custom Fields**
  - Built-in **Government**, **Job**, and **Academic** profiles, plus support for adding custom fields.
  - Enter shared core details (name, contact, address) once across every profile, or override them per profile.
- **Local Document Vault**
  - Keep multiple photos, signatures, PDFs, certificates, and identity documents locally in IndexedDB.
- **Local Image & PDF Preparation**
  - Crop, zoom, and rotate photos to match form aspect ratios while keeping the original file intact.
  - Compress/resize JPEGs and reduce PDF size locally to meet file-size limits.
  - PDF flattening requires explicit confirmation and warns that it can remove selectable text, links, and signatures.
- **Review Before Fill**
  - Inspects eligible form fields on the active tab (via `activeTab` and `scripting`) and previews each suggested answer.
  - Skip any field you prefer not to fill, or enter missing values on the spot and optionally tick **Remember** to save them.
  - Supports text inputs, dropdowns, radio choices, simple checkboxes, and dates in the requested format. Agreement checkboxes are always left untouched.
  - Never submits forms automatically; once filled, the receiving site can read the entered values and files immediately.
- **Flexible Extension Window**
  - Launch from the toolbar button, **`Alt+Shift+F`**, or the right-click context menu on any editable field.
  - Opens in a movable, resizable window (one per form) or can be switched to a full tab.
  - Supports drag-and-drop file uploads and preserves unsaved drafts in session memory if the window closes.
- **Optional Local Encryption & Backups**
  - Protect local storage with a passphrase and configurable auto-lock timeout (`15 minutes` by default in the extension).
  - Unlock keys and unsaved drafts for encrypted vaults are held in browser session memory only and cleared when the browser closes.
  - Export and restore independently encrypted backups to move data across browsers or devices. *(There is no passphrase reset.)*
- **Strict Local-Only Content Security Policy**
  - Extension and web vault CSP enforces `connect-src 'none'` and `object-src 'none'`—no remote executable code or outbound network calls.
- **Interactive Demo & Web Vault**
  - `index.html` provides an interactive sample application (including a drag-and-drop demo and a typing speed race against Dastavez).
  - `vault.html` (generated into `dastavez/`) provides a standalone web vault interface separate from extension storage.

## Technologies & Frameworks

- **Vanilla HTML, CSS, and JavaScript** (no frontend framework or `package.json`)
- **WebExtensions Manifest V3** (`background.js` service worker for Chromium; background scripts configured for Firefox in `package-site.py`)
- **IndexedDB** for local browser persistence
- **Mozilla PDF.js** (bundled locally in `vendor/pdf.js` and `vendor/pdf.worker.js`)
- **Bundled Web Fonts (OFL):** Archivo, Bodoni Moda, Caveat, JetBrains Mono (`fonts/`)
- **Python 3** (`package-site.py`) to assemble the static site and deterministic browser extension ZIP archives
- **Node.js + Playwright** (`check.cjs`, `*.test.cjs`) for browser UI and extension automated tests
- **Vercel** (`vercel.json`) configured for static deployment with `"framework": null` and `"outputDirectory": "dastavez"`

## Extension Permissions

Defined in `manifest.json` (no permanent host permissions):

| Permission | Purpose |
| :--- | :--- |
| `activeTab` | Temporary access to the current tab after the user invokes the extension |
| `scripting` | Runs the packaged form scanner and fill logic on the active tab |
| `storage` | Stores unsaved drafts and a time-limited unlock key in session memory |
| `alarms` | Automatically ends the unlock timeout period |
| `contextMenus` | Adds one right-click menu entry on editable fields |

## Installation & Setup

### Option 1: Load the Pre-built Extension Archives

The `dastavez/` directory contains packaged archives for Chromium and Firefox:

- **Chrome / Edge (`dastavez/Dastavez-Chrome.zip`)**
  1. Extract `dastavez/Dastavez-Chrome.zip` into a permanent folder.
  2. Open `chrome://extensions` or `edge://extensions`.
  3. Enable **Developer mode**.
  4. Click **Load unpacked** and select the extracted folder.
- **Firefox (`dastavez/Dastavez-Firefox.zip`)** *(temporary desktop test)*
  1. Extract `dastavez/Dastavez-Firefox.zip`.
  2. Visit `about:debugging#/runtime/this-firefox`.
  3. Click **Load Temporary Add-on** and select `manifest.json`.
  4. Export a backup before restarting Firefox, as temporary add-ons are cleared on restart.

### Option 2: Load Unpacked Directly from Source (Chromium)

1. Clone this repository:
   ```bash
   git clone https://github.com/konaineleo/formfill.git
   cd formfill
   ```
2. Open `chrome://extensions` or `edge://extensions`, enable **Developer mode**, click **Load unpacked**, and select the repository root folder (which contains `manifest.json`).

## Usage

1. Open Dastavez on any HTTP/HTTPS form using the **toolbar icon**, **`Alt+Shift+F`**, or by **right-clicking an editable field**.
2. Go to **Details** to save only the answers you want to reuse.
3. Go to **Files** to add photos, signatures, PDFs, certificates, or identity documents.
4. Use **Backup** to enable optional passphrase encryption, adjust unlock duration, export encrypted backups, restore data, or forget saved site choices.
5. Open **Fill** to inspect the target website and every suggested value, skip fields as needed, adjust/crop files for size limits, and confirm filling manually.

> **Note:** The web vault (`dastavez/vault.html`) and each installed browser extension maintain separate IndexedDB storage. To transfer data between them, export an encrypted backup and restore it in the destination.

## Running Locally & Building

### Serve the Static Site / Web Vault Locally

You can open `index.html` directly or serve the built `dastavez/` directory with any static HTTP server, for example:

```bash
python3 -m http.server 8000 --directory dastavez
```

Then visit `http://localhost:8000` (landing page) or `http://localhost:8000/vault.html` (web vault).

### Rebuild the Static Site and Extension Archives

Requires **Python 3** (standard library only):

```bash
python3 package-site.py
```

This script reads the tracked source files and outputs:
- Static site files and `vault.html` into `dastavez/`
- `dastavez/Dastavez-Chrome.zip`
- `dastavez/Dastavez-Firefox.zip`
- `release.json` (file manifest with sizes and SHA-1 hashes)

## Environment Variables

**No environment variables or API keys are required** to run the Dastavez extension, open the web vault, or build with `package-site.py`.

Optional environment variables are used only by the local **Node.js + Playwright** test scripts (`check.cjs` and `*.test.cjs`):

| Variable | Description |
| :--- | :--- |
| `PW` | Module name or path for Playwright (defaults to `playwright`) |
| `CHROME_BIN` | Path to Chromium/Chrome executable used by page tests (e.g., `check.cjs`, `crop.test.cjs`, `forms.test.cjs`) |
| `FULL_CHROME` | Path to full Chrome executable used by extension-loading tests (e.g., `extension.test.cjs`, `detached.test.cjs`, `features.test.cjs`, `master.test.cjs`, `people.test.cjs`, `remember.test.cjs`, `toolbar.test.cjs`) |
| `PREVIEW` | Optional flag in `check.cjs` to write viewport preview screenshots to the current directory |
| `S` | Optional output directory path for screenshots in `crop.test.cjs`, `detached.test.cjs`, `race.test.cjs`, and `remember.test.cjs` |

Example (page check):

```bash
PW=playwright CHROME_BIN=<path-to-chromium> node check.cjs
```

Example (extension test):

```bash
PW=playwright FULL_CHROME=<path-to-chrome> node extension.test.cjs
```

## Project Structure

```text
.
├── manifest.json           # Manifest V3 extension definition (v0.7.0)
├── background.js           # Extension background service worker / scripts
├── popup.html              # Extension UI (also compiled into dastavez/vault.html)
├── popup.js / popup.css    # Extension popup, review, fill, and vault UI logic
├── vault.js                # Local IndexedDB vault and encryption logic
├── portable.js             # Encrypted backup export and restore
├── catalog.js              # Profile and field definitions
├── fields.js               # Form field matching and formatting helpers
├── files.js                # Document handling and preparation helpers
├── processing.js           # Local image/PDF processing and sizing logic
├── crop.js                 # Image cropping, zoom, and rotation UI
├── index.html              # Static landing page and interactive sample demo
├── privacy.html            # Local-storage and privacy policy page
├── site.js / site.css      # Landing page script and styles
├── desk.js / desk.css      # Interactive sample desk UI and shared styles
├── profile.js              # Sample profile editor for the landing demo
├── play.js                 # Interactive typing-race demo logic
├── package-site.py         # Builds dastavez/, vault.html, ZIPs, and release.json
├── vercel.json             # Static deployment config (outputDirectory: dastavez)
├── check.cjs               # Playwright responsive & interaction check script
├── *.test.cjs              # Playwright unit, matching, vault, and extension tests
├── fonts/                  # Bundled OFL fonts (Archivo, Bodoni Moda, Caveat, JetBrains Mono)
├── icons/                  # Extension icons (16, 32, 48, 64, 96, 128 px)
├── store/                  # Store listing copy, details image, and screenshot template
├── vendor/                 # Bundled Mozilla PDF.js and license
└── dastavez/               # Built static site output, vault.html, and browser ZIPs
```

## Privacy

- All saved answers, documents, selected profiles, and site field choices stay in IndexedDB inside your browser.
- The extension makes no outbound requests to Dastavez servers and has no analytics or ad tracking.
- Loading the hosted static website sends ordinary HTTP requests to the hosting provider (Vercel).
- Details and files are sent **only** to the website you choose when you confirm **Fill**.
- See [`privacy.html`](privacy.html) for the complete privacy policy.
