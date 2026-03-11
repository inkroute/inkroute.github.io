# inkroute

A minimal Jekyll blog focused on privacy, static sites, and local-first software. No tracking, no external resources, no JavaScript.

## What's inside

- **Zero JavaScript** — Plain HTML and CSS
- **No external fonts or CDNs** — Everything is served locally
- **Dark, readable styling** — Monospace-first, low-contrast enough for long reading sessions
- **RSS feed** — Available at `/feed.xml`
- **Responsive layout** — Works on mobile and desktop
- **Accessible structure** — Semantic HTML and `lang="en"`

## Quick start

### Prerequisites

- Ruby 3.1 or later
- Bundler

### Installation

```bash
# macOS: install a newer Ruby if the system one is too old
brew install ruby@3.1

# use Homebrew Ruby in this shell
export PATH="/opt/homebrew/opt/ruby@3.1/bin:$PATH"

# clone or navigate to the repository
cd inkroute.github.io

# install dependencies
bundle install
```

To make the Ruby change permanent in `zsh`:

```bash
echo 'export PATH="/opt/homebrew/opt/ruby@3.1/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### Serve locally

If port `4000` is already in use, stop the old Jekyll process first:

```bash
lsof -nP -iTCP:4000 -sTCP:LISTEN
kill <PID>
```

Then start the site:

```bash
cd inkroute.github.io
bundle exec jekyll serve --host 127.0.0.1 --port 4000
```

Open `http://127.0.0.1:4000` in your browser.

### Building

```bash
bundle exec jekyll build
```

The generated site is written to `_site/`.

## Writing a new post

1. Create a file in `_posts/` using the format `YYYY-MM-DD-slug.md`
2. Add front matter at the top:

```yaml
---
title: "Your Post Title"
date: 2026-03-11
excerpt: "A short summary for the index and feed."
---
```

3. Write the post in Markdown below the front matter
4. Posts automatically show a reading time estimate
5. Rebuild with `bundle exec jekyll serve` to preview changes

## Site structure

```
.
├── _config.yml              # Site configuration
├── _layouts/
│   ├── default.html         # Base layout
│   └── post.html            # Post layout
├── _posts/                  # Blog posts in Markdown
├── assets/
│   └── css/style.css        # Main stylesheet
├── index.html               # Blog index
├── about.md                 # About page
├── projects.md              # Projects page
├── feed.xml                 # RSS feed
└── README.md                # This file
```

## Philosophy

This site is built around a few simple constraints:
- **Resilience** — No dependence on third-party services
- **Privacy** — No ads, no analytics, no surveillance scripts
- **Simplicity** — Static output, fast load times, low overhead
- **Ownership** — The content stays portable and easy to host

## Deployment

### GitHub Pages

1. Push to `main` (or whichever branch is configured for Pages)
2. Let GitHub build and publish the site

### Other hosts

Upload the contents of `_site/` to any static host.

## Customization

Edit `_config.yml` to change:
- `title` — Site title
- `description` — Meta description
- `baseurl` — Use this if the site lives in a subdirectory

Edit `assets/css/style.css` to change:
- `--bg` — Background color
- `--text` — Text color
- `--accent` — Link and highlight color
- `--code-bg` — Code block background

## License

MIT.

## RSS

`https://inkroute.github.io/feed.xml`
