# English Resource Shelf

A simple one-page website for storing and downloading your teaching
materials — organised into "folders" by year, with a tab for each one.
No coding knowledge needed to use or update it.

## What's inside

```
site/
├── index.html          ← the whole website (open this in a browser to preview)
├── README.md            ← this file
└── files/
    ├── year4/
    │   ├── Year4_Grammar_Checklist.docx
    │   └── Year4_Grammar_Checklist.xlsx
    └── year5/
        ├── Year5_Grammar_Checklist.docx
        └── Year5_Grammar_Checklist.xlsx
```

## Preview it right now (no hosting needed)

Double-click `index.html`. It opens in your browser and works fully —
downloads included — straight from your computer.

## Put it online for free (pick one)

### Option A — Netlify Drop (easiest, 2 minutes, no account needed to preview)
1. Go to **https://app.netlify.com/drop**
2. Drag the whole `site` folder onto the page.
3. You'll get a public link immediately (e.g. `random-name-123.netlify.app`).
4. (Optional) Make a free Netlify account to keep the link permanently and rename it.

### Option B — GitHub Pages (best if you'll keep updating it)
1. Create a free account at **https://github.com** if you don't have one.
2. Create a new repository, e.g. `english-resource-shelf`.
3. Upload everything **inside** the `site` folder to that repository
   (drag and drop on the GitHub website works fine — use "Add file → Upload files").
4. Go to the repo's **Settings → Pages**, set Source to your main branch, save.
5. GitHub gives you a link like `https://yourname.github.io/english-resource-shelf/`.

Either option is free forever for a site like this.

## Adding new files later

1. Put the new file inside `files/year4/`, `files/year5/`, or a new folder
   like `files/year6/`.
2. Open `index.html` in any text editor (Notepad, TextEdit, VS Code, etc.).
3. Find the section for that year — each one looks like this:

```html
<div class="doc-row">
  <div class="doc-icon docx">W</div>
  <div class="doc-info">
    <h3>Grammar Focus Checklist</h3>
    <p>Printable, tick-box version — grouped by unit with a notes page</p>
  </div>
  <a class="dl-btn" href="files/year4/Year4_Grammar_Checklist.docx" download>Download ↓</a>
</div>
```

4. Copy that whole block, paste it right below, and change three things:
   - The title (`<h3>`)
   - The short description (`<p>`)
   - The file path in `href="..."` to point at your new file
5. Use `doc-icon docx` for Word files, `doc-icon xlsx` for Excel files,
   or just leave it as whichever is closest — it's only a label colour.
6. Save the file. If you're hosted on Netlify or GitHub Pages, re-upload
   the changed `index.html` (and the new file in `files/`) the same way you
   uploaded it the first time.

## Adding a whole new year (e.g. Year 6)

1. Make a folder `files/year6/` and put its files inside.
2. In `index.html`, find the `<nav class="tabs">` block near the top and
   copy one `<div class="tab" data-year="5">...</div>` block, pasting it
   just before the "+ Add a year" tab. Change `data-year="5"` to `data-year="6"`
   and the visible "5" to "6".
3. Copy the whole `<div class="panel" data-year="5">...</div>` block further
   down, paste it before the "add" panel, and change `data-year="5"` to
   `data-year="6"` throughout, updating the titles, descriptions and file
   paths inside it.
4. Save and re-upload.

## Making it yours

- Change the page title and intro text near the top of `index.html`
  (`<h1>English Resource Shelf</h1>` and the paragraph below it).
- The colour for each year's tab is set near the top of the `<style>`
  section (`--y4`, `--y5`) — change the hex codes to any colour you like.

That's it — everything else on the page updates itself.
