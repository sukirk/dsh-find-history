# dsh-find-history

[中文](README.md) | **English**

Adds a search icon to the "Workspaces" header in the DSH Web sidebar. Click it and the search box expands in that row, the sidebar switches to a search page, and you can search what **you typed** across every workspace to find and reopen a conversation you forgot.

The plugin version matches the supported DSH release: `0.3.0` targets DSH `0.3.x`.

<p align="center">
  <img src="https://img.shields.io/badge/version-0.3.0-blue" alt="version">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="license">
  <img src="https://img.shields.io/badge/DSH-0.3.0-7c3aed" alt="DSH">
  <img src="https://img.shields.io/badge/dependencies-0-brightgreen" alt="dependencies">
</p>

<p align="center">
  <img src="docs/panel.png" alt="Search results with highlighted keywords, each row showing the session title, matching excerpt, workspace and time" width="360">
</p>
<p align="center"><sub>Search results with highlighted keywords; each row shows the session title, matching excerpt, workspace and time.</sub></p>

## How it differs from the built-in search

The DSH sidebar already has a search icon; it matches session titles. This plugin searches message bodies.

| | Built-in sidebar search | This plugin |
| --- | --- | --- |
| Searches | Session titles | Message text: what you typed, optionally each turn's final answer |
| Good for | You remember what the session is called | You remember a sentence but not which session it is in |

## Features

- **Fast results**: searches scan a local in-memory index, with no external service to wait for.
- **Usable right after install**: plain JavaScript, zero dependencies, no build step; a ~3 MB local index is built in the background.
- **Indexes real input**: searches what you typed by default, or enable "output" to include each turn's final answer.
- **Simple query semantics**: the entire input is treated as a literal; `Aa`, `ab` and `.*` only toggle case, whole-word matching and regex. Chinese works as a plain substring without tokenization.
- **Easy to navigate**: highlighted keywords, hover previews, and click-to-open with the first match located in the conversation.
- **Local first**: reads local session logs only and makes no external network requests.

## Installation

After installing, refresh the page. A "Find History" entry appears on the sidebar Plugins page and can be disabled at any time.

**Install from GitHub source**

```bash
dsh plugin --profile web add github:sukirk/dsh-find-history
```

**Let an AI assistant install it**

> Install and verify this plugin following `INSTALL_GUIDE.md` in the `sukirk/dsh-find-history` repository.

The package is plain JavaScript with no build step, so a git install needs no `allowBuilds` approval.

## Usage

Click the magnifier icon in the "Workspaces" header (left of the built-in search icon) and type a keyword. `Esc` or the `×` button clears the query and folds the search page back to the session list.

| Control | Behavior |
| --- | --- |
| Scope | Searches your input by default; enable "output" to include each turn's final answer |
| Spaces, quotes, `!` | Ordinary characters: the input is not split into keywords and carries no query syntax |
| `Aa` | Match case |
| `ab` | Whole-word matching: checks ASCII word boundaries only at the query ends, with spaces kept literal; Chinese matches as a contiguous substring and is never relaxed |
| `.*` | JavaScript regular expression; `^` and `$` anchor to lines; invalid or unsafe patterns are reported |
| Sort | By time (default) or relevance |
| Filter and group | Filter by workspace, or group hits by session to see where each session matched |
| Approximate matches | When nothing matches exactly, results relax to overlapping character-pair or word coverage (60% threshold) and are labelled; whole-word and regex searches never relax |
| Keyboard | `↑` `↓` move through results, `Enter` opens, `Esc` closes; the last 10 submitted queries are kept |
| Open a result | Opens the session and locates the first match; archived sessions are unarchived first |

<p align="center">
  <img src="docs/preview-hover.png" alt="Hovering a result row previews the matching message with the keyword highlighted" width="300">
</p>
<p align="center"><sub>Hover a result row to preview the matching message, with the hit highlighted.</sub></p>

## Privacy and data

- Reads session logs only; writes only the local index under `~/.dsh/cache/find-history/`.
- The index stores text you typed and optional final answers, without copying raw session logs. Delete the cache directory to clear it.
- No external network access. Searches use the local same-origin route `/dsh-find-history/search`.
- Archived sessions are not indexed.

Full uninstall:

```bash
dsh plugin --profile web remove dsh-find-history && rm -rf ~/.dsh/cache/find-history
```

## Compatibility and known limits

- Targets DSH `0.3.x` (tested with `0.3.0-rc.1`) and requires Node.js ≥ 22. Tested on Linux only so far.
- The sidebar header row has no public slot, so the entry icon is injected into the DOM. If the icon is missing, refresh the page and check that "Find History" is enabled on the sidebar Plugins page. A sidebar structure change in DSH may need an update here.
- Highlighting uses the browser's CSS Custom Highlight API (Chromium 105+); without it the plugin still scrolls to the match.
- Output search includes only each turn's final answer, not intermediate messages or tool calls.

## Development and tests

```bash
npm test                                  # node --test
node --check index.mjs scan.mjs store.mjs backfill.mjs client.js
node scripts/bench-search.mjs             # synthetic search benchmark
```

Release history: [CHANGELOG.md](CHANGELOG.md). Development notes: [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
