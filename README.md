# Unfold App Store developer site (GitHub Pages root)

This site preserves the existing Unfold support and privacy pages and adds the AdMob app-ads.txt file at the host root. Publish this content from the GitHub user-site repository `m5t21k.github.io` so the file is available at `https://m5t21k.github.io/app-ads.txt`.

## Before publishing

1. Compare the `app-ads.txt` line with the personalized snippet in AdMob (Apps → View all apps → app-ads.txt). Keep the AdMob-provided value if it differs.
2. Create the public repository `m5t21k.github.io` and enable GitHub Pages using the included GitHub Actions workflow.
3. After deployment, verify that `/`, `/support/`, `/privacy/`, and `/app-ads.txt` return HTTP 200.
4. Set the App Store Connect Marketing URL to `https://m5t21k.github.io/` when releasing the app. Keep the existing Support URL and Privacy Policy URL pointed at their respective paths.
5. After the app is publicly available in the App Store, link it in AdMob and run app-ads.txt verification.

Do not publish this copy until the AdMob snippet is checked. The existing project site remains separate and unchanged.
