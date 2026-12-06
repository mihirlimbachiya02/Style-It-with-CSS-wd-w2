# Portfolio Page

A responsive personal portfolio page built with plain HTML and CSS, made for the internship tasks
**Week 1: Build the Page Structure** and **Week 2: Style It with CSS**.

## Preview

| Desktop (1280px) | Phone (375x667) | Phone (360x740) |
|---|---|---|
| ![Desktop view](screenshots/desktop.png) | ![375px phone view](screenshots/mobile -375.png) | ![360px phone view](screenshots/mobile-360.png) |

## Sections

- **Header and menu:** sticky header with links to each section.
- **About:** profile picture and a short introduction.
- **Skills:** a list of the technologies I use.
- **Projects:** three cards (eBookCreator, Vibe, Space Mission Dashboard), each with a link.
- **Contact:** form with name, email and message fields (layout only, it does not send messages yet).
- **Footer:** copyright and GitHub link.

## Design choices

- **Colours:** indigo scheme saved as CSS variables at the top of `style.css`, so the theme can be changed in one place.
- **Font:** [Poppins](https://fonts.google.com/specimen/Poppins) from Google Fonts, with Arial as a backup.
- **Hover effects:** menu links, buttons, skill tags and project cards.
- **Accessibility:** semantic tags, alt text on every image, labels on all form fields, visible keyboard focus, and reduced motion support.

## Responsive layout

The project cards use CSS Grid.

| Screen width | Cards per row |
|---|---|
| Above 900px | 3 |
| 601px to 900px | 2 |
| 600px and below | 1 (stacked) |

## Project structure

```
portfolio/
├── index.html      page structure
├── style.css       all styling and media queries
├── images/         profile picture and project banners (SVG)
├── screenshots/    images used in this README
└── README.md
```

## How to run

1. Download or clone the repository.
2. Open `index.html` in a browser. No install or build step is needed.

Optional: use the **Live Server** extension in VS Code to reload the page automatically.

## Known limitations

- The contact form has no back end, so submitting it does nothing.
- Project banners are simple placeholder graphics, not real screenshots.

## Author

Mihirr, [github.com/mihirlimbachiya02](https://github.com/mihirlimbachiya02)
