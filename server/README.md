# Server deploy (Hetzner, when CX23 secured)

1. Provision one CX23, Germany (Falkenstein/Nuremberg), no extras.
2. SSH key only, firewall: 22/80/443. Automatic security updates.
3. `git clone https://github.com/Sojeph-Serrot/cardinal-obelisk.git /var/www/cardinalobelisk`
4. Serve static landing via Caddy (automatic HTTPS) — see docker-compose.yml.
5. Point Porkbun DNS A records at server IPv4; www CNAME to apex.
6. Members app added under app/ only after terms/counsel review.
Updates: `git pull` on server (modern successor to FTP upload).
