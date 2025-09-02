
# Mechanical Engineering – Jekyll Site (GitHub Pages)

A Markdown-powered site that GitHub Pages will build for you using an official theme.

## Quick Start
1. Create a **public** repository named `USERNAME.github.io` (replace USERNAME).
2. Copy the contents of this folder to the repo root and commit.
3. Go to **Settings → Pages** and ensure Source = `Deploy from a branch`, Branch = `main` & `/ (root)`.
4. Your site will appear at `https://USERNAME.github.io/`

## Update
- Edit `*.md` pages, or add new posts to `_posts/` using the filename format `YYYY-MM-DD-title.md`.
- Commit to `main`. GitHub rebuilds your site automatically.

## Customize Theme
- This starter uses `pages-themes/cayman`. You can switch by changing `remote_theme` in `_config.yml`:
  - `pages-themes/minimal@v0.2.0`
  - `pages-themes/primer@v0.6.0`
  - `pages-themes/slate@v0.2.0`
- Avoid unsupported plugins. Use only themes/plugins whitelisted by GitHub Pages.

## Optional: Custom Domain
- Add your domain in **Settings → Pages** and create a `CNAME` DNS record pointing to `USERNAME.github.io`.
- Commit a `CNAME` file (just the domain name inside) at the repo root for persistence.
