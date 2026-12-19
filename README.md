# Personal profile card

A responsive personal profile card, built as a single `index.html` file with no
dependencies and no build step.

Built with OpenAI Codex as a practical assignment.

## What it does

- Name, role and three technical skills
- Light and dark themes, driven entirely by CSS custom properties
- Theme toggle that follows the operating system on a first visit, remembers an
  explicit choice in `localStorage`, and keeps following system changes until
  the user overrides it
- A **Save contact** button that builds a vCard 3.0 in the browser, downloads it
  via a Blob and an object URL, then revokes the URL. No libraries, no server
- A pointer-tracked 3D tilt with a specular highlight, disabled under
  `prefers-reduced-motion` and on touch devices

## Running it

Open `index.html` in a browser. There is nothing to install.

## Notes

- Text contrast was checked against WCAG AA in both themes
- Layout holds from 320px up with no horizontal scroll
- `<meta name="theme-color">` is updated on toggle so mobile browser chrome
  matches the active theme
