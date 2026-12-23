<!-- Repo path: SETUP.md (3c-boardroom-hq) -->
# 3C Boardroom HQ — SETUP

Names only. No secret values are written in this file. Written to the Cooking Lab Standard, section G (v1.4), on 23.12.2026. It replaces the older 11-step guide; the useful steps (tables, R2 files, Worker secrets) are kept in sections 4, 5 and 7.

---

## 1. What it is

Repo: `Anica-blip/3c-boardroom-hq`. Caelum's private workspace, where Chef and Caelum meet: a slide-out chat with Caelum, a document panel (copy and download as `.md`), a bookshelf of folders whose files can be opened, edited and saved, and dated session minutes.

**Status: ON HOLD (Plan A, Chef 15.11). The pages are live at `https://threadcommand.center/` (domain connected via Cloudflare on GitHub Pages); the Worker is not deployed.** Facts checked on 23.12.2026:

- No Boardroom Worker exists in Cloudflare (the account's Worker list has none).
- `config.js` still holds the placeholder `YOUR_WORKER_URL` for the Worker address, so the chat, minutes and bookshelf cannot reach any Worker.
- GitHub Pages: live, with the domain `threadcommand.center` connected via Cloudflare.

## 2. Addresses

| What | Address |
|---|---|
| App (private) | `https://threadcommand.center/` (file `CNAME`) |
| Sign-in page | `https://threadcommand.center/login.html` |
| Worker | none yet (planned name `caelum-boardroom-hq`; no address) |
| Admin page | none; the app itself is the private workspace |

## 3. External services

| Service | Used for |
|---|---|
| GitHub Pages, with the domain on Cloudflare | Hosts the pages at `threadcommand.center` (live; domain connected via Cloudflare on GitHub Pages) |
| Supabase project 3C Control Center (`uqyqpwhkzlhqxcqajhkn`) | GitHub sign-in and the six `caelum_` tables |
| GitHub | Sign-in provider, through Supabase |
| Cloudflare Worker `caelum-boardroom-hq` | Not deployed. Would stream Caelum's replies and read and save Boardroom files |
| Cloudflare R2, bucket `3c-boardroom-hq` | Brain file, skill files, minutes and bookshelf files. The bucket exists (created 29 May 2026); what is inside was not checked |
| Claude (Anthropic) | Caelum's replies, called by the Worker with the secret `CLAUDE_API_KEY` |

**Self-hosted since 23.12.2026** (nothing is loaded from Google or a CDN any more):

| What | Where | Version |
|---|---|---|
| Open Sans | `css/fonts.css`, `fonts/open-sans-latin-wght-normal.woff2` | variable, latin |
| Supabase sign-in library | `vendor/supabase/supabase.js` | supabase-js 2.121.0 |
| marked (Markdown reader for the document panel) | `vendor/marked/marked.umd.js` | 18.4.4 |

Licences: Open Sans SIL OFL 1.1; supabase-js and marked MIT (marked's licence is in `vendor/marked/LICENSE.md`).

## 4. Supabase

- **Project:** 3C Control Center (`uqyqpwhkzlhqxcqajhkn`); the Boardroom has no project of its own.
- **Tables** (script `sql/schema.sql`, safe to run again): `caelum_sessions`, `caelum_messages`, `caelum_folders`, `caelum_files`, `caelum_minutes`, `caelum_decisions`. **Checked 23.12.2026:** all six exist, row-level security is on, 4 policies each. The policy wording was not read.
- **Sign-in:** GitHub provider. Redirect addresses used by the pages: `https://threadcommand.center/index.html` (login page) and the page's own origin plus `/index.html` (`js/supabaseAPI.js`). `https://threadcommand.center/**` must be in Supabase's redirect URL list; **not read from here**.
- **Public values in code:** the Supabase URL and anon key (`config.js`), as designed. Nothing else.
- **Setup steps if starting again:** open the Supabase SQL Editor, run `sql/schema.sql`, then Authentication, Providers, GitHub: enable it with the GitHub OAuth App's client id and secret (entered in Supabase only).

## 5. Workers

| | |
|---|---|
| Name | `caelum-boardroom-hq` (from `worker/wrangler.toml`) |
| Status | **Not deployed** |
| Code | `worker/worker.js`; config `worker/wrangler.toml` |
| Deploy | Wrangler from the `worker/` folder (`wrangler deploy`); never GitHub Actions |
| Binding | R2 bucket `3c-boardroom-hq` as `BOARDROOM_BUCKET` |
| Secrets the code reads, names only | `CLAUDE_API_KEY`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `ALLOWED_USER_ID` |
| Routes | `POST /chat`, `GET /minutes/latest`, `GET /list/<prefix>`, `GET /files/<key>`, `POST /files/<key>` |
| Access | Every request except the browser preflight needs a Supabase sign-in, and only the account whose User UID is `ALLOWED_USER_ID` is let in; without the three Supabase secrets set it refuses everything |
| Browsers allowed | `https://threadcommand.center`, `https://www.threadcommand.center`, `https://anica-blip.github.io` |
| Model | `claude-sonnet-4-20250514` (set in `worker.js`) |
| Register | No row in the Workers and Logins register (checked in update 2 of 22 Nov 2026). It needs one when the Worker is deployed |

**When taken off hold:** set the four secrets with `wrangler secret put <NAME>` from the `worker/` folder, run `wrangler deploy`, then put the Worker's address into `WORKER_URL` in `config.js`. `ALLOWED_USER_ID` is the User UID of Chef's GitHub user (Supabase, Authentication, Users).

**R2 files the Worker reads** (if one is missing, Caelum still replies, with less to work from):

| R2 path | Used for |
|---|---|
| `brain/caelum-core.md` | Caelum's brain file, read on every reply |
| `boardroom/minutes/*.md` | The file whose name sorts last is the latest minutes; start names with the date (for example `2026-10-03-session.md`) |
| `skills/campaign-strategy.md` | Keywords: campaign, youtube, tiktok, shorts, video |
| `skills/brand-voice.md` | Keywords: brand, voice, copy, caption, post |
| `skills/pr-manager.md` | Keywords: pr, press, announcement |
| `boardroom/youtube/podcast-roadmap.md` | Keyword: podcast |
| `3c-lifeline/overview.md`, `aurion.md`, `jan.md`, `anica.md`, `casey.md` | Keywords: lifeline, aurion, jan, anica, casey |
| `3c-members/overview.md`, `falcon.md`, `panther.md`, `wolf.md`, `lion.md` | Keywords: member, persona, falcon, panther, wolf, lion |
| `brand-kit/brand-guidelines.md` | Keywords: logo, philosophy, culture |

Only one skill file loads per message, chosen from the keywords in Chef's message.

## 6. Login

GitHub sign-in through Supabase (section 4).

1. `index.html` loads `js/auth.js`, which asks Supabase for the signed-in user. None: the visitor is sent to `login.html`. The name `@<github user>` is shown in the header.
2. `login.html` starts the GitHub sign-in and returns to `https://threadcommand.center/index.html`.
3. **The page only checks that someone is signed in.** It does not check that the account is the owner (no `is_owner()` call). The owner lock is in the Worker (`ALLOWED_USER_ID`, section 5) and in the table policies (section 4, wording not read). With no Worker deployed, there is no lock on the chat and files.
4. **Session name:** none of its own; the Supabase library's default (`sb-uqyqpwhkzlhqxcqajhkn-auth-token`) is used. The newer 3C tools each have their own `storageKey`.
5. The Boardroom page has a sign-out button (bottom right, door icon).

## 7. Deploy

- **Pages:** live; domain connected via Cloudflare on GitHub Pages. It serves from the repo with the custom domain `threadcommand.center` (the `CNAME` file is in the repo), so a push to `main` updates the live pages.
- **Worker:** by hand with Wrangler (section 5). Nothing is automatic.
- **After the domain is in place:** the Supabase redirect list and `config.js` `WORKER_URL` must match it.
- **Live check (when off hold):** open the address signed out (it should go to the sign-in page), sign in as the owner, open the chat and send a message, open the bookshelf and save a file.

## 8. Tests

| Check | Result |
|---|---|
| Supabase tables | Six `caelum_` tables, row-level security on, 4 policies each (read-only query, 23.12.2026) |
| Cloudflare | No Boardroom Worker in the account; bucket `3c-boardroom-hq` exists (read-only, 23.12.2026) |
| Pages in a headless Chrome (23.12.2026, desktop and phone width, with stand-ins for Supabase) | `login.html` and `index.html` load with no page errors; the font, the Supabase library and `marked` come from the repo (`marked.parse` turns Markdown into HTML); no request leaves the site |
| Real sign-in, chat, bookshelf, minutes | Not tested (no Worker to talk to) |
| Worker | Not tested (not deployed) |
| Supabase redirect list, R2 contents | Not checked |

## 9. Open points

- **On hold.** The pages are live, but the chat, minutes and bookshelf do nothing until the Worker is deployed and `WORKER_URL` is set.
- The pages do not check for the owner (section 6); the lock depends on the Worker and the table policies.
- `worker/wrangler.toml` comments say to set a secret `SUPABASE_SERVICE_ROLE_KEY`; the code does not read it (section 5 lists what it reads).
- This app has no row in the Workers and Logins register (no Worker yet, but the sign-in exists; session name in section 6).
- The old script address for `marked` (`jsdelivr.net/npm/marked/marked.min.js`): the current `marked` package (18.4.4) has no `marked.min.js` at its root, so that address may not have worked (jsDelivr may build one; could not be checked live). The repo now carries its own copy.

## 10. Change log

| Date | Change | By |
|---|---|---|
| 23.12.2026 | README: Status written as on hold (Plan A, Chef 15.11; pages live, Worker not deployed); How It Is Built, File Structure, Security and Privacy and Documentation sections added. SETUP.md rewritten to section G | Champ, on Chef's word (Chief's report 23.12) |
| 23.12.2026 | Self-hosted the font, the Supabase library and marked (`css/fonts.css`, `fonts/`, `vendor/`); Google Fonts and CDN links removed from `index.html`, `login.html` and `css/styles.css` | Champ, on Chef's word |
