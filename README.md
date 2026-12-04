# Formatted Sheet Export (PNG / JPG / JPEG / PDF)

Export any formatted Google Sheets range directly into **PNG**, **JPG**, **JPEG**, or **PDF** via a dynamic URL—hosted 100% on GitHub Pages with zero backend servers.

**Base URL:** `https://prasad360.github.io/SHEET-TO-PNG/`

---

## Features

- **Exact Sheet Formatting:** Preserves background colors, cell borders (solid, medium, thick, double, dashed, dotted), font styles (bold, italic, underline, strikethrough, font family, size, color), alignments, text wrapping, merged cells, and exact column widths/row heights.
- **4 Output Formats:** Export as `png`, `jpg`, `jpeg`, or single-page `pdf` using the `format` parameter.
- **Zoom or Exact Pixel Dimensions:** Choose between proportional scaling (`zoom=2.5`) or exact pixel resolution (`res=1000x900`).
- **Nearest Target File Size (`size` in KB):** Automatically optimizes quality, color quantization, and scale so the output file lands as close as possible to your target KB (e.g., `size=100`).
- **Dynamic Cell-Based Filenames:** Pull the output filename directly from one or more sheet cells using `name_cell`.
- **Auto-Download & Live Preview:** Automatically triggers a download, renders an on-page preview, and provides a manual download button.

---

## URL Parameters

| Parameter | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `id` | Yes | — | Google Spreadsheet ID (found between `/d/` and `/edit` in your sheet URL). |
| `format` | No | `png` | Output format: `png`, `jpg`, `jpeg`, or `pdf` *(aliases: `ext`, `type`)*. |
| `tab` | No* | First tab | Exact worksheet tab name (e.g., `QUARY`). |
| `gid` | No* | `0` | Numeric tab ID from the sheet URL (`#gid=...`). Used if `tab` is omitted. |
| `range` | No | `A1:L39` | Cell range to export (e.g., `A1:L39`). |
| `zoom` | No** | `2.5` | Scale multiplier from `0.25` to `6` (e.g., `zoom=2.5`). |
| `res` | No** | — | Exact pixel dimensions (`WidthxHeight`, e.g., `res=1000x900`, `50`–`8000` px) *(alias: `resolution`)*. |
| `fit` | No | `contain` | When using `res=`: `contain` (preserves aspect ratio) or `stretch`. |
| `size` | No | — | Target nearest file size in **KB** (e.g., `size=100`) *(aliases: `kb`, `target_kb`)*. |
| `name_cell` | No | — | Cell or range to read the filename from (e.g., `A1`, `A1:B1`, or `OtherTab!B2`) *(alias: `name_range`)*. |
| `name` | No | `Tab_Range` | Static fallback filename if `name_cell` is omitted or empty. |
| `gridlines` | No | `false` | Set to `true` to show faint default spreadsheet gridlines. |

*\*If neither `tab` nor `gid` is provided, the first tab of the spreadsheet is exported.*  
*\*\*Mutual Exclusivity Rule: Use either `zoom=` OR `res=` in a single URL, not both together.*

---

## Usage Examples

### 1. PNG Export with Nearest `100 KB` Size & Dynamic Cell Filename
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&format=png&size=100&name_cell=A1](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&format=png&size=100&name_cell=A1)
```

### 2. JPG Export at Exact `1000×900` Resolution (`~100 KB`)
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&format=jpg&res=1000x900&size=100&name_cell=A1](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&format=jpg&res=1000x900&size=100&name_cell=A1)
```

### 3. PDF Export (`~100 KB`)
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&format=pdf&size=100&name_cell=A1](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&format=pdf&size=100&name_cell=A1)
```

### 4. High-Resolution Zoom Export (No Size Limit)
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&gid=2112637115&range=A1:L39&format=png&zoom=3&name=Report_HD](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&gid=2112637115&range=A1:L39&format=png&zoom=3&name=Report_HD)
```

---

## Generate Dynamic Links Inside Google Sheets

Use this formula in any Google Sheet cell to generate clickable export links automatically:

```excel
="[https://prasad360.github.io/SHEET-TO-PNG/?id=](https://prasad360.github.io/SHEET-TO-PNG/?id=)" & A1 & "&tab=" & ENCODEURL(B1) & "&range=" & C1 & "&format=png&size=100&name_cell=D1"
```

---

## Setup & Self-Hosting

1. **Enable Google Sheets API:**
   - Open [Google Cloud Console](https://console.cloud.google.com/), select your project, and enable **Google Sheets API** under **APIs & Services → Library**.
2. **Create an API Key:**
   - Go to **APIs & Services → Credentials → + Create Credentials → API key**.
   - *(Recommended)* Restrict the key under **API restrictions** to `Google Sheets API` and under **Website restrictions** to `https://YOUR_USERNAME.github.io/*`.
3. **Add API Key to `index.html`:**
   - Paste your key into `<meta name="api-key" content="YOUR_API_KEY">` at line 6 of `index.html`.
4. **Share Your Google Sheet:**
   - Click **Share** on your Google Sheet and set general access to **Anyone with the link (Viewer)**.
5. **Deploy on GitHub Pages:**
   - Go to your repository **Settings → Pages**, select **Deploy from a branch** (`main` / `/root`), and save.
