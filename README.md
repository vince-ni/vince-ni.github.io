# vince-ni.github.io

Personal site, writing and résumé for Vince Ni.

Live: https://vince-ni.github.io

## Stack

Plain HTML + modern CSS. No build step. No JavaScript beyond the two inline print handlers on `cv.html`. No tracking.

```
.
├── index.html                           Home: positioning, writing, projects, CV entry
├── zh.html                              Chinese home and entry points to English projects
├── cv.html                              Plain CV: experience, education, skills; Cmd+P → single-column PDF
├── zen.html                             Project page: what runs, what is public code, what is a candidate
├── writing/
│   ├── index[.zh].html                  All writing, with a 2026 timeline in two languages
│   ├── looking-back[.zh].html           Four questions with dated external sources
│   ├── 2026-MM[.zh].html                Monthly chapters with stable #dMMDD links
│   ├── keep-the-practice[.zh].html      Growing with AI, essay 1
│   ├── what-would-change-my-mind[.zh].html  Essay 2
│   ├── the-next-decision[.zh].html      Essay 3
│   ├── targeted-mutation-review.html    Experiment report (Nov 2026, published Dec 2026)
│   ├── task-run-execution.html          Design note (Sep 2026, candidate)
│   ├── cross-vendor-review.html         Incident report (Aug 2026, updated Sep 2026)
│   └── heldout-gate.html                Incident report (Aug 2026, updated Dec 2026)
├── style.css                            Screen styles (Inter + Fraunces, single column, 760px max)
├── article.css                          Article and project-page styles, status tags
├── essays.css                           Home and essay typography
├── journal.css                          Timeline, reading guide and chapter navigation
├── print.css                            Print stylesheet — Cmd+P on the CV page → ATS-friendly PDF
└── README.md                            This file
```

## Editing

1. Edit `index.html` (content) or `style.css` (visual)
2. Preview locally: `python3 -m http.server 8787` then open http://localhost:8787 (or `open index.html`)
3. Commit and push: GitHub Pages rebuilds automatically (~60 seconds)

## Maintaining the timeline

The English and Chinese chapters first appeared on 28 December 2026. Individual dates track the underlying record. Keep the note date and page publication date separate. Label later recollections, revisions, proposals and first-known archive dates in both versions. Keep the source material outside the public tree.

Each entry has a stable fragment such as [January 28](writing/2026-01.html#d0128) and a same-day link in the [other language](writing/2026-01.zh.html#d0128). Update both indexes and check incoming fragments when adding a note. The reading guide orders questions by how directly readers can test them. Place dated links to research alongside the claims they support.

## Publishing: three timestamps per release

Commit dates are author-set and prove nothing on their own. After the publish commit is pushed, three cheap third-party stamps:

```bash
# 1. GitHub Release (server-side timestamp), one per published or revised page.
git tag -a writing/heldout-gate@2026-09-25 -m "Publish: Prompt Evolution Overfits (Sep 2026 revision)"
git push origin writing/heldout-gate@2026-09-25
gh release create writing/heldout-gate@2026-09-25 --title "heldout-gate, Sep 2026" --notes "Case-study sections added; fixture epsilon correction noted."

# 2. Internet Archive snapshot of the live page.
curl -s "https://web.archive.org/save/https://vince-ni.github.io/writing/heldout-gate.html" -o /dev/null -w "%{http_code}\n"
```

3. For citable artifacts (library releases, paper drafts): a Zenodo DOI. Enable the repository once in Zenodo's GitHub integration; every later GitHub Release is archived with a DOI automatically. Paper drafts can also be uploaded to Zenodo directly as preprints.

Each page's status block links to the file's commit history on GitHub, so the revision trail is public.

## License

Text on this site is © Vince (Shenjunyan) Ni and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): reuse with attribution (name, page URL, date). Code samples are MIT. Third-party brand names remain theirs.

## Claims discipline

Every number on the site must trace to a primary log; the private ledger that tracks each claim lives outside this repo. Each article and project page opens with a status block: status (draft → in progress → finished → superseded), the kind of evidence it rests on, a confidence label for its central claim (certain / likely / possible / unlikely, each with a reason), the date it was last verified and what was re-checked, and one sentence on what would change the author's mind.

## Print to PDF

Open the page in any browser, hit ⌘P (or Ctrl+P on Windows). The print stylesheet collapses the layout to a clean single-column ATS-safe format. Save as PDF for résumé submissions.

## Why no framework

The whole site is seven hand-written pages. SSGs (Astro / Next.js / Jekyll) are overkill at this size. Plain HTML/CSS embodies the same "complexity is a liability" principle I apply to my agent stack — the simplest tool that does the job, no more.
