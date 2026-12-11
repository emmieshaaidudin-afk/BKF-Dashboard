[README.md](https://github.com/user-attachments/files/36193828/README.md)
# BKF Dashboard

A single web page (`bkf-dashboard.html`) for lots, department activities and uploaded `.xlsx` reports. Nothing needs installing or building.

## Launch on GitHub Pages

1. Create a GitHub repository, for example `bkf-dashboard`.
   Free GitHub Pages needs a **public** repository. Private repositories need a paid GitHub plan.
2. Upload `bkf-dashboard.html` to the `main` branch.
   Optional: rename it to `index.html`, so the link is just `https://<your-user>.github.io/<repo>/`.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`, and click **Save**.
4. Wait about a minute, then open `https://<your-user>.github.io/<repo>/bkf-dashboard.html`
   (or `https://<your-user>.github.io/<repo>/` if you renamed the file to `index.html`).

## Share reports with others

Uploaded reports are saved only in the browser that uploaded them. To let others search them:

1. Open the dashboard, go to **Reports**, upload your `.xlsx` files, then click **Export reports.json**.
2. In the GitHub repo, add the downloaded file as `reports.json` next to `index.html` and commit it.
3. Everyone who opens the dashboard now sees those reports as **Shared reports** and can search them. They cannot delete them. Update the file the same way when the reports change.

**Privacy:** a public repo and its GitHub Pages site can be read by anyone who has the link, and `reports.json` contains the report data. For confidential data, use a private repo, or do not publish reports this way.

## Notes

- **Where data is saved:** lots, activities and uploaded reports are stored in the browser on that device (local storage). They do not sync between devices or browsers, and clearing the site's browser data erases them. Keep your original `.xlsx` files backed up.
- **Reports stay on the device:** the spreadsheet is read in the browser. Nothing is uploaded to GitHub.
- **Internet needed:** the page loads its fonts from Google Fonts and the spreadsheet reader (SheetJS 0.18.5) from cdnjs.cloudflare.com.
- **Monthly reset:** incident counts cover the current calendar month and reset automatically on the 1st. Lots need a process (Flux cleaning, Prebake, Plasma, UF Cure or Underfill) to be counted in the incident tabs.
- **Column matching:** reports are matched by header names (PRODUCT, PROCESS, MACHINE, INCIDENT, QTY IN, QTY AFFECTED, STATUS, PRELIM, REJECTS 100% IR / CSAM / OS / VM, REJECTS TOTAL REJECTS, REMARKS). If a column is not found, open **Reports → Column matching** and choose it.
