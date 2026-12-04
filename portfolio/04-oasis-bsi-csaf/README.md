# OASIS and BSI: from the CSAF 2.1 standard to its validator library

[← All case studies](../README.md) · [Part 1: CSAF 2.1 review](#part-1-csaf-21-review-october-2026) · [Part 2: csaf-validator-lib](#part-2-csaf-validator-lib-november-and-december-2026) · [Delivered files](./delivered/)

CSAF, the Common Security Advisory Framework, "is a language to exchange Security Advisories"
([csaf.io](https://www.csaf.io/)); the OASIS CSAF Technical Committee develops it. One contribution went to the
standard, one to a library that checks documents against it.

| | |
|---|---|
| **Organisations** | OASIS CSAF Technical Committee; BSI (Federal Office for Information Security, Germany), Secvisogram project |
| **When** | October 2026 (review comment), November and December 2026 (pull request) |
| **Result** | A note in CSAF 2.1 Committee Specification 01; pull request #914 merged and released in csaf-validator-lib 3.0.5 |
| **Credited in** | Issue #1724 and the committee's comment resolution log (part 1) |

## Part 1: CSAF 2.1 review, October 2026

In the public review of CSAF 2.1 I showed that a new conversion rule would change the initial release date of 12,765
of 40,882 published CSAF 2.0 documents and move 2,041 of them into a different year folder. The committee added a note
on this to CSAF 2.1 Committee Specification 01 (November 2026).

### Why it matters

CSAF 2.1 defines a converter for documents published under CSAF 2.0, and Requirement 11 places a document in a folder
named after the year of its `initial_release_date`. If the conversion changes that year, the same advisory can
sit in two different year folders while both versions are distributed side by side.

### What I found

A count over 40,882 published CSAF 2.0 documents from 50 publishers (the CIRCL Vulnerability-Lookup dumps of
4 October 2026) showed that the new rule (clause 9.1.18, test 6.1.66 of the review draft CSD04) would replace the date
in 12,765 of them, almost all from Cisco and MSRC. In 2,041 documents it would move into a later year. Example:
`msrc_cve-2023-0225` has the initial release date 2023-04-01 and a single revision dated 2024-10-15, so the converted
document would move from folder 2023 to folder 2024.

### What I delivered

A public comment on the committee's `csaf-comment` list with the counts, the example and the question "Is that
intended?", and a counting script that reproduces every number from the public dumps. Both are in [`delivered/`](./delivered/).

### What changed

On 9 November 2026 the editors' resolution ([pull request #1739](https://github.com/oasis-tcs/csaf/pull/1739)) added
an informative note to both converter rules and to test 6.1.66, and the committee accepted it as comment resolution.
The note reads, in the CSAF 2.0 to CSAF 2.1 converter:

> If the year of the `initial_release_date` changed during this conversion step
> it can lead to a situation where a CSAF document moves from one year folder to another […].
> Issuing parties are strongly advised to double-check whether that conversion reflects the facts.

The committee approved CSAF 2.1 Committee Specification 01 by ballot on 18 November 2026, and OASIS published it on
19 November 2026 with the note in
[6.1.66](https://docs.oasis-open.org/csaf/csaf/v2.1/cs01/csaf-v2.1-cs01.html#non-draft-initial-release-date),
[9.1.5](https://docs.oasis-open.org/csaf/csaf/v2.1/cs01/csaf-v2.1-cs01.html#conformance-clause-5-cvrf-csaf-converter)
and [9.1.18](https://docs.oasis-open.org/csaf/csaf/v2.1/cs01/csaf-v2.1-cs01.html#conformance-clause-18-csaf-2.0-to-csaf-2.1-converter).

### Credited in

- [Issue #1724](https://github.com/oasis-tcs/csaf/issues/1724) in the committee's repository, opened 28 October 2026:
  "The below issue was created on behalf of Christian Bucher:"
- [Comment resolution log of the CSD04 review](https://github.com/oasis-tcs/csaf/blob/74ec4239480ce5d83f9a56053ec4559b6d5b93a6/csaf_2.1/comment_resolution/log_from_csd04pr.md?plain=1#L13),
  9 November 2026: "CB = Christian Bucher"; item 4 links to issue #1724 and is marked "Completed".

<details>
<summary>Evidence for part 1: the full counts, the committee's steps and how to verify</summary>

**The counts** (from the [comment as posted](./delivered/csaf-comment-csd04.md)): 40,882 CSAF 2.0 documents from 50
publishers, CIRCL Vulnerability-Lookup dumps of 4 October 2026, excluding Red Hat and SUSE. The converter would replace
`initial_release_date` in 12,765 of them (2,850 Cisco, 9,808 MSRC). In 9,658 MSRC documents revision 1 is dated later
than `initial_release_date`; for these the converter moves the date later, in 2,041 documents into a later year and in
1,436 by more than 365 days. The [counting script](./delivered/count_6_1_66.py) and the checksums of the 50 input files
([`input-files.sha256`](./delivered/input-files.sha256)) are in `delivered/`; the steps to rerun it are in
[`delivered/README.md`](./delivered/README.md).

**The committee's steps, with fixed links:**

- 2026-10-28: comment on the `csaf-comment` list (the
  [thread](https://groups.oasis-open.org/discussion/csd04-6-1-66-9-1-18-converted-documents-can-change-their-year-folder-requirement-11-1)
  shows it as re-posted on 29 October); issue #1724 opened to track it.
- 2026-10-30: reply on the list from Thomas Schmidt (BSI).
- 2026-11-07: comment resolution log drafted in [pull request #1735](https://github.com/oasis-tcs/csaf/pull/1735)
  ([`17ee1e5`](https://github.com/oasis-tcs/csaf/commit/17ee1e59d562d580d453ee80cd43a0110dc2cd95)).
- 2026-11-09: [pull request #1739](https://github.com/oasis-tcs/csaf/pull/1739), "Comment Resolution CSD04PR: #1724",
  merged into the editor revision (merge commit
  [`5425f92`](https://github.com/oasis-tcs/csaf/commit/5425f92370d40ea73c022cb239bfd401eed751f4)). The note as merged:
  [CVRF CSAF Converter](https://github.com/oasis-tcs/csaf/blob/5425f92370d40ea73c022cb239bfd401eed751f4/csaf_2.1/prose/edit/src/conformance-01-cls-05-cvrf-converter.md?plain=1#L238-L242),
  [CSAF 2.0 to CSAF 2.1 Converter](https://github.com/oasis-tcs/csaf/blob/5425f92370d40ea73c022cb239bfd401eed751f4/csaf_2.1/prose/edit/src/conformance-01-cls-18-csaf-2-0-converter.md?plain=1#L408-L412),
  [test 6.1.66](https://github.com/oasis-tcs/csaf/blob/5425f92370d40ea73c022cb239bfd401eed751f4/csaf_2.1/prose/edit/src/tests-01-mndtr-66-non-draft-initial-release-date.md?plain=1#L37-L41).
- 2026-11-09: TC meeting. The minutes ([issue #1743](https://github.com/oasis-tcs/csaf/issues/1743); as merged into
  `master`:
  [`2026-11-09.md` at `e8fdccc`, lines 118–129](https://github.com/oasis-tcs/csaf/blob/e8fdccc765bca69456a91daa6a847288803164c1/meeting_minutes/2026/2026-11-09.md?plain=1#L118-L129))
  list "PR #1739 — Issue #1724: add informative guidance about year changes during conversion and correcting
  inconsistent source data" among the pull requests accepted as comment resolutions and marked "Completed" in the
  comment log; "The motion carried by unanimous consent."
- 2026-11-09: the editor revision ([pull request #1747](https://github.com/oasis-tcs/csaf/pull/1747)) merged into
  `master` (merge commit [`c74c79a`](https://github.com/oasis-tcs/csaf/commit/c74c79aeae3bb847a1ef394ba456bd597dd49a0d),
  tag `csaf-2.1-cs-01-20261109-rc1`); issue #1724 closed as completed.
- 2026-11-18: ballot on CS01 closed with 10 Yes, 0 No, 0 Abstain.
- 2026-11-19: [OASIS announcement](https://www.oasis-open.org/2026/11/19/csaf-v2-1-approved-as-committee-specification/);
  [CSAF 2.1 CS01](https://docs.oasis-open.org/csaf/csaf/v2.1/cs01/csaf-v2.1-cs01.html) published.

**How to verify:**

1. Open [CSAF 2.1 CS01](https://docs.oasis-open.org/csaf/csaf/v2.1/cs01/csaf-v2.1-cs01.html) and search for "year
   folder to another": three matches, in 6.1.66, 9.1.5 and 9.1.18.
2. Open [issue #1724](https://github.com/oasis-tcs/csaf/issues/1724) (first sentence, status) and the
   [comment resolution log at `74ec423`](https://github.com/oasis-tcs/csaf/blob/74ec4239480ce5d83f9a56053ec4559b6d5b93a6/csaf_2.1/comment_resolution/log_from_csd04pr.md?plain=1#L13)
   (line 13 and item 4).
3. Recount the numbers from the public dumps with the [counting script](./delivered/count_6_1_66.py), as described in
   [`delivered/README.md`](./delivered/README.md).

</details>

## Part 2: csaf-validator-lib, November and December 2026

In BSI's CSAF validator library, two of the validation tests searched the same data again for every product, work
that adds up in large documents. My pull request replaced these searches with indexed lookups and added unit tests for
both; it was merged and released in version 3.0.5 (December 2026).

### Why it matters

BSI's CSAF Validator Lib "is intended to include logic that can be shared across application working with CSAF"
([README](https://github.com/secvisogram/csaf-validator-lib)); the project's validator service "uses the
csaf-validator-lib under the hood" ([README](https://github.com/secvisogram/csaf-validator-service)).

### What I found

Test 6.2.1 checked for every product ID whether the document references it, and each check searched the document's
references again, so "the runtime grew with (number of product ids) x (document size)", as the
[commit message](https://github.com/secvisogram/csaf-validator-lib/commit/c572963cff1392e3556faf3e52cc41f4f8858b02)
puts it.
Test 6.2.3 searched all scores of a vulnerability again for every affected product.

### What I delivered

[Pull request #914](https://github.com/secvisogram/csaf-validator-lib/pull/914), opened on 26 November 2026: unit
tests for both tests, indexed lookups in test 6.2.1 and in test 6.2.3 (CSAF 2.0 and 2.1), and, after the review, a
rename. The pull request description lists timings before and
after the change.

### What changed

The review read "one small nit but LGTM otherwise" (30 November 2026); the pull request was approved on 1 December,
merged into `main` on 2 December 2026 and released the same day in
[version 3.0.5](https://github.com/secvisogram/csaf-validator-lib/releases/tag/v3.0.5), also on
[npm](https://www.npmjs.com/package/@secvisogram/csaf-validator-lib/v/3.0.5).

### Where to see it

- [Release notes of version 3.0.5](https://github.com/secvisogram/csaf-validator-lib/releases/tag/v3.0.5),
  2 December 2026, list the pull request.
- The four commits in the repository carry my name as author ("Christian Bucher").

<details>
<summary>Evidence for part 2: commits and how to verify</summary>

| Commit | Message |
|---|---|
| [`1f471e0`](https://github.com/secvisogram/csaf-validator-lib/commit/1f471e0edbcac5f60328a58c091ee8e60eb97f37) | "test: add unit tests for optional tests 6.2.1 and 6.2.3" |
| [`c572963`](https://github.com/secvisogram/csaf-validator-lib/commit/c572963cff1392e3556faf3e52cc41f4f8858b02) | "perf: use indexed lookups in optional test 6.2.1" |
| [`77cd784`](https://github.com/secvisogram/csaf-validator-lib/commit/77cd784ae06954f6adb37b20df5bf5d8877d2372) | "perf: use indexed lookups in tests 6.2.3 (CSAF 2.0 and 2.1)" |
| [`84f6faf`](https://github.com/secvisogram/csaf-validator-lib/commit/84f6faf406a648f9af9d2581c7dee83a4415b5da) | "refactor: rename createIsReferenced to indexProductReferences" (after review) |

Merge commit [`344d7b7`](https://github.com/secvisogram/csaf-validator-lib/commit/344d7b735b2b16233a89a485207a61d0741c44b1)
(2026-12-02), contained in tag [`v3.0.5`](https://github.com/secvisogram/csaf-validator-lib/releases/tag/v3.0.5).
The commits are in the maintainers' repository and are not copied here.

**How to verify:**

1. The [commit list](https://github.com/secvisogram/csaf-validator-lib/commits?author=christian140903-sudoo) shows the
   four commits (the pull request was opened from my second account, christian140903-sudoo). In a clone (`git clone https://github.com/secvisogram/csaf-validator-lib`),
   `git log -1 --format='%an | %cn' 1f471e0` prints `Christian Bucher | Christian Bucher` (likewise for the other three).
2. `git merge-base --is-ancestor 344d7b7 v3.0.5 && echo yes` prints `yes`.
3. `npm view @secvisogram/csaf-validator-lib@3.0.5 gitHead` prints `343763efa6b0be60d1a16a2a642743bcb7a637e2`, the
   commit of tag `v3.0.5`.

</details>

---

[← All case studies](../README.md) · [Profile](https://github.com/christian140903-sudo)
