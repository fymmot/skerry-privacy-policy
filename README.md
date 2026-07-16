# Skerry Privacy Policy

The privacy policy for the [Skerry](https://signalk.org/) Android app, published via GitHub Pages for use in the Google Play Console.

The policy lives in [`index.md`](index.md) and renders at the site root.

## Deploy to GitHub Pages

1. Create a new **public** repository on GitHub named `skerry-privacy-policy`.
2. Push this folder to it:
   ```bash
   git remote add origin https://github.com/<your-username>/skerry-privacy-policy.git
   git branch -M main
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`, and save.
5. Wait a minute, then your policy is live at:
   ```
   https://<your-username>.github.io/skerry-privacy-policy/
   ```
6. Paste that URL into the **Google Play Console** under *App content → Privacy policy*.

## Updating

Edit `index.md`, update the "Last updated" date, commit, and push. GitHub Pages rebuilds automatically.
