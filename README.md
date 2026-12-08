# ezmail 💌

A self-hosted webmail client. A Bun + Elysia backend talks IMAP/SMTP to your mail server; a React 19 + Vite + Tailwind 4 frontend runs in the browser. Part of the `ez-*` family alongside ezhost and eziarr.

## Features

- **Any mailbox can sign in.** Credentials are checked directly against your IMAP server; there are no ezmail accounts.
- **Reading:** server-side pagination, search (with `from:`, `to:`, `subject:`, `is:`, `before:` and `after:` operators), sort, and unread counts on every folder. Optional message previews under each subject. Conversation view built from `Message-ID` / `References` across INBOX and Sent.
- **Live updates:** new mail arrives over IMAP IDLE, streamed to the browser with server-sent events. Optional desktop notifications and an unread count in the tab title.
- **Writing:** compose, reply, reply-all and forward (attachments are copied on the server). Optional Markdown body. One draft per mailbox auto-saves locally and is also saved to the server's Drafts folder (when closing and periodically while editing), where "Edit draft" resumes it as plain text; uploaded files are kept in the server draft once it is saved, and must be added again if only the local draft remains (attachments total at most 24 MiB per message). Recipient autocomplete from addresses you have sent to (kept in the browser, cleared on logout), a per-mailbox signature, and a 5-second Undo before sending. A copy of each sent message is saved to Sent. Ctrl/⌘+Enter sends.
- **Organising:** bulk select with checkboxes or Shift+arrows, move, archive, delete, mark read. Undo for moves and deletes. Drag messages onto a folder on desktop, rename or delete empty folders from the sidebar, and use the reader toolbar to archive, move, star or mark unread. Swipe left on mobile to archive. Image attachments preview in a lightbox.
- **Safe rendering:** HTML mail is sanitised and shown in a sandboxed iframe with a strict Content-Security-Policy. Remote images, CSS backgrounds, fonts and media stay blocked until you allow them for that message. Attachments download on demand.
- **Security:** server-side sessions, optional passwordless TOTP login, rate-limited login and code attempts.
- **Extras:** per-mailbox display name and signature, server-side filters (Dovecot Sieve), optional LLM summaries, light/dark theme, keyboard shortcuts.

## Quick start

Requires [Bun](https://bun.sh) 1.4+.

```bash
bun install                         # installs root, backend and frontend deps
cp backend/.env.example backend/.env
# edit backend/.env: at least IMAP_HOST and SMTP_HOST
bun dev                             # backend :5000 + Vite :5173
```

Open http://localhost:5173 and sign in with any mailbox on your server and its password.

## Configuration

Everything is set in `backend/.env` (see [`backend/.env.example`](backend/.env.example)). Server settings are never editable from the UI.

| Variable | Default | Purpose |
| --- | --- | --- |
| `IMAP_HOST` | — (required) | IMAP server. The backend refuses to start while this is unset. |
| `IMAP_PORT` / `IMAP_SECURE` | `993` / `true` | IMAP port and implicit TLS. |
| `SMTP_HOST` | — | SMTP submission server. |
| `SMTP_PORT` / `SMTP_SECURE` | `587` / `false` | `false` means STARTTLS on 587; use `465` / `true` for implicit TLS. |
| `PORT` | `5000` | HTTP port. |
| `NODE_ENV` | — | `production` hides `/openapi` and error details, and forces Secure cookies. |
| `COOKIE_SECURE` | auto | Force the Secure cookie flag (e.g. TLS terminated at a reverse proxy). |
| `TOTP_ENC_KEY` | generated | Key that encrypts stored mailbox passwords (sessions and TOTP). Set a stable random 64-char string in production. Changing it signs everyone out and invalidates TOTP enrolments. |
| `JWT_SECRET` | — | Legacy fallback for `TOTP_ENC_KEY`. |
| `TRUSTED_PROXIES` | `private` | Peers whose `X-Forwarded-For` gives the client address for login throttling: addresses, CIDR blocks or `private`, comma-separated, or `none`. A malformed value stops the start. The old `TRUST_PROXY` still works for now (`true` = `private`, `false` = `none`). |
| `IMAP_POOL_IDLE_MS` | `30000` | How long an idle IMAP connection is kept for reuse. `0` disables reuse. |
| `SAVE_SENT` | `true` | Append sent mail to the Sent folder. Set `false` if your server already does (e.g. Gmail). |
| `SIEVE_HOST` | `IMAP_HOST` | ManageSieve server hostname. |
| `SIEVE_PORT` | `4190` | ManageSieve server port. |
| `SIEVE_TLS` | `starttls` | ManageSieve TLS mode: `starttls` or `implicit`. |
| `LLM_SERVER` / `LLM_SERVER_APIKEY` / `LLM_MODEL` | — | Optional Ollama or OpenAI-compatible server for summaries. |
| `DB_PATH` | `backend/data/ezmail.db` | SQLite file. |

Filters normally use ManageSieve with the signed-in mailbox credentials. The
server must offer TLS and `CHECKSCRIPT`. If it is unavailable, select **Use
ezmail filtering** to opt into the IMAP fallback instead. The fallback checks
the inbox about once a minute while ezmail is running, including after logout;
it catches up after a restart, but cannot run while ezmail is stopped. It moves
only messages arriving after the rules are enabled, with the first match winning.
Existing server-side rules can still run and are not imported or disabled.
The Filters panel shows which method is active and, for the fallback, the last
successful check and any current error.
The fallback stores the mailbox password encrypted in ezmail's database until
the fallback is disabled or deleted. Keep the database and `TOTP_ENC_KEY` secure;
after changing the mailbox password, sign in with the new credentials (or use
TOTP recovery) to refresh the worker's stored password.
Rules are listed in priority order and can be reordered; a **Test your rules**
box shows which rule a sample sender, recipient or subject would match without
moving mail.
Active scripts are editable only when they exactly match ezmail's generated
template. Other active scripts are shown read-only and must be managed
externally. New scripts use new names; ezmail keeps the previous managed
version and removes older recognized ezmail history after a successful save.
The old `MAIL_DATA_DIR` files remain on disk and are not migrated automatically;
back them up and migrate them manually with a ManageSieve client if needed.
Avoid concurrent external edits while saving filters in ezmail. ManageSieve
does not provide an atomic compare-and-swap for the active script: ezmail
rechecks before activation, but cannot prevent a change in the final interval.

### LLM summaries (optional)

Set `LLM_SERVER` (and `LLM_MODEL`, plus `LLM_SERVER_APIKEY` if needed). At boot the backend probes the server (`/v1/models` or `/api/tags`). If it answers, opening a message shows a slide-out **Summary** column. Presence is only checked at boot, so restart after bringing the LLM server up.

## Production

### Docker

```bash
docker build -t ezmail .
docker run -d -p 5000:5000 \
  --env-file backend/.env -e NODE_ENV=production \
  -v ezmail-data:/app/backend/data \
  ezmail
```

Mount `/app/backend/data` so sessions, TOTP enrolments and settings survive restarts. Published images: `calypso666/ezmail:<version>` and `:latest`.

### Run with Docker Compose

1. Copy the example compose file and the settings file:

   ```bash
   cp compose.example.yml compose.yml
   cp backend/.env.example .env
   ```

2. Fill in `.env`: at least `IMAP_HOST` and `SMTP_HOST`.
3. Start it:

   ```bash
   docker compose up -d
   ```

You should see ezmail at http://localhost:5000.

### pm2

```bash
bun run build:client
bun start            # pm2-runtime, NODE_ENV=production, PORT 5000
```

### Run behind a reverse proxy

ezmail works behind any reverse proxy (Traefik, Caddy, nginx, a cloud load balancer) or none. Point the proxy at port 5000 of the container.

- **Client IP**: nothing to set for a proxy on the same Docker network or LAN. ezmail reads `X-Forwarded-For` from private and loopback peers (`TRUSTED_PROXIES=private`, the default). For a proxy elsewhere, set `TRUSTED_PROXIES` to its address or subnet; `none` turns forwarding headers off.
- **Close the port**: with a proxy in front, don't publish port 5000 to the network. Remove `ports:` or bind it to `127.0.0.1`. Otherwise someone can reach ezmail around the proxy and choose their own IP.
- Terminate TLS at the proxy and set `COOKIE_SECURE=true` (implied by `NODE_ENV=production`).
- `GET /api/v1/mail/events` is a long-lived server-sent events stream. Disable response buffering and allow long read timeouts for it. ezmail sends `X-Accel-Buffering: no`, which covers nginx; other proxies may need their own setting.
- Each signed-in user with an open tab holds one extra IMAP connection for live updates. Dovecot's default `mail_max_userip_connections` is 10, so raise it if users keep many tabs or devices open.

## Keyboard shortcuts

Press `?` in the app for the full list.

| Key | Action |
| --- | --- |
| `j` / `k`, `↓` / `↑` | Next / previous message (also while reading) |
| `Shift` + arrows, `PgUp` / `PgDn`, `Home` / `End` | Extend selection |
| `Enter` / `o` | Open message |
| `x` | Toggle selection |
| `c` | Compose |
| `r` / `a` / `f` | Reply / reply all / forward |
| `e` | Archive |
| `s` | Star / unstar |
| `u` | Mark unread |
| `#` / `Delete` | Delete |
| `z` | Undo |
| `/` | Search |
| `Esc` | Clear selection or close |

## Security model

- Login is verified against IMAP. Errors are generic and never say whether the mailbox or the password was wrong.
- The browser holds only an opaque session token in an HttpOnly, SameSite=Strict cookie. The mailbox password is kept server-side, encrypted with `TOTP_ENC_KEY`, so IMAP/SMTP can be proxied. Logging out deletes the session.
- With TOTP enabled, a mailbox signs in with a 6-digit code instead of its password.
- See [SECURITY.md](SECURITY.md) for reporting vulnerabilities and known limitations.

## Documentation

- [DEVELOPERS.md](DEVELOPERS.md): architecture, internals, gotchas
- [CONTRIBUTING.md](CONTRIBUTING.md): workflow, tests, commit style
- [AGENTS.md](AGENTS.md): instructions for AI coding agents
- [SECURITY.md](SECURITY.md): security policy
- [CHANGELOG.md](CHANGELOG.md): release notes

## License

See [LICENSE.md](LICENSE.md).
