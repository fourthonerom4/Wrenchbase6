# WrenchBase6 — Public Website

This repository folder contains the **public, read-only WrenchBase6 website** for GitHub Pages.

## Files

- `index.html` — website entry point served by GitHub Pages.
- `.nojekyll` — tells GitHub Pages not to run Jekyll processing.
- `.gitignore` — helps prevent accidental commits of local admin files and backups.

## Publish with GitHub Pages

1. Create a GitHub repository named `WrenchBase6`.
2. For a straightforward GitHub Pages setup on GitHub Free, set the repository visibility to **Public**.
3. Upload the contents of this folder to the repository root. Do not upload the separate private admin package.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then save.
7. Wait for the deployment status and open the URL shown in the Pages settings.

## Security reminders

- This repository is for the public website only. Anything committed here should be treated as public.
- Do not commit the private admin HTML, passwords, API keys, private backups, or confidential information.
- The public website's HTML, CSS, JavaScript, and public directory data can be viewed and copied by visitors.
- A separate private repository is useful for storing your local admin file and backups, but a client-side password screen is not server-side authentication.
- To support secure online editing later, connect a backend with authentication and server-enforced database permissions.

## Updating the website

Edit and test `index.html`, then commit and push the updated file to the `main` branch. GitHub Pages will redeploy it. Keep a separate offline backup before making major changes.
