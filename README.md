# Google Scholar Library Bulk PDF Downloader

A lightweight **Tampermonkey userscript** that helps you batch-download PDFs from your **Google Scholar Library**, using **paper titles as filenames** and giving you full control over what gets downloaded.

This script is designed for researchers who already curate papers in Google Scholar and want a faster, more organized way to download available PDFs.

---

## Purpose

Google Scholar is great for discovering and saving papers, but downloading PDFs one by one from your library is slow and tedious.  
This userscript bridges that gap by turning your **Google Scholar Library** into a controllable download list.

The script does **not** scrape Scholar, bypass paywalls, or guess PDF locations. It only works with PDFs that Scholar already exposes via visible `[PDF]` links.

---

## Features

- Works **only on Google Scholar Library pages** (`scilib=1`)
- Detects all papers in your library that have visible PDF links
- Floating panel UI with:
  - Individual selection checkboxes
  - Select all / deselect all buttons
- Downloads PDFs using **paper titles as filenames**
- Automatically sanitizes filenames for filesystem safety
- Uses the browser’s native download mechanism (stable and fast)
- No external dependencies
- No background scraping or automation

---

## Intended Workflow

1. Search for papers on **Google Scholar**
2. Save relevant papers to **My Library**
3. Open **My Library**
4. Use this script to:
   - Review which PDFs are available
   - Select exactly which papers you want
   - Download them in one batch

This keeps **discovery**, **selection**, and **downloading** clearly separated — ideal for literature reviews, systematic reviews, and large reading lists.

---

## Installation

1. Install **Tampermonkey** (Chrome, Edge, or Firefox)
2. Create a new userscript
3. Paste the script code into the editor
4. Save the script
5. Go to **Google Scholar → My Library**
6. Reload the page

You should see a **“📚 Library PDF Downloader”** button in the bottom-right corner.

---

## Usage

1. Click **📚 Library PDF Downloader**
2. Review the list of detected papers
3. Select or deselect papers as needed
4. Click **⬇ Download selected PDFs**
5. PDFs will download using paper titles as filenames

The download location is controlled by your browser’s download settings.

---

## Filename Behavior

- Filenames are derived from the **visible paper title**
- Scholar labels (e.g. `whq`, `sans gen`) are excluded
- Illegal filesystem characters are removed automatically
- Long titles are truncated to avoid path-length issues

Example output:

A taxonomy of illocutionary acts.pdf
Theories of Reference and Linguistic Relativity.pdf


---

## Permissions

The script uses only:

- `GM_download` — to trigger browser downloads

It does **not** make cross-origin requests, scrape external sites, or collect any data.

---

## Limitations

- Only downloads PDFs that are already linked in Scholar
- Does not bypass paywalls or authentication
- Only works on **Google Scholar Library pages**
- Folder selection is handled by the browser, not the script

These limitations are intentional to ensure stability and transparency.

---

## License

MIT License

You are free to use, modify, and distribute this script.

---

## Disclaimer

This project is not affiliated with or endorsed by Google.  
Google Scholar is a trademark of Google LLC.
