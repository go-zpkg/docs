---
title: "The seed: where the first compiler comes from"
weight: 75
---

# The seed: where the first compiler comes from {#the-seed}

A compiler is built by another compiler, so every toolchain rests on one that
somebody else built. [`go-zpkg/seed`](https://github.com/go-zpkg/seed) builds
ours without a prebuilt compiler: it starts from
[live-bootstrap](https://github.com/fosslinux/live-bootstrap)'s hex0 seed, a few
hundred bytes of machine code, and ends with gcc 15.2.0 and glibc 2.41 for
x86_64 and aarch64.

Everything runs on GitHub-hosted runners, from public inputs, and every image is
public and signed. No private runner, private store or go-pkgx artifact takes
part, so anyone can replay the chain.

> **Not used by the package registry yet.** The packages published today are not
> built from this seed. Publishing the seed's toolchain as packages is the next
> milestone; until then a first pass borrows another registry's artifacts, as
> described in [Supply chain]({{< relref "supply-chain.md" >}}#a-seed-pass-builds-from-another-registry-and-says-so).

## The chain {#the-chain}

live-bootstrap is pinned at commit `390b0f2633f1fbcf0da8120fae580df6ab81e178`.
Each stage starts from the published image of the stage before it, pulled by
digest with its signature verified, and compiles without network access.

| stage | what it adds |
| --- | --- |
| `pass1` to `pass3` | live-bootstrap: hex0, M2-Planet, Mes, tcc, gcc 4.0.4, 4.7.4, 10.5.0, then 15.2.0 with musl (i686) |
| `cross` | a cross gcc 15.2.0 and glibc 2.41 for x86_64 |
| `stage2` | a userland and a compiler that run on that glibc |
| `seed1` | gcc rebuilt natively, with perl, Python and the other build tools |
| `seed2`, `seed3` | the same toolchain and userland, each rebuilt inside the stage before |
| `cross-aarch64`, `stage2-aarch64` | the two cross stages again, for aarch64, from the x86_64 fixed point |
| `seed1-aarch64` | gcc rebuilt natively on an arm runner, with perl, Python and the other build tools; glibc, binutils and the base userland stay cross-built |

aarch64 is cross-built because live-bootstrap supports x86 only. Its trust
therefore rests on the x86_64 chain.

## What has been checked {#what-has-been-checked}

**The x86_64 toolchain reproduces itself.** `seed3`, built inside `seed2`, is the
same image as `seed2`, down to the digest. That is the fixed point: rebuilding
the toolchain with itself changes nothing.

**The aarch64 images were rebuilt and match.** On 2026-12-26 each of the three
was rebuilt by a separate job that holds no signing key, and every entry and the
layer matched the published image.

The images are tags of `ghcr.io/go-zpkg/seed0`, prefixed with
`lb-390b0f2633f1fbcf0da8120fae580df6ab81e178`. These are the stages after the
live-bootstrap passes:

| tag suffix | image digest |
| --- | --- |
| `-cross` | `sha256:805ebba7d0a6b1dec0fee254389e3965e6b1de883cf59153202c30e9b655dc89` |
| `-stage2` | `sha256:ac47eccdd8e9961217c1dbff0a34608a7bc3f7fe55f952116e142353873c7da3` |
| `-seed1` | `sha256:75dffb5f52c1dd745eebe4bc649d2ac0cdf27948e3f8d5eb05e81cb9e1744078` |
| `-seed2`, `-seed3` | `sha256:5a975a68edbe8e597dfbb77ff043b357bc6d45ccb91b2fcad3832c6bb3b8bbf3` |
| `-cross-aarch64` | `sha256:02bcf144c7d774890190ef6e5f558962e05696b25bf2b7ead35db83993e20c0c` |
| `-stage2-aarch64` | `sha256:193cb03b4e5b5c2dd52bc61347c12fc6c93c68045d43797ecc4d4d07d7d6e3c3` |
| `-seed1-aarch64` | `sha256:1a6b6e7c3b5d598459984150a8d620ba3e73d542c02d6464796f0c0c6570fc73` |

## What these checks do not prove {#what-these-checks-do-not-prove}

- The machine around the build is trusted, not built from the seed: the runner
  image and its Linux kernel, `bubblewrap`, the Python that starts
  live-bootstrap, and `seedtool`, our Go program that fetches, verifies and
  publishes the trees, compiled with a prebuilt Go.
- Of the three live-bootstrap passes, only `pass1` has been rebuilt on a second
  machine and compared. `pass2` and `pass3` have not.
- aarch64 has no fixed point yet: its toolchain has not been rebuilt with itself.
  What was checked is that repeating the same build gives the same bytes.
- The aarch64 rebuilds ran on the same kind of hosted runner as the builds. They
  do not rule out something that every such runner shares.
- The provenance is self-attested: it is signed with the project's key, and no
  third party vouches for the builder. Trust rests on that key and on replaying
  the chain.
- A fixed point shows that the toolchain is stable, not that its sources are
  harmless.

## Replay it {#replay-it}

You need a Linux x86-64 machine with `bubblewrap` and Go. The
[replay instructions](https://github.com/go-zpkg/seed#replay-it-yourself) cover
fetching and checking every live-bootstrap source, running its passes offline,
and comparing the result with the published image entry by entry
(`seedtool verify-repro`). The later stages are scripts in the repository's
`seed1/` directory, run by its workflows; there is no step-by-step guide for
replaying them by hand yet. The sources are published too, as `ghcr.io/go-zpkg/seed0-sources` and
`ghcr.io/go-zpkg/seed1-sources`.

The reasons behind each step, and the measurements, are in
[DESIGN.md](https://github.com/go-zpkg/seed/blob/main/DESIGN.md).
