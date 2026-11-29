---
title: "The build prefix and DESTDIR"
weight: 85
---

# The build prefix and DESTDIR {#build-prefix}

Since **zpkb v0.128.0** a recipe is configured at the prefix it will run from, and
installed into a staging tree that is renamed onto that prefix when the build ends
([GNU Coding Standards §7.2.4](https://www.gnu.org/prep/standards/html_node/DESTDIR.html)).

What a recipe author needs to know:

1. **`{{prefix}}` is the final prefix.** `./configure --prefix={{prefix}}` compiles
   the right paths into the binaries. It no longer ends in `+builddir`.
2. **`make install` must honour `DESTDIR`.** The build exports `DESTDIR`, and the
   files it receives land in a stage that is renamed onto the final prefix
   atomically. A recipe that ignores `DESTDIR` (`go build -o {{prefix}}/bin/x`,
   `pip --prefix`) writes the final prefix directly and is accepted as an in-place
   install. A build that installs **nothing at all** is refused (since
   **v0.129.1**; v0.129.0 lost the guard): with no prior prefix it fails with
   `stage install: the build installed nothing under <prefix> (does the install step
   honour DESTDIR?)`. An empty stage over a prefix that already exists is read as an
   in-place install and the live prefix is left untouched.
3. **A post-install step sees the installed files through `{{prefix}}`** (since
   **v0.129.0**). While the build runs, the not-yet-existing final prefix is a symlink
   to the stage, so `sed -i {{prefix}}/lib/pkgconfig/*.pc` or `fix-shebangs.ts
   {{prefix}}/bin/x` after `make install` act on the staged files. The link is
   removed before the atomic rename. A rebuild whose prefix already exists gets no
   link. `fix-shebangs.ts` exits non-zero on a path that does not exist.
4. **The `+builddir` refusal remains.** The fix-up step refuses any binary that still
   carries the staging path, because rewriting a binary corrupts it. It now fires only
   when a recipe really baked `DESTDIR` into the build.
