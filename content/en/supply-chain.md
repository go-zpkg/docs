---
title: "Supply chain"
weight: 70
---

# Supply chain {#supply-chain}

Every package in [`ghcr.io/go-pkgx/packages`]({{< relref "registry.md" >}}) ships with the evidence
needed to audit and trust it. Three artifacts are attached to each package as **OCI
referrers**, so they travel with the image and are discoverable from its digest:

- a **CycloneDX SBOM** — the package's components and versions
  ([`go-attest/sbom`](https://github.com/go-attest/sbom));
- an in-toto **SLSA provenance** statement — how and from what the package was built;
- a **cosign-style + minisign signature** over the package
  ([`go-attest/sign`](https://github.com/go-attest/sign)).

## What went IN, not only what came out {#what-went-in-not-only-what-came-out}

Those three describe the **output**. Until recently nothing recorded the input:
of 1858 recipes with a source URL (measured 2026-09; re-counted 2026-10-05 as
**1874 distributable URLs across 1899 recipes**, reaching **233 distinct
upstream hosts**), exactly one declared a checksum, and none was verified. A source tarball that changed upstream produced a different package,
correctly signed, attesting a URL rather than the bytes that came back from it.

The provenance now carries the source as a SLSA `resolvedDependency` — the
archive's SHA-256, or a git checkout's commit:

```json
"resolvedDependencies": [{
  "uri": "https://github.com/ROCm/ROCR-Runtime/archive/refs/tags/rocm-7.2.4.tar.gz",
  "digest": {"sha256": "60532cd86edce5a603aa18df406ec1f5a3d18f0663d79b3b7822ff721c5a04ec"}
}]
```

It records the candidate URL that **answered**, which for a recipe listing
mirrors is not always the first one — a build that fell through to a mirror and
one that did not are different builds.

And where a recipe declares a `sha:` URL — the form the pkgx format already had
and nothing read — the digest is verified. A mismatch fails the build rather
than falling through to the next mirror: a build that quietly succeeded from a
second host after the first served unexpected bytes would hide the one event
that check exists to surface.

## And what BUILT it, which no digest can show {#and-what-built-it}

A signature says the bytes are ours. A source digest says what went in. Neither
says **whose compiler produced them** — and on an architecture being brought up
from nothing, that is the only question that matters.

Bringing one up needs two registries. The first generation takes its compiler
and shell from the host distribution, because on an architecture with no
artifacts there is nothing else to take them from, so it publishes to a
**throwaway** registry on the runner and never leaves it. Getting anything out
of there needs one fact per artifact: *was the host's toolchain involved?*

Measured on 2026-11-01, the registry could not answer:

```console
$ zpkb buildenv --platform linux/s390x lz4.org 1.10.0
buildenv: lz4.org 1.10.0 (linux/s390x): the provenance records no build environment
```

⛔ **An empty build environment is a hint, not a statement.** A bootstrap build
resolves no artifacts, so its environment is empty — but so is a mirrored
artifact's, and so is every artifact published by an older `zpkb`. Three situations,
one silence, and a gate cannot read a silence.

So the factory records the verdict, and `zpkb origin` reads it back:

```console
$ zpkb origin --platform linux/s390x lz4.org 1.10.0
lz4.org 1.10.0 linux/s390x
  host toolchain used: no — built from artifacts
  inputs resolved from: oci://ghcr.io/go-pkgx/packages
```

`inputs-from` is the second fact, and it is the one no digest or signature can
show: it distinguishes an artifact built against a seed's loopback registry from
one built against the production one.

### A gate whose default answer is no {#a-gate-whose-default-answer-is-no}

`zpkb origin --promotable` is silent and exits 0 **only** when the provenance
proves the host toolchain was unused. `zpkb factory --mirror-from …
--require-origin` applies the same rule to every artifact it would copy, and
refuses the rest:

```console
❌ FAIL lz4.org 1.10.0: origin: not promotable: it was built with --bootstrap,
   so its compiler and shell came from the host distribution rather than from artifacts
```

⛔ **It requires an explicit `0` and treats every other answer as no**, silence
included. The recorded value is a tri-state rather than a boolean for exactly
that reason: a boolean's zero is `false`, which reads as "not a bootstrap", so
every artifact published before this existed would have claimed to be promotable.

The asymmetry is the whole argument. Refusing a good artifact costs a rebuild.
Promoting a host-built one puts an unpinned distribution compiler's output into
the production registry **under our signature**. The default answer to "may
I?" is no.

Three further properties, each a way this could have been built wrong:

- The check runs **before** the download — nothing about having the tarball in
  hand makes an artifact more promotable.
- The verdict is **carried, not restated**. The facts belong to the build, and
  copying an artefact between registries does not change what built it;
  restating them would launder a verdict the copying run did not make, and
  would overwrite `inputs-from`.
- **"I could not ask" is not "the answer was no."** An unreachable source
  registry is reported as a read failure naming the registry, never as a
  judgement about the artifact — a gate that folds the two together turns every
  network blip into a permanent verdict.

### A promotion stages and verifies without a secret {#a-promotion-stages-and-verifies-without-a-secret}

Since `zpkb` v0.102.0, `zpkb factory --mirror-from <seed> --require-origin
--stage-only` fetches the seed artifacts and verifies each one: the seed key's
signature, the signed origin claim, and that the downloaded bytes are the digest
that claim names. It signs and pushes nothing, so the job that runs it holds no
key and no registry password. It writes a `publish-plan.json` whose entries carry
the verdict `mirrored-verified` (never `pass`: no test ran) and a record of what
was verified.

The hosted publish job runs `zpkb publish-stage`, which accepts that verdict only
when the record says the verification succeeded, the source is an `oci://`
registry, the digest equals the staged file's, and the origin is sovereign.
`--require-origin` is mandatory with `--stage-only --mirror-from`, and the
dispatch input `require_origin=1` is mandatory with `mirror_from`; verification
cannot be switched off for a promotion.

An artifact published before `zpkb` v0.47.0 records no origin and therefore reads as
**not promotable**. That is the intended answer rather than a regression:
nothing is promoted that cannot be vouched for.

### A seed pass builds from another registry, and says so {#a-seed-pass-builds-from-another-registry-and-says-so}

The first build of our own toolchain needs something that runs. Since `zpkb`
v0.107.0 a **seed pass** uses another registry's signed artifacts (go-pkgx's) as
the build environment of one pass, and records that it did:

```sh
zpkx --seed-from oci://ghcr.io/go-pkgx/packages --seed-ledger seed.jsonl -- \
  zpkb factory --stage-only --seed-ledger seed.jsonl ...
zpkb builder --seed-from oci://ghcr.io/go-pkgx/packages --seed-ledger seed.jsonl --out rootfs
```

- `factory --seed-ledger` needs `--stage-only` and a seed in force. A seed in
  force without the flag is refused, and the flag without a seed is refused, so
  an artifact built from a seed is never signed unmarked. `--mirror-from` is
  refused with it.
- The factory reads the ledger once, before any recipe has run, and signs that
  reading. `--seed-ledger-sha256` names the digest the outside of the build
  recorded for it; a ledger that does not match is refused.
- `publish-stage` writes the seed into the provenance (`externalParameters.seed`,
  `seed-source`, and one material per seed artifact with its digest) and into the
  signed claim `zpkb-seed`, so the fact cannot be stripped afterwards.
- A seed-built artifact is **never promotable**: `--mirror-from ...
  --require-origin` refuses a signed `zpkb-seed`. Only a second pass that builds
  from our own outputs, with no seed, produces artifacts that promote.
- `builder --seed-from` installs the rootfs from the seed (signatures verified,
  HTTP and unverified refused) and refuses `--dist` beside it. go-pkgx stays
  refused as a dependency source and as a publish target.

Since `zpkb` v0.108.0 the seed pass is checked more strictly:

- `origin --seeded` compares the installed tree with the artifact the signature
  vouches for. The pulled bytes must hash to the **signed digest**, so a registry
  that re-points a tag between the digest read and the pull is refused. Every
  file and directory must also match in kind, permission, setuid, setgid and
  sticky bits, content and link target.
- The plan-phase ledger must still be empty when the seed is signed.

Since `zpkb` v0.113.0 the provisioner's per-call ledger is an inherited pipe
(`/dev/fd/3`) instead of a file in a temporary directory. There is no file left
to change between zpkx's write and the factory's read, and a process that
inherits the descriptor can only append. The factory reads the pipe to EOF with a
short grace period, so a descendant that keeps it open cannot hang the build. A
ledger over the size bound, an unreadable pipe and a malformed line are refused,
never skipped. On a platform that cannot pass a descriptor, the provisioner
refuses to run.

Since `zpkb` v0.114.0 a seeded `factory` run refuses a `zpkx` older than 0.46.1,
the version zpkb drives, and the refusal names both versions.
The version comes from the binary's build information, then from a stamped
`zpkx --version`. A `zpkx` whose version cannot be read (a development build) is
refused too, unless `ZPKB_ALLOW_UNVERSIONED_ZPKX=1` is set. That opt-in prints a
warning and never excuses a `zpkx` known to be older than the minimum.

Since `zpkb` v0.120.0 `builder --require-sonames` turns the staged-tree census
into a gate. `builder` always reads the `DT_NEEDED` of every ELF it staged (Go's
`debug/elf`) and reports each soname that no staged file or symlink provides;
that report is only a log line by default. With the flag, any such soname makes
the run fail, with the count, before the rootfs is used. It is the check that
would have caught the pass-1f seed: its `grep` wanted `libpcre2-8.so.0` because
the recipe listed `pcre.org/v2` under `build.dependencies` only (now a runtime
`dependencies` entry), and its `libpsl` was the ICU-linked 0.23.1 where our own
0.23.3 recipe links libidn2. The check sees `DT_NEEDED`, never `dlopen`.

Since `zpkb` v0.121.0 the gate is on by default whenever `builder` is given
`--seed-from`; `--require-sonames=false` turns it off explicitly. A seed installs
exactly what the registry metadata names, so a missing library is fixed in the
artifact's own `dependencies`, and the next such seed now fails at staging
instead of exiting 127 in every test environment (pass 1g: `grep` and
`libpcre2-8.so.0`).

Since `zpkb` v0.123.0 the census asks the loader, not the tree. Counting a soname
as provided because some staged file carries its name was not enough: pass 1h
logged "every NEEDED soname is provided (53 distinct)" and then `grep` exited 127
on `libpcre2-8.so.0`, because the library sat in a directory the loader never
reads. The census now resolves each `DT_NEEDED` the way `ld.so` does: the
`DT_RUNPATH`/`DT_RPATH` of the file (with `$ORIGIN` expanded), then the directory
that holds the staged `libc.so.6` (the loader's search path in the test
environment, for a binary whose `PT_INTERP` is the staged glibc). A library that
is staged but off that path is **linked** into the `libc.so.6` directory (a
relative symlink, never replacing a name that is already there) and the number
of links is logged; one that is staged nowhere still fails `--require-sonames`
with the count. A closure that cannot be resolved is logged and every staged
library directory is counted, so the gate errs towards reporting, not hiding.

The same staging step also audits every stub it wrote in `/usr/bin`. For each
one it resolves the exec target inside the rootfs as the guest would, following
symlinks from the root, and for an ELF target it resolves the `PT_INTERP`
loader too. A stub whose target or loader is absent fails the run, because the
shell prints the same `required file not found` for both (pass 1g: `gzip` inside
`gettext`'s configure). This audit is always on.

A limit, stated plainly: code running as the factory's user, or as root, while a
build runs is outside what these checks cover. This is not a tamper-proof
record, and it is not claimed to be.

## And where a recipe declares nothing, which is nearly everywhere {#and-where-a-recipe-declares-nothing-which-is-903-of-904}

Verifying a declared `sha:` is worth having and reaches almost nothing. Measured
on 2026-10-05 against a fresh `pkgxdev/pantry`: **one recipe of 904** carried a
`sha:` at all. Re-counted on 2026-11-08 at pantry commit `4eb778f`, with the
builder's own loader deciding what a recipe is rather than a grep:

| field | recipes | which |
|---|---:|---|
| `sha:` | 1 | `openssl.org` |
| `sha256:` | 1 | `github.com/Virviil/oci2git` |
| `sig:` | 3 | `ffmpeg.org`, `libuv.org`, `openssl.org` |

out of **1932** recipes. A fourth `sig:` sits in
`haskell.org/package.yml-from-source`, which is not a filename the loader reads
— so it is in the tree and not in the pantry.

⛔ The projects are named because the earlier figure was quoted for a month and
one half of it was wrong: this page and go-zpkg/zpkb#282 both said `openssl.org`
was the **only** recipe naming a `sig:`, and there are three. A count nobody can
follow back to a name is a count nobody can refute, including its author.

`openssl.org`'s `sha:` points at `${{url}}.sha256`, a file served by the **same
host** as the tarball. It catches corruption in transit, which TLS already
catches. It does not catch substitution: a host serving different bytes serves a
matching `.sha256` beside them. `sha256:` is the stronger field — pinned in the
recipe, needing no network, and able to refuse a **first** fetch, which is the
case neither of the others covers — and it is the one used once.

So the source mirror grew a second job. It already kept every archive a build
downloads, addressed by its SHA-256; it now also records **which digest each URL
served**, and a later fetch that disagrees is refused:

```
fetch: this URL has served different bytes before:
  https://…/x-1.2.tar.gz now serves 2c26b4…, and served 9f86d0… before
```

Trust on first use. It does not make an upstream trustworthy — it makes a
**change** visible, which is the part nobody had.

A **version bump is a first use**, because the version is in the URL: a new
release asks a question never asked before and is recorded rather than refused.
That is why there is no `--no-pin` escape; the case it would serve does not
arise.

The uncomfortable case is a mirror that cannot be **asked**. That is not an
absent pin, and treating the two alike is how trust-on-first-use quietly becomes
trust-every-time. They are distinguished, said out loud, and
`--source-pin-strict` chooses which is fatal — warn and continue by default,
because an unreachable registry is not evidence of tampering.

It is **opt-in**: `--source-mirror` is empty unless a run asks for it. Turning it
on is safe rather than risky — the mirror's existing contents carry only content
tags, so the first pass records and only the second enforces.

### The signature: read now, and at the moment the digest is written {#the-signature-read-at-pin-time}

`sig:` is the only control in the recipe format a compromised host could not
forge — the signing key is not on `www.openssl.org`. Nothing read it until
`zpkb` v0.73.0, and the question that held it up was never the cryptography. It
was **whose key, pinned where**: a verifier that accepts any key proves only
that somebody signed something.

`zpkb sourcepin --sig` answers it, and **where** it answers is the design:

```
zpkb sourcepin --sig auto --key upstream.asc \
  --key-source "https://upstream.example/keys, fetched 2026-11-08" \
  --version 5.8.4 https://upstream.example/xz-5.8.4.tar.gz
```

The check happens when the digest is **recorded**, not at every build. That is
Guix's division, read from its own manual: the `origin` record has **no
signature field at all**, because `guix refresh` does the checking and the hash
is then the durable pin. The signature's job is to justify *writing* the hash.
Verifying at every build instead — which Gentoo's `verify-sig` and Arch's
`validpgpkeys` do — needs the signature *and* the key reachable forever, from
inside a sandbox, for every consumer: three network dependencies for a fact
settled once.

Two deliberate divergences from the four systems that do this at all:

**No keyserver is ever asked.** Guix's `--key-download` defaults to `auto`,
documented as `interactive` on a TTY and *"else `always`"* — and `always` is
"Always download missing OpenPGP keys from the key server". In CI, where this
runs, an unknown key would be fetched and accepted, and the check degrades from
"this key signed it" to "somebody signed it". Here the keyring is a file the
author passes, and an unknown key is a refusal.

**`--key-source` is mandatory, with no default.** Not one of Gentoo, Arch,
Debian or Guix records where a fingerprint came from. Debian's `uscan(1)` is the
most explicit and it is an instruction rather than a procedure: *"You must verify
the downloaded OpenPGP key using its full fingerprint value which you know is
the trusted one."* Which you know. That is unauditable by construction, so this
asks, and prints a `provenance` block naming the fingerprint, the identity, the
signature URL that actually answered, and the author's own basis for trusting
the key.

### ⛔⛔ And then it was used on a real project, which found three more things {#using-it-found-three-more-things}

v0.73.0 shipped the flags above. Pinning one real tarball — `gzip 1.15` from
`ftp.gnu.org`, which publishes a detached signature beside every archive —
produced three findings, and v0.74.0 is all three.

**A keyring is a set, not a choice.** `https://ftp.gnu.org/gnu/gnu-keyring.gpg`
is **3 700 423 bytes and holds every GNU maintainer's key**. `--key` pointed at
it accepts a signature from *any* of them — which is exactly the degradation
criticised two paragraphs above in Guix's `--key-download=always`. Writing that
criticism and then shipping the same hole took one real run to find.
`--fingerprint` is Arch's `validpgpkeys`, whose `PKGBUILD(5)` states the
semantics: makepkg "will only accept signatures from the keys listed here and
**will ignore the trust values from the keyring**". Compared on the *primary*
key, with spaces and colons ignored, because that is how `gpg --fingerprint`
prints one.

**That keyring cannot be read whole.** `openpgp.ReadKeyRing` refuses it with
`Cannot have multiple embedded signatures` — it stops at the first entity it
cannot assemble and returns *nothing*, discarding what came before. One entity
in a thirty-year public archive. So naming a fingerprint also **rescues** such a
file: only that key is assembled and the rest is never touched. 326 primary keys
were walked to reach gzip's. That is the mechanical reason Debian ships
`debian/upstream/signing-key.asc` and Gentoo a `sec-keys/openpgp-keys-<project>`
package — one project, one key — rather than a convention.

**`gpg --keyring` is silently ignored under `keyboxd`.** The obvious workaround,
exporting the one key with gpg, prints `Note: Specified keyrings are ignored due
to option "use-keyboxd"` and `WARNING: nothing exported`, **exits 0**, and
leaves a zero-byte file. An extraction that reports success having done nothing
is not something to build a pipeline on, which is why the key selection happens
in Go, over the bytes.

So the output now always says how many keys the file held, and warns when there
are several and no fingerprint was named: an author otherwise cannot tell "I
passed a choice" from "I passed a set" by reading the `signed by` line.

**Still missing**: the builder does not honour a recipe's `sig:` at *build*
time. Under the division above it does not need to — the digest written beside
it is what the build checks — but a recipe pinned before v0.73.0 carries a
digest nobody verified a signature for, and nothing distinguishes the two
today.

### ⛔⛔ And then two more, which is the pattern rather than the exception {#two-more-from-real-projects}

Both were found the same way as the three above — by pinning a real tarball —
and both have the same shape: **a good signature, by the key the author named,
refused.** A verifier that refuses what `gpg --verify` accepts does not fail
loudly enough to be noticed, because its refusal looks exactly like the one it
is *for*. In both cases the author's next move was to audit the key, and in
both cases the key was fine.

**The key's expiry was judged at the wrong instant.** `sourcepin` asked whether
the signing key is valid *now*; the question is whether it was valid **when it
signed**. GNU maintainers let keys lapse routinely, and a warrant issued in
2024 by a key that was valid in 2024 does not stop being one because the key
lapsed in 2025. Three real signatures were refused where `gpg --verify` exits 0
with `Good signature` and a *note* about the expiry: `gnu.org/wget` 1.25.0,
and `x.org/libX11` 1.8.14, signed by Alan Coopersmith — which is what sent it
to be fixed rather than worked around. The clock now comes from the signature,
and a signature dated in the **future** is refused outright with an hour of
slack for skew, because that is the one claim a signature's own clock cannot be
trusted for.

⚠ The weakening is real and bounded, so it is stated rather than buried: the
creation time comes from the signature, which an attacker writes, so somebody
holding a lapsed *private* key could backdate a forgery past the expiry check.
What that buys them is nothing this check defended — the key is still theirs,
the fingerprint is still compared against the one the author published, and
**expiry has never been revocation.** A revoked key is refused at any clock.
`gpg` draws the line in the same place, and the alternative is a verifier that
degrades into "cannot check" as keys age, which is how it stops being able to
re-check the pantry at all.

**The signature did not cover the bytes being hashed.** kernel.org signs the
**uncompressed** tar, and its own `signature.html` says why:

> You will notice that the signature is made against the uncompressed version of
> the archive. This is done so there is only one signature required for .gz and
> .xz compressed versions of the release.

Every `.sign` file repeats it in the armour header — `Comment: This signature is
for the .tar version of the archive`. A recipe's `distributable.url` names the
`.tar.xz`, so the verifier was handed bytes the signature never covered.
`--sig-covers served|decompressed` says which. Measured against
`cdn.kernel.org`, same command one flag apart:

| | `--sig-covers served` | `--sig-covers decompressed` |
| --- | --- | --- |
| verdict | `openpgp: invalid signature: RSA verification failure` | **GOOD** |
| signer | — | `647F28654894E3BD457199BE38DBBDC86092693E` |

⭐ **The digest pinned is still the compressed file's**, because that is what a
build downloads: one operation over two byte streams. The `provenance` block
records which stream was checked, since the digest and the warrant no longer
describe the same bytes and neither value reveals that on its own.

⛔ It is a flag and **not** a fallback. Retrying the other stream whenever the
first fails would make *"it verified the other way"* indistinguishable from
*"somebody signed a different archive"*, and the entire value of this check is
that a refusal means something. A misspelt value is a usage error rather than a
silent return to the default, which would verify the served bytes and then
print a pin claiming it checked the other ones.

⚠ And `--sig auto` could not have found that signature in principle. It appends
to the archive's URL, and a signature is published under the name of the bytes
it **covers**: `linux-7.2.15.tar.xz.asc` 404, `.tar.xz.sig` 404, `.tar.xz.sign`
404, `linux-7.2.15.tar.sign` **200**. In this mode it strips the compression
suffix first.

### ⛔⛔ And a third cause behind the same sentence, which is why the sentence had to go {#a-refusal-names-the-cause-it-met}

*"A good signature our verifier cannot read"* now covers **three unrelated
defects** in this pantry: the clock, the bytes, and this one. A phrase that
designates three causes is a symptom, and it had been standing in for a
diagnosis — including once in a merged pull request body, where it was asserted
of the wrong one.

So the refusal stopped being one sentence. Every refused signature used to end
*"what failed is **WHO** signed them, so do not pin this until you know why"* —
wrong whenever the key is present and fine, and it sends the reader to audit a
keyring that is not the problem. The three states are now separated by reading
the signature's issuer against the keyring:

| state | what the refusal says |
| --- | --- |
| no key has that id | says so, and **names the id** it looked for — the thing you grep the keyring for |
| the key is there but cannot sign | names *that*, with the **self-signature's** date, and that `gpg` disagrees |
| the key is there and may sign | the bytes or the cryptography — and only here does `--sig-covers` mean anything |

⭐ **The third cause itself is worth knowing, because it is not a weak
algorithm.** `gnu.org/help2man` 1.49.3 is signed by a key whose self-signature
was made in **2001** and carries no key-flags subpacket at all, so nothing in
the key states that it may sign data. `openpgp/keys.go:343` skips it, the
candidate list empties, and the caller is told the issuer is unknown. Measured
against the real 3 700 423-byte GNU keyring and the real 95-byte signature:
`KeysById` **1**, `KeysByIdUsage(KeyFlagSign)` **0**, and `VerifySignature` by
hand **nil** — the signature is good. **A key older than the flag.**

⚠ And nothing was relaxed, because the spec was read before anything was
changed. Treating a flagless key as sign-capable is what `gpg` does and it
would make that signature verify — patching the one field proves it — but RFC
9580 §5.2.3.29 does not say what an absent subpacket implies, and its nearest
statement goes the other way: *"If a list is shorter than an implementation
expects, the unstated flags are considered to be zero."* So the conservative
reading stands, and the open question is now narrower and better posed: not
*"how much is a SHA-1 signature worth"* but **"does this pantry pin on a key
whose self-signature predates key flags?"**

### ⛔⛔ And two more from one recipe, `gnu.org/libidn2` {#two-more-from-libidn2}

`gnu.org/libidn2` 2.3.8 is signed by Simon Josefsson, and his key is in the GNU
keyring. `sourcepin` still could not verify the signature, for two separate
reasons. Each one is now fixed in `zpkb`.

**The key was past the point where the keyring walk stopped.** The rescue
described above (*"only that key is assembled and the rest is never touched"*)
was not quite true. The walk still parsed every entity *before* the named one,
so it stopped at the first entity it could not parse. On the GNU keyring that
happened after **402** primary keys, while `gpg` reads **614**. The signer's
key was further in. Since zpkb v0.88.0 (go-zpkg/zpkb#511) the walk reads each
packet's length from its header (RFC 9580 §4.2) and steps over the packets it
does not need. Only the named key's packets are parsed. libidn2's key was found
after 556 primary keys.

**The key was refreshed after it signed.** The previous section moved the clock
to the instant the signature was made. But `go-crypto` checks the key's own
self-signatures at that same instant, and it treats a self-signature made
*after* that instant as expired (`packet/signature.go:762-765`). A keyring
holds a key's **current** self-signatures. Maintainers refresh them routinely,
for example to extend an expiry date. After a refresh, every release signed
before it is refused. libidn2 was signed on 2025-03-08, and the key's user-ID
self-signature is dated 2026-04-17.

Since zpkb v0.89.0 (go-zpkg/zpkb#513), the clock is **the later of** the
signature's own instant and the key's newest relevant self-signature:

- the refresh's instant is capped at the present, so a self-signature dated in
  the future cannot move the clock;
- the clock is never earlier than the signature's own instant;
- with no refresh, the clock is exactly what it was before.

`sourcepin` prints both instants when they differ, so the output no longer
claims that expiry was judged at the signing instant:

```text
signed at 2025-03-08T23:10:44Z; judged at 2026-04-17T08:55:45Z, the key's newest
self-signature, because the key was refreshed after it signed (go-zpkg/zpkb#512)
```

An expiry refusal now says that the cause is expiry. Before, it got the
`--sig-covers` hint, which is about which **bytes** were signed.

⚠ One behaviour change, stated: a data signature that carries **its own**
expiry, which ended between the signing and a later refresh, is now refused.
One clock cannot serve both cases, and release signatures rarely carry an
expiry.

⚠ And the project page names the wrong keys.
[libidn's page on gnu.org](https://www.gnu.org/software/libidn/) lists
two keys for its releases. Both have expired (2014 and 2021), and neither one
signed 2.3.8. The recipe takes the signer's fingerprint from the GNU keyring and
records that limit in its `provenance` block.

### The first recipe that carries one {#the-first-recipe-that-carries-one}

`gnu.org/gzip` in `go-zpkg/recipes` is the fourth whole recipe of the
sovereign pantry and the first whose digest is vouched for. Its `provenance`
block records both limits on the warrant, because every other distribution's
documentation is silent on them:

- the key came from a file served by the **same host** as the tarball, which
  establishes continuity and not independence — a host serving different bytes
  could serve a matching keyring. It is still strictly more than a digest alone,
  since the signature is over the archive and the keyring is a published, dated,
  widely-mirrored artefact; but it is not a key obtained out of band, and saying
  so is the entire point of recording where a fingerprint came from;
- the keyring is a set, so the fingerprint had to be named.

The digest was then confirmed by a second, independent fetch-and-hash. That is
not belt-and-braces for its own sake: this builder has a recorded incident of
`curl` writing a 504 error page and `shasum` hashing it into a perfectly
plausible digest, which is why `zpkb sourcepin` exists at all.

## One unreachable host must not cost a whole run {#one-unreachable-host}

Resolving a version is one GET against the host a recipe names, retried five
times. In seed pass 1e `ftp.gnu.org` timed out from the runner's network while
`ftpmirror.gnu.org` answered, and 26 projects each spent about three minutes on
it until the job timeout. Since zpkb v0.115.0:

- **Host breaker.** Once a host has spent its retries on a transport failure
  (timeout, refused, reset), every later lookup to it in the same process fails
  at once, naming the first failure. It lives in memory for that run only and is
  never persisted. An HTTP answer such as 404 never opens it.
- **GNU mirror.** A failed `https://ftp.gnu.org/gnu/...` listing is read from
  `ftpmirror.gnu.org` instead, and a line on stderr says so. `ZPKB_GNU_MIRROR`
  names another base URL; `off` or `none` disables it.

Since zpkb v0.119.0 **source downloads** share both defences. In seed pass 1f,
24 tarball downloads each waited out the same `ftp.gnu.org` timeout (about 64
minutes) because only listings knew about the mirror. Now a failed
`https://ftp.gnu.org/gnu/...` download is read from the mirror at once and the
host's circuit opens, so the following downloads skip the timeout. Any other host
that spent its retries opens its circuit: the next download from it fails at once
with a `skipped` error instead of being retried. `ZPKB_GNU_MIRROR=off` disables
the mirror for downloads too.

A mirror changes where the bytes come from, never whether they are accepted. The
digest pin is still checked against the **original** URL and the bytes that
actually arrived, so a mirror serving other bytes is refused.

## The test environment has the build's loader path {#test-loader-path}

Since zpkb v0.119.0 the environment a package's `test:` block runs in carries the
same `LD_LIBRARY_PATH` entries as its build: the `lib` and `lib64` directories of
its runtime and test dependencies, resolved by the hash of the build made in the
same run. A dependency built minutes earlier is in no registry, which is why
perl's test failed to find `libcrypt.so.1`. A standalone `zpkb test` resolves
nothing and is unchanged. This does not help a library that no package provides
at all, such as `libpcre2-8.so.0` for grep: that one has to be in the seed.

## The trust set {#the-trust-set}

Signatures verify against a **set** of keys and a **threshold** of them, not
against one key. The set contains, by default, the project's own:

```
RWQ+rmH+fXy2iYr+gReQAOQtYWtH0A7UlxcAa2hpr+txNBwGqtpFsR6L
```

The factory signs with the matching private key (held only as a CI secret).

| variable | effect |
| --- | --- |
| `ZPKG_TRUSTED_KEYS` | **replaces** the set — `name:KEY`, whitespace separated |
| `ZPKG_EXTRA_TRUSTED_KEYS` | **adds** to it |
| `ZPKG_TRUST_THRESHOLD` | how many **distinct** trusted keys must have signed (default `1`) |

The shape is [TUF](https://theupdateframework.github.io/specification/latest/)'s
— a role's keys and a threshold, §4.3 — with its counting rule: a client *"MUST
NOT count more than one verified SIGNATURE from that KEYID towards the
THRESHOLD"* (§5.4.2). Without that rule a threshold of two is met by pushing
one signature twice, which anyone who can push can do. The spelling of the key
list is Nix's `trusted-public-keys`, because an operator who has configured a
binary cache already knows it.

## What an artefact says about itself {#what-an-artefact-says-about-itself}

Trust in a supply chain is not a property of a registry; it is what each
artefact can be made to answer about itself, to someone who has only the
artefact. Every artifact carries, as OCI referrers travelling with its digest:

| | |
| --- | --- |
| **what it is made of** | CycloneDX SBOM |
| **what built it, and from what** | in-toto SLSA provenance — `runDetails.builder.id` is the factory **with its version**, `resolvedDependencies` the closure it was built against and the source archive's SHA-256 |
| **what it is, exactly** | the `io.github.go-zpkg.spec` annotation: platform, variants, resolved closure, recipe digest — the inputs its identity hash is computed from, so a reader can **recompute** the hash in its tag rather than take it on faith |
| **who vouches for it** | one cosign/minisign signature referrer per signer, each carrying that signer's key id |

Read straight off the registry, no download:

```console
$ zpkb attest --platform linux/x86-64 lz4.org 1.10.0
lz4.org 1.10.0 linux/x86-64: 3 referrer(s)
  application/vnd.cyclonedx+json        pkg:pkgx/lz4.org@1.10.0
  …cosign.artifact.sig.v1+json          signed
  application/vnd.in-toto+json          https://github.com/go-pkgx/bk@v0.26.0
```

That last line is the builder and its version — here an old one, under the
organisation's former name, which is the registry being stale rather than the
field being absent.

### The builder is recorded, and deliberately not in the hash {#the-builder-is-not-in-the-hash}

A build's identity is `{platform, variants, resolved closure, recipe digest}`.
The **builder is not among them**, and that is the same position Nix and Spack
take about their own: putting the build tool in the hash re-addresses every
artefact in the registry on every release of it, spending the whole fleet's
build capacity on a version bump that changed nothing about any binary.

The consequence has to be stated rather than glossed: **two factories building
identical inputs produce the same identity**, so the hash cannot tell them
apart and the provenance is the only thing that can. That is why `zpks
builds` prints a **BUILT BY** column beside **SIGNED BY** — *what made this*
and *who vouches for it* are different questions, and a listing that answered
only the second would have thrown the first away.

It has two further consequences, and both are handled rather than hoped away.

**A hashed tag is never moved.** A build tool whose output differs produces
different bytes under the *same* tag, and publishing them would silently
rewrite what every existing lock, every install and every **signature** refers
to — the signature worst of all, because the old one still verifies against
the old bytes and would then sit beside content it was never made for. So the
factory refuses: before pushing, it compares the bytes it is about to publish
with the digest already at that tag and stops if they differ, printing both.
Re-publishing *identical* bytes stays silent, because that is the ordinary
idempotent case; and anything it cannot check — an unreachable registry, a tag
that does not exist yet — is never a refusal, since halting a campaign over a
network blip would be a worse fault than the one being guarded.

**A skip says when it is stale.** Because the publish-check is keyed on the
identity, a build-tool fix that changes the bytes finds its tag occupied and
is skipped — which would otherwise be silent, and permanent. It now names the
factory that made what is already there:

```
⏭  SKIP fftw.org 3.3.11-h27o3… (linux/x86-64) — already published
   ⚠ it was built by …/bk@v0.26.0, and this is …/zpkb@v0.64.0 — `force` to rebuild it
```

It does not rebuild on its own: that would spend the fleet's whole build
capacity on every release of the build tool, for a change that usually alters
no output. It turns an invisible skip into a fact somebody can act on.

## Two builders, one artifact {#two-builders-one-artifact}

Two people who build the same inputs get the **same** artifact, hash and all.
That is deliberate: an identity that varied with the builder could never be
compared, and the collision is precisely the evidence. So you do not tell two
builders apart by the artefact — you tell them apart by **who signed it**.

The registry holds one artifact and, potentially, several signature referrers
over it. A threshold of 2 means *I install nothing that a second builder did
not independently reproduce*.

```sh
export ZPKG_EXTRA_TRUSTED_KEYS='alice:RWQ…'
export ZPKG_TRUST_THRESHOLD=2
zpkm install lz4.org
```

Nix requires one signature from one trusted key; Guix likewise checks a single
authorised signature on a narinfo and compares servers out of band with
`guix challenge`. A threshold makes that comparison a **precondition of
installing** instead of an audit somebody runs afterwards.

The rebuilder's side is two commands in `zpkb`:

```
$ zpkb reproduce yours.tar.gz theirs.tar.gz    # do they agree, and how not?
$ zpkb sign -key you.sec -project fftw.org -version 3.3.11-h27o3… yours.tar.gz
```

`zpkb sign` pushes **no artifact** — re-publishing to add a signature is how you
end up with two objects where the point was that there is one — and it
**refuses when the digests differ**, printing both. That divergence is the
finding: either the recipe is not reproducible, or one of the two machines is
not what it claims.

Three rules worth stating, because each is a way the mechanism could have been
quietly useless:

- A signature from **outside** the trust set is counted and ignored, never an
  error. Anybody may sign a public artefact; if a stranger's signature
  invalidated an artifact, invalidating any artifact would cost one push.
- A **malformed** signature referrer is counted, not skipped. *Unsigned* and
  *signed, but the referrer is broken* are different facts, and the second
  names a publishing bug.
- The signer **name** you read comes from your own trust set, never from the
  registry. The referrer carries only a key id, which is checkable — and which
  is used to decide which key to *try first*, never which may succeed.

## Rotating a key, and revoking one {#rotating-and-revoking}

A key is lost, or it leaks. Both need an answer, and they are **opposite**
answers — which is why there are two lists and not one.

| | signs | counts towards the threshold | reported as |
| --- | --- | --- | --- |
| **current** | yes | yes | its name |
| **retired** | no | **yes** | its name |
| **revoked** | no | **no** | named, with the reason |

**Retiring** is changing the key you sign *with*. A signature is a statement
about bytes, made once; replacing the key says nothing about what is already
signed. So a retired key stays trusted, nothing needs re-signing, and a
rotation is an edit to two lists — the new key up, the old one down.

That matters more than it sounds: rotation is the answer to a lost or
compromised key, so a design in which rotating invalidates the registry is
one in which **nobody rotates**.

A retired key is also **not discounted**. An artifact signed by the current key
and a retired one counts as *two* — exactly right during an overlap, where
the publisher deliberately signs with both. Ranking retired keys lower would
make a threshold of 2 unmeetable precisely while rotating.

**Revoking** says somebody else may hold the key. Nothing it signed can be
told apart from a forgery, so its signatures count for nothing — *including*
on artifacts it signed legitimately before the compromise. The remedy is to
rebuild, which is expensive, which is why it is a separate and louder act.

### ⛔ Why "before the compromise" is not a thing we can check {#why-before-is-not-checkable}

The obvious fix is a `signed-at` field. It does not work, and the reason is
worth stating because it generalises: **whoever holds the key writes that
field too**, and backdates it. Self-asserted metadata is forgeable by exactly
the party it is meant to expose.

Nor can the artifact help. Every published artifact carries the same *pinned*
timestamp — that is what makes a re-publish byte-identical — so the artefact
has no time on it to read.

The standard answer is a **third party**. RFC 3161 puts it normatively: a
verifier may accept a signature made before a revocation when

> the date/time of revocation shall be later than the date/time indicated by
> the TSA

— the time comes from a Time Stamping Authority, whose key the attacker does
not hold and whose clock they cannot move. Sigstore's Rekor gives the same
guarantee a different way, as "an immutable, tamper-resistant ledger" that
auditors can confirm "remains append-only and entries are never mutated or
removed".

Whether to take on that dependency is open:
[artifact#215](https://github.com/go-zpkg/artifact/issues/215). Until it is
settled, a revoked key voids everything it signed, which is the safe reading
and the expensive one.

A revoked signature is reported **as itself**, never folded into "signed by
an untrusted key". A stranger's signature on a public artefact is noise
anybody can make; *your own revoked key* on an artifact is a fact about your
supply chain that you have to act on. Every revocation carries a reason,
because a revocation without one is a rumour.

### Where the key lives, and how to check you have the right one {#where-the-key-lives}

⛔ **Write this down before you need it.** On 2026-11-06 nobody could say
where the signing key was. Two scans of a workstation — 2,167,120 files —
found no key file, and what had been pasted into the CI secret turned out to
be the **public** half, which fails with `sign: malformed secret key` and
sends the reader hunting for a corrupted paste.

| | |
| --- | --- |
| **the secret key** | lives wherever this table says it lives. If this row is still a placeholder, that is the defect |
| **in CI, production** | `ZPKG_SIGNING_KEY`, a secret of the `packages` repository. It signs `oci://ghcr.io/go-zpkg/packages` and nothing else, and a run for that destination fails when it is empty |
| **in CI, seed key** | `ARTIFACT_SIGNING_KEY`. It signs only non-production destinations such as `oci://ghcr.io/go-zpkg/smoke`, and never a `go-zpkg` production artifact |
| **the public half** | `artifact.SigningPublicKey`, compiled into every released client |

Only the GitHub-hosted `publish` job of each `packages` workflow holds a
signing key or a token that can write to the registry. The build jobs on
self-hosted runners hold neither, and run with a read-only token. Between the
two, the staged tree is checked against the digest the build job declared, and
a missing declaration fails the run. `oci://ghcr.io/go-zpkg/smoke` is a
non-production destination, signed with the seed key.

A GitHub secret **cannot be read back**, ever. It is a write-only copy, not a
backup — so a key that exists only there is a key you will lose.

Telling the two files apart, since both open with `untrusted comment:` and
both hold one base64 line:

| | payload line |
| --- | --- |
| **public** — safe to read, cannot sign | **56** characters |
| **secret** — the one CI needs | **96** characters |

### Rotating {#rotating-the-key}

1. Generate the new keypair somewhere durable, and put the secret half in the
   password manager **first**. The CI secret is a copy, never the original.
2. Move the old entry from `SigningPublicKey` into
   `RetiredSigningPublicKeys` as `name:key`, and put the new public key in
   `SigningPublicKey`. Release `artifact`; the clients pick it up on their next
   release.
3. Set `ZPKG_SIGNING_KEY` to the new **secret** key. (`ARTIFACT_SIGNING_KEY`
   is the seed key for non-production destinations; rotate it separately, and
   only if it was the one that changed.)
4. Publish one artifact and read it back from another machine — `zpks builds
   <project>@<version>` must show it signed by the new name.

Nothing already published needs re-signing: the old key stays trusted
because it is retired, not revoked. If instead the key **leaked**, it goes in
`RevokedSigningKeys` with a reason, and everything it signed has to be
rebuilt — see above for why no date can spare you that.

### The current key, and the two retired ones {#current-key}

The key has been rotated twice, on **2026-11-06** and **2026-11-21**
(`go-zpkg/artifact` v0.91.0 made the current one the trusted
`SigningPublicKey`):

| key id | state | what it signed |
| --- | --- | --- |
| `e1c51236d062b0d0` | current (`RWThxRI20GKw0BWqZHXpqJ/Wo2nX8ntSLIrXIFwK/FKm9F/vSE6Bl+mU`) | everything from 2026-11-21 |
| `df35c3a46931d3e6` | retired, as `go-zpkg-until-2026-11-21` | 2026-11-06 to 2026-11-21 |
| `3eae61fe7d7cb689` | retired, as `go-zpkg-until-2026-11` | every artifact before 2026-11-06 |

Both retired keys are still trusted, so nothing already signed stops
verifying. A client built before 2026-11-21 does not trust the current key and
refuses what it signs: upgrade it, or add the key with

```sh
export ZPKG_EXTRA_TRUSTED_KEYS='go-zpkg:RWThxRI20GKw0BWqZHXpqJ/Wo2nX8ntSLIrXIFwK/FKm9F/vSE6Bl+mU'
```

The table is kept in the
[`go-zpkg/artifact` README](https://github.com/go-zpkg/artifact#readme), which
is the source of truth.

### The seed key {#seed-key}

`ARTIFACT_SIGNING_KEY` is the **non-production smoke and rehearsal key**. It
signs the seed registry and non-production destinations, and **clients never
trust it**: it is in no trusted-key list. Its public half:

| key id | public key |
| --- | --- |
| `AC15D0943C9EE308` | `RWSsFdCUPJ7jCHA0LJCPd23ONL4OOKV5efaYVFSbp8jwO/JvWI0oKUYf` |

A production promotion that has to verify something the seed key signed is
handed that line explicitly, as `source_trusted_keys: seed-b6:RWSsFdCUPJ7jCHA0LJCPd23ONL4OOKV5efaYVFSbp8jwO/JvWI0oKUYf`,
for that run only. It is derived from the secret by the `signing public keys`
workflow in `go-zpkg/packages` (a GitHub secret cannot be read back), which
also checks that `ZPKG_SIGNING_KEY` still equals the trusted `SigningPublicKey`.

## Verify on install {#verify-on-install}

The [`go-zpkg/artifact`](https://github.com/go-zpkg/artifact) backend that both `zpkx`
and `zpkm` import performs verification at install time:

- every signature referrer on the artifact is collected, and the distinct trusted
  keys among them are counted against the threshold;
- **`ZPKG_VERIFY`** is on by default and **fail-closed**: a package with no
  signature, or too few that verify, is **refused** rather than installed.

```sh
# refuses to install anything the trust set cannot vouch for
ZPKG_DIST=oci://ghcr.io/go-pkgx/packages ZPKG_VERIFY=1 zpkm install lz4.org
```

Every path that brings bytes onto the machine goes through that check — not
"every install": every pull, the store **cache included**. A cache hit is
re-checked against the signatures the registry advertises, because a cache is
an optimisation and never an authority.

This closes the loop end to end: the factory signs and attests at publish time, and
the consumer refuses to run anything it cannot verify.

## What unpacking an archive refuses {#what-extract-refuses}

A signature says who published the bytes, not that unpacking them is safe, and
a source tarball from an upstream host is input nobody here produced. `Extract`,
the one tar extractor of [`go-zpkg/artifact`](https://github.com/go-zpkg/artifact),
bounds what it writes. Since v0.109.5 an archive is refused when it:

| exceeds | ceiling | refusal |
| --- | --- | --- |
| the bytes of its entry bodies, written or skipped | 64 GiB (`MaxExtractBytes`) | `ErrExtractTooLarge` |
| the entries it creates, parent directories included | 4 Mi (`MaxExtractEntries`) | `ErrExtractTooManyEntries` |
| the length of an entry name or hard-link target | 4096 bytes (`MaxExtractNameBytes`) | `ErrExtractNameTooLong` |

The reason is that `archive/tar` bounds nothing: a header declares any size,
and a compressed stream of zeros makes a terabyte entry cost a few KiB on the
wire. The budget is charged before the entry writes a byte. `ExtractWithLimits`
lets a caller lower the byte and entry ceilings, never raise them. A refusal
leaves what was already written; the installer removes its staging tree, even
when an extracted directory had been given a mode that forbids removing it.

One thing is **not** bounded: the GNU long-name and PAX header chain that
`archive/tar` consumes inside a single `Next` call is invisible to `Extract`,
so a caller handing it an untrusted stream must still bound the reader itself
([go-zpkg/artifact#287](https://github.com/go-zpkg/artifact/issues/287), open).

## Known vulnerabilities, asked at the version we publish {#known-vulnerabilities-asked-at-the-version-we-publish}

Signing says *these are the bytes we built*. It says nothing about whether those
bytes are known to be vulnerable. That is a second question, and it is asked
daily, **for every platform we publish**, by a scheduled job in
[`go-zpkg/packages`](https://github.com/go-zpkg/packages/blob/main/.github/workflows/vulnscan.yml).

The whole design is in **which** question it asks. Ask OSV about each package
*as a whole* and it returns every advisory that package has ever carried —
**748 findings across 21 projects** over this pantry on 2026-10-17, nearly all
of them fixed long before anything we ship. Ask at the version the published
catalogue says we carry, and skip outright the identities a platform carries no
version of (2026-10-20):

| platform | asked at version | unanswerable by OSV | not asked (no artifact) | findings |
| --- | --- | --- | --- | --- |
| linux/x86-64 | 133 | 1089 | 451 | 0 |
| linux/aarch64 | 132 | 1104 | 437 | 0 |
| darwin/aarch64 | 137 | 1082 | 452 | 0 |
| darwin/x86-64 | 137 | 1074 | 462 | 0 |
| windows/x86-64 | 94 | 461 | 1118 | 0 |
| linux/s390x | 1 | 28 | 1644 | 0 |

Each row adds to **1673**, the identity count of the pantry — that sum is the
control that no bucket is a silent drop. *Unanswerable* means an identity OSV is
not keyed on: a repository or a CPE rather than a package in an ecosystem.

### ⛔ It asked about two of six until 2026-10-20 {#it-asked-about-two-of-six}

The platform list was **written into the workflow**, and it named `linux/x86-64`
and `darwin/aarch64` while the registry published six — `linux/aarch64` among
them, the largest here by artifact count. All four of the missing ones were
clean, so the cost was **coverage, not exposure**; but an enumeration copied
into a file freezes while the population grows.

The list is now derived. The index has always known which platforms exist — a
platform that is not published is refused with `platform not in index` — and
`zpks catalog platforms` asks it:

```sh
zpks catalog platforms          # one per line, ready for --platform
go run ./vulnsweep -pantry pantry -advisories advisories -store "$ZPKG_DIR"
```

A seventh platform is covered the day it is published, by nobody's decision.
`vulnsweep` prints a line per platform, keeps going after a red one — a sweep
that stops at the first reports one problem and hides the rest — and refuses to
sweep nothing: an empty list, a list of noise, or a list it could not obtain is
an error, never the clean zero this lane would otherwise print on the day the
registry stops answering.

⭐ **The first derived run found three real advisories**, against `vitejs.dev`,
on four platforms — two of which had never been scanned at all. We published
vite 8.2.1 and the affected range is `>= 8.2.0, < 8.2.4`. The remedy was a
rebuild at a version npm actually publishes above the fix boundary, which is
worth checking: the 8.3 line is affected too, below 8.3.3.

`-fail-on-new` is a verdict, not a report: a finding already recorded has a
decision behind it, and one that is not is a question with an answer. The job
holds `contents: read` and never writes to the advisory tree — recording a
decision stays a pull request, by a person.

### What a decision looks like, and how far it reaches {#what-a-decision-looks-like-and-how-far-it-reaches}

A decision is a dated event in `advisories/<project>/advisories.yaml`, and
`zpkb publish --advisories` attaches it to the artifact as an **OpenVEX v0.2.0**
document, signed with everything else.

```yaml
- id: MAL-2026-3020
  events:
    - timestamp: 2026-10-11T10:29:00Z
      type: detection
      detected-version: 1.22.1
    - timestamp: 2026-10-11T10:31:00Z
      type: false-positive-determination
      detected-version: 1.22.1
      justification: component_not_present
```

⛔ **`detected-version` is not paperwork.** A purl names a version, so a VEX
statement is a claim *about a version* — and the emitter will not restate the
two statuses that tell a reader to stop looking, `not_affected` and `fixed`,
about a version no event in the record names:

```
record determines not_affected for 1.22.1, artifact is 1.22.1   → not_affected + justification
record determines not_affected for 1.22.1, artifact is 2026.9.1 → under_investigation + status_notes
record names no version at all                                → under_investigation + status_notes
```

Neither the justification nor the prose travels onto a downgraded statement:
both were written about another artefact. `affected` is deliberately **not**
downgraded — restating a warning for an unexamined version over-warns, which
costs noise, while downgrading it would turn a warning into "we are looking into
it".

The **gate** and the **document** therefore read an absent version in opposite
directions, on purpose: `vulnfetch -fail-on-new` treats a record that names no
version as covering everything and stays green, because it interrupts *us*; the
emitter treats it as covering nothing, because it reassures a *stranger*, and a
stale "not affected" stops them looking. *When in doubt do not interrupt
ourselves; when in doubt do not reassure somebody else.*

### ⛔ All of the above is keyed on a DECLARED dependency {#all-of-the-above-is-keyed-on-a-declared-dependency}

Every number on this page is reached through the dependency graph. An artifact
declares `openssl.org ^3`, the sweep asks OSV about the openssl version the
catalogue says we carry, and a fix lands by rebuilding the openssl artifact. The
whole mechanism rests on one assumption nothing was checking: that a declared
dependency is the copy the artefact actually uses.

`rpm.org/rpm-sequoia` declares `openssl.org ^3` on linux and links **no
libssl at all**. A rebuild linked openssl 3.6.4 statically into the library —
4.2 MB to 12.6 MB, openssl's own version banner inside the `.so`, nothing in
`DT_NEEDED`.

A broken reference is **visible**: an unresolvable soname is something a sweep
counts and `zpkb unresolved` reports. A vendored copy is **invisible**. The
manifest still reads `openssl.org ^3`, so the scan asks about the right project
at the right version and gets a true answer about a copy the artifact does not
load. When openssl ships a fix, updating the openssl artifact does not change the
artifact that embedded it, and its own version does not move either. There is
nothing to compare.

`zpkb unlinked` asks the question backwards — which projects does an artifact
*declare* and never link?

```sh
zpkb unlinked --platform linux/x86-64 rpm.org/rpm-sequoia
zpkb unlinked --fail --platform linux/x86-64 < recipes.txt   # as a gate
```

```
rpm.org/rpm-sequoia   declares openssl.org, which ships afalg.so, capi.so,
legacy.so, libcrypto.so, libcrypto.so.3, libssl.so, libssl.so.3,
loader_attic.so, padlock.so, and links none of them
```

`--platform` matters more here than anywhere else on this page: the one
confirmed case is published for linux and not for darwin, so a host-only
command could not look at the very artifact the check was written for.

A finding is a **candidate**, and the output says so. Two different defects
leave the same trace — a vendored copy, and an edge that is simply no longer
needed — and only the second is harmless. The check reports direct edges only:
a transitive dependency is one nobody promised to link, so a package that
declares `curl.se` and links no openssl has done nothing wrong. A dependency
that ships no shared library at all is never reported, because it cannot be
linked and declaring it says something else — a program run at runtime, a data
set like `curl.se/ca-certs`, an interpreter.

### ⛔ What a finding is not, and the noise floor it has {#what-a-finding-is-not}

That last rule is a heuristic, and it has a floor worth stating before you read
a list rather than after.

**A program dependency whose artifact also ships a library is reported, and
should not be.** `gnome.org/glib` declares `python.org`, and its recipe says
why — *"several of the bins are scripts"*. Nothing links `libpython`, but
python's artifact ships one, so the silence rule does not fire. The same happens
for `gnu.org/coreutils`, whose artifact contains exactly one `.so`
(`libstdbuf.so`, an `LD_PRELOAD` helper nobody links). Read those as
**declared for a program**, not as defects.

**A platform-split dependency is a real finding, not noise.** `gnome.org/glib`
also declares `gnu.org/gettext: ^0.21` for every platform, and on Linux that is
dead weight: `libc.so.6` of glibc 2.44 exports `gettext`, `dcgettext`,
`dgettext`, `bindtextdomain`, `textdomain` and `ngettext` itself, so nothing
links `-lintl` there. GNU `libintl` is needed where libc lacks those — macOS.
Ten projects in this pantry declare gettext unsplit; every Linux consumer
installs it for functions already in libc.

**The check sees `DT_NEEDED`, never `dlopen`.** A plugin host that opens its
providers at runtime links none of them by design, and will be reported. That
is the one case where a finding can be both correct and uninteresting.

A short history is worth keeping beside the output, because it bears on how
much a clean run is worth. The first sweep of a pantry with this command
produced findings that measured the command: a soname was attributed to one
owner when two projects shipped a file of that name (fixed in `zpkb` v0.44.1),
and a real `libfolly.so.0.58.0-dev` was refused for its non-numeric version
suffix while a `libstdc++.so.6.0.33-gdb.py` had earlier been counted as a
library (v0.44.2: the name is a prefilter, the magic number decides). Both were
caught by a finding that was not merely surprising but **impossible** — C++
libraries linking no C++ runtime. Use at least v0.44.2, and treat an impossible
finding as a statement about the instrument.

## ⛔ End-of-life is not a CVE, and OSV cannot say so {#end-of-life-is-not-a-cve}

Everything above asks *what is known to be wrong with this version*. A release
line upstream has abandoned has nothing known about it **yet** — and never
will, because nobody is looking and no fix is coming. So the daily sweep
returns a clean zero for a package whose upstream stopped issuing fixes years
ago. `zpkb eol` asks the other question:

```sh
zpkb eol -product openssl 3.2.6 3.3.7 3.4.7 3.5.8 3.6.4 4.0.2
```

```text
3.2.6        end-of-life  line 3.2 ended 2025-11-23
3.3.7        end-of-life  line 3.3 ended 2026-04-09
3.4.7        end-of-life  line 3.4 ended 2026-10-22
3.5.8        supported    line 3.5 supported until 2030-04-08 (LTS)
3.6.4        expiring     line 3.6 ends 2026-11-01
4.0.2        supported    line 4.0 supported until 2027-05-14

longest-supported openssl line: 3.5 (LTS), until 2030-04-08
```

Judged on 2026-10-29, when `^3` took the newest 3.x — **3.6**, three days from
the end of its line — while 3.5 LTS ran to 2030 and was already in the
registry. Nothing in the CVE lane could say that.

A finding names its destination, because *"3.6 ends on Sunday"* is a problem
and *"3.5 is supported to 2030"* is the next step. `-fail` makes it a gate and
`-within` sets what counts as expiring.

### And then Sunday came {#and-then-sunday-came}

Those six versions are not all this registry publishes. Measured on
2026-11-01, `openssl.org` carries **72 tags across nine lines** — 1.1.1, 3.0
and 3.1 as well — of which **seven are end-of-life** and two supported:

| line | verdict |
| --- | --- |
| 1.1.1 | ended 2023-09-11 (LTS) |
| 3.0 | ended 2026-09-07 (LTS) |
| 3.1 | ended 2025-03-14 |
| 3.2 | ended 2025-11-23 |
| 3.3 | ended 2026-04-09 |
| 3.4 | ended 2026-10-22 |
| 3.6 | ended 2026-11-01 |
| **3.5** | **supported to 2030-04-08 (LTS)** |
| **4.0** | **supported to 2027-05-14** |

A gate that reports a problem on the day it arrives has still left everyone on
the abandoned line, so since zpkx v0.30.0 the **resolver** acts on the
verdict:

```console
$ zpkx --graph --platform linux/x86-64 +openssl.org@^3
openssl.org 3.5.8
```

It is a **rank, not a filter**. `=3.6.4`, `^3.6.4`, `~3.6` and every lock
still resolve to 3.6.4 — nothing supported satisfies them — and say so on
stderr:

```text
zpkx: openssl.org 3.6.4 is on end-of-life release line 3.6 and nothing
      supported satisfies "=3.6.4"; using it
```

Reproducibility outranks the preference: a lock that stopped resolving would
be a worse defect than the one this fixes. So the preference changes an answer
only where a supported candidate *also* satisfies the constraint, which is why
it can never reach across a soname boundary — `^3` and `^4` share no
satisfier.

The one answer that moves stays inside `libssl.so.3`, and its ABI cost was
measured rather than assumed: 3.6.4 exports **6499** symbols and 3.5.8
**6476**, so 23 symbols are the whole of the risk (the new KEM
`CMS_RecipientInfo_kemri_*`, the `CRYPTO_*_array` allocators, `EVP_SKEY` and
friends). Across the ten heaviest consumers — curl.se, openssh.com,
python.org, ruby-lang.org, postgresql.org, nodejs.org, php.net, erlang.org,
openldap.org, libssh2.org — **45,601 imported symbols, none of them on that
list**. A sample of ten out of ~160 runtime dependents, not a proof about all
of them.

`ZPKG_DEPRECATED` names a JSON file that **replaces** the built-in list,
`{"openssl.org": ["3.6"]}`; `{}` turns the preference off. A named file that
cannot be read or parsed is an empty list **and a warning**, never a silent
fall back to the built-in one: naming a file is a statement about what you
want, and substituting something else would hide the mistake behind behaviour
that looks like it worked.

The build side is not there yet. `zpkb` resolves build-time dependencies through
the same resolver and does not carry the list, so the factory still builds
against 3.6.4 what zpkx now runs against 3.5.8 (go-zpkg/zpkb#378). The list also
still lives in the binary rather than in the signed catalogue, where it would
be computed instead of committed (go-zpkg/artifact#179).

### The field that would have inverted the verdict {#the-field-that-lies}

endoflife.date reports, for openssl:

```json
{"name":"1.1.1","isEol":true,"eolFrom":"2023-09-11","isMaintained":true}
{"name":"3.0",  "isEol":true,"eolFrom":"2026-09-07","isMaintained":true}
```

Both lines have been out of support for a while, and both say
`isMaintained: true` — it reflects the **paid** extended support openssl sells.
A check reading that field would report 1.1.1 as healthy, and this pantry has
32 artifacts linking it. `zpkb eol` reads `isEol` and the date, never
`isMaintained`; the field is not decoded into the type at all, so no later
reader can reach for it by accident. An absent date is reported as **unknown**,
never as supported: nobody committing to a date is not the same as a date far
away.

## Metadata is not a program, and a key is not a caption {#metadata-is-not-a-program-and-a-key-is-not-a-caption}

Signatures cover the **bytes**. The strings beside them — a project's name, its
summary, the commands it provides, its versions and platforms — reach your
terminal before any of that is checked, and they are written by people who are
not you: a pantry recipe author, whoever wrote the lock you were handed,
whatever registry `ZPKG_DIST` points at.

Measured, with a crafted lock:

```console
$ zpkx --lock esc.lock.hcl true | cat -v
zpkx: no version of zlib.net satisfies "=1.3.2\x1b[2K\r…" (available: 2);
  asked for by =1.3.2^[[2K^Mzlib.net  1.9.9  ✓ verified (requested)
```

`ESC[2K` erases the line and `\r` returns the cursor, so on a terminal that line
rubs itself out and reprints as something reassuring. The same hole was in the
catalogue, where `zpks ls` printed versions straight through.

Three treatments, and which one applies depends on **what the field is** and
**who writes it**:

| field | treatment | why |
| --- | --- | --- |
| project name | the whole file is **refused** | a name becomes a URL and a path; a bad one means somebody wanted something |
| summary, provides | **cleaned and shown** | cosmetic — refusing a catalogue over one paragraph would deny service for a typo |
| version, platform **in a lock** | the whole file is **refused** | exactness is the entire point of a lock |
| version, platform **in a catalogue** | that entry is **dropped**, the file is kept, and the count is printed | these come from a pantry recipe's `versions:`, so refusing would hand any recipe author a switch that turns off `zpks ls`, `search` and every `<TAB>` for everyone |
| a tag from the registry | skipped | a registry is a configured endpoint |

A **key** can never be cleaned the way a caption is: a cleaned key would select
something other than what it says. So it is refused or dropped, never silently
repaired.

```console
$ zpks catalog
~/.zpkg/catalog/darwin-aarch64.json
1908 project(s), 956 with dependencies, 2 hour(s) old
```

If a catalogue ever carried an unreadable version, a third line would say so —
`1 version string(s) were unreadable and are not listed`. On a catalogue our own
factory published it should never appear.

The allowlist was measured before it was written: across the two catalogues
published on 2026-10-06, **2801 version strings use fifteen distinct runes** and
the longest is 19 bytes. What is accepted is deliberately wider than that, because
a guard that refuses the ordinary case is a worse bug than the one it fixes.
