# Portfolio and résumé

The website reads `content/profile.json`. The checked-in application PDF is a one-page export with direct project links. The LaTeX builder provides an alternate layout and overwrites both PDF copies when run. Check the rendered page before committing.

Only projects marked shipped with resume.include enabled and no target flag can appear in the LaTeX export. Update measured results and link the evidence in each project README. Keep phone numbers out of public exports.

## Commands

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check + static build to dist/
npm run resume     # needs pdflatex (TeX Live / MacTeX / MiKTeX)
npm run artifact   # single-file build for a claude.ai preview
```

## Deploy (Vercel)

Import the repo, framework preset **Vite**, build command `npm run build`, output `dist`. No environment variables needed.

## What moves, and where

| Where | Effect |
|---|---|
| Hero | The name is sampled into ~3–6k points that sweep in left to right, scatter from the pointer and drift apart as you scroll |
| Results ticker | Real project numbers; speeds up and skews with scroll velocity |
| Section titles | Letters start scattered and settle as the heading scrolls in (always readable) |
| Project list | Letter-roll on hover, a cursor-following cover preview, accordion with a self-drawing cover |
| Story | Pinned horizontal timeline on wide screens with a progress line |
| Say hello | Letters gain weight near the pointer (variable font axis) |
| Everywhere | Custom cursor and magnetic buttons on mouse devices |

`prefers-reduced-motion` turns all of it off and shows the static page.
