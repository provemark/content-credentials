# Reading and verifying C2PA metadata

How to read the C2PA metadata out of a media file in PHP — extract what the
credential claims, inspect the assertions, check whether the asset is marked as
AI-generated, and verify the signature. Verification does not need the signing
service. This page covers both readers, how to bind the in-process one in
Laravel, and the trade-off between them. Back to the [README](../README.md).

## Reading without the signing service

**Verification needs no signing service.** It needs no private key and no
certificate either — checking a credential is a function of the asset bytes plus,
optionally, a trust list. Until now it needed a service anyway, because reading
and signing shared one transport. `ExtC2paReader` removes that.

```bash
pie install ericmann/ext-c2pa      # https://github.com/php/pie
```

```php
use Provemark\ContentCredentials\Core\Reading\ExtC2paReader;

$reader = new ExtC2paReader($anchorsPem);   // PEM contents, not a path
$report = $reader->read(new Asset($bytes, MediaType::Png));

$report->isVerifiedAiGenerated();   // no HTTP, no service, no key
```

Both readers implement `ReaderInterface` and return the same `ManifestReport`,
so choosing between them is an installation decision, not an API one:

```php
$reader = ExtC2paReader::isAvailable()
    ? new ExtC2paReader($anchorsPem)
    : new SigningServiceReader($client, $factory, $factory, $config);
```

Construction throws `ExtensionMissingException` when the extension is absent. It
deliberately does **not** fall back to the service reader: a caller who asked for
in-process reading and silently got HTTP cannot tell, and the fallback would need
a URL and token they never supplied.

### In Laravel

Set the mode in `config/content-credentials.php`; everything resolved from the
container — the facade, the jobs, the artisan commands — follows it.

```dotenv
CONTENTAUTH_READER=auto            # service (default) | extension | auto
CONTENTAUTH_TRUST_ANCHORS=/path/to/anchors.pem   # or the PEM contents
```

⚠️ **The default is `service`, so installing the extension does nothing until you
set this.** That is deliberate. The two readers run different c2pa-rs versions,
and an extension installed for an unrelated reason should not silently change
which engine decides your trust verdicts. `auto` is the setting most people want
— but as a choice you made, not one that happened to you.

One property of `auto` worth knowing: it picks the extension whenever the
extension is loaded, **without considering the media type**. That is harmless
today, because both engines sign and read all thirteen supported types. It would
stop being harmless if a format were ever readable by one engine and not the
other — which is the situation a capability method would exist for, and which
does not exist yet. See [Stability and support](stability.md) for why that is
left unbuilt.

`php artisan content-credentials:read <file>` prints the engine it resolved
*and* what the configuration asked for, so "which engine produced this report,
and was that a choice or a detection?" is answerable without reading config:

```
reader             : extension (configured: auto)
hasManifest        : true
```

`CONTENTAUTH_TRUST_ANCHORS` accepts PEM contents **or** a path — a path is read
for you, because every trust surface underneath this one takes contents and
silently verifies nothing when handed a path.

It applies to the **extension reader only**. The service reader's trust
verification is configured on the service, through `CONTENTAUTH_TRUST_SETTINGS`.
Same concept, two places: if you set `CONTENTAUTH_TRUST_ANCHORS` and the service
reader still reports `isTrusted()` false, that is why.

### What you are taking on

- **[`ericmann/ext-c2pa`](https://github.com/ericmann/ext-c2pa) is at `v0.1.0`.**
  It is an Automattic VIP product built for a WordPress plugin, not neutral
  infrastructure, and its API may move. The adapter is the containment: a break
  is one class to fix, and callers see nothing.
- **The two readers run different engines.** The extension carries **c2pa-rs
  0.89.0**; the signing service carries **0.90.22**. They agree today — an
  integration test compares both readers accessor by accessor on the same asset,
  and that test is what would tell us they had stopped. Run it with
  `vendor/bin/pest --group=SPEC-019` before relying on a mixed setup.
- **A fault in the extension's parser can end the PHP process.** An exception
  from the extension becomes a `ReadFailedException` you can catch; a panic in
  its Rust code cannot be caught at all. Measured on 2026-10-08: one malformed
  MP3 makes ext-c2pa `v0.1.0` abort the whole PHP process (exit 134), whatever
  media type you declare for it. Under PHP-FPM that ends the worker serving the
  request; in a queue it ends the worker. The cause is a dependency of the
  extension (`id3` 1.17.0) that was fixed after `v0.1.0` was built: the same
  source rebuilt with only that dependency updated reads the file normally.
  Until a release of the extension carries the fix, read uploaded files through
  the service reader or the `verifier` reader, which both read that file
  without trouble. Note that `auto` picks the extension whenever it is loaded,
  so a site on `auto` takes this on without having chosen it.
- **Signing still goes through the service.** The extension can sign too, and
  this library does not expose that: it would put the private key in your web
  process, which is the one thing this architecture exists to avoid. Reading
  in-process while signing through the service is a supported, and probably the
  best, combination.

## What the report tells you

Both readers return the same `ManifestReport`. It answers four different
questions, and keeping them apart is the point — a file can be marked as
AI-generated by a signature nobody trusts.

| Question | Accessor |
|---|---|
| Is there a credential at all? | `hasManifest()`, `activeManifestLabel()` |
| Does it claim AI? | `isAiGenerated()`, `involvesGenerativeAi()`, `digitalSourceTypes()`, `softwareAgents()` |
| Does the cryptography hold? | `isSignatureValid()`, `hasTimestamp()`, `validationState()`, `validationStatusCodes()` |
| Do you trust who signed it? | `isTrusted()`, `signer()` |
| Which rules does it claim to follow? | `declaredSpecVersion()` |

> **One inherited exception to that declaration, now ended.** Manifests signed
> by this package declare `2.4.0`. Up to c2pa-node 0.10.1 (c2pa-rs 0.91) there
> was one departure we did not control: the engine placed its generated
> thumbnail in the manifest's `gathered_assertions`, the field C2PA defines for
> assertions *"provided to the claim generator by other components in the
> workflow"*. The generator made that thumbnail, so the placement contradicted
> what the field means. Upstream tracks it as
> [c2pa-rs #2106](https://github.com/contentauth/c2pa-rs/issues/2106). The
> exception ended with c2pa-rs 0.92.2 (c2pa-node 0.12.2): the thumbnail now
> lands in `created_assertions`. A service that has not been rebuilt still
> emits the old placement, and assets signed earlier keep it. We kept the
> thumbnail throughout rather than delete a useful feature to make a declaration
> look tidier.

`isVerifiedAiGenerated()` is the two middle columns at once — marked **and** the
signature checked out — which is usually the one you want.

Two distinctions that catch people out:

- **`isAiGenerated()` means exactly `trainedAlgorithmicMedia`**, generative AI
  output. `involvesGenerativeAi()` is the wider question; it is false for
  `algorithmicMedia`, which is an algorithm but not a trained model. See
  [What you can mark](marking.md).
- **A valid signature is not a trusted certificate.** `isSignatureValid()` can
  be true while `isTrusted()` is false, and for test certificates it always is.
  Trust is a separate check against anchors you supply.

**A file with no credential is not an error.** Reading an ordinary photo gives a
report where `hasManifest()` is `false` and the rest answers accordingly — no
exception, nothing to catch. Most files on the internet are this case.

## Which reader, and what it costs

`SigningServiceReader` sends the asset to the service; `ExtC2paReader` parses it
in-process through `ext-c2pa`. The usual comparison is operational — no second
process, no network hop, faster — and that is real. There is a second difference
worth deciding deliberately.

**The extension parses untrusted input inside your application process.** A
manifest arrives as bytes from somewhere you do not control, and verifying it
means parsing a container format in native code. With the service reader that
parsing happens in a separate, disposable process; with the extension it happens
in the PHP worker that also holds your session data and your database
connections.

This is the mirror image of the argument in
[ADR-0003](adr/ADR-0003-ext-c2pa-and-signer-backends.md): the signing *key* is kept
out of the web process by putting the signer behind a service, and the extension
reader moves parsing in the opposite direction. Neither is wrong — a memory-safety
bug in c2pa-rs is not a thing anyone has demonstrated — but the trade is worth
making on purpose rather than inheriting it because an extension happened to be
installed.

That is also why `reader` defaults to `service` and why `auto` has to be chosen
explicitly (SPEC-020): installing the extension for an unrelated reason should
not silently move where hostile input is parsed.

### A third route, for hosts that can run neither

[`provemark/c2pa-verifier`](https://github.com/provemark/c2pa-verifier) verifies
in pure PHP: no second process, no native extension, no binary. It exists for
the hosts where neither reader above can run — cheap shared hosting, where most
WordPress and Drupal sites live — and it reads and verifies only. It never
signs, so it replaces nothing in this package.

Since SPEC-042 it is a reader like the other two. It is optional: install it
yourself, and nothing changes until you select it.

```bash
composer require provemark/c2pa-verifier
```

```php
use Provemark\ContentCredentials\Core\Manifest\MediaType;
use Provemark\ContentCredentials\Core\Reading\C2paVerifierReader;
use Provemark\ContentCredentials\Core\Signing\Asset;

$reader = new C2paVerifierReader(file_get_contents('/path/to/c2pa-trust.settings.json')); // or no argument
$report = $reader->read(new Asset($bytes, MediaType::Png));
```

In Laravel, `CONTENTAUTH_READER=verifier` selects it, and
`CONTENTAUTH_VERIFIER_SETTINGS` is the **path** to a trust settings file in
`c2patool`'s JSON shape — the same document as `certs/c2pa-trust.settings.json`.
Empty verifies without trust; a path that does not resolve is an error, not
"no trust". `auto` never picks this reader.

It answers this section's question a third way. Parsing happens in the PHP
worker, as with the extension, but in PHP rather than native code: a
memory-safety bug is not the failure mode there, a logic bug is, and what a
logic bug costs is a wrong verdict rather than a compromised process. Every
parser in it is bounded, and it opens no network connection while verifying.

What it gives back is `c2patool`'s answer — the same `validation_state` and the
same C2PA 2.4 §15 status codes — over the claim signature, the hash binding, the
certificate chain against a trust list you supply, the RFC 3161 timestamp and
the OCSP responses stapled into the signature.

**On assets this package signs, the three readers agree. On other files, this
one is stricter.** Measured on 2026-10-07 against verifier v0.5.0:

- For an asset signed by the service, every accessor of the report agrees with
  both other readers on eleven of the thirteen media types, trust and timestamp
  included.
- On 482 files signed elsewhere, from the verifier's own test corpus (c2pa-rs
  test files, published files from Adobe, Amazon, Truepic and Microsoft, and
  deliberately damaged files), 47 that c2pa-rs 0.90.22 calls `Valid` do not
  read `Valid` here: 29 are `Invalid`, 16 raise `ReadFailedException`, and 2
  declare a remote manifest, which c2pa-rs fetched by default and this reader
  never fetches (below; the service no longer fetches either). Among
  them are files from Adobe Lightroom, Amazon Titan, Truepic and Microsoft
  Bing. The verifier documents its deliberate differences from c2pa-rs in its
  [`docs/comparison.md`](https://github.com/provemark/c2pa-verifier/blob/main/docs/comparison.md).
  Checked there for the published files: a timestamp authority counts only
  when your trust settings anchor it, so a signer whose certificate has since
  expired is `signingCredential.expired` here and `Valid` there (Amazon,
  Truepic); Truepic's hash exclusions are refused; and Bing's stores are
  read differently. The rest of the 47 were not traced one by one.
- The other way round, two files read `Valid` here and `Invalid` with c2pa-rs
  0.90.22. Both carry certificate names in T61String encoding, and the newer
  `c2patool` 0.28.1 agrees with the verifier on both.

This package now asks for verifier `^0.9` (SPEC-042 Amendments 4 to 10;
0.6.1 reads an icon kept in a data box, as C2PA Sign writes a site logo, and
checks its hash, which SPEC-045's tests rely on; 0.7.0 refuses a hash that
leaves the picture unsigned, and verifies Pixel Camera video; 0.8.0 closes
four ways to a wrong `Valid` or `Trusted` found by a review of its whole
code base, and 0.8.1 two more found by a fuzzer for its manifest graph; 0.8.2 refuses two signatures that `c2patool` refuses; 0.9.0 reads stored OCSP responses against the issuer its chain walk verified). Re-measured
on 2026-10-09 against v0.6.0: for an asset signed by the service, every accessor
still agrees with both other readers on the same eleven media types, with and
without trust. The 482-file comparison above was not repeated. 0.6.0 refuses
some shapes 0.5 accepted, each named in its `docs/comparison.md`, so the
`Invalid` count on files signed elsewhere can only stay or grow.

So switching an existing site to this reader can turn verdicts on uploaded files
from `Valid` to `Invalid`. Try it on your own files before relying on it. What
else differs:

- **SVG is refused** with `ReadFailedException`. The verifier does not read
  it, and would otherwise report a signed file as carrying no credentials.
  TIFF was refused the same way until verifier 0.13, which reads its tag
  52545; from this package's 0.23.0 it is read (SPEC-042 Amendment 14). To decide before reading, ask
  `C2paVerifierReader::supports($mediaType)`: it answers without the verifier
  installed, and `read()` refuses exactly what it says no to (SPEC-044).
- **The declared media type plays no part.** The verifier identifies the
  container from its bytes; the other two readers pick a handler by the type
  you declare.
- **A damaged manifest is an exception here, an `Invalid` report there.** A
  byte changed inside a PNG's manifest chunk fails its CRC: this reader throws
  `ReadFailedException`, the other two report `Invalid` with
  `hasManifest() === true`. None of the three says `Valid`.
- **A manifest declared only by URL is an exception, never fetched.** A file
  can point at its manifest instead of carrying it (XMP `dcterms:provenance`).
  This reader raises `ReadFailedException` naming the URL, as `ExtC2paReader`
  does. Since SPEC-043 the service does not fetch it either, so all three
  readers raise; until then it fetched the URL taken from the uploaded file and
  reported the verdict (see [`service.md`](service.md#remote-manifests)).
- **Trust settings: a top-level `trust.allowed_list` is refused** when the
  reader is constructed. Put it inside a `trust.anchors[]` entry instead; see
  [`production.md`](production.md).
- **Memory and disk.** The asset is already a string in `Asset`. The reader's
  own copy stays in memory up to 2 MiB and goes to the system temp directory
  above that, for the length of one read, so a large file is not held twice.
  A temp directory that cannot be written is a `ReadFailedException`. What the
  verifier itself allocates while parsing is not bounded here, and the service
  path's 20 MB body cap does not apply, so bound uploads before they reach it.
- **The verifier's own report of the same read: `readVerified()`.** `read()`
  gives the same `ManifestReport` the other two readers give. The verifier's
  own report also holds the evidence behind a verdict (the anchor and time
  each manifest was judged at, the certificates, the time-stamps and OCSP
  responses found, which trust lists were used), and writes it down as a
  document to keep. `readVerified($asset)` returns both, from one and the
  same read (SPEC-046):

  ```php
  use Provemark\C2paVerifier\Trust\TrustSettings;
  use Provemark\C2paVerifier\Verifier\Verifier;

  $reader = new C2paVerifierReader(
      TrustSettings::fromTrustLists($signerPem, $tsaPem), // or a settings document as a string
      new Verifier(revocationSource: $source),             // optional: a verifier configured your way
  );
  $read = $reader->readVerified($asset);
  $read->report;                          // the ManifestReport, as read() gives it
  $read->verification->evidenceToJson();  // what that verdict rested on, to keep
  ```

  Calling the verifier a second time for the evidence would be a second read,
  at another moment: a revocation answer or the clock may differ, and the
  evidence would not be that of the verdict shown. The evidence names the
  trust lists only when they come as `TrustSettings::fromTrustLists()`; a
  settings document gives none. Keeping the document, and recording which
  file it belongs to, is yours to do. A refused or unreadable asset throws the
  same `ReadFailedException` as `read()`. Where the verifier answered and
  its answer was refused (a store it refused, a file it could not read), it
  is a `VerifierRefusalException`, whose `verification` is that report: its
  `toCrJson()` writes the failure, for a harness that answers in crJSON
  (SPEC-046 Amendment 1).
- **A validation time: `readVerified($asset, $time)`.** By default a read is
  judged at the clock. Given a `\DateTimeInterface`, the verifier judges the
  signer, the chain and any OCSP response at that time wherever no trusted
  time-stamp gives the signing time (SPEC-047; the verifier's SPEC-073). The
  `VerificationReport` keeps the time, and its crJSON writes it in UTC: what
  a conformance harness, which is given a time per asset, needs. A time
  whose UTC year lies outside 0001–9999 cannot be written as RFC 3339 and is
  refused with `InvalidValidationTimeException` before anything is read.
  `read()` stays at the clock.
- **A stapled `revoked` is believed in one case the service does not.** A
  signer issued directly by a trust anchor, whose file carries only its own
  certificate and a stapled OCSP response saying `revoked`, is `Invalid` here
  (verifier 0.9, its SPEC-030 amendment 5) and `Trusted` with `c2patool`
  0.28.3. No file in the verifier's corpus has that shape outside its own
  probes.

It is a first version: thoroughly tested and not yet used by anyone. Treat a
verdict as something to check, and see its own README for what is known to be
missing.
