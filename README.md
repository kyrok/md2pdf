# md2pdf

Render a Markdown file to a print-styled A4 PDF — one command, eleven themes, zero config.

```bash
md2pdf DOC.md                     # → DOC.pdf ("clean" theme)
md2pdf -t github DOC.md           # GitHub README look
md2pdf -t compact DOC.md out.pdf  # explicit output path
md2pdf --css custom.css DOC.md    # bring your own stylesheet
md2pdf --list-themes
```

Built for the everyday case: you wrote a spec, a contract, or a report in
Markdown and need to send it as a clean PDF.

## How it works

GFM Markdown → HTML (via [`marked`](https://github.com/markedjs/marked), run
through `npx`) → wrapped in a print stylesheet → rendered by headless
Google Chrome (`--print-to-pdf`). No LaTeX, no pandoc, nothing to configure.

## Requirements

- macOS or Linux with Bash
- Node.js (for `npx`)

That's it — if no Chrome/Chromium is installed, md2pdf downloads
[`chrome-headless-shell`](https://developer.chrome.com/blog/chrome-headless-shell)
on first run (one-time, cached in `~/.local/share/md2pdf/browsers/`).
An installed Google Chrome or Chromium is used automatically when present;
override the browser binary with `MD2PDF_CHROME=/path/to/chrome`.

## Install

```bash
git clone git@github.com:kyrok/md2pdf.git
ln -s "$PWD/md2pdf/bin/md2pdf" ~/.local/bin/md2pdf   # or anywhere on PATH
```

## Themes

**Built-in** (self-contained, defined as small CSS-variable blocks inside the script):

| Theme | Character |
|---|---|
| `clean` *(default)* | Neutral sans-serif, bordered tables — business documents |
| `serif` | Georgia/book typography, wide margins — contracts, long-form |
| `minimal` | No boxed tables, horizontal rules only — airy and modern |
| `compact` | Small type, tight margins — fewest pages, technical readers |
| `slate` | Blue accent headings — lightly branded |

**Web** (fetched on first use, cached in `~/.local/share/md2pdf/`, offline afterwards):

| Theme | Source |
|---|---|
| `github`, `github-dark` | [sindresorhus/github-markdown-css](https://github.com/sindresorhus/github-markdown-css) |
| `modest`, `air`, `splendor`, `retro` | [markdowncss](https://markdowncss.github.io/) |

Web themes get a print-adjustment layer on top (A4 page setup, page-break
rules, print-safe backgrounds, print font size).

## Adding a theme

Each built-in theme is a ~10-line CSS-variable block in `bin/md2pdf`
(`theme_vars()`). Copy one, change fonts/colors/margins, add its name to
`--list-themes`. Web themes are one URL in `web_theme_url()`.

## License

MIT
