# ApexFX Terminal — GitHub Pages & Google Play Deploy Guide

## 1. Deploy Website to GitHub Pages
Upload the entire contents of this `github_deploy/` folder to a GitHub repository (for example, `apexfx-terminal`):

```bash
cd github_deploy
git init
git add .
git commit -m "Deploy ApexFX Terminal website and privacy policy"
git branch -M main
git remote add origin https://github.com/<your-username>/apexfx-terminal.git
git push -u origin main
```

Then in GitHub:
1. Open **Settings → Pages**.
2. Set **Source** to `Deploy from a branch`.
3. Select branch `main` and folder `/ (root)`, then click **Save**.
4. Your live URLs will be:
   - Landing page: `https://<your-username>.github.io/apexfx-terminal/`
   - Privacy Policy (for Google Play Console): `https://<your-username>.github.io/apexfx-terminal/privacy-policy.html`

## 2. Upload to Google Play Console
1. Create app **ApexFX Terminal: Forex & Charts** (`com.apexfx.trader`).
2. Upload the signed Android App Bundle: `app/build/outputs/bundle/release/app-release.aab`.
3. Upload graphics from the root project folder:
   - App icon (`512x512`): `playstore_icon_512.png`
   - Feature graphic (`1024x500`): `playstore_banner_1024x500.png`
   - Phone screenshots (`1080x1920`): `screenshots/screenshot_01..04.png`
4. Copy store descriptions, data safety answers, and declarations from `PLAYSTORE_LISTING.md`.
