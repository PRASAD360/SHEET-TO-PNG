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
|
