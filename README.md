# Expense Tracker (web app)

A single-page money tracker that runs entirely in the browser.
Your data is saved in the browser you use (localStorage). Use
Settings → Copy backup to move it to another device.

## Deploy on GitHub Pages (free)

1. Go to https://github.com and sign in (create a free account if needed).
2. Click the **+** at the top right → **New repository**.
   - Name: `expense-tracker`
   - Choose **Public**, then click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html`, then click **Commit changes**.
4. Open **Settings → Pages**.
   - Under **Build and deployment**, set **Source** to *Deploy from a branch*.
   - Set **Branch** to `main` and folder to `/ (root)`, then click **Save**.
5. Wait 1–2 minutes and refresh the Pages screen. It shows your live address:
   `https://YOUR-USERNAME.github.io/expense-tracker/`

## Updating later

Open `index.html` in the repository, click the pencil icon, or upload a new
file with the same name, then commit. The site updates in about a minute.

## Notes

- Data stays in each browser. Back up regularly from Settings.
- Anyone with the link can open the app, but they only see data stored in their own browser.
