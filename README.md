# PaperPing — Privacy Policy & App Showcase

Official Privacy Policy, Google Play Data Safety disclosure, and app showcase website for **PaperPing** (`com.paperping`).

## Live Structure

```text
.
├── .nojekyll
├── README.md
├── index.html
└── assets/
    └── images/
        ├── app-icon.jpg
        ├── icon-512x512.png
        ├── feature-graphic.jpg
        ├── screenshot-1-home.jpg
        ├── screenshot-2-scan.jpg
        ├── screenshot-3-livetext.jpg
        ├── screenshot-4-search.jpg
        ├── screenshot-5-pdf-tools.jpg
        ├── screenshot-6-widgets.jpg
        └── screenshot-7-privacy.jpg
```

## Key Privacy & Disclosure Highlights

- **100% On-Device Document Storage:** Scans, images, OCR text, reminders, and notes stay strictly in the app's private local sandbox (`android:allowBackup="false"`).
- **Offline ML Kit OCR:** Bundled on-device OCR across 5 scripts (Latin/English, Devanagari, Chinese, Japanese, Korean).
- **Security & Recovery:** Optional biometric/PIN App Lock, AES-256-GCM encrypted local backup (`.ppbak`), AES-128 password-protected PDF export, and 30-day Trash recovery.
- **Fair Ads Disclosure:** Google Mobile Ads (AdMob v17) with Google UMP consent prior to SDK init (`delay_app_measurement_init: true`). One adaptive banner on Home only, zero interstitials, optional user-initiated rewarded video ads (`1 ad = 3 credits`) for Pro PDF/text tools.
- **Contact:** `blueskytechnologies06@gmail.com`

## Deploying to GitHub Pages

1. Push the contents of this folder to your public GitHub repository (`paperping-privacy-policy`).
2. Go to **Settings → Pages → Build and deployment**.
3. Set **Source** to `Deploy from a branch`, select `main` and `/ (root)`, then save.
4. Your page will be live at `https://blueskytechnologies06-creator.github.io/paperping-privacy-policy/`.
