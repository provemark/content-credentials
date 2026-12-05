# Step 86 — The verifier range moves to 0.12, from 0.12.1 (2026-12-05)

SPEC-042 Amendment 13, approved by Maurice van Loon the same day. Branch
`spec-042-am13-verifier-0.12`. No code changes in `src/`.

## Why

`provemark/c2pa-verifier` released 0.12.0 and 0.12.1 on 2026-12-05.
0.12.0 refuses a data box twin of unknown type that 0.11 let pass; 0.12.1
follows three rules C2PA 2.5 changed, as `c2patool` reads them (a zeroed
redaction placeholder is a redaction; the same chain under COSE label 33
and `"x5chain"` is one credential; a cut or doubled text wrapper is no
manifest). `conflict` `<0.11 || >=0.12` kept every host of this package on
0.11.

## What changed

- `composer.json`: `require-dev` `^0.12.1`, `conflict` `<0.12.1 || >=0.13`.
  One minor as before, the floor on the patch that carries the reason, as
  Amendment 8 did with 0.8.2.
- `tests/Unit/VerifierVersionRangeTest.php`: the pin "tests against the
  verifier that reads the C2PA 2.5 redaction placeholder" replaces
  Amendment 12's. SPEC-042 AC9 and SPEC-046 AC6 name it.
- `CHANGELOG.md` under *Unreleased*.

## Measured

- The new pin red on the old `composer.json` (`'^0.11'` against
  `'^0.12.1'`).
- `composer update provemark/c2pa-verifier`: v0.11.2 → v0.12.1.
- `composer check` with 0.12.1 and both pins: Pint, PHPStan, Deptrac clean;
  545 passed, 7 skipped, one failure, Amendment 12's pin, as it should.
  After removing it: 545 passed, 7 skipped.
- Integration tests against the running service (colima, `docker compose
  up -d --build`): `VerifierReaderEquivalenceTest`,
  `IngredientEquivalenceTest`, `RemoteManifestFetchTest`: 52 passed,
  4 skipped, as with 0.11.0.
- `bin/spec-check.php`: 0 errors, 22 warnings.

## Next

A patch release, 0.22.1, through a "Release 0.22.1" PR, on Maurice's word.
