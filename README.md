# Dependency Changes in AI Coding Agent Pull Requests: Evidence from Python Repositories in AIDev

**English** | [Tiếng Việt](README.vi.md)

[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Data: CC BY 4.0](https://img.shields.io/badge/Data-CC%20BY%204.0-lightgrey.svg)](DATA_LICENSE.md)
[![Dataset: AIDev](https://img.shields.io/badge/Dataset-AIDev-FFD21E)](https://huggingface.co/datasets/hao-li/AIDev)

This repository contains the measurement tool and analysis scripts for the paper:

> Thai Thi Thanh Thao and Vo Hoang Anh. *Dependency Changes in AI Coding Agent Pull Requests: Evidence from Python
> Repositories in AIDev.* In: Proceedings of TAIMMA 2027, Communications in Computer and Information Science
> (CCIS), Springer, 2027. DOI: *to be added on publication*.

**Contents:** [Abstract](#abstract) · [Research questions](#research-questions) · [Method](#method) ·
[Repository layout](#repository-layout) · [Reproducing the results](#reproducing-the-results) ·
[Paper figures and tables](#paper-figures-and-tables) · [Measurement checks](#measurement-checks) ·
[Data availability](#data-availability) · [License](#license) · [How to cite](#how-to-cite) · [Contact](#contact)

## Abstract

Changes that pass code review can still alter how modules depend on one another. We compare import-based dependency
graphs before and after 20,475 merged pull requests (PRs), comprising 1,539 agent PRs and 18,936 human PRs from the
same 162 open-source Python repositories in AIDev. Agent PRs add internal import edges less often (19.4% versus
23.8%). The association persists in repository-clustered models that adjust for PR size, merge style, merge date, and
repository size (odds ratio 0.78, 95% CI 0.65–0.94). Among PRs that add edges, both groups add a median of three.
The adjusted estimate for bringing a package into a dependency cycle is imprecise (odds ratio 0.87, 95% CI
0.56–1.36), and layering violations are too rare for a meaningful comparison. In this sample, fewer agent PRs
introduce internal dependencies, but the evidence on architectural erosion is inconclusive.

**Keywords:** AI coding agents · architecture erosion · dependency graphs · pull requests · mining software
repositories

<p align="center">
  <img src="results/figures/fig1_pipeline_en.png" alt="Workflow for measuring dependency changes in merged PRs" width="90%">
  <br><em>Workflow for measuring dependency changes in merged PRs (Fig. 1 in the paper).</em>
</p>

## Research questions

- **RQ1.** How do dependency additions, package cycles, and coupling change in agent and human PRs?
- **RQ2 (exploratory).** How often do the groups introduce layering violations?
- **RQ3.** How do dependency changes vary across agents?

## Method

The paper gives the full description (Sections 3 and 4). In short:

1. **Agent PRs.** AIDev-pop v4 (Hugging Face `hao-li/AIDev`, revision `7840b6e`, CC BY 4.0) is screened to
   repositories whose primary language is Python, that are not forks, whose open-source licence permits reuse, and
   that have at least three merged agent PRs changing a Python source file.
2. **Merged PRs from Git history.** Each repository is shallow-cloned from 200 days before its first agent PR. On the
   first-parent history of the default branch, a commit subject `Merge pull request #N` (merge style) or a subject
   ending in `(#N)` (squash style) identifies PR *N*. The integration commit `M` and its first parent `M′` are the
   states after and before the PR. No GitHub API token is needed.

   <p align="center">
     <img src="results/figures/fig_pr_identification_en.png" alt="Before and after states of a merged PR" width="85%">
     <br><em>The first-parent history identifies the before (M′) and after (M) states of a merged PR (Fig. 2 in the paper).</em>
   </p>

3. **Comparison group.** Agent PRs are matched to AIDev by repository and PR number. Other PRs merged from six months
   before the first agent PR to six months after the last one form the human group if account identities, co-author
   signatures, commit messages, and branch names show no bot or agent involvement. For merge-style PRs, the author is
   the author of the first commit on the PR branch. At most 300 human PRs per repository are sampled (seed 42).
4. **Dependency graph.** Python source files are parsed with `ast` (tests, documentation, examples, and `setup.py`
   excluded). Each import is mapped to the longest matching internal module. Imports inside functions and inside
   `try/except` blocks are included; imports inside `TYPE_CHECKING` blocks are omitted; dynamic loading through
   `importlib` or `__import__` is not captured. Renamed modules are aligned with `git diff -M`. Graphs are built at
   file and package (directory) level with NetworkX. Two variants (all imports; module-level imports only) are used
   for sensitivity analysis.
5. **Outcomes (after minus before).**

   | Outcome | Definition |
   |---|---|
   | New edges | file-level and package-level imports present after the PR with no counterpart before it |
   | C<sub>new</sub> | at least one package becomes part of a strongly connected component (SCC) of two or more packages |
   | C<sub>exist</sub> | new edges inside existing cyclic components, with no newly cyclic package |
   | ΔC<sub>e</sub> | change in efferent coupling, averaged over packages containing files changed by the PR |
   | ΔI | change in instability I = C<sub>e</sub>/(C<sub>a</sub> + C<sub>e</sub>) of the core packages (top 10% by C<sub>a</sub>; 5% and 20% in sensitivity checks) |
   | Layering violations | new edges against an import-linter `layers` contract or, otherwise, against layers inferred from directory names |

6. **Statistics.** Fisher's exact test with odds ratios (ORs), Mann–Whitney *U* test with Cliff's δ, Wilson 95%
   confidence intervals for proportions, and logistic generalized estimating equations (GEE) with repository
   clusters, adjusted for changed lines, changed files, baseline module count, merge style, and merge date. RQ3 uses
   Kruskal–Wallis tests with ε² and Dunn's post-hoc tests for agents with at least 30 PRs. Holm adjustment is applied
   within test families (α = 0.05, two-sided).

## Repository layout

```
config/          settings.yaml (thresholds, seeds, paths) and generated per-repository layer rules
src/aierosion/   library: data filters, Git access, import graph, outcomes, layer rules, statistics
scripts/         pipeline steps 00-08
tests/           unit tests
tools/           export of the draw.io diagrams
results/figures/ workflow diagrams and their draw.io sources (src/)
```

`data/`, `results/tables/`, `results/manual_check/`, and `results/logs/` are created by the scripts.

## Reproducing the results

**Requirements**

- Windows, macOS, or Linux with `git` 2.45 or newer (`GIT_NO_LAZY_FETCH` is used for partial clones)
- [uv](https://docs.astral.sh/uv/), which installs Python 3.12 and the pinned dependencies from `uv.lock`
- About 20 GB of free disk space during mining (each clone is removed after its repository is processed)
- No GitHub token: all steps use `git` and public github.com URLs

The study was run on Windows 11 with Python 3.12.

**Commands**

```bash
uv python install 3.12
uv sync
uv run python scripts/00_check_env.py        # environment report
uv run pytest -q                             # 19 unit tests

uv run python scripts/01_download_aidev.py   # about 1.4 GB, pinned dataset revision
uv run python scripts/02_filter_agent_prs.py
uv run python scripts/03_mine_repos.py --workers 8          # several hours; resumable
uv run python scripts/04_layer_violations.py
uv run python scripts/03b_core_sensitivity.py --workers 4   # core-package thresholds 5%, 10%, 20%; resumable
uv run python scripts/05b_review_violations.py
uv run python scripts/05c_screen_human_prs.py
uv run python scripts/06_statistics.py
uv run python scripts/07_figures.py --lang en
uv run python scripts/08_numbers.py
```

`03_mine_repos.py` caches each repository in `data/interim/mined/` and can be stopped and restarted. Options:
`--repos owner/name ...` mines selected repositories, `--retry-errors` re-mines repositories that failed for
transient reasons, and `--limit N` runs a trial. Repositories deleted from GitHub are reported and excluded.

| Step | Script | Main outputs |
|:---:|---|---|
| 00 | `00_check_env.py` | environment report |
| 01 | `01_download_aidev.py` | `data/raw/aidev/*.parquet`, `schema.json` |
| 02 | `02_filter_agent_prs.py` | `data/interim/agent_prs.csv`, `results/logs/filter_funnel.csv` |
| 03 | `03_mine_repos.py` | `data/interim/mined/`, `data/interim/mined_prs.csv`, `results/logs/mining_repos.csv` |
| 04 | `04_layer_violations.py` | `data/processed/pr_metrics.csv`, `data/processed/violations.jsonl`, `config/layer_rules/*.json` |
| 03b | `03b_core_sensitivity.py` | `results/tables/core_sensitivity.csv` |
| 05b | `05b_review_violations.py` | `results/manual_check/violations_review.csv` (every flagged layering edge with its commit link) |
| 05c | `05c_screen_human_prs.py` | `results/manual_check/human_screen.csv` (audit of 50 random human PRs for agent traces) |
| 06 | `06_statistics.py` | `results/tables/*.csv`, `stats_summary.json` |
| 07 | `07_figures.py` | `results/figures/fig3`–`fig7` (PNG at 300 dpi and SVG) |
| 08 | `08_numbers.py` | `results/tables/numbers.json`, `claims.json` |

Each script appends a record (code commit, time, parameters, outputs) to `results/logs/runs.jsonl`.

<details>
<summary><b>Per-PR output: <code>data/processed/pr_metrics.csv</code></b></summary>
<br>

| Column | Meaning |
|---|---|
| `repo`, `number`, `group`, `agent` | repository, PR number, `agent` or `human`, agent name or `Human` |
| `sha_before`, `sha_after`, `merge_style` | commits `M′` and `M`; `merge` or `squash` |
| `status` | `ok`, `not_on_first_parent`, `no_py_source_change`, or `error` |
| `loc_changed`, `files_changed`, `py_files_changed` | PR size |
| `added_edges`, `removed_edges`, `edges_per_file`, `added_pkg_edges` | dependency changes |
| `cycle_new_pkgs`, `cycle_existing_only`, `new_cycle`, `d_cyclic_pkgs`, `d_cyclic_modules` | cycle changes (C<sub>new</sub>, C<sub>exist</sub>) |
| `added_edges_all`, `added_edges_top`, `cycle_new_pkgs_all`, … | the same outcomes on the two alternative graphs |
| `pkgs_touched` | packages whose source files the PR changes |
| `d_ce_mean`, `d_i_core` | ΔC<sub>e</sub> and ΔI |
| `new_violations`, `has_violation`, `rq2_eligible`, `layer_source` | layering |
| `renamed_py`, `rename_detection`, `missing_blobs`, `parse_errors` | data-quality flags |

Commit author names and e-mail addresses are not included in this file.

</details>

## Paper figures and tables

| Paper | Content | Source |
|---|---|---|
| Fig. 1 | Workflow | `results/figures/src/fig1_pipeline_en.drawio` |
| Fig. 2 | Before and after states of a merged PR | `results/figures/src/fig_pr_identification_en.drawio` |
| Fig. 3 | Example of a new edge, a new cycle, and a layering violation | `results/figures/src/fig2_metric_example_en.drawio` |
| Fig. 4 | Incidence of dependency changes by group | `07_figures.py` → `fig3_rates_by_group_en` |
| Fig. 5 | Distribution of new edges (cumulative) | `07_figures.py` → `fig6_edges_ecdf_en` |
| Fig. 6 | Mean new edges per PR by repository | `07_figures.py` → `fig7_repo_scatter_en` |
| Fig. 7 | Dependency additions and newly cyclic packages by agent | `07_figures.py` → `fig5_per_agent_en` |
| Tables 1–6 | Screening, sample, RQ1 comparison, GEE estimates, size quartiles, agents | `02_filter_agent_prs.py`, `06_statistics.py`, `08_numbers.py` |

`07_figures.py` also draws `fig4_size_strata`, a supplementary figure that is not in the paper (Table 5 gives the same
comparison). The draw.io diagrams are exported with `uv run python tools/export_drawio.py`, which needs draw.io
desktop. Error bars in the data figures are Wilson 95% confidence intervals.

## Measurement checks

| Check | Description |
|---|---|
| Unit tests | 19 tests in `tests/` cover import resolution, renamed files, cycle indicators, author screening, layering, and tie-breaking for core packages |
| Comparison with diffs | Samples of PRs were compared with their diffs on GitHub during development; each error found was fixed, covered by a test, and the data were recomputed |
| Layering violations | Every flagged edge was checked against the source code (`05b_review_violations.py`) |
| Human-group audit | 50 random human-labelled PRs were checked for agent traces on github.com (`05c_screen_human_prs.py`) |

These checks do not establish the accuracy of the tool on a representative sample (paper, Section 6).

## Data availability

The input data, AIDev, are available from [Hugging Face](https://huggingface.co/datasets/hao-li/AIDev) under
CC BY 4.0. The per-PR outcomes (`data/processed/`) and result tables (`results/tables/`, `results/manual_check/`)
will be added to this repository after the paper is published. Only repositories with a reuse-permitting open-source
licence are analysed. The repository publishes computed outcomes, file paths, and commit identifiers, not source code
from those repositories, and it does not publish commit author names or e-mail addresses.

## License

Copyright (c) 2026 Thai Thi Thanh Thao and Vo Hoang Anh.

- Code: MIT License (see [`LICENSE`](LICENSE)).
- Derived data and figures: CC BY 4.0 (see [`DATA_LICENSE.md`](DATA_LICENSE.md)).

## How to cite

If you use this tool or its data, please cite the paper. GitHub also offers a *Cite this repository* button based on
[`CITATION.cff`](CITATION.cff).

```bibtex
@inproceedings{thao2027dependency,
  author    = {Thai, Thi Thanh Thao and Vo, Hoang Anh},
  title     = {Dependency Changes in {AI} Coding Agent Pull Requests: Evidence from {Python} Repositories in {AIDev}},
  booktitle = {Proceedings of TAIMMA 2027},
  series    = {Communications in Computer and Information Science},
  publisher = {Springer},
  year      = {2027},
  note      = {DOI to be added on publication}
}
```

The study uses AIDev:

> H. Li, H. Zhang, and A. E. Hassan. AIDev: Studying AI Coding Agents on GitHub. arXiv:2602.09185, 2026.

## Contact

Faculty of Information Technology, Ho Chi Minh City University of Foreign Languages – Information Technology
(HUFLIT), 828 Su Van Hanh Street, Hoa Hung Ward, Ho Chi Minh City, Viet Nam.

| Author | ORCID | E-mail |
|---|---|---|
| Thai Thi Thanh Thao (corresponding author) | [0000-0003-4180-7022](https://orcid.org/0000-0003-4180-7022) | thaottt1@huflit.edu.vn |
| Vo Hoang Anh | – | 23DH110130@st.huflit.edu.vn |

Bug reports and questions can be submitted through the issue tracker of this repository.
