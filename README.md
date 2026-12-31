# Cardinal Obelisk

Landing infrastructure for cardinalobelisk.com.

- Static, mobile-friendly: `index.html` + `styles.css`, no build step.
- Temporary host: GitHub Pages (CNAME file included).
- Production host: Hetzner Cloud, Germany first (CX23), Hillsboro expansion later.
  Deploy by copying these files to the server web root (e.g. `/var/www/cardinalobelisk/`)
  behind nginx/Caddy with HTTPS, then point Porkbun DNS A/AAAA records at the server.
- Domain: Porkbun, order 13309667, paid through 2027-12-31, WHOIS privacy + transfer lock on.
