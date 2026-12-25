# BX — Blood X Client

A fast, native X (Twitter) client written in [Blood](https://github.com/anomalyco/blood), with both a desktop GUI (`--gui`) and a terminal UI (TUI).

![BX — Blood X Client GUI](assets/screenshot.png)

- Reads your **For You** and **Following** home timelines
- Loads replies (via `fxtwitter`), avatars, links, quoted posts, and media
- Supports likes, reposts, replies, sorting (**Recent** / **Popular**), pagination, and auto-polling
- Shows an on-screen setup guide on launch if no X credentials are configured

## Requirements

- [Blood toolchain](https://github.com/anomalyco/blood) installed (`blood` on `PATH`)
- An X account (to grab `auth_token` and `ct0` session cookies)
- Opening links in the browser currently invokes `open` (macOS)

## Getting Your X Credentials

> **Security warning:** `auth_token` and `ct0` grant full access to your X account. Never commit `auth.json` or share these values publicly. On Unix/macOS, restrict permissions with `chmod 600 auth.json`.

1. Open `https://x.com` in your browser and sign in.
2. Open Developer Tools:
   - macOS: `Cmd + Option + I`
   - Windows / Linux: `F12` or `Ctrl + Shift + I`
3. Open cookies for `https://x.com`:
   - Chrome / Arc / Brave / Edge: **Application → Cookies → `https://x.com`**
   - Firefox: **Storage → Cookies → `https://x.com`**
4. Copy the exact values of:
   - `auth_token` (required)
   - `ct0` (required)

### Optional Overrides (only if X rotates GraphQL query IDs)

Built-in defaults are already included in `x_client.blood`. If timeline loading or actions stop working, open the **Network** tab in DevTools, filter by `graphql`, reload `x.com` (or perform the action), and copy the query ID from `/i/api/graphql/<ID>/<Operation>`:

| `auth.json` key | Env var | Purpose |
| --- | --- | --- |
| `bearer` | `X_BEARER` | `Authorization: Bearer ...` header value |
| `graphql_id` | `X_HOME_GRAPHQL_ID` | `HomeTimeline` (For You) query ID |
| `latest_graphql_id` | `X_LATEST_GRAPHQL_ID` | `HomeLatestTimeline` (Following) query ID |
| `like_graphql_id` | `X_LIKE_GRAPHQL_ID` | `FavoriteTweet` query ID |
| `repost_graphql_id` | `X_REPOST_GRAPHQL_ID` | `CreateRetweet` query ID |
| `reply_graphql_id` | `X_REPLY_GRAPHQL_ID` | `CreateTweet` query ID |

## Where to Put Your Keys

Credentials are checked in this order:

1. **Environment variables**
   ```bash
   export X_AUTH_TOKEN="your_auth_token"
   export X_CT0="your_ct0"
   ```
   Optional: `X_BEARER`, `X_HOME_GRAPHQL_ID`, `X_LATEST_GRAPHQL_ID`, `X_LIKE_GRAPHQL_ID`, `X_REPOST_GRAPHQL_ID`, `X_REPLY_GRAPHQL_ID`.

2. **Local config file** (`./auth.json` in the project folder — gitignored)
   ```bash
   cp auth.example.json auth.json
   chmod 600 auth.json
   ```
   Then fill in `auth_token` and `ct0` (leave optional fields empty unless overriding defaults).

3. **Global fallback file** (`~/.config/xterm/auth.json`)

If you launch the GUI or TUI without valid credentials, the app displays these setup instructions on screen. After adding your keys, click **RELOAD CREDENTIALS** or press `r` to connect without restarting.

## Build, Run & Test

```bash
# Typecheck and run unit tests
blood check
blood test

# Build the optimized release binary
blood build --release --lto thin -o xterm

# Launch GUI
./xterm --gui

# Launch TUI
./xterm

# Print 10 timeline posts to stdout (debugging)
./xterm --dump
```

## Keybindings

### GUI (`--gui`)
| Key | Action |
| --- | --- |
| `j` / `k` or `↓` / `↑` | Select next / previous post |
| `e` / `Enter` | Toggle replies |
| `l` | Like selected post |
| `t` | Repost selected post |
| `s` | Toggle sort menu (`RECENT` / `POPULAR`) |
| `m` | Load more posts |
| `r` | Refresh feed / reload credentials |
| `b` | Toggle background canvas effects |
| `q` | Quit |

### TUI (default)
| Key | Action |
| --- | --- |
| `j` / `k` or `↓` / `↑` | Select next / previous post |
| `J` / `K` or `PgDn` / `PgUp` | Scroll reading pane |
| `f` / `Tab` (`1` / `2`) | Switch **For You** / **Following** feed |
| `s` | Toggle sort (**Recent** / **Popular**) |
| `m` | Load more posts |
| `e` / `Enter` | Toggle replies |
| `l` | Like selected post |
| `t` | Repost selected post |
| `c` | Open inline reply composer (`Enter` send, `Esc` cancel) |
| `o` | Open first link in browser (falls back to first media URL) |
| `O` | Open first media URL in browser |
| `p` | Toggle inline media preview |
| `r` | Refresh feed / reload credentials |
| `q` | Quit |

## Project Structure

```text
.
├── main.blood         # Entry point, CLI flags (--gui, --dump), TUI mode
├── ui_main.blood      # Native GUI client and setup screen
├── x_client.blood     # Auth loader, X GraphQL + fxtwitter HTTP client, parsers
├── fonts/             # Bundled .ttf fonts used by the GUI + OFL.txt license
├── package.blood      # Blood package manifest
├── package.lock       # Locked dependency versions
├── auth.example.json  # Credential template (safe to commit)
├── .gitignore         # Ignores auth.json, secrets, .blood/, binaries, OS files
└── README.md
```

## Disclaimer

This is an **unofficial**, independent project and is not affiliated with, endorsed by, or connected to X Corp. (Twitter).

BX interacts with X's internal web GraphQL endpoints using your own browser session cookies (`auth_token` and `ct0`). Use at your own risk: X may change or break these endpoints at any time, and using unofficial clients may violate X's Terms of Service or result in rate-limiting or account restrictions. This software is provided "as is", for personal and educational use, without warranty of any kind.
