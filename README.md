# vnvs.github.io

Small Jekyll site for personal links.

Edit links in `_data/links.yml`; the homepage and redirect pages read from that file.

The homepage contains only centered LinkedIn and GitHub icons. Each link has a screen-reader label, a 48px click target, and a visible keyboard focus outline. The page follows the system's light or dark appearance and disables hover motion when reduced motion is enabled.

The `/in/` and `/gh/` pages load the same stylesheet, so their backgrounds and text colors match the homepage's light or dark appearance during the redirect.

Google Analytics 4 is configured via `google_analytics` in `_config.yml` and enabled only in production builds (`JEKYLL_ENV=production`, which GitHub Pages sets automatically). The homepage loads `gtag.js` via `_includes/google-analytics.html`, and the `/in/` and `/gh/` redirect pages send `page_view` and `redirect` beacons before calling `window.location.replace(...)` (with immediate fallback on script error, a 1s safety timeout, and a `<noscript>` meta-refresh).

The local assets in `assets/icons/` are the official [LinkedIn in logo](https://brand.linkedin.com/downloads) and [GitHub Invertocat](https://brand.github.com/foundations/logo). The LinkedIn asset includes its registration mark; its width keeps the main square the same height as the GitHub icon.
