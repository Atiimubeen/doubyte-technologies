# DOU BYTE TECHNOLOGIES — GitHub Pages website

Prepared 2026-12-21 for the Google Play Console organization account setup.
Muhammad chose the free GitHub Pages route, with the contact email left as a
placeholder for now because the real email still has to be created/decided.

## Files (upload these to the repo root)
- `index.html` — Home / About / Services / Apps / Contact
- `privacy.html` — general privacy policy page

## Publish steps (GitHub Pages, free)
1. Log in to GitHub with the account that should own the site
   (ideally Huzaifa's, since the organization is his).
2. Create a new public repository named `doubyte-technologies`.
3. Upload `index.html` and `privacy.html` to the repository root.
4. Repo Settings -> Pages -> Build and deployment: Source = Deploy from a branch,
   Branch = `main`, Folder = `/ (root)`. Save.
5. After a minute the site is live at
   `https://<github-username>.github.io/doubyte-technologies/`

## Then: Search Console verification
- In Google Search Console (signed in with the Google account that will own the
  Play Console organization account), add a URL-prefix property for the
  GitHub Pages URL above.
- Verify with the HTML file or HTML meta tag method: add the file/tag Google gives
  to this repo, wait for Pages to redeploy, then click Verify.
- Play Console website verification then sends an association request to that
  Search Console property; approve it (automatic if same Google account).

## TODO before Play Console verification
- Replace the placeholder contact email (`to be added before publishing`,
  search `CONTACT_EMAIL`) with the real email in both HTML files and re-upload.
  Do not submit the Play Console verification with the placeholder still live.
