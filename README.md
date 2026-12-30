# CALIE 2026: Computer Applications Lab for Industrial Engineers

A 19-lab computer applications course for industrial engineering students at An-Najah National University: 14 core labs plus 5 extension labs. Version 2 (December 2026) runs the data labs on six well-known public datasets, adds a guided activity with checkpoints, an AI activity, common mistakes and an exit ticket to every lab, and replaces the separate AI lab with course-wide [AI rules](https://ramizassaf.github.io/calie-2026/ai/).

Website: https://ramizassaf.github.io/calie-2026/

## Data

The labs use six public datasets. Each has a Kaggle page and a pinned, no-login copy in [`data/`](data/) with a README data card (columns, units, known issues, licence and citation):

| Dataset | Kaggle | Rows | Labs |
|---|---|---|---|
| AI4I 2020 Predictive Maintenance | [stephanmatzka/predictive-maintenance-dataset-ai4i-2020](https://www.kaggle.com/datasets/stephanmatzka/predictive-maintenance-dataset-ai4i-2020) | 10,000 | 4, 5, 6, 13, 19 |
| Steel Industry Energy Consumption | [csafrit2/steel-industry-energy-consumption](https://www.kaggle.com/datasets/csafrit2/steel-industry-energy-consumption) | 35,040 | 5, 6, 7, 15, 19 |
| Online Retail II | [mashlyn/online-retail-ii-uci](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci) | 1,067,371 | 8 |
| DataCo Smart Supply Chain | [shashwatwork/dataco-smart-supply-chain-for-big-data-analysis](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) | 180,519 | 9, 10, 15, 16, 18 |
| Steel Plates Faults | [uciml/faulty-steel-plates](https://www.kaggle.com/datasets/uciml/faulty-steel-plates) | 1,941 | 6 |
| Concrete Compressive Strength | [maajdl/yeh-concret-data](https://www.kaggle.com/datasets/maajdl/yeh-concret-data) | 1,030 | 6, 13 |

The pinned copies are identical to the Kaggle files (checked value by value against the UCI originals), or marked DERIVED in their data cards, so that the checkpoints and answer keys stay valid. Small teaching files for Solver, engineering economy, CPM, DOE and OEE are in `labs/lab-NN/datasets/`.

## The book

[Download the lab book (PDF)](https://ramizassaf.github.io/calie-2026/downloads/CALIE_2026_Lab_Book.pdf): all 19 labs with their guided activities, AI activities, exit tickets, assessments and references, 391 questions and problems, the AI rules, a bibliography and a dataset index. The book prints no answers; an instructor key and an instructor guide with session plans are available from the author.

## Contents

| Part | Labs |
|---|---|
| I. Professional and communication skills | 1 Resume and LinkedIn · 2 Technical presentations · 3 Word, Google Docs and Notion |
| II. Excel for engineering data | 4 Excel I: tables, references and formulas · 5 Excel II: dynamic arrays, GROUPBY, LAMBDA and the Excel agent · 6 Charts for engineers · 7 PivotTables, dashboards and OEE |
| III. Data, models and decisions | 8 Power Query · 9 SQL I · 10 SQL II · 11 Solver part 1 · 12 Solver part 2 · 13 Statistics and DOE · 14 Engineering economy |
| IV. Advanced analytics and planning (extension) | 15 Forecasting · 16 Monte Carlo risk · 17 CPM and PERT · 18 Power BI and Tableau · 19 Python |

Also included: 95 exit-ticket questions as a Moodle GIFT file, a page of guided-activity checkpoints, a Moodle package and a bundle of the book with the course files and classroom-size data.

## Layout

| Path | Contents |
|---|---|
| `index.html` | Home page |
| `labs/` | `lab-01/` to `lab-19/`; labs that use course files have a `datasets/` folder |
| `data/` | The six public datasets with data cards |
| `ai/` | Working with AI in this course |
| `test-banks/` | Exit tickets (page, GIFT file, key) |
| `solutions/` | Guided-activity checkpoints |
| `datasets/` | Index of all data |
| `downloads/` | Book, bundle, Moodle package, slides |
| `about/`, `references/` | Course notes and bibliography |

## Author and license

Prepared by Dr. Ramiz Assaf, Department of Industrial Engineering, An-Najah National University. Part of the [IE Interactive Lab](https://ramizassaf.github.io/industrial-engineering-lab/).

Copyright © 2026 Ramiz Assaf.

- **Text, figures and questions** (lab pages, the book, test banks): [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE-CONTENT.md](LICENSE-CONTENT.md).
- **Code and course files**: MIT License. See [LICENSE](LICENSE).
- **Public datasets in `data/`**: their own licences (CC BY 4.0 on UCI and Mendeley; CC0 or as stated on Kaggle), credited in each data card.

Suggested citation: Assaf, R. (2026). *Computer Applications Lab for Industrial Engineers* (CALIE 2026 ed., version 2). An-Najah National University. https://ramizassaf.github.io/calie-2026/
