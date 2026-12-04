# AIT: the CAM-LDS analysis scripts, and what came after

[← All case studies](../README.md) · [Delivered files](./delivered/)

For the repository that accompanies AIT's CAM-LDS paper I contributed three commits, merged in October 2026: a prompt
script that follows the sampling described in the paper, a script that reproduces the numbers given in the README, and
documentation notes. After this contribution, AIT invited me to join the team.

| | |
|---|---|
| **Organisation** | AIT Austrian Institute of Technology, Vienna |
| **When** | October 2026 |
| **Result** | Three commits, merged into `main` on 21 October 2026 |

## Why it matters

AIT's paper *CAM-LDS: Cyber Attack Manifestations for Automatic Interpretation of System Logs and Security Alerts*
(International Journal of Information Security, 2026,
[doi:10.1007/s10207-026-01318-x](https://doi.org/10.1007/s10207-026-01318-x)) comes with a repository that "contains
scripts to process and analyze the Cyber Attack Manifestations - Log Data Set (CAM-LDS) using LLMs"
([repository](https://github.com/ait-aecid/attack-manifestations-interpretation)). The three commits add the
resampling described in Sect. 5.1.2 of the paper as a script, and a script that reproduces the numbers in the README
from the repository's own data.

## What I contributed

- `create_llm_prompt_resample.py` works like the existing prompt script and takes the same parameters, but draws a
  new sample of log lines in every repetition, as Sect. 5.1.2 of the paper describes.
- `count_identical_prompts.py` counts the distinct prompts of each attack step and reproduces the numbers given in the
  README.
- README notes on the versions of the data set and on `attack_times.csv`.

The three commits, as delivered on 20 October 2026, are in [`delivered/`](./delivered/).

## What changed

AIT merged the three commits into `main` on 21 October 2026. The
[README](https://github.com/ait-aecid/attack-manifestations-interpretation/blob/42bbd2cf8409f64a1e6c8fc936c91725e8c558b2/README.md)
now points to both scripts:

> To create prompts with new random samples of log lines in every repetition, as described in Sect. 5.1.2 of the paper,
> use the following script instead.

> The numbers in this clarification can be reproduced with the following script.

## What came after

After this contribution, AIT invited me to join the team. Since 1 December 2026 I have been working there part-time,
on the DetectMate project.

## Where to see it

- [Commit history](https://github.com/ait-aecid/attack-manifestations-interpretation/commits?author=christian140903-sudo),
  21 October 2026: three commits authored under my GitHub account (git author "Christian Bucher").

<details>
<summary>Evidence: commits and how to verify</summary>

| Commit on `main` | Message | Delivered file |
|---|---|---|
| [`a0a0bd9`](https://github.com/ait-aecid/attack-manifestations-interpretation/commit/a0a0bd9980e1a2b23ccec00bf6372607ee53c9e2) | Add prompt creation with new log samples per repetition | [patch 0001](./delivered/ait-cam-lds-resample/patches/0001-Add-prompt-creation-with-new-log-samples-per-repetit.patch), [script](./delivered/ait-cam-lds-resample/create_llm_prompt_resample.py) |
| [`c839210`](https://github.com/ait-aecid/attack-manifestations-interpretation/commit/c8392102e23a94245b8f8173a08f3ffef47f895d) | Add script to count identical prompts per step | [patch 0002](./delivered/ait-cam-lds-resample/patches/0002-Add-script-to-count-identical-prompts-per-step.patch), [script](./delivered/ait-cam-lds-resample/count_identical_prompts.py) |
| [`42bbd2c`](https://github.com/ait-aecid/attack-manifestations-interpretation/commit/42bbd2cf8409f64a1e6c8fc936c91725e8c558b2) | Add notes on data set versions and attack_times.csv to README | [patch 0003](./delivered/ait-cam-lds-resample/patches/0003-Add-notes-on-data-set-versions-and-attack_times.csv-.patch) |

All three commits are also in one git mailbox,
[`cam-lds-resample.mbox`](./delivered/ait-cam-lds-resample/cam-lds-resample.mbox), with the upstream
[license](./delivered/ait-cam-lds-resample/LICENSE) (GPL-3.0).

**Timeline:** 2026-10-20 commits delivered, based on upstream commit `54bd78e` · 2026-10-21 merged into `main`.

**How to verify:**

1. The [commit list](https://github.com/ait-aecid/attack-manifestations-interpretation/commits?author=christian140903-sudo)
   shows the three commits under "Commits on Oct 21, 2026".
2. The delivered patches are the commits on `main`:

   ```bash
   git clone https://github.com/ait-aecid/attack-manifestations-interpretation && cd attack-manifestations-interpretation
   for c in a0a0bd9 c839210 42bbd2c; do git show $c | git patch-id --stable; done
   for p in /path/to/delivered/ait-cam-lds-resample/patches/*.patch; do git patch-id --stable < "$p"; done
   ```

   Both loops print the same three patch IDs (`0c2366e2f06d…`, `de3f952de4a4…`, `6ddff294eb0d…`).
3. `git show a0a0bd9:create_llm_prompt_resample.py | cmp - /path/to/delivered/ait-cam-lds-resample/create_llm_prompt_resample.py`
   and `git show c839210:count_identical_prompts.py | cmp - /path/to/delivered/ait-cam-lds-resample/count_identical_prompts.py`
   report no difference.

</details>

---

[← All case studies](../README.md) · [Profile](https://github.com/christian140903-sudo)
