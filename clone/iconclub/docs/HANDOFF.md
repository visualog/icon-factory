# Iconsclub / Icon Factory Handoff

Updated: 2026-06-17

## Current State

This workspace is `/Users/im_018/Documents/GitHub/collect-ref`, but the working product lives under `clone/iconclub`.

The user-facing artifact is a standalone offline app icon browser with a new A/B comparison page:

- Current app: `clone/iconclub/index.html`
- A/B comparison: `clone/iconclub/ab-test.html`
- Runtime app script: `clone/iconclub/assets/offline-app.js`
- Runtime styles: `clone/iconclub/assets/index-i4XtprWd.css` and `clone/iconclub/assets/offline-overrides.css`
- Local data: `clone/iconclub/data/apps.json`
- Local icons: `clone/iconclub/assets/icons/*.jpg`

The verified local URL is:

```txt
http://127.0.0.1:3014/ab-test.html
```

Validation performed this session:

```txt
curl -s -I http://127.0.0.1:3014/ab-test.html
HTTP/1.0 200 OK
```

The server was started with:

```sh
python3 -m http.server 3014 --bind 127.0.0.1
```

## What Changed

`ab-test.html` was added as a browser-checkable comparison surface.

A side: embeds the current Iconsclub offline clone through `index.html`.

B side: changed from an experimental moodboard/canvas layout to a Curater-inspired curation feed because square app icons do not suit freeform moodboard composition well. The current B type uses:

- Left vertical rail
- Top `Curations / For You / More` navigation
- `Curated icon sets` section
- Horizontal-ish curated set cards generated from `data/apps.json`
- Lower editorial feed with large icon preview cards
- Theme click behavior that updates active set, feed copy, and preview icons

Important copy correction: Curater was used as a layout/design reference only. Do not copy Curater-specific labels like `Browse by themes` or `Glauber curated`. Current copy is Iconsclub-specific: `Curated icon sets`, `Iconclub curated`, and visual-language comparison wording.

## Recent Remote Work

Requested remote:

```txt
https://github.com/visualog/icon-factory.git
```

Remote `icon-factory` was added locally:

```sh
git remote add icon-factory https://github.com/visualog/icon-factory.git
```

Pushed commits:

```txt
f99f2f3 Add iconclub A/B comparison prototype
113a22b Remove Bookmark and video references from icon-factory
```

Remote `icon-factory/main` was verified at:

```txt
113a22be742f769985ddd0aced5475bb39529030 refs/heads/main
```

That remote tree now keeps `clone/` and `.gitignore`, while removing `Bookmark` and `x-동영상-yt-dlp`.

## Repo Boundary Notes

There is an important local/remote mismatch:

- Local `main` / `origin/main` currently points at the broader `collect-ref` history.
- `icon-factory/main` points at the icon factory cleanup line with `clone/iconclub` retained.
- `clone/iconclub/` is ignored by the local `.gitignore` in the current `collect-ref` working tree.

This means new edits inside `clone/iconclub` may not appear in `git status` unless force-added or committed from a tree based on `icon-factory/main`.

Do not blindly push local `main` to `icon-factory/main`; it can remove the iconclub files from the remote. When updating `icon-factory`, base the change on `icon-factory/main` or explicitly verify the target tree contains `clone/iconclub` before pushing.

## Known Gaps

- `ab-test.html` is a static prototype, not integrated into the main `index.html` app navigation.
- The B type is visually useful for comparison, but it is not wired to real save/bookmark/export flows.
- Some UI glyphs in the rail are placeholder symbols, not final icon assets.
- The local running server may still be active from this session; verify with `curl -I` before reporting a URL.
- This handoff file is local under an ignored folder unless explicitly added/committed to the desired remote.

## Recommended Next Step

Turn the B type from a comparison prototype into a product-ready route or mode:

1. Decide whether `ab-test.html` remains a separate experiment or becomes part of `index.html`.
2. Replace placeholder rail symbols with consistent icons.
3. Add real interactions for save, theme filtering, and preview expansion.
4. If committing to `icon-factory`, base the commit on `icon-factory/main` and verify `Bookmark` and `x-동영상-yt-dlp` stay removed.

## Copy-Paste Prompt For Next Session

```txt
Continue work in /Users/im_018/Documents/GitHub/collect-ref, focusing on clone/iconclub. Read clone/iconclub/docs/HANDOFF.md first. The current browser URL is http://127.0.0.1:3014/ab-test.html if the local server is still running. The important remote is https://github.com/visualog/icon-factory.git on icon-factory/main, currently at 113a22b after removing Bookmark and x-동영상-yt-dlp. Do not blindly push local main to icon-factory/main because local main is the broader collect-ref branch and clone/iconclub is ignored there. Continue improving the B Curated Feed UI, keeping Curater as layout inspiration only and using Iconsclub-specific copy.
```
