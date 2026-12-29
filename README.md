# PaperPing Privacy Policy (GitHub Pages)

Static privacy policy and `app-ads.txt` site for **PaperPing** (`com.paperping`).

## Before publishing
1. Open [index.html](index.html) and replace:
   - `[YOUR DEVELOPER NAME]` with your real name or studio name (must match Google Play Console developer name).
   - `[YOUR-SUPPORT-EMAIL@DOMAIN.COM]` with your real support email.
2. Open [app-ads.txt](app-ads.txt) and replace `pub-XXXXXXXXXXXXXXXX` with your real AdMob Publisher ID.

## Publish on GitHub Pages (free, ~2 minutes)
1. Create a new **public** GitHub repository named `paperping-privacy`.
2. Push this folder to the repository:
   ```bash
   cd /Users/rajzadafiya/Projects/paperping-privacy
   git init
   git add .
   git commit -m "Add PaperPing privacy policy and app-ads.txt"
   git branch -M main
   git remote add origin https://github.com/<YOUR-USERNAME>/paperping-privacy.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source → Deploy from a branch → `main` / `/ (root)` → Save**.
4. After ~1 minute, your live URLs will be:
   - **Privacy Policy URL (paste into Google Play Console):**
     `https://<YOUR-USERNAME>.github.io/paperping-privacy/`
   - **AdMob Developer Website URL (paste into Play Store listing so AdMob crawls `app-ads.txt`):**
     `https://<YOUR-USERNAME>.github.io/paperping-privacy/`
