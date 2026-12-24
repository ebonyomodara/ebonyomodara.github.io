# Naming Conventions & Asset Organization

## Folder Structure

```
portfolio/
├── assets/
│   ├── project-photos/     (All project-related images)
│   │   ├── [project-name]-cover.png
│   │   ├── [project-name]-[description].png
│   │   └── ...
│   │
│   └── about-me-photos/    (Profile and about page images)
│       ├── profile-01.jpg
│       ├── profile-02.jpg
│       └── ...
│
├── content/
│   ├── projects/           (Project markdown files)
│   │   ├── smartwear-for-connection.md
│   │   ├── text_to_image_AI_app.md
│   │   └── ...
│   └── projects.json       (Project metadata)
│
└── ...
```

## Image Naming Convention

### Pattern: `{project-slug}-{description}.{extension}`

**Examples:**
- `smartwear-for-connection-cover.png` — Project cover image
- `smartwear-for-connection-persona-jane.png` — User persona
- `smartwear-for-connection-lofi-prototype.png` — Prototype iteration
- `smartwear-for-connection-results-social-presence.png` — Research findings
- `ID_management_automation-cover.png` — Existing project (uses underscores)
- `text_to_image_AI_app-cover.png` — Existing project

### Best Practices

✅ Use hyphens to separate words: `concept-map`, `hifi-prototype`
✅ Use descriptive keywords: `persona`, `sketch`, `prototype`, `results`, `testing`
✅ Lowercase all letters
✅ No special characters except hyphens
✅ Keep names concise but clear (aim for 3-5 words)

## Project Photos Organization

### Smartwear for Connection Images (19 files)

```
smartwear-for-connection-*.png

Core Images:
- cover.png                   (Hero image)
- concept-map.png            (Research/planning)

User Research:
- persona-jane.png           (User persona 1)
- persona-john.png           (User persona 2)
- storyboard.png             (User journey)

Design Process:
- sketch.png                 (Initial concept)
- detailed-sketch.png        (Refined design)

Prototyping:
- lofi-prototype.png         (Lo-fi prototype)
- lofi-prototype-detailed.png (Detailed lo-fi)
- controls.png               (Feature controls)
- testing.png                (User testing setup)

Hi-Fi Prototype:
- hifi-prototype.png         (Final hoodie)
- hifi-interior.png          (Internal components)

Technical:
- hardware-diagram.png       (System architecture)

Evaluation:
- research-tools.png         (Assessment methods)
- results-social-presence.png (Quantitative findings 1)
- results-enchantment.png    (Quantitative findings 2)
- results-correlation.png    (Data correlation)

Demo:
- app-demo.gif               (Application demonstration)
```

## File References in Markdown

All markdown files in `content/projects/` reference images using relative paths:

```markdown
![Image description](../../assets/project-photos/smartwear-for-connection-cover.png)
```

The path structure:
- `../../` — Navigate up two levels from `content/projects/` to portfolio root
- `assets/project-photos/` — Navigate into the project photos folder
- `{filename}.png` — Image file

## About Me Photos

```
about-me-photos/

- profile-01.jpg.README      (Placeholder)
- profile-02.jpg.README      (Placeholder)  
- profile-03.jpg.README      (Placeholder)
- about-photo.jpg.README     (Placeholder)
```

These are currently placeholders and should be populated with actual profile photos when available.

