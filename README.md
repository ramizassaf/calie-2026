# CALIE 2026: Computer Applications Lab for Industrial Engineers

A 14-lab computer applications course for second-year industrial engineering students at An-Najah National University. Each lab has learning outcomes, a lesson with worked examples, downloadable data, and a practical assessment with a weighted rubric.

Website: https://ramizassaf.github.io/calie-2026/

## The book

[Download the lab book (PDF)](https://ramizassaf.github.io/calie-2026/downloads/CALIE_2026_Lab_Book.pdf): a designed cover, contents, all 14 labs with their assessments, and 307 questions and problems (review questions, data problems, challenge problems, self-checks and analytical exercises), plus a dataset index, software setup and a quick reference. The book prints no answers; an instructor key is available from the author.

## Contents

| Part | Labs |
|---|---|
| I. Professional and communication skills | 1 Resume and LinkedIn · 2 Technical presentations · 3 Generative AI and prompt engineering |
| II. Documentation and Excel core | 4 Word, Google Docs and Notion · 5 Excel foundations · 6 Plotting and visualisation |
| III. Excel for analytics, data and decisions | 7 PivotTables and dashboards · 8 Power Query · 9 SQLite part 1 · 10 SQLite part 2 · 11 Solver part 1 · 12 Solver part 2 · 13 Statistics and DOE · 14 Engineering economy |

Also included:

- **Test banks**: a 40-question quiz on Labs 1 to 5 (20 true/false, 20 multiple choice, 6 tricky) and 8 analytical CLOZE questions with 48 blanks. Both run in the browser with answer keys, and both ship as Moodle GIFT files.
- **Worked solutions** to all 14 assessments, as a web page and a PDF.
- **61 datasets**, including `shopfloor.db`, a 500-run SQLite production database.
- **Downloads**: the full manual as one PDF, a bundle of PDFs and datasets, a Moodle package, and Lab 4 slides on Notion.

## Layout

| Path | Contents |
|---|---|
| `index.html` | Home page |
| `labs/` | Labs index and `lab-01/` to `lab-14/`, each with `index.html` and a `datasets/` folder |
| `test-banks/` | Quiz and CLOZE pages, GIFT files, plain-text keys, the CLOZE question 8 dataset |
| `solutions/` | Worked solutions |
| `datasets/` | Index of every data file |
| `downloads/` | PDFs, bundle, Moodle package, slides |
| `extras/` | Lab 6 extra: Google Sheets for visualisation |
| `about/` | Course, software, answer keys, edition notes, author |
| `assets/` | Shared styles and icon |

The site is static. Open `index.html` locally or serve the folder; GitHub Pages publishes it from `main`.

## Use in Moodle

1. Unzip `downloads/CALIE_2026_Moodle_14weeks.zip`. Each `WeekNN/index.html` is self-contained; add it as a File or Page resource with that week's `datasets` files.
2. Import the test banks: Question bank → Import → GIFT format.

The answer keys and solutions are public on this site.

## Author and license

Prepared by Dr. Ramiz Assaf, Department of Industrial Engineering, An-Najah National University. Part of the [IE Interactive Lab](https://ramizassaf.github.io/industrial-engineering-lab/).

Copyright © 2026 Ramiz Assaf.

- **Text, figures and questions** (lab pages, the book, test banks, solutions): [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). See [LICENSE-CONTENT.md](LICENSE-CONTENT.md).
- **Code and data** (SQL scripts, `shopfloor.db`, datasets, website source): MIT License. See [LICENSE](LICENSE).

Suggested citation: Assaf, R. (2026). *Computer Applications Lab for Industrial Engineers* (CALIE 2026 ed.). An-Najah National University. https://ramizassaf.github.io/calie-2026/
