# Shared App Store developer site (GitHub Pages root)

This GitHub Pages user site is a neutral directory for multiple apps. Each app keeps its own support and privacy pages under its existing project path, while `app-ads.txt` is shared at the host root.

## Before publishing

1. Compare the `app-ads.txt` line with the personalized snippet in AdMob (Apps → View all apps → app-ads.txt). Keep the AdMob-provided value if it differs.
2. Publish this content from the GitHub user-site repository `m5t21k.github.io` using the included GitHub Actions workflow.
3. Verify that `/`, `/app-ads.txt`, `/pictana-pages/`, and `/unfold-pages/` return HTTP 200.
4. When submitting each app's next version, set its Marketing URL to its app-specific page. Google will use the hostname root to find the shared `app-ads.txt` file.
5. After an app is publicly available in the App Store, link it in AdMob and run app-ads.txt verification.

Before submitting the next Unfold version, compare the `app-ads.txt` line with the personalized snippet in AdMob (Apps → View all apps → app-ads.txt) and keep the AdMob-provided value if it differs. App-specific support and privacy sites remain in their existing repositories.
