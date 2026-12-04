# CIRCL: training data for vulnerability severity models

[← All case studies](../README.md) · [Part 1: vulnerability-scores](#part-1-vulnerability-scores-october-2026) · [Part 2: Vulnerability-FSTEC](#part-2-vulnerability-fstec-november-2026) · [Delivered files](./delivered/)

CIRCL's VLAI models estimate how severe a vulnerability is from its description. In the datasets they are trained on
I found test rows whose descriptions also appeared in training, and CVSS vectors that were read inconsistently or not
at all. In one dataset, 58% of the labelled test rows had a training row with the same description, and the accuracy
reported for its RoBERTa model was about 7 points higher than on a leakage-free split. CIRCL adopted my fixes in
VulnTrain 3.4.0 and 3.5.0, rebuilt both datasets, retrained the models and published a technical report.

| | |
|---|---|
| **Organisation** | CIRCL (Computer Incident Response Center Luxembourg), project VulnTrain |
| **When** | October and November 2026 |
| **Result** | Released in VulnTrain 3.4.0 and 3.5.0; two datasets rebuilt, two classifiers retrained, technical report with DOI |
| **Credited in** | Release notes, technical report, blog post, dataset and model cards |

## Why it matters

The VLAI models are published on Hugging Face
([model card](https://huggingface.co/CIRCL/vulnerability-severity-classification-roberta-base)) and trained on
datasets that VulnTrain builds from CIRCL's vulnerability database. When test rows also sit in the training data, the measured
accuracy is too high; when CVSS vectors are read in different ways, one vulnerability can carry two severity labels.

## Part 1: vulnerability-scores, October 2026

### What I found

Two problems in revision `34e6a14` of the dataset `CIRCL/vulnerability-scores`. First, copies of the same
vulnerability landed on both sides of the train/test split, mostly a CVE record and the GitHub advisory for the same
CVE: according to CIRCL's report, 58.45% of the labelled test rows had a training row with the same description.
Second, CVSS 4.0 scores were read in two ways – the published score for CVE records, a score computed from the full
vector for advisories – so CVE-2025-6876 was labelled Medium and GHSA-pq67-v76v-mvgg Low, with the same description
and the same vector.

### What I delivered

On 28 October 2026: three patches (a train/test split that keeps related records together, one reading for every
CVSS 4.0 score, checkpoint selection on a validation split), a leakage check that can run on any dataset revision, an
evaluation script and unit tests. The files are in
[`delivered/vulnerability-scores-fix/`](./delivered/vulnerability-scores-fix/).

### What changed

On 29 October 2026 CIRCL committed the three patches and the leakage check, released them in
[VulnTrain 3.4.0](https://github.com/vulnerability-lookup/VulnTrain/releases/tag/v3.4.0), rebuilt the dataset,
retrained its RoBERTa classifier and published a
[technical report](https://doi.org/10.5281/zenodo.23760802). From the report:

> Figures reported on the previous split are about 7 points higher for RoBERTa than the leakage-free figures, and are
> superseded by the new ones.

From the report's next steps: "The leakage check runs after every rebuild of the dataset, so future versions keep the
same guarantee."

### Credited in

- [Release notes of VulnTrain 3.4.0](https://github.com/vulnerability-lookup/VulnTrain/blob/v3.4.0/CHANGELOG.md),
  29 October 2026: "Train/test leakage and CVSS 4.0 scoring in `CIRCL/vulnerability-scores`, reported and fixed by
  Christian Bucher."
- [Technical report](https://vulnerability-lookup.github.io/VulnTrain/vulnerability-scores-leakage-report.html),
  29 October 2026: "It is the result of a careful external review by Christian Bucher, who measured two problems in
  the previous version, contributed the patches that fix them and a leakage check that now guards every rebuild."
- [Blog post on vulnerability-lookup.org](https://www.vulnerability-lookup.org/2026/10/29/improving-vulnerability-scores/),
  29 October 2026, and the leakage check itself
  ([line 31](https://github.com/vulnerability-lookup/VulnTrain/blob/v3.4.0/tools/dataset/check_split_leakage.py#L31)).

<details>
<summary>Evidence for part 1: commits, all mentions and how to verify</summary>

**Commits** authored under my GitHub account (git author "Christian Bucher"), committed by Cédric Bonhomme (CIRCL) on
2026-10-29, merged with [pull request #27](https://github.com/vulnerability-lookup/VulnTrain/pull/27):

| Commit | Content | Delivered file |
|---|---|---|
| [`7ad1525`](https://github.com/vulnerability-lookup/VulnTrain/commit/7ad1525c0d7ecafee26586fdee4124e4eb0fa791) | Group-aware train/test split (description, id, alias), removal of repeated documents | [patch 0001](./delivered/vulnerability-scores-fix/patches/0001-new-dataset-group-aware-train-test-split-description.patch) |
| [`595aa75`](https://github.com/vulnerability-lookup/VulnTrain/commit/595aa754f61439e0f5cd541a3d508cf96c957939) | One reading for every CVSS 4.0 score (base metrics only, CVSS-B) | [patch 0002](./delivered/vulnerability-scores-fix/patches/0002-fix-utils-score-every-CVSS-4.0-vector-with-one-readi.patch) |
| [`1b521f4`](https://github.com/vulnerability-lookup/VulnTrain/commit/1b521f4bc741d101cb272393ed5b8632d5d32ae4) | Checkpoint selection on a validation split | [patch 0003](./delivered/vulnerability-scores-fix/patches/0003-chg-trainers-select-checkpoints-on-a-validation-spli.patch) |
| [`42131f4`](https://github.com/vulnerability-lookup/VulnTrain/commit/42131f4de01333e2ee3320a1cfa78a41b040eed8) | Leakage check as `tools/dataset/check_split_leakage.py` | [`check_split_leakage.py`](./delivered/vulnerability-scores-fix/scripts/check_split_leakage.py) |

The evaluation script [`eval_seen_unseen.py`](./delivered/vulnerability-scores-fix/scripts/eval_seen_unseen.py) and
the [unit tests](./delivered/vulnerability-scores-fix/scripts/tests/test_package.py) are named in the report's
acknowledgements and are not part of the repository. The index of the delivery is
[`delivered/README.md`](./delivered/README.md#1-october-2026-vulnerability-scores-fix).

**What CIRCL published, with fixed links:**

- Dataset revision [`55a886a`](https://huggingface.co/datasets/CIRCL/vulnerability-scores/commit/55a886a483bb27aabb6461edc64e8058cc136e24)
  (2026-10-29): "Leakage-free group split (80/10/10) and CVSS-B scoring for CVSS 4.0".
- Classifier revision [`064daa2`](https://huggingface.co/CIRCL/vulnerability-severity-classification-roberta-base/commit/064daa20420f89e47cf1667cc7228e4ae09b0918)
  (2026-10-29): 74.15% on the leakage-free test split (macro F1 0.646, according to the report); the model card explains the new split in its
  "Note (October 2026)"
  ([at revision `d5cd435`](https://huggingface.co/CIRCL/vulnerability-severity-classification-roberta-base/blob/d5cd435c9c172b44e53d2133c6957455e0be0df9/README.md)).
- Technical report by Cédric Bonhomme (CIRCL): *Improving vulnerability-scores: Leakage-Free Splits and Consistent
  CVSS 4.0 Scoring*, [doi:10.5281/zenodo.23760802](https://doi.org/10.5281/zenodo.23760802), also as a
  [web page](https://vulnerability-lookup.github.io/VulnTrain/vulnerability-scores-leakage-report.html). According to
  it, the split was "a plain random train_test_split(test_size=0.1), with no seed, no grouping and no deduplication",
  and the previous RoBERTa classifier scored 81.17% on that test split but 73.02% on the test rows it had never seen in
  any form.
- Publishing runbook, commit [`dbd0de0`](https://github.com/vulnerability-lookup/VulnTrain/commit/dbd0de013009804bcadfd52dea42eb6b816be57a)
  (2026-10-30): "run the leakage check after each push".

**Further mentions, verbatim:**

- Blog post, "Thanks": "These improvements come from a careful external review by Christian Bucher, who measured both
  problems and contributed the fixes and the leakage check. Thank you!"
- Leakage check `tools/dataset/check_split_leakage.py` at tag v3.4.0, line 31: "Contributed by Christian Bucher
  (https://github.com/christian140903-sudo)."
- Report, "Measurement on revision 34e6a14": "These figures were reported by Christian Bucher and reproduced
  independently with the same script: the per-row flags match his on all 82,314 test rows."
- Report, "Acknowledgements": "Many thanks to Christian Bucher for his careful and constructive review: the analysis,
  the patches (group-aware split, CVSS 4.0 reading, validation split), the per-row twin flags, and the leakage and
  seen/unseen evaluation scripts."
- Report, "Extent": "Christian Bucher found that the CVE records are not consistent either: in the 45,432 cvelistV5
  records for 2025, at least 586 of the 12,498 CNA CVSS 4.0 blocks publish a baseScore with Exploit Maturity applied,
  mostly from GitHub and QNAP as CNA."
- Zenodo record: "The changes follow an external review by Christian Bucher, which found two problems in the previous
  dataset revision (34e6a14)".
- [Pull request #27](https://github.com/vulnerability-lookup/VulnTrain/pull/27): "Fixes the two problems that
  Christian Bucher reported in `CIRCL/vulnerability-scores` …"
- Commit [`4dd7913`](https://github.com/vulnerability-lookup/VulnTrain/commit/4dd791365666e476953fab0c8994b625ad795c86),
  which adds the report: "… crediting Christian Bucher."

**Timeline:** 2026-10-14 dataset revision `34e6a14` published · 2026-10-28 package delivered · 2026-10-29 commits,
pull request #27, VulnTrain 3.4.0, dataset `55a886a`, classifier `064daa2`, report and blog post · 2026-10-30
publishing runbook `dbd0de0`.

**How to verify:**

1. Credit: the [CHANGELOG at tag v3.4.0](https://github.com/vulnerability-lookup/VulnTrain/blob/v3.4.0/CHANGELOG.md)
   (lines 7–8); search the
   [report](https://vulnerability-lookup.github.io/VulnTrain/vulnerability-scores-leakage-report.html) for "Bucher".
2. The delivered patches are the code CIRCL committed – compare patch IDs in a clone of VulnTrain:

   ```bash
   git clone https://github.com/vulnerability-lookup/VulnTrain && cd VulnTrain
   for c in 7ad1525 595aa75 1b521f4; do git show $c | git patch-id --stable; done
   for p in /path/to/delivered/vulnerability-scores-fix/patches/*.patch; do git patch-id --stable < "$p"; done
   ```

   Both loops print the same three patch IDs (`6cf719c6126b…`, `49d73be2d614…`, `1e9c9b77b510…`).
3. Authorship and release: `git log -1 --format='%an | %cn' 7ad1525` prints `Christian Bucher | Cédric Bonhomme`
   (likewise for `595aa75`, `1b521f4`, `42131f4`); `git merge-base --is-ancestor 7ad1525 v3.4.0 && echo yes` prints
   `yes`.
4. Leakage check:
   `git show 42131f4:tools/dataset/check_split_leakage.py | diff - /path/to/delivered/vulnerability-scores-fix/scripts/check_split_leakage.py`
   shows only the two lines CIRCL added: an empty line and the line "Contributed by Christian Bucher …".

</details>

## Part 2: Vulnerability-FSTEC, November 2026

### What I found

`CIRCL/Vulnerability-FSTEC` holds "Russian vulnerability descriptions with CVSS scores from the Data Bank of Security
Threats (BDU) of FSTEC of Russia" and trains CIRCL's severity classifier for Russian
([dataset card](https://huggingface.co/datasets/CIRCL/Vulnerability-FSTEC)). BDU stores its CVSS v3 and v4 vectors
without the `CVSS:3.x/` and `CVSS:4.0/` prefix. The parser rejected them without a message, so the v3 and v4 scores
were empty in every row and every severity label came from CVSS 2.0. According to CIRCL's
[release notes](https://github.com/vulnerability-lookup/VulnTrain/blob/v3.5.0/CHANGELOG.md), reading the vectors
changes 21,457 of the 82,960 labels (25.9%).

### What I delivered

On 3 November 2026: three patches that read the stored v3 and v4 vectors, score v4.0 like every other source and keep
one CVE id in `cve_id`, a list of the affected rows and the scripts behind it. The files are in
[`delivered/vulnerability-fstec-fix/`](./delivered/vulnerability-fstec-fix/).

### What changed

The same day CIRCL merged the three commits, together with two of its own, in
[pull request #28](https://github.com/vulnerability-lookup/VulnTrain/pull/28) and rebuilt the dataset; its card now
opens with "Revision a104085 (2026-11-03) fixes the CVSS scores." On 4 November 2026 CIRCL released
[VulnTrain 3.5.0](https://github.com/vulnerability-lookup/VulnTrain/releases/tag/v3.5.0) and retrained its classifier
for Russian on the corrected dataset.

### Credited in

- [Release notes of VulnTrain 3.5.0](https://github.com/vulnerability-lookup/VulnTrain/blob/v3.5.0/CHANGELOG.md),
  4 November 2026: "CVSS scores in `CIRCL/Vulnerability-FSTEC`, reported and fixed by Christian Bucher."
- [Dataset card of `CIRCL/Vulnerability-FSTEC`](https://huggingface.co/datasets/CIRCL/Vulnerability-FSTEC/blob/808245d581fea9a9f01f1c50d546b01e96fade49/README.md),
  3 November 2026: "Reported and fixed by Christian Bucher, see VulnTrain #28."
- [Model card of the classifier for Russian](https://huggingface.co/CIRCL/vulnerability-severity-classification-russian-ruRoberta-large/blob/55abf65f1403a89af7a88fe1b6ca7d62991249b2/README.md),
  4 November 2026: "Thanks to Christian Bucher (christian140903-sudo) for finding and fixing the CVSS reading of the
  FSTEC dataset."

<details>
<summary>Evidence for part 2: commits, the label count and how to verify</summary>

**Commits** authored under my GitHub account (git author "Christian Bucher"), committed by Cédric Bonhomme (CIRCL) on
2026-11-03 and merged into `main` with [pull request #28](https://github.com/vulnerability-lookup/VulnTrain/pull/28)
(merge commit [`8a770c6`](https://github.com/vulnerability-lookup/VulnTrain/commit/8a770c608f87f7815814db8ca822ec3687d196a8)):

| Commit | Content | Delivered file |
|---|---|---|
| [`483f4ee`](https://github.com/vulnerability-lookup/VulnTrain/commit/483f4ee9fc8b09216cac67d580852abb3063b798) | Reads the stored v3 and v4 vectors: adds the missing prefix, reports a vector that still cannot be read | [patch 0001](./delivered/vulnerability-fstec-fix/patches/0001-fix-dataset-read-the-FSTEC-CVSS-v3-and-v4-vectors-mi.patch) |
| [`947e608`](https://github.com/vulnerability-lookup/VulnTrain/commit/947e608a982580359773437cced1694748143af5) | Scores the FSTEC v4.0 vectors with `cvss4_score()` (base metrics only, CVSS-B) | [patch 0002](./delivered/vulnerability-fstec-fix/patches/0002-fix-dataset-score-the-FSTEC-CVSS-4.0-vectors-as-CVSS.patch) |
| [`765d7b6`](https://github.com/vulnerability-lookup/VulnTrain/commit/765d7b667cdd933a758fbc40cedb003844841f0c) | `cve_id` holds the first CVE id; the other identifiers move to a new column `other_identifiers` | [patch 0003](./delivered/vulnerability-fstec-fix/patches/0003-chg-dataset-FSTEC-cve_id-one-CVE-id-other-identifier.patch) |

CIRCL's own additions in the same pull request (not part of my delivery):
[`c064c97`](https://github.com/vulnerability-lookup/VulnTrain/commit/c064c97960fcdf4837d9c0e9cc8cdee2d00ebb9d)
"fix: [dataset] treat no-impact FSTEC vectors (score 0.0) as missing" and
[`df989e1`](https://github.com/vulnerability-lookup/VulnTrain/commit/df989e1b111011229ad44d47e4fab24da24f9ee0)
"chg: [tools] leakage check reads cve_id and cve_ids, as the group split does".

The delivered list [`affected_rows.csv.gz`](./delivered/vulnerability-fstec-fix/data/affected_rows.csv.gz) has one row
for each of the 65,618 rows of revision `5bd7fba` whose BDU record has a v3 or v4 vector (no titles or descriptions);
the index of the delivery is [`delivered/README.md`](./delivered/README.md#2-november-2026-vulnerability-fstec-fix).

**The label count.** The delivered list marks 21,458 changed labels; CIRCL's own addition `c064c97` (a score of 0.0
treated as missing) explains the difference of one to the 21,457 in the release notes (step 4 below).

**What CIRCL published, with fixed links:** dataset revision
[`a104085`](https://huggingface.co/datasets/CIRCL/Vulnerability-FSTEC/commit/a1040858f08db3bbfd0d23cfc24126f638e0637d)
(2026-11-03); classifier revision
[`5268240`](https://huggingface.co/CIRCL/vulnerability-severity-classification-russian-ruRoberta-large/commit/526824012c84950e8f82a6f9511fc35c483ab9b7)
(2026-11-04), 69.95% test accuracy (macro F1 0.585, release notes). Its model card notes: "Accuracy is lower than
before (70.0% against 74.2%), but the two figures are not comparable: the labels and the split both changed."

**Further mentions, verbatim:**

- [Pull request #28](https://github.com/vulnerability-lookup/VulnTrain/pull/28): "Fixes the CVSS scores of
  `CIRCL/Vulnerability-FSTEC`, reported by Christian Bucher …"
- Dataset card, "Acknowledgements": "Thanks to Christian Bucher (christian140903-sudo) for finding and fixing the CVSS
  reading …"
- Model card, "Note (November 2026)": "The issue was reported and fixed by Christian Bucher, see VulnTrain #28."
- The message of the annotated tag `v3.5.0` repeats the release-notes line.
- All seven of my VulnTrain commits:
  [commit list](https://github.com/vulnerability-lookup/VulnTrain/commits?author=christian140903-sudo).

**Timeline:** 2026-04-06 dataset revision `5bd7fba` published · 2026-11-03 package delivered; commits, pull request
#28, dataset `a104085` and dataset card `808245d` · 2026-11-04 classifier `5268240`, model card `55abf65`, tag and
release `v3.5.0`.

**How to verify:**

1. The delivered patches are the code CIRCL committed:

   ```bash
   git clone https://github.com/vulnerability-lookup/VulnTrain && cd VulnTrain
   for c in 483f4ee 947e608 765d7b6; do git show $c | git patch-id --stable; done
   for p in /path/to/delivered/vulnerability-fstec-fix/patches/*.patch; do git patch-id --stable < "$p"; done
   ```

   Both loops print the same three patch IDs (`c49bb5bba942…`, `54d4ec1372f0…`, `5aa22820d0ad…`).
2. Authorship and release: `git log -1 --format='%an | %cn' 483f4ee` prints `Christian Bucher | Cédric Bonhomme`
   (likewise for `947e608` and `765d7b6`); `git merge-base --is-ancestor 765d7b6 v3.5.0 && echo yes` prints `yes`.
3. The copy: in [`delivered/vulnerability-fstec-fix/`](./delivered/vulnerability-fstec-fix/),
   `sha256sum -c SHA256SUMS` reports `OK` for all ten files.
4. The count in the release notes: in `affected_rows.csv.gz`, take for each row the first of `cvss_v4_0_cvss_b`,
   `cvss_v3_0` and `cvss_v2_0` that is neither empty nor 0.0 and map it to a severity (9.0 and above Critical, 7.0 and
   above High, 4.0 and above Medium, otherwise Low). 21,456 rows get a severity other than `severity_label_published`;
   `BDU:2025-01575` loses its label: 21,457. Without skipping 0.0, 21,458 rows change (column `label_changed`).

</details>

---

[← All case studies](../README.md) · [Profile](https://github.com/christian140903-sudo)
