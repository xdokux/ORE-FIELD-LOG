# O.R.E. Pilot Log

A static capsuleer field log hosted on GitHub Pages.

## Setup

1. Push this folder to a GitHub repository
2. Go to **Settings → Pages** and set the source to your main branch, root folder
3. Your site will be live at `https://yourusername.github.io/your-repo-name/`

## Personalise

Replace `PLACEHOLDER_NAME` with your pilot's name in:
- `index.html` (line with `id="pilot-name"` and the `<title>`)
- `entry.html` (line with `id="pilot-name"` and the `<title>`)

## Adding a new log entry

Open `entries.json` and add a new object to the array. Copy this template:

```json
{
  "id": 2,
  "date": "YC126.06.28",
  "realDate": "2026-06-28",
  "title": "Your entry title",
  "system": "Josametto",
  "region": "The Forge",
  "sec": "0.6",
  "ship": "Venture-class",
  "tags": ["Tag one", "Tag two"],
  "body": [
    "First paragraph of your log entry.",
    "Second paragraph.",
    "Third paragraph."
  ]
}
```

Rules:
- `id` must be unique and higher than the previous entry
- `body` is an array of strings — each string becomes one paragraph
- `date` should be in YC format (YC126 = year 2024 in EVE lore, roughly add 2 years to real year)
- Save the file, then `git add . && git commit -m "new entry" && git push`

## File structure

```
index.html      ← entry list / home page
entry.html      ← individual entry (loaded via ?id=N)
style.css       ← full ORE theme
entries.json    ← all your log data lives here
README.md       ← this file
```

## Local preview

Because the site fetches `entries.json` via JavaScript, you need a local server to preview it — opening `index.html` directly in a browser will block the fetch.

The easiest way:
```bash
npx serve .
```
Or if you have Python:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.
