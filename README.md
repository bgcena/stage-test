# stage.akamai.tools

Static single-page guide: **Akamai Staging Test Guide**.

- `index.html` — served at `https://stage.akamai.tools/`
- `akamai-staging-test-guide.html` — same content at a named path

Self-contained HTML (inline CSS/JS/SVG icons); the only external request is Google Fonts (IBM Plex Sans, JetBrains Mono), with system-font fallbacks. Deployed via Coolify
using the static/nginx build pack — no build step required.
