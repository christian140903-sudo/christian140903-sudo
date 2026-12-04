# AIP: swapped site coordinates in the APPLAUSE plate archive

[← All case studies](../README.md)

The Leibniz Institute for Astrophysics Potsdam (AIP) runs APPLAUSE, a database of digitised astronomical photographic
plates. In its plate tables the columns `site_latitude` and `site_longitude` are swapped for two plate archives:
`archive_id` 205 and 208 in data release DR4, and 205 in DR3. I reported this to the maintainers in October 2026, and
AIP added an erratum to the documentation of both releases:

> Errata: [10/2026] User (C. Bucher, Wien) has pointed out that the column names site_latitude and site_longitude
> are swapped. The swap also affects the zenit_angle and airmass values in table source_calib. […] The errors will be
> corrected in a further data release.

– [APPLAUSE DR4, plate-table documentation](https://www.plate-archive.org/metadata/applause_dr4/plate/); the same
erratum is in the [DR3 documentation](https://www.plate-archive.org/metadata/applause_dr3/plate/).

---

[← All case studies](../README.md) · [Profile](https://github.com/christian140903-sudo)
