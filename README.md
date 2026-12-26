# Ebony Omodara — Portfolio

Static portfolio site. No build step, no framework. Edit content in markdown and JSON, push to GitHub, site updates automatically.


## Quick start

1. Create a GitHub repo named `yourusername.github.io`
2. Upload this entire folder to the repo
3. Go to Settings > Pages > Source: main branch, root
4. Site is live at `https://yourusername.github.io` within a minute


## Folder structure

```
index.html                   Homepage (all sections: hero, projects, about (3 views), contact)
project.html                 Template that renders any project detail page
project-styles.css           Styles for project detail pages

content/
  projects.json              Project list: titles, descriptions, categories, pills
  projects/
    project-03.md            Template: copy this to start a new case study
    smartwear-for-connection.md   One case study per file, named after its slug

assets/
  project-photos/            Covers and images for case studies, named {project-slug}-{description}.ext
  about-me-photos/           Profile photos (hero circle, hover satellites and about section)
  what-i-like-photos/        Objects for the About > Off the clock view
```


## How to edit

### Change project titles, descriptions, order, or categories

Edit `content/projects.json`. Each project has:

```json
{
  "id": 1,
  "slug": "project-slug",        ← Must match the markdown filename
  "title": "Your Project Name",
  "desc": "One-line description shown on the homepage card.",
  "category": "Product Design",  ← Must match a filter button name
  "pills": ["Product Design", "Live App"],
  "cover": "assets/project-photos/project-slug-cover.png",
  "coverColor": "linear-gradient(135deg, #1B4DFF 0%, #6B8AFF 100%)",
  "featured": true               ← Shows under the Featured filter
}
```

### Write or edit a case study

Edit `content/projects/{project-slug}.md`. Format:

```markdown
---
title: Project Name
category: Product Design
pills: [Product Design, Live App]
tools: [Figma, AppSheet]
cover: assets/project-photos/project-slug-cover.png
---

## Section Heading

Your paragraph text here.

- Bullet point
- Another point

**Bold text** for emphasis.
```

### Change your about text

Edit `content/about.md`. Plain markdown.

### Add images

Name every image `{project-slug}-{description}.{ext}` (see Naming conventions below) and put it in the matching folder:

- **Project images** (covers, figures): `assets/project-photos/`
  - Cover: recommended 16:9, JPG or PNG. Set it as `cover:` in the project's markdown frontmatter and in its `projects.json` entry.
- **Profile photos** (hero circle + hover satellites): `assets/about-me-photos/`
  - Square, at least 400×400px. The hero circle (`#hero-avatar` in `index.html`) holds one `.photo-slide` per photo; the first shows by default and the rest cycle while it's hovered. The About me photo (`#about-image`) holds the same photos as `.about-slide` images: each has a `data-caption` (the handwritten text that curves around its corner) and a matching `.about-dot` button underneath.
- **About photo**: also `assets/about-me-photos/`, referenced in the `about-image` block in `index.html`. Portrait, 4:5 ratio, at least 600×750px.
- **About views**: "How I work" pills are `.skill` buttons (description in `data-desc`); "Off the clock" items are `.like` blocks (desktop position `--x`/`--y`, mobile `--mx`/`--my`). Their images live in `assets/what-i-like-photos/` as `what-i-like-{item}.{ext}` (transparent background where possible) and are drawn at real-world scale: `--w` is the image width in centimetres, multiplied by `--u` (px per cm, set on `.likes-field`). `--min` sets a smallest size for tiny objects; `--r` rotates an image.

### Add a new project

1. Copy `content/projects/project-03.md` to `content/projects/{project-slug}.md` and fill it in.
2. Add an entry to `content/projects.json` with `"slug": "{project-slug}"` (must match the markdown filename).
3. Add the cover image to `assets/project-photos/`.
4. Commit

## Naming conventions

- **Project slugs** are lowercase, hyphenated, and describe the project: `smartwear-for-connection`. The slug is used for the markdown filename, the `slug` in `projects.json`, and the start of every image name.
- **Project images**: `{project-slug}-{description}.{ext}`, for example `smartwear-for-connection-persona-jane.png`.
- **Profile photos**: `about-me-{description}-{year}.jpg`, for example `about-me-masters-hci-2025.jpg`.
- Use hyphens, not spaces or underscores. Use lowercase letters.
- Don't rename existing `ID_management_automation-*` images without also updating their references in `projects.json` and `content/projects/ID_management_automation.md`.

### Change links (LinkedIn, email)

Search `index.html` for `linkedin` and `mailto:` and replace with your real URLs.


## Categories

The filter buttons on the homepage are: Featured, Product Design, Research, Publications. To change them, edit the `<button>` elements in `index.html` (search for `filters`). Make sure the `data-cat` value matches what you use in `projects.json`.

If you add, rename or remove a category, also update the `CATEGORIES` list at the top of the script in `project.html`, which builds the project-page breadcrumbs.

Each category has its own link, so you can share one directly: `index.html?category=research#projects`. The category name is lowercased, with spaces turned into dashes (Product Design → `product-design`). Project pages use these links for their breadcrumb (Projects › Category › Project) and their "Back to … projects" link.


## Previewing locally

Browsers block local `fetch` requests, so you can't just open `index.html` directly. Run:

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.


## Design changes

Text and content changes can all be done in GitHub's web editor. For visual/layout changes (CSS, new sections, restructuring), use Claude Code: open the folder, describe what you want, review the diff, push.
