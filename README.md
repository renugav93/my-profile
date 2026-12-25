# My Learning Journey — Student Portfolio

A responsive, Google-inspired student portfolio with a weekly observation journal.

## Files

- `index.html` — page structure and sections
- `style.css` — layout, colours, responsive design and dark mode
- `script.js` — navigation, search, journal rendering and add-observation form
- `data/observations.json` — published observation records

## Run it locally

Because the website loads JSON using `fetch()`, open it through a local web server rather than double-clicking `index.html`.

### Option 1: VS Code Live Server
1. Extract this folder.
2. Open the folder in VS Code.
3. Install the **Live Server** extension if needed.
4. Right-click `index.html` and choose **Open with Live Server**.

### Option 2: Python
From this folder, run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Add a weekly observation

1. Open the website and go to **Journal**.
2. Click **New observation**.
3. Enter a title, date, summary and full observation.
4. Save it. It is stored in the current browser's local storage.
5. Click **Export journal JSON**.
6. Replace `data/observations.json` with the downloaded file.
7. Commit and push the change to GitHub.

The updated JSON file becomes the published journal data after your GitHub Pages deployment updates.
