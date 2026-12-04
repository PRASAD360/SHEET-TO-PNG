# Sheet to PNG

Convert any Google Sheets cell range into a formatted PNG image directly through a dynamic URL—hosted 100% on GitHub Pages with zero backend servers.

**Base URL:** `https://prasad360.github.io/SHEET-TO-PNG/`

---

## Features

- **Full Sheet Formatting:** Preserves background colors, cell borders (solid, medium, thick, dashed, dotted), font styles (bold, italic, underline, strikethrough, size, family), text alignments, text wrapping, merged cells, and exact column widths/row heights.
- **Dynamic URL Controls:** Change Spreadsheet ID, Tab Name or GID, Cell Range, Resolution, and Output Filename directly in the URL.
- **Ultra-Low Mode (`<100 KB`):** Pass `res=ultralow` to automatically quantize colors and scale dimensions so the downloaded PNG stays strictly under **100 KB**.
- **Dynamic Cell-Based Filenames:** Automatically name the downloaded PNG from the value of a specific cell or range in your sheet using `name_cell`.
- **Auto-Download + Preview:** Displays a live preview on the page, triggers an automatic download, and provides a manual **Download PNG** button.

---

## URL Parameters

| Parameter | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `id` | Yes | — | Google Spreadsheet ID (found between `/d/` and `/edit` in your sheet URL). |
| `tab` | No* | First tab | Exact name of the worksheet tab (e.g., `Sheet1`). |
| `gid` | No* | `0` | Numeric tab ID from the URL (`#gid=...`). Used if `tab` is not provided. |
| `range` | No | `A1:L39` | Cell range to capture (e.g., `A1:H25`). |
| `res` | No | `2.5` | Resolution scale from `0.3` to `6`, or `ultralow` for `<100 KB` compressed output. |
| `max_kb` | No | — | Custom maximum file size target in KB (e.g., `80`). |
| `name_cell` | No | — | Cell or range to read the PNG filename from (e.g., `A1`, `A1:B1`, or `OtherTab!B2`). |
| `name` | No | `Tab_Range` | Static fallback filename if `name_cell` is omitted or empty. |
| `gridlines` | No | `false` | Set to `true` to show faint default spreadsheet gridlines. |

*\*If neither `tab` nor `gid` is passed, the first tab of the spreadsheet is exported.*

---

## Usage Examples

### 1. Standard HD Export (with Tab Name)
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=Sheet1&range=A1:L39&res=2.5&name=Report_01](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=Sheet1&range=A1:L39&res=2.5&name=Report_01)
```

### 2. Ultra-Low Size (`<100 KB`) + Dynamic Filename from Cell `A1`
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&gid=2112637115&range=A1:L39&res=ultralow&name_cell=A1](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&gid=2112637115&range=A1:L39&res=ultralow&name_cell=A1)
```

### 3. High-Resolution Print Export (Custom Max KB)
```text
[https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=Invoice&range=B2:G30&res=4&name_cell=Invoice!C3](https://prasad360.github.io/SHEET-TO-PNG/?id=YOUR_SHEET_ID&tab=Invoice&range=B2:G30&res=4&name_cell=Invoice!C3)
```

---

## Generate Dynamic Links Inside Google Sheets

Use this formula inside any cell to generate clickable PNG download links dynamically:

```excel
="[https://prasad360.github.io/SHEET-TO-PNG/?id=](https://prasad360.github.io/SHEET-TO-PNG/?id=)" & A1 & "&tab=" & ENCODEURL(B1) & "&range=" & C1 & "&res=ultralow&name_cell=D1"
```

---

## Setup & Self-Hosting

1. **Enable Google Sheets API:**
   - Open [Google Cloud Console](https://console.cloud.google.com/), select or create a project, and enable **Google Sheets API** from **APIs & Services → Library**.
2. **Create an API Key:**
   - Go to **APIs & Services → Credentials → + Create Credentials → API key**.
   - *(Recommended)* Restrict the key under **API restrictions** to `Google Sheets API` and under **Website restrictions** to `https://YOUR_USERNAME.github.io/*`.
3. **Configure `index.html`:**
   - Paste your API key into the `API_KEY` constant at the top of the `<script>` tag in `index.html`.
4. **Share Your Google Sheet:**
   - Click **Share** on your Google Sheet and set general access to **Anyone with the link (Viewer)**.
5. **Deploy on GitHub Pages:**
   - Go to your repository **Settings → Pages**, select **Deploy from a branch** (`main` / `/root`), and save.
