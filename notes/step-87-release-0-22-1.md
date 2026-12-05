# Step 87 — 0.22.1 prepared and released

*2026-12-05.* Maurice: "ja, merge maar en bereid de release 0.22.1 voor".
A patch: SPEC-042 Amendment 13 moves only the tested verifier range, and
the Drupal module's `^0.22` can take it.

## Done

- PR #224 (SPEC-042 Amendment 13, step 86) squash-merged as `f1597f3`;
  its 20 checks were green.
- Branch `release-0.22.1`: `CHANGELOG.md` *Unreleased* becomes **0.22.1 —
  2026-12-05**, with an introduction; the service entries of step 85 go
  under its "in the signing service, not in a tag" heading, as 0.20.1 did;
  the compare links move on.

## Measured

- Verifier 0.12.1 is installed locally and is the newest release
  (Packagist lists it; its tag's CI 9 of 9).
- On step 86's code: `composer check` 545 passed, 7 skipped; the
  integration tests that use the verifier 52 passed, 4 skipped;
  spec-check 0 errors. The release branch changes the CHANGELOG and the
  notes only.

## Released

All on Maurice's word, on 2026-12-05 ("ja, push maar en open de PR";
"ja, merge maar en tag en release v0.22.1"; recorded at "ja, leg de
release vast"):

- **#225**, *Release 0.22.1: the verifier range moves to 0.12, from
  0.12.1*: CI 20/20, squash-merged as `c35497c`.
- **CI on `main`** at `c35497c` (run 47501906976): 20 of 20 jobs `success`.
- **Tag `v0.22.1`**, annotated, on `c35497c`. GitHub Release `v0.22.1`,
  with the CHANGELOG section as its text:
  https://github.com/provemark/content-credentials/releases/tag/v0.22.1
- **Packagist** lists `v0.22.1`, source `c35497c`.
- **A fresh install** in an empty directory of
  `provemark/content-credentials:^0.22` with `provemark/c2pa-verifier:^0.12`
  resolved 0.22.1 and verifier 0.12.1. The package holds 75 files, equal to
  the tag's `git archive`. `readVerified()` at 2026-12-05T12:00:00Z on two
  of the verifier's fixtures whose verdict 0.12.1 changes,
  `redaction-uuid/zeroed.png` and `chain-constraints/x5chain-same-unprotected.png`,
  gives `Valid` for both (verifier 0.11: `Invalid`).
- The `dev-main` alias stays `0.22-dev`.
