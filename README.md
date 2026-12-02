# vnvs.github.io

Small Jekyll site for personal links.

Edit links in `_data/links.yml`; the homepage and redirect pages read from that file.

The homepage contains only centered LinkedIn and GitHub icons. Each link has a screen-reader label, a 48px click target, and a visible keyboard focus outline. The page follows the system's light or dark appearance and disables hover motion when reduced motion is enabled.

The `/in/` and `/gh/` pages load the same stylesheet, so their backgrounds, typography, and colors match the homepage's light or dark appearance during the redirect.

Google Analytics 4 is configured via `google_analytics` in `_config.yml` (with Google Signals and ad personalization signals disabled) and enabled only in production builds (`JEKYLL_ENV=production`, which GitHub Pages sets automatically for its built-in Jekyll build). The homepage loads `gtag.js` via `_includes/google-analytics.html`, and the `/in/` and `/gh/` redirect pages send `page_view` and `redirect` (`link_key`, `link_label`, `link_url`) events via beacon before calling `window.location.replace(...)` — falling back on script error or no-op ad-blocker stub, a 750ms safety timeout, and a `<noscript>` meta-refresh. For historical breakdowns of `redirect` events in GA4 reports, register `link_key`, `link_label`, and `link_url` as event-scoped custom dimensions in GA4 Admin.

The local assets in `assets/icons/` are the official [LinkedIn in logo](https://brand.linkedin.com/downloads) and [GitHub Invertocat](https://brand.github.com/foundations/logo). The LinkedIn asset includes its registration mark; its width keeps the main square the same height as the GitHub icon.
