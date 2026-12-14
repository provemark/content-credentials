# Step 88 — The verifier range moves to 0.13, and TIFF is read (2026-12-14)

SPEC-042 Amendment 14, approved by Maurice van Loon the same day. Branch
`verifier-0-13`. One line changes in `src/`: AC3's refused set.

## Why

`provemark/c2pa-verifier` 0.13.0 (2026-12-08, its SPEC-093) reads TIFF: the
manifest store in tag 52545. `conflict` `<0.12.1 || >=0.13` kept every host
of this package on 0.12, and `UNSUPPORTED` refused TIFF before the
verifier was called. The Drupal module's SPEC-052 asks for TIFF on its
verifier route; it can only follow this package.

## What changed

- `composer.json`: `require-dev` `^0.13`, `conflict` `<0.13 || >=0.14`.
- `C2paVerifierReader::UNSUPPORTED = [MediaType::Svg]`.
- Tests: the pin "tests against the verifier that reads TIFF" replaces
  Amendment 13's; "reads a signed TIFF, which it refused before verifier
  0.13" is new; AC3's and SPEC-044's refused datasets keep SVG alone; the
  tripwire title says twelve readable; the `supports()` child process
  expects `"svg":false,"tiff":true`; SPEC-046 AC5's TIFF datasets are gone
  (SVG stays); `spec042ComparableTypes()` gains TIFF.
- `.github/workflows/ci.yml`: both comparison counts 11 → 12.
- `docs/readers.md`: SVG refused, TIFF read since 0.13.
- Traceability in SPEC-042, SPEC-044 and SPEC-046 names the new titles.
- `CHANGELOG.md` under *Unreleased*.

## Measured

- Red first, with only the tests changed: 5 failed (the TIFF read, TIFF in
  "accepts every other media type" and "says it reads every other media
  type", the `supports()` child process, the pin).
- `composer update provemark/c2pa-verifier`: v0.12.1 → v0.13.0.
- `composer check`: Pint, PHPStan, Deptrac clean; 544 passed, 7 skipped.
- `VerifierReaderEquivalenceTest` against the running service
  (`docker-compose up -d --build`, rate limits 1000): `defaults` 37 passed,
  12 of 12 types through the verifier agree with the service, and 12 of 12
  with `ExtC2paReader` (loaded here); `hardened` (trust settings,
  `REQUIRE_AI_MARKING=true`) 37 passed, 12 of 12.
- Before the change, in a scratch copy: `not-jumbf.tif` (the verifier's
  fixture) raises `VerifierRefusalException`; 0.22.1 with verifier 0.12.1
  refuses `signed-spec042.tiff` with `ReadFailedException`.
- `bin/spec-check.php`: 0 errors, 22 warnings (as before).

## Next

Push the branch and open the PR on Maurice's word; then release 0.23.0, a
minor, as the amendment says.
