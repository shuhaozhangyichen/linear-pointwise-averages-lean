# Furstenberg's pointwise convergence problem — Lean 4

**Pointwise convergence of linear multiple ergodic averages for one transformation**

Zhuowen Guo, Zongrui Hu, Renhui Wan, Rongzhong Xiao, and Shuhao Zhang.

This standalone code archive preserves the original public Lean snapshot from **2026-12-12**, not a newly claimed proof date. It contains the formalization source and verification records only, not a copy of the manuscript.

中文：单一变换下线性多重遍历平均的点态收敛（Furstenberg 点态遍历问题）。张书豪（Shuhao Zhang）等五位作者的 Lean 4 形式化代码；验证相对于登记的外部数学定理，尚无独立认证。

[Academic project page / 论文介绍](https://shuhaozhangyichen.github.io/papers/linear-pointwise-averages.html) · [Software Heritage permanent source archive](https://archive.softwareheritage.org/swh:1:rev:3278452c037068eabb8a5b07a3d681b1621215fe/) · [Download original code release](https://github.com/shuhaozhangyichen/linear-pointwise-averages-lean/releases/tag/snapshot-2026-12-12)

**Permanent software DOI:** [10.5281/zenodo.25140794](https://doi.org/10.5281/zenodo.25140794) (version v2026.12.13); [all versions](https://doi.org/10.5281/zenodo.25140793).

## Result and verification status

The manuscript claims almost-everywhere convergence of finite linear multiple ergodic averages for arbitrary integer powers of one invertible measure-preserving transformation, without a mixing hypothesis. The authors' Lean 4.35.0 report is **relative to registered external mathematical axioms** (11 for the bounded-input convergence theorem and 9 for the weak-mixing limit and the distal characteristic-factor formula). It is not foundational or independently certified. Review of the correspondence of external inputs with the cited literature remains necessary.

- [Main formal statement](../LinearPointwiseFull/MainStatement.lean)
- [Main proof](../LinearPointwiseFull/MainTheorem.lean)
- [Original verification report](../checks/verification_status.json)
- [Registered external inputs](../EXTERNAL_INPUTS.json)
- [Detailed README](../README.md)

## Original public record (UTC)

The project maintainer reports that the initial proof development and completion took place on **2026-12-12 (China Standard Time)**. This is an author-reported research date, distinct from the independently observable Git history below.

- [Initial public Git commit: 2026-12-12 06:24:15](https://github.com/shuhaozhangyichen/shuhaozhangyichen.github.io/commit/9307c17e474b6a11ed720b5992bfa387ea2a07f3)
- [Main theorem and weak-mixing certificate: 2026-12-12 06:24:16](https://github.com/shuhaozhangyichen/shuhaozhangyichen.github.io/commit/2a2225e0418502d2151aecdfb152c614c77a6a2f)
- [Author's verification report: 2026-12-12 06:42:01 UTC](https://github.com/shuhaozhangyichen/shuhaozhangyichen.github.io/blob/f4a42cc88c3f3dce6766aedbb367d35687a26018/projects/linear-pointwise-averages/formalization/checks/verification_status.json)
- [Updated characteristic-factor proof and final archived snapshot: 2026-12-12 06:51:50](https://github.com/shuhaozhangyichen/shuhaozhangyichen.github.io/commit/f4a42cc88c3f3dce6766aedbb367d35687a26018)

The dates above are the original commit/report timestamps; they are not a claim of independent verification or worldwide priority. The standalone mirror was established on 2026-12-13. The original 337 files were copied without edits from the pinned snapshot. Verify the original archive against `MANIFEST.sha256` in a clean checkout of [the `snapshot-2026-12-12` tag](https://github.com/shuhaozhangyichen/linear-pointwise-averages-lean/tree/snapshot-2026-12-12), before running checks. Later reproduction fixes on `main` and regenerated local reports are not part of that original checksum claim.

## Reproduce from this repository root

Run `lake exe cache get`, `python3 tools/sync_auxiliary.py --check`, `python3 tools/verify_auxiliary.py`, and `python3 tools/verify_full.py` from a fresh checkout at this package root, using the pinned environment. See [ENVIRONMENT.md](../ENVIRONMENT.md) for setup and preservation of the original check records. The standalone import workflow does not run the Lean certificate.

[Original paper (external link only)](https://shuhaozhangyichen.github.io/papers/linear-pointwise-averages.pdf) · [Original source tree](https://github.com/shuhaozhangyichen/shuhaozhangyichen.github.io/tree/f4a42cc88c3f3dce6766aedbb367d35687a26018/projects/linear-pointwise-averages/formalization) · [Original manuscript mapping](https://github.com/shuhaozhangyichen/shuhaozhangyichen.github.io/blob/f4a42cc88c3f3dce6766aedbb367d35687a26018/projects/linear-pointwise-averages/MANUSCRIPT_MAPPING.md)

The mathematical work and formalization were developed with AI assistance.

## Public project records

- [Lean Community project registration](https://github.com/leanprover-community/project-intentions/issues/61) (registered project; not proof certification).
- [Google DeepMind Formal Conjectures](https://github.com/google-deepmind/formal-conjectures/issues/10414) (statement proposal).
- [Awesome AI-Solved Math](https://github.com/bonninr/awesome-ai-solved-math/issues/3) (entry suggestion).
- [AI Math Catalogue](https://github.com/icyklop/ai-math-catalogue/issues/3) (entry suggestion).
- [Formalization Corpus](https://github.com/dzackgarza/formalization-corpus/issues/27) (source-index proposal).
