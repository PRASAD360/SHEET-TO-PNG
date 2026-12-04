# Formatted Sheet to PNG

Export any formatted Google Sheets cell range directly into a **PNG** image via a dynamic URL—hosted 100% on GitHub Pages with zero backend servers.

**Base URL:** `https://prasad360.github.io/SHEET-TO-PNG/`

---

## Features

- **Exact Sheet Formatting:** Preserves background colors, cell borders (solid, medium, thick, double, dashed, dotted), font styles (bold, italic, underline, strikethrough, font family, size, color), text alignments, text wrapping, merged cells, and exact column widths/row heights.
- **Zoom or Exact Pixel Resolution:** Choose between proportional scaling (`zoom=2.5`) or exact pixel dimensions (`res=1000x900`).
- **Nearest Target File Size (`size` in KB):** Uses binary search scaling and color quantization so the output PNG file size lands as close as possible to your target KB (e.g., `size=100`).
- **Dynamic Cell-Based Filenames:** Read the output filename directly from a sheet cell or range using `name_cell` (including cross-tab references like `Sheet2!A1`).
- **Auto-Download & Live Preview:** Automatically triggers a PNG download, displays an on-page preview, and includes a manual **Download PNG** button.

---

## URL Parameters

| Parameter | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `id` | Yes | — | Google Spreadsheet ID (found between `/d/` and `/edit` in your sheet URL). |
| `tab` | No* | First tab | Exact worksheet tab name (e.g., `QUARY`). |
| `gid` | No* | `0` | Numeric tab ID from the sheet URL (`#gid=...`). Used if `tab` is omitted. |
| `range` | No | `A1:L39` | Cell range to capture (e.g., `A1:L39`). |
| `zoom` | No** | `2.5` | Proportional scale multiplier from `0.25` to `6` (e.g., `zoom=2.5`). |
| `res` | No** | — | Exact pixel dimensions (`WidthxHeight`, e.g., `res=1000x900`, `50`–`8000` px) *(alias: `resolution`)*. |
| `fit` | No | `contain` | When using `res=`: `contain` (preserves aspect ratio) or `stretch`. |
| `size` | No | — | Target nearest file size in **KB** (e.g., `size=100`) *(aliases: `kb`, `target_kb`)*. |
| `name_cell` | No | — | Cell or range to read the PNG filename from (e.g., `A1`, `A1:B1`, or `OtherTab!B2`) *(alias: `name_range`)*. |
| `name` | No | `Tab_Range` | Static fallback filename if `name_cell` is omitted or empty (`.png` added automatically). |
| `gridlines` | No | `false` | Set to `true` to draw faint default spreadsheet gridlines. |

*\*If neither `tab` nor `gid` is provided, the first tab of the spreadsheet is exported.*  
*\*\*Mutual Exclusivity Rule: Use either `zoom=` OR `res=` in a single URL, not both together.*

---

## Usage Examples

### 1. Nearest `100 KB` PNG + Dynamic Filename from Cell `A1`
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&size=100&name_cell=A1](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&size=100&name_cell=A1)
```

### 2. Exact `1000×900` Resolution (`~100 KB`)
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&res=1000x900&size=100&name_cell=A1](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&res=1000x900&size=100&name_cell=A1)
```

### 3. Ultra-Low `200×400` Resolution
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&res=200x400&name_cell=A1](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=QUARY&range=A1:L39&res=200x400&name_cell=A1)
```

### 4. High-Resolution Zoom Export (No File Size Limit)
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&gid=2112637115&range=A1:L39&zoom=3&name=Report_HD](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&gid=2112637115&range=A1:L39&zoom=3&name=Report_HD)
```

---

## Generate Dynamic Links Inside Google Sheets

Use this formula inside any Google Sheet cell to generate clickable PNG download links dynamically:

```excel
="[https://prasad360.github.io/SHEET-TO-PNG/?id=](https://prasad360.github.io/SHEET-TO-PNG/?id=)" & A1 & "&tab=" & ENCODEURL(B1) & "&range=" & C1 & "&size=100&name_cell=D1"
```

---

## Setup & Self-Hosting

1. **Enable Google Sheets API:**
   - Open [Google Cloud Console](https://console.cloud.google.com/), select your project, and enable **Google Sheets API** under **APIs & Services → Library**.
2. **Create an API Key:**
   - Go to **APIs & Services → Credentials → + Create Credentials → API key**.
   - *(Recommended)* Restrict the key under **API restrictions** to `Google Sheets API` and under **Website restrictions** to `https://YOUR_USERNAME.github.io/*`.
3. **Configure `index.html`:**
   - Paste your API key into `const API_KEY = "YOUR_API_KEY";` inside the `<script>` tag in `index.html`.
4. **Share Your Google Sheet:**
   - Click **Share** on your Google Sheet and set general access to **Anyone with the link (Viewer)**.
5. **Deploy on GitHub Pages:**
   - Go to your repository **Settings → Pages**, select **Deploy from a branch** (`main` / `/root`), and save.
