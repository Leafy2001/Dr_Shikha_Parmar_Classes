# Dr. Shikha Parmar Classes — Study Material

A lightweight static website for GitHub Pages. Lecture information is loaded from `videos.csv` every time the page is opened. No framework, backend, database, or build process is required.

## Files

- `index.html` — website layout, search, thumbnails, pagination and popup.
- `videos.csv` — lecture list and document links. Keep this file in the same folder as `index.html`.

## CSV format

The first row contains column headings. Use these columns:

1. **Video URL** — YouTube video URL (required).
2. **Video Title** — title displayed on the lecture tile (recommended).
3. **Keywords** — optional search terms such as subject, chapter, class or topic.
4. **Any further columns** — document links. The column heading becomes the document label in the popup.

Example:

```csv
Video URL,Video Title,Keywords,Chapter Notes (PDF),Practice Questions (PDF),Extra Reading
https://www.youtube.com/watch?v=VIDEO_ID,Human Circulatory System,biology heart blood,https://example.com/notes.pdf,https://example.com/questions.pdf,https://example.com/reading.pdf
```

Replace the example URLs with real links. Add one row per lecture. Add more document columns whenever needed. Leave a cell blank if that lecture does not have that document. If a document cell needs multiple URLs in the same category, separate them with commas. Excel will automatically wrap that CSV cell in quotes when you save as CSV UTF-8. The popup will show them as separate links labelled with the category and a number (for example, `Chapter Notes (PDF) 1`, `Chapter Notes (PDF) 2`). The older `|` separator is also supported.

**CSV tips:**
- In Excel, choose **Save As → CSV UTF-8 (Comma delimited) (*.csv)**.
- When a cell contains multiple links separated by commas, Excel should quote that entire cell in the exported CSV. Do not remove those surrounding quotes.
- If a title, keyword or URL contains a comma, Excel will quote the cell automatically. Keep those quotes in the CSV.
- Use publicly accessible document URLs. Google Drive files must be shared so anyone with the link can view them.
- Keep the header names as shown, especially `Video URL`, `Video Title` and `Keywords`.

## How updates appear

The website fetches `videos.csv` each time a visitor opens or refreshes the page, using a cache-busting request so it asks for the latest file. After editing the Excel sheet, save it as `videos.csv` and upload/commit that file to the same GitHub repository. The website code does not need to change when adding lectures or document columns.

## Website features

- 6 videos per page, with numbered pagination above and below the tiles.
- 3 columns on desktop, 2 on medium screens, and 1 on small mobile screens.
- YouTube thumbnails are generated from the video URL and lazy-loaded.
- Video playback is only loaded when a tile is clicked.
- Search filters lecture titles and keywords instantly.
- The popup shows the video and all document links for that row.

## Publish on GitHub Pages

1. Create a GitHub repository.
2. Upload both `index.html` and `videos.csv` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. GitHub will provide the published website URL.

When updating content later, upload the newly exported `videos.csv` to GitHub. You do not need to edit `index.html`.
