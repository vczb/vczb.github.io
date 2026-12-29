# Project instructions

Personal blog by Vinicius Zucatti, built with Jekyll and the `plainwhite-jekyll`
remote theme, published via GitHub Pages at `https://vczb.github.io`.

## Content language

- All posts and user-facing site copy are written in Brazilian Portuguese.
- Keep technical terms and code in English when they are normally used that way.

## Posts

- Always push a new post as a pull request; never push posts directly to `main`.
  The author reviews and merges PRs manually.
- Posts live in `_posts/` and are named `YYYY-MM-DD-slug.md` (lowercase, words
  separated by `-` or `_`; existing files use both).
- `./new_post.sh` prompts for a title and creates an empty file at
  `_posts/YYYY-MM-DD-lowercase-title.md`. Add front matter after running it, or
  use the `newpost` VS Code snippet in `.vscode/markdown.code-snippets` as a
  template (update its placeholder date).
- Required front matter:

  ```yaml
  ---
  layout: post
  title: "Título do post"
  date: 2026-12-16 19:00:00 +0530
  categories: categoria
  ---
  ```

- Post images go in `assets/images/<YYYYMMDD>/` and are referenced with an
  absolute path like `/assets/images/20210712/image.png`.
- The homepage lists posts from `search.json`; keep post titles/subtitles
  plain enough for the Liquid JSON template to escape correctly.

## Site structure

- `_config.yml` — site metadata, theme settings (`plainwhite`), social links,
  analytics, sitemap and search flags.
- `_layouts/`, `_includes/`, `_sass/`, `assets/` — local overrides of the
  remote theme. Files not present here come from `thelehhman/plainwhite-jekyll`.
- `search.json` — builds the client-side search index (`sitemap: exclude: 'yes'`).
- Pages: `index.md`, `about.md`, `sobre.md`, `contato.html`, `timer.html`.
- Custom p5.js include (`_includes/p5js.html`) is present but commented out in
  `_layouts/default.html`.

## Build and verification

- Requires Ruby/Bundler; this environment may not have them installed.
- Install dependencies with `bundle install`.
- Serve locally with `bundle exec jekyll serve`.
- Verify changes with `bundle exec jekyll build` before finishing, when possible.
- `_site/`, `.jekyll-cache/` and `Gemfile.lock` are gitignored; do not commit them.

## Conventions

- Follow `.editorconfig`: 2-space indentation, LF, UTF-8, trimmed trailing
  whitespace, final newline.
- Prefer YAML front matter over inline HTML for post metadata.
- Keep `_config.yml` valid YAML; do not change `remote_theme` unless asked.
- Commit messages: short, capitalized imperative sentences (recent history is in
  English), no attribution.
