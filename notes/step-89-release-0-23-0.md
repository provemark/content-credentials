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

## Released

All on Maurice's word, on 2026-12-14 ("ja, push release-0.23.0 en open de
PR"; "ja, merge #229, zet de tag v0.23.0 en publiceer de release"; recorded
at "ja, open de PR's voor de notitie en de branch-alias"):

- **#229**, *Release 0.23.0: the verifier route reads TIFF*: 19 of 20
  checks green; `integration (ext-c2pa)` red in "Install ext-c2pa (PIE)",
  three download attempts failing ("Could not download ericmann/ext-c2pa
  using pre-packaged-binary method"), tests never started. The same leg was
  green on #228 with the same code, and it does not block. Squash-merged as
  `42496d9`.
- **CI on `main`** at `42496d9` (run 49367511710): 20 of 20 jobs `success`,
  `ext-c2pa` included.
- **Tag `v0.23.0`**, annotated, on `42496d9`. GitHub Release `v0.23.0`,
  with the CHANGELOG section as its text:
  https://github.com/provemark/content-credentials/releases/tag/v0.23.0
  It was first published with an empty text (the command that cut the
  section failed); the text was set with `gh release edit` straight after.
- **Packagist** lists `v0.23.0`, source `42496d9`, `conflict`
  `<0.13 || >=0.14`.
- **A fresh install** in an empty directory of
  `provemark/content-credentials:^0.23` with `provemark/c2pa-verifier:^0.13`
  resolved 0.23.0 and verifier 0.13.0. The package holds 75 files, equal to
  the tag's `git archive`. `C2paVerifierReader::supports(MediaType::Tiff)`
  is `true`, and `read()` of `signed-spec042.tiff` gives a manifest with
  `trainedAlgorithmicMedia`.
- The `dev-main` alias moves to `0.23-dev` in #230.
