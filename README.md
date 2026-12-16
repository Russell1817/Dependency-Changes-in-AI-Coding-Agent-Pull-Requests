# Dependency Changes in AI Coding Agent Pull Requests: Evidence from Python Repositories in AIDev

[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Data: CC BY 4.0](https://img.shields.io/badge/Data-CC%20BY%204.0-lightgrey.svg)](DATA_LICENSE.md)
[![Dataset: AIDev](https://img.shields.io/badge/Dataset-AIDev-FFD21E)](https://huggingface.co/datasets/hao-li/AIDev)

The English version is shown below. Click **Tiếng Việt** to expand the Vietnamese version on this page.
Bản tiếng Anh hiển thị bên dưới. Bấm **Tiếng Việt** để mở bản tiếng Việt ngay trên trang này.

<details open>
<summary><b>English</b></summary>
<br>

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

</details>

<details>
<summary><b>Tiếng Việt</b></summary>
<br>

**Thay đổi phụ thuộc trong pull request của AI coding agent: bằng chứng từ các kho Python trong AIDev**

Kho mã này chứa công cụ đo và các script phân tích của bài báo:

> Thai Thi Thanh Thao and Vo Hoang Anh. *Dependency Changes in AI Coding Agent Pull Requests: Evidence from Python
> Repositories in AIDev.* In: Proceedings of TAIMMA 2027, Communications in Computer and Information Science
> (CCIS), Springer, 2027. DOI: *bổ sung khi bài được đăng*.

Bài được viết và xuất bản bằng tiếng Anh; phần này là bản tiếng Việt của README.

**Mục lục:** [Tóm tắt](#tóm-tắt) · [Câu hỏi nghiên cứu](#câu-hỏi-nghiên-cứu) · [Phương pháp](#phương-pháp) ·
[Cấu trúc thư mục](#cấu-trúc-thư-mục) · [Chạy lại kết quả](#chạy-lại-kết-quả) ·
[Hình và bảng trong bài](#hình-và-bảng-trong-bài) · [Kiểm tra phép đo](#kiểm-tra-phép-đo) ·
[Dữ liệu](#dữ-liệu) · [Giấy phép](#giấy-phép) · [Trích dẫn](#trích-dẫn) · [Liên hệ](#liên-hệ)

## Tóm tắt

Một thay đổi đã qua bước duyệt mã vẫn có thể làm khác đi cách các module phụ thuộc vào nhau. Chúng tôi so sánh đồ
thị phụ thuộc dựng từ lệnh import trước và sau 20.475 pull request (PR) đã hợp nhất, gồm 1.539 PR của agent và
18.936 PR của người trong cùng 162 kho Python mã nguồn mở thuộc AIDev. PR của agent thêm cạnh import nội bộ ít
thường xuyên hơn (19,4% so với 23,8%). Mối liên hệ này vẫn còn trong mô hình phân cụm theo kho, có điều chỉnh theo
kích thước PR, kiểu hợp nhất, ngày hợp nhất và kích thước kho (tỷ số chênh 0,78, khoảng tin cậy (KTC) 95%
0,65–0,94). Trong các PR có thêm cạnh, trung vị số cạnh thêm của cả hai nhóm đều là ba. Ước lượng đã điều chỉnh cho
việc đưa một package vào chu trình phụ thuộc chưa đủ chính xác (tỷ số chênh 0,87, KTC 95% 0,56–1,36), và vi phạm
phân tầng quá hiếm để so sánh có ý nghĩa. Trong mẫu này, tỷ lệ PR của agent thêm phụ thuộc nội bộ thấp hơn, nhưng
bằng chứng về xói mòn kiến trúc chưa đủ để kết luận.

**Từ khóa:** AI coding agent · xói mòn kiến trúc · đồ thị phụ thuộc · pull request · khai phá kho mã nguồn

<p align="center">
  <img src="results/figures/fig1_pipeline.png" alt="Quy trình đo thay đổi phụ thuộc trong các PR đã hợp nhất" width="90%">
  <br><em>Quy trình đo thay đổi phụ thuộc trong các PR đã hợp nhất (Hình 1 trong bài).</em>
</p>

## Câu hỏi nghiên cứu

- **RQ1.** Việc thêm phụ thuộc, chu trình package và độ ghép nối thay đổi thế nào trong PR của agent và PR của người?
- **RQ2 (thăm dò).** Mỗi nhóm tạo vi phạm phân tầng thường xuyên đến mức nào?
- **RQ3.** Thay đổi phụ thuộc khác nhau thế nào giữa các agent?

## Phương pháp

Bài báo mô tả đầy đủ ở mục 3 và 4. Tóm tắt các bước:

1. **PR của agent.** Từ AIDev-pop v4 (Hugging Face `hao-li/AIDev`, revision `7840b6e`, CC BY 4.0), chọn các kho có
   ngôn ngữ chính là Python, không phải bản sao (fork), có giấy phép mã nguồn mở cho phép dùng lại và có ít nhất ba PR
   của agent đã hợp nhất sửa file Python mã nguồn.
2. **Xác định PR đã hợp nhất từ lịch sử Git.** Mỗi kho được clone nông, bắt đầu từ 200 ngày trước PR đầu tiên của
   agent. Trên lịch sử theo cha thứ nhất (first-parent) của nhánh mặc định, commit có tiêu đề
   `Merge pull request #N` (kiểu merge) hoặc tiêu đề kết thúc bằng `(#N)` (kiểu squash) xác định PR số *N*. Commit
   hợp nhất `M` và cha thứ nhất `M′` của nó là trạng thái sau và trước PR. Không cần GitHub API token.

   <p align="center">
     <img src="results/figures/fig_pr_identification.png" alt="Trạng thái trước và sau của một PR đã hợp nhất" width="85%">
     <br><em>Lịch sử theo cha thứ nhất xác định trạng thái trước (M′) và sau (M) của một PR đã hợp nhất (Hình 2 trong bài).</em>
   </p>

3. **Nhóm đối chứng.** PR của agent được ghép với AIDev theo kho và số PR. Các PR khác được hợp nhất trong khoảng từ
   sáu tháng trước PR đầu tiên đến sáu tháng sau PR cuối cùng của agent sẽ vào nhóm người nếu tài khoản, chữ ký đồng
   tác giả, nội dung commit và tên nhánh không cho thấy bot hay agent tham gia. Với PR kiểu merge, tác giả là người
   viết commit đầu tiên trên nhánh PR. Mỗi kho lấy tối đa 300 PR của người (seed 42).
4. **Đồ thị phụ thuộc.** File Python mã nguồn được phân tích bằng `ast` (bỏ test, tài liệu, ví dụ và `setup.py`).
   Mỗi lệnh import được ánh xạ tới module nội bộ khớp dài nhất. Import trong hàm và trong khối `try/except` được tính;
   import trong khối `TYPE_CHECKING` bị bỏ qua; nạp động qua `importlib` hoặc `__import__` không được ghi nhận. Module
   đổi tên được ghép bằng `git diff -M`. Đồ thị được dựng ở mức file và mức package (thư mục) bằng NetworkX. Hai biến
   thể (mọi import; chỉ import ở mức module) dùng cho phân tích độ nhạy.
5. **Các chỉ số (sau trừ trước).**

   | Chỉ số | Định nghĩa |
   |---|---|
   | Cạnh mới | import mức file và mức package có sau PR mà trước PR không có cạnh tương ứng |
   | C<sub>new</sub> | ít nhất một package trở thành một phần của thành phần liên thông mạnh (SCC) gồm từ hai package trở lên |
   | C<sub>exist</sub> | có cạnh mới trong các thành phần đã có chu trình, nhưng không có package nào mới đi vào chu trình |
   | ΔC<sub>e</sub> | thay đổi độ ghép nối hướng ra, lấy trung bình trên các package chứa file mà PR sửa |
   | ΔI | thay đổi độ bất ổn định I = C<sub>e</sub>/(C<sub>a</sub> + C<sub>e</sub>) của các package lõi (10% đầu theo C<sub>a</sub>; 5% và 20% trong phân tích độ nhạy) |
   | Vi phạm phân tầng | cạnh mới đi ngược hợp đồng `layers` của import-linter hoặc, nếu không có, ngược các tầng suy ra từ tên thư mục |

6. **Thống kê.** Kiểm định chính xác Fisher kèm tỷ số chênh (OR), kiểm định Mann–Whitney *U* kèm Cliff's δ, KTC
   Wilson 95% cho tỷ lệ, và phương trình ước lượng tổng quát (GEE) dạng logistic phân cụm theo kho, có điều chỉnh
   theo số dòng thay đổi, số file thay đổi, số module trước PR, kiểu hợp nhất và ngày hợp nhất. RQ3 dùng kiểm định
   Kruskal–Wallis kèm ε² và kiểm định hậu nghiệm Dunn cho các agent có ít nhất 30 PR. Hiệu chỉnh Holm được áp dụng
   trong từng nhóm kiểm định (α = 0,05, hai phía).

## Cấu trúc thư mục

```
config/          settings.yaml (ngưỡng, seed, đường dẫn) và quy tắc phân tầng sinh cho từng kho
src/aierosion/   thư viện: lọc dữ liệu, truy cập Git, đồ thị import, chỉ số, quy tắc phân tầng, thống kê
scripts/         các bước 00-08 của quy trình
tests/           unit test
tools/           xuất hình draw.io
results/figures/ sơ đồ quy trình và file nguồn draw.io (src/)
```

Các thư mục `data/`, `results/tables/`, `results/manual_check/` và `results/logs/` do script tạo ra.

## Chạy lại kết quả

**Yêu cầu**

- Windows, macOS hoặc Linux, có `git` 2.45 trở lên (dùng `GIT_NO_LAZY_FETCH` cho partial clone)
- [uv](https://docs.astral.sh/uv/), dùng để cài Python 3.12 và đúng phiên bản thư viện trong `uv.lock`
- Khoảng 20 GB trống khi khai thác kho (mỗi bản clone bị xóa sau khi xử lý xong)
- Không cần GitHub token: mọi bước dùng `git` và địa chỉ github.com công khai

Nghiên cứu được chạy trên Windows 11 với Python 3.12.

**Lệnh**

```bash
uv python install 3.12
uv sync
uv run python scripts/00_check_env.py        # báo cáo môi trường
uv run pytest -q                             # 19 unit test

uv run python scripts/01_download_aidev.py   # khoảng 1,4 GB, cố định revision dữ liệu
uv run python scripts/02_filter_agent_prs.py
uv run python scripts/03_mine_repos.py --workers 8          # vài giờ; chạy tiếp được nếu dừng giữa chừng
uv run python scripts/04_layer_violations.py
uv run python scripts/03b_core_sensitivity.py --workers 4   # ngưỡng package lõi 5%, 10%, 20%
uv run python scripts/05b_review_violations.py
uv run python scripts/05c_screen_human_prs.py
uv run python scripts/06_statistics.py
uv run python scripts/07_figures.py           # hình nhãn tiếng Việt; thêm --lang en cho nhãn tiếng Anh
uv run python scripts/08_numbers.py
```

`03_mine_repos.py` lưu kết quả từng kho trong `data/interim/mined/`, dừng rồi chạy lại được. Tùy chọn:
`--repos owner/name ...` chỉ khai thác các kho được chọn, `--retry-errors` khai thác lại các kho lỗi do mạng hoặc máy
ngủ, `--limit N` chạy thử. Kho đã bị xóa khỏi GitHub được ghi nhận và loại ra.

| Bước | Script | Kết quả chính |
|:---:|---|---|
| 00 | `00_check_env.py` | báo cáo môi trường |
| 01 | `01_download_aidev.py` | `data/raw/aidev/*.parquet`, `schema.json` |
| 02 | `02_filter_agent_prs.py` | `data/interim/agent_prs.csv`, `results/logs/filter_funnel.csv` |
| 03 | `03_mine_repos.py` | `data/interim/mined/`, `data/interim/mined_prs.csv`, `results/logs/mining_repos.csv` |
| 04 | `04_layer_violations.py` | `data/processed/pr_metrics.csv`, `data/processed/violations.jsonl`, `config/layer_rules/*.json` |
| 03b | `03b_core_sensitivity.py` | `results/tables/core_sensitivity.csv` |
| 05b | `05b_review_violations.py` | `results/manual_check/violations_review.csv` (mọi cạnh vi phạm phân tầng bị đánh dấu, kèm link commit) |
| 05c | `05c_screen_human_prs.py` | `results/manual_check/human_screen.csv` (kiểm tra 50 PR của người chọn ngẫu nhiên để tìm dấu vết agent) |
| 06 | `06_statistics.py` | `results/tables/*.csv`, `stats_summary.json` |
| 07 | `07_figures.py` | `results/figures/fig3`–`fig7` (PNG 300 dpi và SVG) |
| 08 | `08_numbers.py` | `results/tables/numbers.json`, `claims.json` |

Mỗi script ghi một dòng (commit mã, thời gian, tham số, kết quả) vào `results/logs/runs.jsonl`.

<details>
<summary><b>Kết quả từng PR: <code>data/processed/pr_metrics.csv</code></b></summary>
<br>

| Cột | Ý nghĩa |
|---|---|
| `repo`, `number`, `group`, `agent` | kho, số PR, `agent` hoặc `human`, tên agent hoặc `Human` |
| `sha_before`, `sha_after`, `merge_style` | commit `M′` và `M`; `merge` hoặc `squash` |
| `status` | `ok`, `not_on_first_parent`, `no_py_source_change` hoặc `error` |
| `loc_changed`, `files_changed`, `py_files_changed` | kích thước PR |
| `added_edges`, `removed_edges`, `edges_per_file`, `added_pkg_edges` | thay đổi phụ thuộc |
| `cycle_new_pkgs`, `cycle_existing_only`, `new_cycle`, `d_cyclic_pkgs`, `d_cyclic_modules` | thay đổi chu trình (C<sub>new</sub>, C<sub>exist</sub>) |
| `added_edges_all`, `added_edges_top`, `cycle_new_pkgs_all`, … | cùng các chỉ số trên hai đồ thị thay thế |
| `pkgs_touched` | số package có file mã nguồn bị PR sửa |
| `d_ce_mean`, `d_i_core` | ΔC<sub>e</sub> và ΔI |
| `new_violations`, `has_violation`, `rq2_eligible`, `layer_source` | phân tầng |
| `renamed_py`, `rename_detection`, `missing_blobs`, `parse_errors` | cờ chất lượng dữ liệu |

File này không chứa tên và email của người viết commit.

</details>

## Hình và bảng trong bài

| Trong bài | Nội dung | Nguồn |
|---|---|---|
| Hình 1 | Quy trình đo | `results/figures/src/fig1_pipeline.drawio` |
| Hình 2 | Trạng thái trước và sau của một PR đã hợp nhất | `results/figures/src/fig_pr_identification.drawio` |
| Hình 3 | Ví dụ về cạnh mới, chu trình mới và vi phạm phân tầng | `results/figures/src/fig2_metric_example.drawio` |
| Hình 4 | Tần suất thay đổi phụ thuộc theo nhóm | `07_figures.py` → `fig3_rates_by_group` |
| Hình 5 | Phân phối tích lũy của số cạnh mới | `07_figures.py` → `fig6_edges_ecdf` |
| Hình 6 | Số cạnh mới trung bình mỗi PR theo kho | `07_figures.py` → `fig7_repo_scatter` |
| Hình 7 | Thêm phụ thuộc và package mới đi vào chu trình theo agent | `07_figures.py` → `fig5_per_agent` |
| Bảng 1–6 | Lọc mẫu, mẫu phân tích, so sánh RQ1, ước lượng GEE, nhóm kích thước, các agent | `02_filter_agent_prs.py`, `06_statistics.py`, `08_numbers.py` |

Các file trên là bản nhãn tiếng Việt; bản tiếng Anh dùng trong bài có cùng tên, thêm đuôi `_en`. `07_figures.py` còn vẽ `fig4_size_strata`,
một hình bổ sung không có trong bài (Bảng 5 trình bày cùng phép so sánh). Sơ đồ draw.io được xuất bằng
`uv run python tools/export_drawio.py` (cần draw.io bản desktop). Thanh sai số trong các hình dữ liệu là KTC Wilson
95%.

## Kiểm tra phép đo

| Kiểm tra | Mô tả |
|---|---|
| Unit test | 19 test trong `tests/` cho việc phân giải import, file đổi tên, chỉ số chu trình, lọc tác giả, phân tầng và cách chọn package lõi khi bằng nhau |
| Đối chiếu với diff | Trong quá trình phát triển, các mẫu PR được so với diff trên GitHub; mỗi lỗi tìm thấy đều được sửa, thêm test và tính lại dữ liệu |
| Vi phạm phân tầng | Mọi cạnh bị đánh dấu đều được đối chiếu với mã nguồn (`05b_review_violations.py`) |
| Kiểm tra nhóm người | 50 PR gắn nhãn người, chọn ngẫu nhiên, được kiểm tra dấu vết agent trên github.com (`05c_screen_human_prs.py`) |

Các bước kiểm tra này chưa xác lập được độ chính xác của công cụ trên một mẫu đại diện (bài báo, mục 6).

## Dữ liệu

Dữ liệu đầu vào AIDev có trên [Hugging Face](https://huggingface.co/datasets/hao-li/AIDev) theo giấy phép
CC BY 4.0. Kết quả từng PR (`data/processed/`) và các bảng kết quả (`results/tables/`, `results/manual_check/`) sẽ
được đưa lên kho này sau khi bài được đăng. Nghiên cứu chỉ phân tích các kho có giấy phép mã nguồn mở cho phép dùng
lại. Kho này chỉ công bố chỉ số đã tính, đường dẫn file và mã commit, không công bố mã nguồn của các kho đó, cũng
không công bố tên và email của người viết commit.

## Giấy phép

Copyright (c) 2026 Thai Thi Thanh Thao and Vo Hoang Anh.

- Mã nguồn: giấy phép MIT (xem [`LICENSE`](LICENSE)).
- Dữ liệu và hình đã tính: CC BY 4.0 (xem [`DATA_LICENSE.md`](DATA_LICENSE.md)).

## Trích dẫn

Nếu dùng công cụ hoặc dữ liệu này, xin trích dẫn bài báo. GitHub cũng có nút *Cite this repository* lấy thông tin từ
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

Nghiên cứu dùng bộ dữ liệu AIDev:

> H. Li, H. Zhang, and A. E. Hassan. AIDev: Studying AI Coding Agents on GitHub. arXiv:2602.09185, 2026.

## Liên hệ

Khoa Công nghệ Thông tin, Trường Đại học Ngoại ngữ – Tin học Thành phố Hồ Chí Minh (HUFLIT), 828 Sư Vạn Hạnh,
phường Hòa Hưng, Thành phố Hồ Chí Minh, Việt Nam.

| Tác giả | ORCID | Email |
|---|---|---|
| Thái Thị Thanh Thảo (tác giả liên hệ) | [0000-0003-4180-7022](https://orcid.org/0000-0003-4180-7022) | thaottt1@huflit.edu.vn |
| Võ Hoàng Anh | – | 23DH110130@st.huflit.edu.vn |

Báo lỗi và câu hỏi xin gửi qua mục Issues của kho này.

</details>
