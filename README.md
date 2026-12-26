# Ben Currie

Hugo site for Ben Currie, Signet Studio / ANNEX. Pages and navigation come from one Markdown bullet list. The current page text is placeholder copy.

## Run locally

Install [Hugo](https://gohugo.io/installation/) 0.146 or newer, then from the repository root:

```bash
hugo server
```

Open the URL Hugo prints, usually `http://localhost:1313/`.

Build the static site with:

```bash
hugo
```

The output is written to `public/`.

## Define pages with a bullet list

Edit `content/pages.md`. Each bullet becomes a page, and the bullet text is the page title. The order of the bullets is the order of the navigation.

```markdown
- [Home](/)
- Work
  - Project
- [About](/about/)
- Contact
```

That list maps to pages like this:

| Bullet | Page title | URL |
| --- | --- | --- |
| `- [Home](/)` | Home | `/` |
| `- Work` | Work | `/work/` |
| `- Project` (nested under Work) | Project | `/work/project/` |
| `- [About](/about/)` | About | `/about/` |
| `- Contact` | Contact | `/contact/` |

Rules:

- Add a bullet to add a page and a navigation entry.
- Rename a bullet to rename that page and its navigation entry. A plain title also changes the URL slug. `About` becomes `/about/`. `Studio notes` becomes `/studio-notes/`.
- Reorder bullets to reorder the navigation.
- Nest a bullet with two spaces to make a subpage. `Project` under `Work` is published at `/work/project/`.
- A project can also be created by adding a folder under `content/work/`. See [Add a project](#add-a-project).
- Use a Markdown link when the URL should stay fixed: `- [About](/about/)`. Renaming the link text then changes the title and leaves `/about/` in place.
- `[Home](/)` points at the home page. The home page body lives in `content/_index.md`.
- Lines that are not bullets are ignored, so short notes in `content/pages.md` are fine.

You do not need a Markdown file for every page. A content adapter in `content/_content.gotmpl` reads the list and creates any page that does not already have a content file. A generated page shows a marked placeholder until you add real text.

## Add body text

If a matching content file exists, its body is used as that page's content. The list still supplies the title and the navigation label.

For a top-level page named About, any of these will do:

- `content/about.md`
- `content/about/index.md`
- `content/about/_index.md`

For a nested page, use the parent path:

- `content/work/project.md`
- `content/work/project/index.md`

If a page has subpages, put its own text in `content/work/_index.md` so the folder can also hold those subpages. Images and other files for a page bundle can sit beside `index.md` or `_index.md`.

Keep the file path in sync with the slug from the list. If you rename a plain bullet from `About` to `About the studio`, either rename the content file to match `/about-the-studio/`, or keep the old URL with `- [About the studio](/about/)`.

## Add a project

Create a folder under `content/work/` with a Markdown file and any images:

```text
content/work/harbor-study/
  index.md
  study.jpg
```

```markdown
---
title: Harbor Study
---

Notes about the project.

![Harbor study](study.jpg)
```

That folder is enough. Hugo publishes `/work/harbor-study/`, the Work page lists the project, and a relative image name such as `study.jpg` resolves next to `index.md`. Use a slug for the folder name: `harbor-study`, not `Harbor Study`.

The example project lives in `content/work/project/` and is also named in `content/pages.md`. Use the list when you want to set a project's title or place it in a specific order. A project that exists only as a folder is listed after those bullets, A to Z by title. If the same project is both listed and stored as a folder, it appears once.

Images that sit in the folder but are not referenced in the Markdown are shown under the project text.

## Style knobs

Edit the custom properties at the top of `static/css/site.css`. They control color, type, measure, spacing, and focus style.

```css
:root {
  --color-bg: #14181d;
  --color-text: #e7eaee;
  --color-accent: #d2c2a4;
  --font-mono: "Courier New", Courier, ui-monospace, monospace;
  --measure: 46rem;
  --page-pad: 1.25rem;
}
```

The layout is a single monospace column on a dark slate ground. There is no JavaScript framework. Navigation is a normal list of links, so it works with the keyboard. The skip link appears when it receives focus.

## Deploy to GitHub Pages

The workflow in `.github/workflows/hugo.yaml` builds the site and publishes it with GitHub Actions. It is meant for a project site at `https://bacurrie.github.io/<repo>/`.

1. Push this repository to GitHub.
2. In the repository settings, open Pages and set the source to GitHub Actions.
3. Push to `main`, or run the workflow manually.

The workflow asks GitHub for the Pages base URL and passes it to Hugo. Templates build links with `relURL` and `.RelPermalink`, so stylesheets and navigation stay under `/<repo>/`.

For a local check of that subdirectory layout:

```bash
hugo --baseURL "https://bacurrie.github.io/portfolio-site/"
```

Replace `portfolio-site` with the repository name.

## File layout

```text
content/
  pages.md              bullet list of page titles and navigation order
  _index.md             home page body
  _content.gotmpl       content adapter that turns bullets into pages
  about.md              optional body for the About page
  work/_index.md        optional body for the Work page
  work/project/         example project folder with index.md and images
layouts/
  baseof.html           page shell
  home.html
  page.html
  section.html
  404.html
  _markup/              image and link rendering
  _partials/            list parser, navigation, and page body
static/
  css/site.css          stylesheet and style knobs
.github/workflows/
  hugo.yaml             GitHub Pages deploy
hugo.toml
```
