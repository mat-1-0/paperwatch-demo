# paperwatch

**Client work** · started 15 November 2026 · Python · GitHub Actions

### A research feed that runs itself.

An unattended weekly bot for a nutrition-science public figure's team. It tracks the papers behind a science page and publishes a weekly report of new related research.

## The problem

A science communicator's page cites hundreds of papers. Keeping up with new research around each of them by hand isn't possible.

## Screenshots

![A web page headed NEW PAPERS on a dark blue banner, updated 16 November 2026 with 8 papers listed and 3 new, showing paper cards under a November 2026 heading; each card has a pink NEW mark, its PubMed entry date, a topic tag and the earlier papers it is linked to. The papers are invented sample data.](screenshots/01-most-recent.webp)
*The weekly report's start page: new papers, newest first (sample data)*

![One paper card opened to show a structured abstract with Background, Methods, Results and Conclusions, then its PubMed entry date, its topic, and a line naming the earlier papers it cites or resembles. The study is invented.](screenshots/02-abstract-open.webp)
*A paper unfolded to its full abstract, with the papers it is linked to (sample data)*

![The By topic page with its Filter topics panel open: a search box, five topic checkboxes with two ticked, a Show all button and the line 2 of 5 shown, above the first topic heading.](screenshots/03-by-topic-filter.webp)
*The By topic page and its topic filter (sample data)*

![The status page: a table showing, week by week, how many papers each alternative setting of rules A, B and C would have selected, then an orange warning box and a list of references that could not be matched to PubMed. All figures are invented.](screenshots/04-status-tuning-table.webp)
*The status page: a tuning table, a warning and unmatched references (sample data)*

## What it does

- **Reads the citations.** Parses a science page and pulls out every paper it cites.
- **Matches each to PubMed.** Finds each citation's PubMed record, with rules for the ones that don't match cleanly.
- **Finds what's new.** Each week, looks for new papers that cite the client's sources or closely resemble them.
- **Publishes, unattended.** GitHub Actions rebuilds a weekly report with no one in the loop.

## How it works

**Read** (the science page) → **Match** (to PubMed) → **Search** (citing and similar) → **Publish** (a weekly report)

## Under the hood

paperwatch reads the citations on a science page, matches each one to its PubMed record, and every week looks for new papers that cite them or closely resemble them.

The results go onto a weekly report, rebuilt by GitHub Actions with no one in the loop. It was planned in 21 stages, and each stage closed with its own tests and an audit.

paperwatch began as a client project, built for Glucose Goddess and her team, who now use it.

## By the numbers

| | |
|---|---|
| **Weekly** | runs unattended |
| **21** | planned stages, each audited |
| **302** | commits |
| **1** | real client |

## In this repository

- [sample-output/site/](sample-output/site/): a full weekly report (Most recent, By topic, Status) generated for a made-up science page with fictional papers. Open `index.html` in a browser.
- [sample-output/sample/](sample-output/sample/): the free sample digest paperwatch builds from a prospect's own papers, here for a made-up lab.

## About this repository

This is a public showcase. The source code lives in a private repository; this repo shows what the project delivers: screenshots, sample outputs and release notes.

More on the project: [https://portfolio.mat2s.com/projects/paperwatch/](https://portfolio.mat2s.com/projects/paperwatch/)

Built by Mat ([GitHub](https://github.com/mat-1-0)). All rights reserved unless a LICENSE file says otherwise.
