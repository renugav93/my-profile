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

## Personalise your profile

Open `script.js` and edit the `PROFILE` object near the top:

```js
const PROFILE = {
  name: "Your Name",
  role: "Student",
  department: "Your Department",
  college: "Your College / Institution",
  year: "Your year of study",
  location: "India",
  bio: "Write a short introduction about yourself."
};
```

You can also replace the circular initial avatar with a real image later.

## Add a weekly observation

1. Open the website and go to **Journal**.
2. Click **New observation**.
3. Enter a title, date, summary and full observation.
4. Save it. It is stored in the current browser's local storage.
5. Click **Export journal JSON**.
6. Replace `data/observations.json` with the downloaded file.
7. Commit and push the change to GitHub.

The updated JSON file becomes the published journal data after your GitHub Pages deployment updates.

## Important: how saving works

This starter project is a static website. The add form saves entries in the browser that submitted them; it does **not** directly write to GitHub or a shared server. Other visitors will not automatically see a locally saved entry.

To publish an entry for everyone, export the JSON and update `data/observations.json` in your GitHub repository. For direct online submissions from any device, a backend or hosted database plus appropriate authentication is needed.

## Publish with GitHub Pages

1. Create a GitHub repository.
2. Upload the contents of this folder (keep `data/observations.json` inside the `data` folder).
3. In the repository, open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for the Pages deployment and open the generated site URL.

## Notes

- Search works across title, summary, category and observation text.
- The newest observations appear first by default.
- Light/dark preference is saved in the browser.
- Attachment links should point to a publicly accessible document URL. Do not put private documents on a public website.
