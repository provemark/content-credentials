# Step 87 — 0.22.1 prepared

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

## Left

Each on Maurice's word: push and open *Release 0.22.1*; merge; tag
`v0.22.1` on the merge commit with a GitHub Release from the CHANGELOG
section; check Packagist and a fresh install. The `dev-main` alias stays
`0.22-dev`.
