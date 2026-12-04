# Google Drive & Sheet Exporter (PNG / JPG / JPEG / PDF)

Convert **Google Sheets**, **Google Docs**, **Google Slides**, **Google Drawings**, **Drive PDFs**, and **Drive Images** into **PNG**, **JPG**, **JPEG**, or **PDF** directly through a dynamic URL—hosted 100% on GitHub Pages with zero backend servers.

**Live Tool URL:** `https://prasad360.github.io/SHEET-TO-PNG/`

---

## Supported Google Drive File Types

Simply pass `?id=FILE_ID`—the tool automatically detects the file type via Google Drive API:

| Drive File Type | Supported Outputs | Supported Controls |
| :--- | :--- | :--- |
| **Google Sheets** | `png`, `jpg`, `jpeg`, `pdf` | `tab`, `gid`, `range`, `name_cell`, `zoom` / `res`, `size` (KB) |
| **Google Docs** | `png`, `jpg`, `jpeg`, `pdf` | `page`, `zoom` / `res`, `size` (KB), `name` |
| **Google Slides & Drawings** | `png`, `jpg`, `jpeg`, `pdf` | `page`, `zoom` / `res`, `size` (KB), `name` |
| **Drive PDF Files** | `png`, `jpg`, `jpeg`, `pdf` | `page`, `zoom` / `res`, `size` (KB), `name` |
| **Drive Images (`PNG`, `JPG`, `WEBP`)** | `png`, `jpg`, `jpeg`, `pdf` | `zoom` / `res`, `size` (KB), `name` |

---

## URL Parameters

| Parameter | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `id` | Yes | — | Google Drive File ID or Spreadsheet ID (`/d/FILE_ID/...`). |
| `format` | No | `png` | Output file format: `png`, `jpg`, `jpeg`, or `pdf`. |
| `tab` | No | First tab | *(Google Sheets only)* Worksheet tab name (e.g., `QUARY`). |
| `gid` | No | `0` | *(Google Sheets only)* Numeric tab ID (`#gid=...`). Used if `tab` is omitted. |
| `range` | No | `A1:L39` | *(Google Sheets only)* Cell range to capture (e.g., `A1:L39`). |
| `page` | No | `1` | *(Docs, Slides, Drawings, PDFs)* Page or slide number to export. |
| `zoom` | No* | `2.5` | Scale multiplier (`0.25` to `6`, e.g., `zoom=2.5`). |
| `res` | No* | — | Exact pixel dimensions (`WidthxHeight`, e.g., `res=1000x900`). |
| `size` | No | — | Target nearest file size in **KB** (e.g., `size=100`). |
| `name_cell` | No | — | *(Google Sheets only)* Cell or range to read the filename from (e.g., `A1`). |
| `name` | No | Drive Title | Custom output filename (extension is added automatically). |
| `fit` | No | `contain` | When using `res=`: `contain` (preserves aspect ratio) or `stretch`. |
| `gridlines` | No | `false` | *(Google Sheets only)* Set to `true` to show default gridlines. |

*\*Mutual Exclusivity Rule: Use either `zoom=` OR `res=` in a single URL, not both together.*

---

## Ready-to-Use Examples

### 1. Google Sheet Range → Nearest `100 KB` PNG (Dynamic Name from Cell `A1`)
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&format=png&size=100&name_cell=A1](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&format=png&size=100&name_cell=A1)
```

### 2. Google Sheet Range → Exact `1000×900` JPG (`~100 KB`)
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&format=jpg&res=1000x900&size=100&name_cell=A1](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&format=jpg&res=1000x900&size=100&name_cell=A1)
```

### 3. Google Doc or Slide → Page 1 as Compressed PDF (`~100 KB`)
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_DOC_OR_SLIDE_ID&page=1&format=pdf&size=100](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_DOC_OR_SLIDE_ID&page=1&format=pdf&size=100)
```

### 4. Drive PDF → Page 2 as HD PNG
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_PDF_FILE_ID&page=2&format=png&zoom=2.5](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_PDF_FILE_ID&page=2&format=png&zoom=2.5)
```

### 5. Drive Image → Resize to `800×600` JPEG under `80 KB`
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_IMAGE_FILE_ID&format=jpeg&res=800x600&size=80](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_IMAGE_FILE_ID&format=jpeg&res=800x600&size=80)
```

---

## Setup Guide

1. **Enable APIs in Google Cloud Console:**
   - Open [Google Cloud Console](https://console.cloud.google.com/), select your project, and enable both **Google Sheets API** and **Google Drive API** under **APIs & Services → Library**.
2. **Configure API Key:**
   - Go to **APIs & Services → Credentials**, create or edit your API key, and ensure both **Google Sheets API** and **Google Drive API** are permitted.
   - *(Recommended)* Restrict website usage to `https://YOUR_USERNAME.github.io/*`.
3. **Add Key to `index.html`:**
   - Paste your API key into `const API_KEY = "YOUR_API_KEY";` in `index.html`.
4. **File Permissions:**
   - Set sharing on your Google Sheet, Doc, Slide, PDF, or Image to **Anyone with the link (Viewer)**.
5. **Host on GitHub Pages:**
   - Enable GitHub Pages from **Settings → Pages** (`main` branch / `/root`).
