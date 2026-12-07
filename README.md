# Fresca Website — GitHub Edition

This folder is everything needed to put the Fresca site on GitHub, so updates
no longer depend on the home computer.

Once set up, the routine is:

1. Ask Muse for the change.
2. Muse builds the updated `index.html`.
3. Upload that one file to GitHub (phone or any computer — github.com,
   the repo, "Add file" → "Upload files", drop it in, Commit).
4. The site republishes itself in about 1–2 minutes.

GitHub keeps every old version. If an update ever looks wrong, any previous
version can be restored — nothing is ever lost.

## What's in this folder

- `index.html` — the home page (the logo-styled build). This is the file
  that changes for normal updates.
- `story.html` — the Our Story page. It almost never changes.
- `firebase.json` / `.firebaserc` — same settings as the current home-PC
  project (site: fresca-pizza-pasta).
- `.github/workflows/firebase-hosting-merge.yml` — the auto-publish recipe.
- The photos the site uses are in this folder too (Dad.JPG, staff.jpg,
  pizza.jpg, storefront.jpg, storefront2.jpg, fresca-pizza-logo.png —
  pulled from the live site Dec 7, 2026). Other photos from the home PC
  folder can be added later if a future design needs them.

## One-time setup (about 10–15 minutes, at home, Muse walks you through it)

1. Create a free GitHub account if you don't have one (github.com).
2. Create a new repository, e.g. `fresca-site`. Private is fine.
3. Upload everything in this folder (photos included).
4. In PowerShell, in the site folder, run one command:
   `firebase init hosting:github`
   It asks a few questions, connects GitHub to Firebase, and creates the
   secret key the auto-publish recipe needs. Muse will tell you exactly
   what to answer at each prompt.
5. Done. From then on, uploading a file to GitHub IS publishing the site.

## Notes

- The old way still works: editing the folder on the home PC and running
  `firebase deploy --only hosting` publishes the same site. GitHub just
  removes the "must be home" part.
- Keep the repository private — it holds nothing secret, but there's no
  reason for it to be public.
