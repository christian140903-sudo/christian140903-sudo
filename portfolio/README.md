# Case studies

Problems I found in security data and in the tools that check it, and what the maintainers did about them.
Files delivered with a case are in its folder.

### [CIRCL: training data for vulnerability severity models](./01-circl-vulntrain/README.md)

CIRCL's VLAI models estimate how severe a vulnerability is from its description. In the datasets they are trained on
I found test rows whose descriptions also appeared in training, and CVSS vectors that were read inconsistently or not
at all. In one dataset, 58% of the labelled test rows had a training row with the same description, and the accuracy
reported for its RoBERTa model was about 7 points higher than on a leakage-free split. CIRCL adopted my fixes in
VulnTrain 3.4.0 and 3.5.0, rebuilt both datasets, retrained the models and published a technical report.

### [OASIS CSAF 2.1: a note in the security advisory standard](./04-oasis-bsi-csaf/README.md#part-1-csaf-21-review-october-2026)

In the public review of CSAF 2.1 I showed that a new conversion rule would change the initial release date of 12,765
of 40,882 published CSAF 2.0 documents and move 2,041 of them into a different year folder. The committee added a note
on this to CSAF 2.1 Committee Specification 01 (November 2026).

### [BSI csaf-validator-lib: indexed lookups in two validation tests](./04-oasis-bsi-csaf/README.md#part-2-csaf-validator-lib-november-and-december-2026)

In BSI's CSAF validator library, two of the validation tests searched the same data again for every product, work
that adds up in large documents. My pull request replaced these searches with indexed lookups and added unit tests for
both; it was merged and released in version 3.0.5 (December 2026).

### [AIT: the CAM-LDS analysis scripts, and what came after](./02-ait-cam-lds/README.md)

For the repository that accompanies AIT's CAM-LDS paper I contributed three commits, merged in October 2026: a prompt
script that follows the sampling described in the paper, a script that reproduces the numbers given in the README, and
documentation notes. After this contribution, AIT invited me to join the team.

---

**Outside security.** [AIP, Potsdam](./03-aip-applause/README.md): swapped latitude and longitude columns in the
APPLAUSE plate archive; AIP's errata name me and announce a corrected data release (October 2026).

---

[← Profile](https://github.com/christian140903-sudo)
