# Auto Fill Privacy Policy

This public repository contains only the Auto Fill privacy policy page and its GitHub Pages workflow. It does not contain the extension source code or any API keys.

## Publish

1. Create an **empty public** repository named `autofill-privacy-policy` under `danhx-qa` (do not add a README or license).
2. From this folder, connect and push the prepared repository:

   ```powershell
   git remote add origin https://github.com/danhx-qa/autofill-privacy-policy.git
   git push -u origin main
   ```

3. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
4. The workflow deploys the site on each push to `main`. The expected URL is `https://danhx-qa.github.io/autofill-privacy-policy/`.
5. Wait for the `Deploy Privacy Policy` workflow to succeed, then open the URL in a private browser window to confirm it is publicly accessible over HTTPS.

GitHub Pages on GitHub Free requires a public repository. The Auto Fill product repository remains private; this repository publishes only the privacy policy.

## Keep the published copy in sync

The canonical policy source is `store-site/privacy/index.html` in the private Auto Fill development repository. When that policy changes, copy it over this repository's `index.html`, review the diff, and push the update. The GitHub Pages workflow republishes it automatically.
