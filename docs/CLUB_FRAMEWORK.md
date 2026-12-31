# Cardinal Obelisk — Members Club Framework

Status: framework only. No payments, accounts, or chat live yet.

## Concept (Xephan, 2026-12-30)
- Members-only club, one-time membership fee.
- Secured chat room: extensive poker-table, minimal open secured exchange,
  private member conversation.
- Members informed up front: base line (ecological, mutually beneficial intent)
  and bottom lines (morality above ecology; formal celebration/credit of works).
- Portion of one-time fee finances product production.
- Members get first dibs / increased purchasing power on products.

## Legal framing guardrail
Membership = access + first-dibs purchasing privileges.
Not equity, not securities, no promised investment return.
Terms + counsel review before any fee is charged.

## Architecture when Hetzner lands
- Public landing: this static site (GitHub Pages now, Hetzner later).
- Members app: authenticated web app on Hetzner (app/ placeholder).
- Chat: secured, members-only rooms; moderation + audit log from day one.
- Payments: one-time fee via established processor; no card data on server.
- Data: database + encrypted backups off-server; export/delete member data on request.

## Transfer protocol
Dial-up era: FTP (File Transfer Protocol) — plain, insecure.
Modern: SFTP / rsync over SSH, or `git pull` on the server from this repo.
This repo is the source of truth; server pulls, never hand-edits.
