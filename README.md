# vince-ni.github.io

Personal site / résumé for Vince Ni.

Live: https://vince-ni.github.io

## Stack

Plain HTML + modern CSS. No build step. No JavaScript. No tracking.

```
.
├── index.html       Main page
├── style.css        Screen styles (Inter, single column, ~720px max)
├── print.css        Print stylesheet — Cmd+P → ATS-friendly PDF
└── README.md        This file
```

## Editing

1. Edit `index.html` (content) or `style.css` (visual)
2. Preview locally: `open index.html`
3. Commit and push: GitHub Pages rebuilds automatically (~60 seconds)

## Print to PDF

Open the page in any browser, hit ⌘P (or Ctrl+P on Windows). The print stylesheet collapses the layout to a clean single-column ATS-safe format. Save as PDF for résumé submissions.

## Why no framework

The whole site is one page. SSGs (Astro / Next.js / Jekyll) are overkill for one page. Plain HTML/CSS embodies the same "complexity is a liability" principle I apply to my agent stack — the simplest tool that does the job, no more.
