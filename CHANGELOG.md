# Changelog

All notable changes to ezmail are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed
- Cookies use Elysia's own support instead of `@elysiajs/cookie`.

## [3.1.1] - 2027-01-01

### Changed
- Dependencies updated, including nodemailer 11. A draft saved with an unfinished address, such as `bob@`, no longer keeps it.

## [3.1.0] - 2026-12-08

### Changed
- **Login throttling works behind a proxy with nothing set.** `TRUSTED_PROXIES` (default `private`) names the peers whose `X-Forwarded-For` is read, and the client is the rightmost hop that is not a trusted proxy. It replaces `TRUST_PROXY`, which still works for now (`true` reads as `private`, `false` as `none`). Before, `TRUST_PROXY=true` believed the header from any peer, so a client reaching the port directly could pick its own bucket. A malformed value stops the start, and the effective value is logged at startup.
- `compose.example.yml` is proxy-neutral: the published `:latest` image on a published port, data in `./<app>-data`, no proxy labels. The README's **Run behind a reverse proxy** section covers the rest.

## [3.0.2] - 2026-12-06

### Changed
- Dependencies updated to their latest releases, with Biome 2.6.10 as the linter.
- Docker image and CI on Bun 1.4.5.

## [3.0.1] - 2026-11-21

### Added
- Copy buttons next to email addresses: the sender line, the From / Reply-to / To rows in Details, and your own mailbox in the sidebar (now also shown in full on hover). On plain-HTTP origins, where the Clipboard API is unavailable, it falls back to a hidden textarea copy.
- The shared ez app icon (from ezconv) as favicon, home-screen icon and desktop notification icon, replacing `favicon.ico`.
- Reader toolbar with Archive, Move to…, Star/Unstar and Mark unread; shortcuts `s` (star) and `u` (mark unread). After archiving, deleting or moving from the reader the next message opens, and `j` / `k` also step between messages while reading.
- Drag messages onto a sidebar folder (desktop pointers only), with undo; dropping on Trash deletes.
- Recipient autocomplete in To, Cc and Bcc from addresses you have sent to. The history is kept in this browser per mailbox (`ezmail_contacts:<mailbox>`, at most 200 entries) and is cleared on logout.
- Undo send: a 5-second countdown with an Undo button before a message is sent. Navigation is blocked during it, and closing the tab meanwhile sends nothing and keeps the message as the local draft.
- Per-mailbox plain-text signature (Settings → Profile, up to 2000 characters), added to new messages, replies and forwards.
- Search operators: `from:`, `to:`, `subject:` (values can be "quoted"), `is:unread|read|starred|unstarred`, and `before:` / `after:` with `YYYY-MM-DD` (UTC days). A help popover sits on the search box. `has:attachment` is not supported.
- Rename and delete folders from the sidebar menu. Only empty user folders can be deleted, INBOX and special-use folders are protected, and a notice appears when filter rules still reference the folder (they are not rewritten).
- Image attachments (PNG, JPEG, GIF, WebP) open in a preview lightbox. PDFs and other types still download.
- Server-side drafts: the composer saves to the IMAP Drafts folder when it closes and, while you edit, at most every 30 seconds (skipped while the draft's attachments total 2 MiB or more; those are saved on close only). Saved attachments stay in the draft, up to 24 MiB combined per message. Resume one with "Edit draft" in the Drafts folder (plain-text mode). The local browser draft remains.
- Message previews (the first 140 characters of the body) under each subject in the message list, with a "Show message previews" setting (on by default; stored as `ezmail_previews` in the browser).

### Changed
- Every delete in the UI now goes through `POST /api/v1/mail/delete`, which creates a Trash folder when the mailbox has none instead of failing. Conversation view also searches Archive.
- **API:** `GET /api/v1/mail/message/:folder/:uid` returns 404 (was 400) when the message no longer exists. `POST /api/v1/mail/delete` responses may now also carry `inboxUnseen`, `movedUids` and `trash` (`trash` only when the delete was a move to Trash); existing fields are unchanged. No database, session or environment variable changes.
- **API (additive):** `GET`/`PUT /api/v1/profile` carry `signature`; every `PUT` field is now optional and an omitted field keeps its saved value (a signature over 2000 characters after newline normalisation returns 400, `""` clears it). `GET /api/v1/mail/messages/:folder` `search` understands the operators above, and `snippets=1` adds `snippet` to each row. New `POST /api/v1/mail/folders/rename` (`path`, `newName`) and `POST /api/v1/mail/folders/delete` (`path`) return `filtersAffected` when saved filter rules reference the folder; they answer 400 for INBOX and special-use folders, 404 for an unknown folder and 409 for an existing target or a folder that is not empty. `GET /api/v1/mail/message/:folder/:uid/attachment/:index?inline=1` serves PNG, JPEG, GIF and WebP inline; every other type is unchanged. New `POST /api/v1/mail/drafts` (the send body with every field optional, plus `replaces`) and `POST /api/v1/mail/drafts/discard` (`uid`); message responses gain optional `bcc` (drafts) and `inReplyTo`. `POST /api/v1/mail/move` now rejects an empty `from` or `to` with 400. No database, session or environment variable changes.
- Dependency updates: deadslog 2 (no code changes), Biome 2.6, imapflow 2.11, mailparser 3.14, nodemailer 10.4, marked 18.2, plus patch and minor bumps.

### Fixed
- Messages whose body part is `Content-Disposition: inline` without a filename (for example from mutt) showed a blank body and a phantom attachment. Forward drafts saved in the browser before this release lose their forwarded-attachment references and show the "removed from an older draft" warning, because attachment numbering changed.
- Plain-text mail that looks like Markdown was rendered in the app page and could load remote images without the "Load remote images" opt-in. It now renders in the same sandboxed frame as HTML mail.
- Opening a deleted message returned 400 "Bad request"; it now returns 404.
- A failed move, delete or Empty Trash could be reported as success ("moved to Trash") because imapflow returns a failure value instead of throwing. These now return 502.
- Creating a folder that already exists on the server but was missing from the listing returned success instead of 409.
- The IMAP connection pool could exceed its per-mailbox limit under one wake-up interleaving.
- A failing live-update connection made each tab reconnect every ~3 s indefinitely. The client now backs off from 3 s to 60 s (the delay resets on a mail event or once the stream has stayed up 30 s), the server sends an SSE `retry:` hint, and the watcher uses the bounded connect timeouts.
- `GET /api/v1/mail/messages` with a page or page size below 1 returned 502; values are now clamped.
- Very long threads could drop the message's own Message-ID from the thread lookup.

## [3.0.0] - 2026-10-30

### Breaking
- **Breaking filter configuration:** filters now use ManageSieve instead of writing under `MAIL_DATA_DIR`. Configure `SIEVE_HOST`, `SIEVE_PORT`, and `SIEVE_TLS`; existing files are retained for manual recovery and are not migrated automatically.
- **TOTP codes are single-use:** a code (or one from an earlier time step) is rejected after a successful login or recovery. Re-using the same code within its window now returns 401.
- **Attachment indexes now follow IMAP body-structure order.** Previously saved forwarding drafts may need to be recreated. Downloads and forwarded attachments are limited to 25 MiB.
- Message list sorting now uses mailbox arrival order, including across pages, instead of sorting each page by date. API consumers relying on per-page date ordering should adjust.

### Changed
- IMAP connections are reused for up to 30 s per mailbox (`IMAP_POOL_IDLE_MS`, `0` to disable) and connects now time out after 15 s. Folder-list polling slows to every two minutes while live updates are connected.
- **Login throttling is per client:** with `TRUST_PROXY=true` password and discovery limits key on client address + mailbox, so one person's failures no longer lock a mailbox for everyone; a mailbox-wide ceiling of 100 failures remains. Without `TRUST_PROXY` all clients behind a proxy share one address, as before. Successful logins reset the discovery count.
- Deleting a message in a mailbox without a Trash folder creates one instead of failing. Conversation view also searches Archive.
- HTTP request bodies are limited to 32 MiB, including the base64 representation of outgoing attachments.
- Message display downloads headers and text parts instead of the full MIME source; displayable text is limited to 8 MiB per message.
- Login discovery is rate limited, and password attempts are counted before IMAP verification.

### Added
- Create folders from the sidebar (`POST /api/v1/mail/folders`).
- Bcc recipients when composing (`bcc` on `POST /api/v1/mail/send`). Bcc addresses are used for delivery only and are not in the message or the Sent copy.
- `GET /api/v1/filters/` returns `lastCheck` (epoch milliseconds of the last successful IMAP fallback check) when the fallback is active. Existing databases gain a nullable `fallback_filters.last_success` column automatically on startup.
- Filters panel: rules read as sentences with a folder picker, can be reordered, can be tried against a sample message without moving mail, show the filtering method and any fallback error, and ask before discarding unsaved edits or deleting all rules.
- Optional continuous IMAP filtering when ManageSieve is unavailable. The background worker checks new inbox mail while ezmail is running and retains encrypted credentials until disabled or removed.
- Mail search is debounced and can be cleared; the sidebar shows live-update status. Move notifications remain available for ten seconds and explain when undo is unavailable.
- Compose warns before leaving uploaded files, shows attachment sizes, and explains the local draft and attachment limits. Failed message, folder, profile, filter, and TOTP status loads offer retry.
- TOTP users can update a changed mailbox password using their authenticator code and current password via `POST /api/v1/totp/recover`.
- Send responses indicate when saving to Sent is disabled; the composer warns when saving fails.

### Fixed
- Single-part messages (no MIME multipart) opened with a blank body because imapflow gives their root structure no part number. They now display, and a lone attachment is listed and downloadable.
- Isolate message-list caches between sessions, ignore stale message responses, and surface read-marker and reader errors.
- Preserve the latest draft on navigation and protect an in-flight send. Settings and mail dialogs manage keyboard focus; authentication labels are associated with inputs.
- Pending TOTP re-enrollment preserves the active credentials until confirmation.
- Preserve drafts when leaving the composer, report failed bulk actions, and release mailbox locks on flag errors.

## [2.0.0] - 2026-10-21

### Breaking
- **Server-side sessions replace the password-carrying JWT.** Everyone must sign in again once. The `@elysiajs/jwt` dependency is removed, and the old `ezmail_access` cookie is cleared automatically.
- Major dependency upgrades: imapflow 2.5, nodemailer 10, react-router 8 (replaces `react-router-dom`), Vite 8, @vitejs/plugin-react 6, lucide-react 1.x, qr 0.7, concurrently 10.
- `/api/v1/totp/status` now requires a session for the same mailbox.
- The client-sent `fromName` is ignored; the From name comes from Settings → Profile.

### Added
- Reply, reply-all and forward. Forwarded attachments are copied on the server.
- Keyboard shortcuts (`?` lists them), Shift+arrow / PgUp / PgDn / Home / End range selection, and undo for moves and deletes.
- Locally auto-saved drafts; Ctrl/⌘+Enter sends.
- A copy of each sent message is saved to Sent (`SAVE_SENT=false` turns this off).
- Unread counts on all folders.
- Live INBOX updates through IMAP IDLE → server-sent events, opt-in desktop notifications, and an unread count in the tab title.
- Conversation view linked by `Message-ID` / `References`.
- Per-mailbox display name (Settings → Profile).
- Swipe left to archive (or delete) on mobile.
- Passwordless TOTP login: TOTP mailboxes leave the password blank.
- Rate limiting for login (10 per 15 min) and TOTP codes (5 per 15 min), returning `429` with `Retry-After`.
- Attachment download endpoint `GET /api/v1/mail/message/:folder/:uid/attachment/:index`.
- Test suites (bun test, and Vitest + happy-dom), a CI workflow, and project docs (CONTRIBUTING, AGENTS, SECURITY, CHANGELOG).

### Changed
- **Filters API:** `GET /api/v1/filters/` reports `mode: unavailable` when ManageSieve cannot be reached instead of returning a connection error; `PUT` accepts an optional `mode`. A new `fallback_filters` SQLite table stores the optional worker configuration and progress.
- Attachments download on demand instead of being inlined as base64, and inline `cid:` images load from the endpoint.
- Server-side pagination fetches only the requested page.
- Trash, Sent and Archive are found by IMAP special-use role, not by name.
- The Docker image uses Bun 1.4.3 and installs from the lockfile; tests are excluded from the image.
- Bun's idle timeout is raised to 120s so long LLM summaries complete.

### Fixed
- Mail server failures return 502 instead of 200.
- All remote email content (CSS backgrounds, fonts, media) is blocked via the frame CSP, not just `<img>`.
- Fixed: double-wrapped delete response, empty-Trash expunge, From-name encoding.
- The selection clears when switching folders, and each opened message is fetched once.
- The summary panel's close button had no icon; it now shows one.
- Ollama and OpenAI-compatible LLM servers are detected and called on the matching endpoint.
- `COOKIE_SECURE` is honoured.

## [1.7.1]

Baseline for this changelog. See the git history for earlier changes.
