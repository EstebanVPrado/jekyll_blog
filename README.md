# jekyll_blog

Personal site for [Esteban V. Prado](https://estebanvprado.com), built with
[Jekyll](https://jekyllrb.com/) and the [minima](https://github.com/jekyll/minima) theme.
Pinned to the `github-pages` gem so the local build matches what GitHub Pages serves.

## Requirements

- **Ruby** 2.7 or newer (3.2+ recommended). Check with `ruby -v`.
- **Bundler** — `gem install bundler`.
- On macOS with `rbenv`, make sure the Ruby you want is active: `rbenv local 3.2.2`.

## First-time setup

```sh
git clone <repo-url> jekyll_blog
cd jekyll_blog
bundle install
```

## Run locally

```sh
bundle exec jekyll serve
```

The site is then available at **http://127.0.0.1:4000**.

To rebuild automatically on every save and refresh the browser:

```sh
bundle exec jekyll serve --livereload
```

Handy flags:

| Flag | Purpose |
| --- | --- |
| `--livereload` | Auto-reload the browser after changes |
| `--port 4001` | Use a different port (default `4000`) |
| `--host 0.0.0.0` | Expose the server on your LAN |
| `--incremental` | Rebuild only changed files (faster on large sites) |

Stop the server with `Ctrl+C`.

`_config.yml` is **not** reloaded automatically — restart the server after editing it.

## Build without serving

```sh
bundle exec jekyll build
```

Output goes to `_site/` (git-ignored). Preview a build at a custom location with:

```sh
bundle exec jekyll build --destination /tmp/site && python3 -m http.server -d /tmp/site 8000
```

## Writing content

- Posts live in `_posts/` and must follow `YYYY-MM-DD-title.md`.
- Standalone pages live in `pages/` (or the repo root, e.g. `404.html`).
- Front matter is required, e.g.:

  ```yaml
  ---
  layout: post
  title: "My post title"
  date: 2026-12-04
  categories: posts
  ---
  ```

- Site-wide settings (title, description, social handles, timezone) are in `_config.yml`.
  The timezone is set to `Europe/Berlin`; posts dated "today" are included based on it.

## Project layout

```
_config.yml      Site settings and build configuration
Gemfile          Ruby dependencies (github-pages, minima, jekyll-feed, webrick)
_posts/          Blog posts
pages/           Standalone pages
index.markdown   Home page
404.html         Not-found page
CNAME            Custom domain used by GitHub Pages
_site/           Generated output (git-ignored, do not edit)
```

## Troubleshooting

**`bundle exec jekyll serve` fails with `cannot load such file -- webrick`**
You're on Ruby 3+, where WEBrick is no longer in the standard library. `webrick` is
already in the `Gemfile`; run `bundle install` to pick it up.

**`Bundler can't satisfy your Gemfile's dependencies`**
Run `bundle install`. If the `Gemfile.lock` complains about platforms (for example after
switching between macOS and Windows), refresh it with `bundle update`.

**Need to preview without Bundler**
Useful as a quick fallback if the bundle is broken:

```sh
JEKYLL_NO_BUNDLER_REQUIRE=true jekyll serve
```

This uses globally installed gems and may differ from what GitHub Pages builds.

## Deployment

The site is published with GitHub Pages (`github-pages` gem, `CNAME` for the custom
domain). Commit the changes and push to the branch GitHub Pages serves — no build step
is needed locally.
