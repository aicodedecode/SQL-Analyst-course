# SQL for Data Analysts

A free, self-paced course that takes a learner from no SQL to job-ready data analyst. Every lesson has a live
SQL editor that runs in the browser on a realistic company database, and every exercise is checked automatically.

**Live site:** https://aicodedecode.github.io/SQL-Analyst-course/

![Course home page](assets/img/og-image.png)

## What is inside

| | |
|---|---|
| Modules | 16, from relational basics to analytics patterns and SQL in the BI/Python stack |
| Lessons | 87, each with a job hook, objectives, runnable examples, a common-mistake box, dialect notes, auto-checked exercises with hints and solutions, and self-check questions |
| Module quizzes | 10 to 12 questions per module with explanations, shuffled per attempt, plus 3 interleaved review questions from earlier modules (pass mark 70%) |
| Final exam | 40 multiple-choice questions and 10 auto-graded SQL tasks, 90-minute timer that survives reloads (pass mark 75%) |
| Case studies | 6 portfolio projects (retail sales, e-commerce funnel, HR attrition and pay equity, subscription retention, budget vs actual, CRM data cleaning) with README templates |
| Interview prep | 115 questions: concepts, business scenarios, and easy/medium/hard coding problems with runnable, checked solutions |
| Reference | Cheat sheet with a dialect translation table, glossary, datasets and schema, 12-week study plan, official documentation links |
| Extras | SQL playground, client-side search, spaced review (1, 3, 7, 14 days), progress export/import, certificate generated in the browser |

## How it works

- Pure static HTML, CSS and JavaScript. No runtime dependencies on other servers: fonts, the SQL engine and the database are served from this repository.
- SQL runs in the browser with [sql.js](https://github.com/sql-js/sql.js) (SQLite 3.49 compiled to WebAssembly) on `assets/db/course.sqlite`. Each Run in a lesson uses a fresh copy of the database, so examples never affect one another; the playground keeps its own copy until you reset it.
- Exercises compare your result set with the reference solution's (`assets/js/sqlcheck.js`): column names and column order are ignored, numbers compare to 2 decimal places, and row order matters only when the exercise says so. The checker explains what differs.
- Where PostgreSQL, SQL Server or MySQL behave differently, lessons show the dialect version side by side.
- Progress lives in `localStorage` only. Light and dark themes, responsive from 320 px, keyboard accessible, WCAG 2.1 AA checked with axe-core.

## The data

Brightcart is a fictional Indian retailer. `tools/gen_data.py` generates 16 tables with a fixed seed (byte-identical on every run):
customers, products, orders, order_items, returns, stores, employees, departments, salary_history, web_events,
subscriptions, app_logins, gl_accounts, gl_transactions, budgets and a deliberately messy raw_leads table.
Every table is also published as CSV in `data/` for use in other databases.

## Repository structure

```text
index.html, 404.html, search.html, playground.html, about.html, sitemap.xml, robots.txt, .nojekyll, favicon.ico
course/<module>/              module overview, lessons, quiz
projects/  interview/  reference/  exam/  certificate/
assets/css, js, fonts, img    styles, scripts, self-hosted fonts, icons
assets/db/course.sqlite       the practice database
assets/vendor/sqljs/          sql.js (MIT)
data/                         CSV export of every table
tools/                        gen_data.py, build.py, check_content.py, check_sql.mjs, make_icons.py, mdparse.py
tools/content/                Markdown source of every page (format: tools/content/FORMAT.md)
tests/                        quality gate (Playwright, axe-core, HTML checks, link checks)
```

## Build

```bash
pip install -r tests/requirements.txt
python tools/gen_data.py        # database + CSVs
python tools/check_content.py   # validates content and runs every SQL block and solution in sql.js (needs Node 18+)
python tools/build.py           # all HTML pages, search index, sitemap
python tools/make_icons.py      # favicon, touch icon, Open Graph image
```

## Test

```bash
python -m playwright install chromium
bash tests/run_all.sh                                                   # local server under /SQL-Analyst-course/
bash tests/run_all.sh https://aicodedecode.github.io/SQL-Analyst-course/  # the live site
```

The gate runs: content validation (every SQL block executed), HTML parsing and structure checks, external link
checks, a crawl at 1440 px and 390 px (HTTP status of every link and asset, console errors, overflow, title,
description, single h1), axe-core in light and dark themes (zero violations), every example and every exercise
solution through the real editor UI, and end-to-end interaction tests (quiz, exam, review, playground, certificate).

## Deploy

GitHub Pages with GitHub Actions (`.github/workflows/deploy.yml`). In the repository settings, set
Pages > Build and deployment > Source to **GitHub Actions**. Every push to `main` deploys.

## Licence

Code: [MIT](LICENSE). Lessons, exercises and datasets: [CC BY 4.0](LICENSE-CONTENT.md).
Fonts (Source Sans 3, Fraunces, JetBrains Mono): SIL Open Font License. sql.js: MIT.

## Creators

Created by **Harsh Vardhan Singh** (Paytm) and **Abhit Tomar**.

This course is now also part of the combined [Data Analyst Course](https://aicodedecode.github.io/data-analyst-course/) (Excel, SQL, Power BI and career prep in one path).
