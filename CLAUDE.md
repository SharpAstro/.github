# CLAUDE.md — the SharpAstro org root

This file lives in `github.com/SharpAstro/.github`, cloned as `.github/` inside the
org root, and is imported by the org root's one-line `CLAUDE.md`. It is here so it is
version-controlled and reviewable rather than sitting untracked on one machine —
edit it here. Every path below is relative to the **org root**, one level up.

## The org root is not a repository

It is an **org root**: 23 sibling clones of `github.com/SharpAstro` — 22 code repos
plus this `.github` repo, which carries the org profile README (`profile/README.md`),
this file, and the pattern doc below. `git` commands run at the root itself fail —
`cd` into a repo first. Commit identity comes from `~/.gitconfig`, which maps the org
root path to `sebastian.godelet@outlook.com` via an `includeIf gitdir:` rule.

Most repos carry their own `CLAUDE.md` covering architecture, namespaces and
repo-specific commands — **read it first and defer to it.** (Absent in `AppShell`,
`FITS.Lib`, `Lzip.Lib`, `PlayerOne.SDK`, `QHYCCD.SDK`, `SER.Lib`, `SVBony.SDK`, `ToupTek.SDK`,
`cache-apt-pkgs-action`, `openphd2-multiscope`, `sharpastro.github.io`, `skyfi-forwarder`,
`sofa-c-mirror`.)

## Build & test

Repos target `net10.0` (several also `netstandard2.0`) and CI pins `setup-dotnet` to
`10.0.x`. Eight repos carry a `global.json`: `DIR.Lib`, `Firebase`, `Serial.Lib` and `USB.Lib` only to select
the Microsoft.Testing.Platform test runner; `FC.SDK`, `openphd2-multiscope`, `skyfi-forwarder` and `tianwen` set
an SDK floor of `10.0.403` (`rollForward: latestFeature`): tianwen's CodeAnalysis 5.9.0 pin needs 10.0.400+, and
10.0.403 carries the CVE-2026-111497 (Brotli) runtime fix. The solution sits at the repo root or under `src/`,
as `.sln` or `.slnx` — both are in use.

```bash
dotnet build                                                  # from the repo root
dotnet test src/<Name>.Tests
dotnet test src/<Name>.Tests --filter "FullyQualifiedName~TestMethodName"
```

Tests are **xunit.v3** throughout; `FITS.Lib` is the sole NUnit holdout. `QHYCCD.SDK`,
`canon-edsdk` and `zwo-sdk-nuget` publish packages but have no test step.

## Local builds do not use the pinned packages

The one cross-repo fact that changes how any build behaves here. Eleven repos (`Console.Lib`, `DIR.Lib`, `FC.SDK`,
`Fonts.Lib`, `LALR.CC`, `openphd2-multiscope`, `pilot`, `SdlVulkan.Renderer`, `skyfi-forwarder`,
`WebGl.Renderer`, `tianwen`) carry `UseLocal*` properties that **self-enable** via
`Exists()` when the sibling clone is present — so a local build compiles against
sibling *source* and the `PackageReference` version is never exercised.

- Editing a sibling changes downstream builds with no version bump anywhere. When a
  change spans repos, build the consumer too before assuming it is done.
- To reproduce what CI actually restores: `dotnet build -c Release -p:UseLocalDirLib=false`
  (substitute the relevant switch).
- **`-c Release` is not optional, and omitting it produces a failure that looks like a
  broken package.** A published package is built Release, so every `#if DEBUG` type in it
  is *absent*. A **Debug** consumer of one — the debug-inspector layer is the case here,
  `DIR.Lib.Diagnostics` and its Console.Lib / SdlVulkan.Renderer / tianwen counterparts —
  then fails to compile with `CS0234: the namespace 'Diagnostics' does not exist in
  'DIR.Lib'`. Nothing about that message says "wrong configuration", and against the
  sibling *source* it compiles, so the natural reading is that the package is broken or
  the publish dropped files. It is neither: CI builds Release and the package is fine.

## Versioning

`<VersionMajorMinor>` in `Directory.Build.props` (sometimes under `src/`) is the only
place `MAJOR.MINOR` is written; CI reads it back and appends the run number. A release
bump is that one line — `1.0 → 1.1` additive, `1.x → 2.x` breaking. Everything else
(`VersionPrefix`, `AssemblyVersion`, the workflow) derives from it and must not be
hand-edited. `Lzip.Lib` is the reference implementation.

## Package ids are `SharpAstro.*`; repo names are not

Every package this org publishes moved under the `SharpAstro.` prefix (#20): `DIR.Lib` is the repo, `SharpAstro.DIR`
the package; likewise `SharpAstro.Console`, `SharpAstro.SdlVulkan`, `SharpAstro.WebGl`, `SharpAstro.Canon.SDK` (FC.SDK)
and the rest. Assemblies and namespaces kept their names. A pin, a `PackageReference` or a nuget.org lookup uses the
new id; the old ids are deprecated. The table of old and new ids is in `.github/docs/dotnet-ci-pattern.md`.

## The framework has consumers outside this org

DIR.Lib, SdlVulkan.Renderer, Console.Lib, AppShell, LAN.Lib, WebGl.Renderer, Fonts.Lib,
SharpAstro.Png and SharpAstro.Raster are built on by apps in `sebgod/` as well as tianwen, pilot, FC.SDK and
LALR.CC, and the `sebgod/` root's library folders are junctions to the clones here, so a library edit
reaches all of them at once. `.github/docs/framework-consumers.md` lists them and says where
cross-repo work is tracked (issues in this repo labelled `framework`). **Read it before changing a
library's API**, and build the affected consumers before calling the change done.

## UI changes

`.github/docs/ui-changes.md`, beside this file, is the checklist for any change a person sees: a pixel GUI, a
terminal UI or a web page. `.github/docs/design-language.md` says what the controls are, where the accent goes and
that light and dark are designed together. In short:
- **Look at a capture** at real sizes before calling it done; a test that a property is set is not a look.
- **Check contrast** against the colour the element is actually drawn on.
- **Never cut text silently**: wrap it, or ellipsis plus the whole text on hover.
- **One height and one middle** for the controls on a row.
- **One source** for every value, colour and component.
- **The right control** for the job.
- **No clutter**, and **nothing moving under the pointer**.

Read it before changing a view, and put before and after captures in the PR.

## iOS apps on a device

`.github/docs/ios-device.md` is how an app's iOS build gets onto an iPad from the Windows desktop (AltStore with a free
Apple ID, no developer membership) and how its log and crash reports come back (`python -m pymobiledevice3`). Read it
before installing, debugging on a device, or setting up the next iOS app (TianWen): the Windows setup has several
traps, a sleeping iPad looks like a broken one, and after a missed 7-day refresh the apps must not be deleted.

## Fuller pattern write-up

`.github/docs/dotnet-ci-pattern.md` — in this repo, beside this file — holds the rest:
the CI workflow skeleton, trusted publishing (the nuget.org policy a publishing repo needs), the per-repo
conformance checklist, the `UseLocal*` switch list and its two `..\..\..` depth
conventions, which projects actually propagate a dependency, the known
package-id collisions (`FreeTypeSharp.UWP`), the `SharpAstro.` package ids with the old id of each, orphaned-CPM-entry
examples, and the default-branch drift (`master` for `Codecs`, `FITS.Lib`, `LALR.CC`;
`LALR.CC` publishes on a `v*` tag, not on push).

Read it before: adding or re-scaffolding a repo's CI, bumping a dependency pin,
publishing, judging whether a version looks wrong, or adding a step that signs, strips or
patches a build output (outputs are hard links into the NuGet cache and the source tree).

The `repos` skill (`/repos`) reports across all sibling repos at once — git/dirty/sync
state and build-pattern conformance, pin currency vs published and about-to-be-published
versions, pending work in dependency order, and open PRs with check status. It is a
user-level skill (`~/.claude/skills/repos/`), not part of this repo, because it serves
several org roots; this repo only supplies the SharpAstro pattern doc it reads. Prefer
it over hand-rolling a sweep; use its `worklist.sh` for release order rather than
inferring one from package names.

## A repeating failure is an alarm

The owner's rule (2026-11-07), for every session in this org, controller and workers alike.

- **The second time a failure repeats, stop and find its cause that hour.** A green PR dropped from the merge queue
  again, a leg rechecking for hours, the same test failing on another branch, the machine slow again: measure it
  (step timings, the same tests on both OSes, a trace) and fix it or file it with the numbers.
- **A flake is a bug we have not fixed.** Never call a failure flaky, rerun it until green, or report a green rerun as
  fixed. Read the message, group failures by cause, and file each cause.
- **Fix the slow thing; do not hide it.** Asking for a longer timeout, a higher time bound or more retries is wrong,
  and so is sharding or parallelising work that is slow for a reason nobody has found: both spread the waste instead of
  removing it. A 26-minute CI job behind a 20-minute queue timeout is a bug to find (pilot #813: Windows ran the same
  tests 11x slower than Linux, 50 to 190x in the classes that drive real git), not a timeout to raise or a job to
  split. Measure where the time goes and remove the cause; split work only once it is as fast as it should be and the
  measurement shows the whole is still too long.
- **One fix per problem.** Once a flight or another session owns a fix, steer that one (its brief, a go-around); do not
  write a second fix beside it.
