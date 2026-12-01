# Unfold App Store developer site (GitHub Pages root)

This is a local draft that preserves the existing Unfold support and privacy pages and adds the AdMob app-ads.txt file. It is not currently deployed as a GitHub Pages site. The shared `m5t21k.github.io` root is intentionally left unused so it can serve Pictana or a neutral developer site.

## Before publishing

1. Compare the `app-ads.txt` line with the personalized snippet in AdMob (Apps → View all apps → app-ads.txt). Keep the AdMob-provided value if it differs.
2. Before using this draft, choose an Unfold-specific developer domain (including a custom domain on GitHub Pages) or another hosting arrangement that serves `app-ads.txt` from the hostname root. The existing project URL `https://m5t21k.github.io/unfold-pages/` alone does not make the file available at `https://m5t21k.github.io/app-ads.txt`.
3. After deploying to the chosen host, verify that `/app-ads.txt`, `/support/`, and `/privacy/` return HTTP 200.
4. Set the App Store Connect Marketing URL to the chosen Unfold developer site. Keep Support URL and Privacy Policy URL pointed at their respective pages.
5. After the app is publicly available in the App Store, link it in AdMob and run app-ads.txt verification.

Before publishing, compare the `app-ads.txt` line with the personalized snippet in AdMob (Apps → View all apps → app-ads.txt) and keep the AdMob-provided value if it differs. The existing project site remains separate and unchanged.
