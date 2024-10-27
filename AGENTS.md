# AGENTS.md

Course slides for "Ingénierie des Systèmes d'Information 2" (front-end development with Nuxt 4), built with reveal.js and Vite. Slide content is in French.

## Layout

- `index.html` lists the slides in presentation order, one `<section data-markdown="slides/<chapter>/<slide>.md">` per slide, grouped by chapter.
- `public/slides/<chapter>/*.md`: the slide content (Markdown with reveal.js fragments).
- `public/code/<example>/`: runnable live examples (`index.html`, `script.js`, `style.css`). A slide embeds one with `<div data-code-example="<example>">`, which `src/main.js` turns into an iframe plus links to GitHub and to the standalone page.
- Classes on code blocks in slides: `not-runnable` hides the "evaluate" button on JavaScript snippets; `fix` is a styling class defined in `style/main.css`.

## Conventions

- When a slide shows the code of a live example, the snippet and the files in `public/code/<example>/` must say the same thing. Change both together.
- Live example files use 4-space indentation. Slide snippets may use tighter indentation (1 or 2 spaces) and fold lines so the code fits on a slide; that difference is intended.
- Examples should be driven by user actions (a button click) rather than timers (`setInterval`), so students can connect the code to what happens. The reactivity examples follow this.

