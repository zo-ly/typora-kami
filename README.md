# Kami for Typora

> Good content deserves good paper.

A warm, editorial theme for [Typora](https://typora.io): a parchment canvas, a
single ink-blue accent, and a quiet typographic hierarchy. It adapts the
**kami** document-design system to the Typora editing surface, so writing feels
closer to a printed page than to a code editor.

## What it does

- **Warm parchment background** (`#f6f1e7`) — never pure white.
- **One chromatic accent**, ink blue (`#1B365D`), used sparingly: links, the
  section-heading bar, list markers, code keywords, table rules.
- **Warm-toned grays only** — five text levels, each with a faint yellow-brown
  undertone; no cool blue-grays.
- **Depth from hairlines and whisper shadows**, never hard drop shadows.
- Styled end to end: headings, lists, task lists, blockquotes, inline and
  fenced code (with syntax colors), tables, footnotes, collapsible blocks, and
  the table of contents — plus the sidebar, menus, quick-open, and preference
  panes.

## Typography

| Role | Font | Where it comes from |
| --- | --- | --- |
| Latin text, digits & code | **Fira Code** | bundled in `kami/` (SIL OFL 1.1) |
| Chinese | **Noto Sans SC** (Source Han Sans) | bundled in `kami/` (SIL OFL 1.1) |

- Both faces are **bundled** in `kami/`, so the document paints instantly with no
  network wait, renders the same on every machine, and embeds consistently on
  export. Fira Code ships Regular + Bold (including its programming **ligatures**
  `=> -> != >=` inside code blocks); Noto Sans SC ships the simplified-Chinese
  subset (Regular + Bold, ~2 MB total).
- If a bundled file is ever missing, the theme falls back to the system CJK font
  (PingFang SC on macOS, Microsoft YaHei on Windows).

## Installation

1. Open your Typora themes folder — **Preferences → Appearance → Open Theme
   Folder** — or go there directly:
   - **macOS** — `~/Library/Application Support/abnerworks.Typora/themes/`
   - **Windows** — `%APPDATA%\Typora\themes\`
   - **Linux** — `~/.config/Typora/themes/`
2. Copy **both** `kami.css` **and** the `kami/` folder into it. The folder holds
   the bundled fonts — copying only the `.css` will drop them.
3. Restart Typora, then choose **Kami** from the **Themes** menu.

On a new machine (macOS):

```sh
DEST="$HOME/Library/Application Support/abnerworks.Typora/themes"
git clone https://github.com/zo-ly/typora-kami.git
cp -R typora-kami/kami.css typora-kami/kami "$DEST/"
```

## Inspiration & credits

- **[kami](https://github.com/tw93/kami)** by **[Tw93](https://github.com/tw93)**
  — the document-design system this theme is built on: warm parchment, a single
  ink-blue accent, warm neutrals, and restrained hierarchy. Its palette and
  design tokens are the foundation of this theme. Site: <https://kami.tw93.fun>.
- **[Fira Code](https://github.com/tonsky/FiraCode)** by Nikita Prokopov — the
  bundled monospace face with code ligatures (SIL OFL 1.1; license kept at
  `kami/FiraCode-OFL.txt`).
- **[Noto Sans SC](https://fonts.google.com/noto/specimen/Noto+Sans+SC) /
  Source Han Sans** by Google & Adobe — Chinese type (simplified-Chinese subset),
  bundled via [Fontsource](https://fontsource.org) (SIL OFL 1.1; license kept at
  `kami/NotoSansSC-OFL.txt`).
- **[Typora](https://typora.io)** — the editor this theme dresses up.

Thanks to Tw93 for the kami aesthetic, and to the type designers above for
releasing their work under open licenses.

## License

The theme stylesheet (`kami.css`) is free to use and modify. Bundled fonts
retain their own licenses (SIL OFL 1.1), noted above.
