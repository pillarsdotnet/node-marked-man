# `node-marked-man` — `backport` packaging

Ubuntu's **`node-marked-man` 2.1.1-2** from `stonking` (26.10), rebuilt for
`resolute` (26.04) and published to the `Forgejo` Debian registry.

It exists to unblock its sibling. The `node-marked` 18.0.6 `backport` next
door declares `Breaks: node-marked-man (<< 2.1.1-2~)`, and `resolute` ships
only 1.3.6-1, so until this package is published the two cannot be installed
together — and `node-marked-man` is a build dependency of `node-marked`
itself. That makes the pair circular on `resolute`: the sibling's build pulls
in the archive's 1.3.6-1, which its own `Breaks` then refuses.

## What this repository contains

**Only `debian/`.** The upstream source isn't committed. The build fetches it
from the `.dsc` named in `.forgejo/upstream.conf`, and `dpkg-source -x` checks
every tarball against the `.dsc`'s own SHA-256 sums.

## Changes from `stonking`

**None.** Measured 2026-12-23: `debian/` here is byte-identical to
`stonking`'s `2.1.1-2`, `diff -r` clean. The version `dch` writes at build
time is the whole of the difference, which is what a straight rebuild should
look like. `Resolute` already satisfies every build dependency in
`debian/control` except one, and that one is the sibling.

## The build dependency the archive cannot satisfy

`debian/control` asks for `node-marked (>= 18~)` in both `Build-Depends` and
`Depends`, and no Ubuntu series before `stonking` carries one that new.
`Resolute`'s archive stops at 4.2.3. So the only package that can satisfy it
is the sibling `backport` in this registry, which is why
`.forgejo/registry-upload` adds the registry as an apt source _before_
resolving build dependencies, and then checks explicitly that `apt` offers a
`node-marked` of 18 or later. Without that check `mk-build-deps` reports
nothing more useful than `Unable to install all build-dep packages`.

**So the sibling publishes first.** If both are rebuilt from scratch, run
`node-marked`'s `Registry` workflow, wait for it, then run this one.

## The version has to clear the sibling's `Breaks`

Publishing a version below `2.1.1-2~` would leave the pair exactly as broken
as before, with a green build to say otherwise, so the upload script reads
the bound out of the `node-marked` it just installed and refuses if the
version it's about to publish doesn't clear it. Reading it rather than
writing it down means a later Debian upload that raises the bound is caught
instead of assumed away.

The arithmetic is worth stating once, because `~` is easy to get backwards.
`2.1.1-2~ubuntu26.04~ppa1` is **greater** than `2.1.1-2~`, since `~` sorts
before the end of a string but not before a letter, and still **less** than
Debian's own `2.1.1-2`, so a later `stonking` supersedes this rather than
being shadowed by it. Both verified with `dpkg --compare-versions`.

## Versioning

`<upstream>~ubuntu<release>~ppaN`, for example `2.1.1-2~ubuntu26.04~ppa1`. `N`
is read back from what the registry already publishes for that series, so
rebuilding an unchanged upstream bumps the revision rather than colliding.

## Rebasing onto a newer upstream

1. Find the new `.dsc` in `stonking`'s pool, or a later series once `resolute`
   can satisfy its build dependencies.
2. Update `UPSTREAM_DSC` in `.forgejo/upstream.conf`.
3. Check `debian/` against the new source's and take the differences, if the
   two have stopped being identical.
4. Check the sibling's `Breaks` bound hasn't moved past the new version. The
   build checks this too, but finding out before the build is cheaper.
5. Push. CI rebuilds for every series in the matrix.

## What CI proves before it publishes

A smoke test installs the built `.deb` with `apt-get`, so the declared
dependencies are resolved rather than assumed, and runs `marked-man` over a
small document. Three sanity checks follow, each covering a way this package
can build, install and still be useless:

- `man` reads the generated `roff` **and the body survives it**. Emitting
  something with a `.TH` in it isn't the same as emitting a manual page.
- The `.deb` ships `/usr/share/man/man1/marked-man.1.gz` and it carries a
  `.TH`. The build generates that page by running this very tool over its own
  `README`, and a step that silently emits nothing still leaves a successful
  build. The check reads the `.deb` rather than the filesystem, because
  Ubuntu's container images configure `dpkg` to throw every manual page away
  on install.
- `marked.use(markedMan)` renders `roff` under the container's `node`. The
  sibling's build uses this as a **library**, not through `/usr/bin`, so a
  working `bin` link and a module that won't resolve would pass everything
  above and break the sibling. The check builds a two-symlink `node_modules`
  first, because Debian installs modules under `/usr/share/nodejs`, which is
  on no path `node` resolves from — `NODE_PATH` doesn't apply to modules at
  all. The packaging builds the same farm at build time from
  `debian/nodejs/extlinks`; this rebuilds it against the installed files.

## Installing

The package is `node-marked-man`.
