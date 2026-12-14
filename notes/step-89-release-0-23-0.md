# Step 89 — 0.23.0 prepared

*2026-12-14.* Maurice: "ja, merge #228 en bereid de release 0.23.0 voor".
A minor, as SPEC-042 Amendment 14 says: the verifier route reads TIFF.

## Done

- PR #228 (SPEC-042 Amendment 14, step 88) squash-merged as `5a1b828`;
  its 20 checks were green, the two comparison counts at 12.
- Branch `release-0.23.0`: `CHANGELOG.md` *Unreleased* becomes **0.23.0 —
  2026-12-14**, with an introduction; the compare links move on.

## Measured

- Verifier 0.13.0 is installed locally and is the newest release.
- On step 88's code: `composer check` 544 passed, 7 skipped;
  `VerifierReaderEquivalenceTest` against the running service 37 passed in
  `defaults` and in `hardened`, 12 of 12 types; spec-check 0 errors. The
  release branch changes the CHANGELOG and the notes only.

## Next

On Maurice's word: push and open the release PR; merge; tag `v0.23.0` on
the merge commit and publish the GitHub Release from the CHANGELOG section;
check Packagist; then a PR pointing the `dev-main` branch-alias at
`0.23-dev`.
