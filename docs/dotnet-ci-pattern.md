# The SharpAstro .NET library pattern

Every publishable .NET repo in the `sharpastro` org is built the same way. The
canonical, most-evolved implementation is **`Lzip.Lib`** — read its
`.github/workflows/dotnet.yml` and `Directory.Build.props` when adding a repo or
bringing an old one up to standard.

## Version flows one way

This is the load-bearing convention; the dependency-currency check in `deps.sh`
only works because of it.

1. The repo declares `MAJOR.MINOR` **once**, in the root `Directory.Build.props`:

   ```xml
   <VersionMajorMinor>1.1</VersionMajorMinor>
   <VersionPrefix Condition="'$(VersionPrefix)' == ''">$(VersionMajorMinor).0</VersionPrefix>
   ```

2. CI **reads it back** rather than restating it, and appends the run number as
   the patch component:

   ```yaml
   MM="$(dotnet msbuild Directory.Build.props -getProperty:VersionMajorMinor -nologo)"
   case "$MM" in [0-9]*.[0-9]*) ;; *) echo "::error::..."; exit 1 ;; esac
   echo "VERSION_PREFIX=${MM}.${{ github.run_number }}" >> "$GITHUB_ENV"
   ```

   Published version is `MAJOR.MINOR.<run_number><run_attempt>+<sha>`. Because
   stdout is *captured* here, `DOTNET_NOLOGO: 1` is required at workflow level and
   the shape check must stay — without it a renamed property silently publishes
   everything as `.<run>`.

3. Consumers pin `MAJOR.MINOR.*` and float the patch:

   ```xml
   <PackageVersion Include="SharpAstro.DIR" Version="12.0.*" />
   ```

So a consumer picks up every new producer build for free, but **only within the
minor it pinned**. A producer minor bump therefore has a second half: every consumer
has to bump its pin, or it stays on the old minor indefinitely.

That second half is normally just *not done yet* — the producer bump lands, the
minor gets published, and the consumer pins follow. `deps.sh` calls it
`minor-pending` and `worklist.sh` lists it in dependency order precisely so the
remaining pushes are visible rather than forgotten. It is not a defect on its own.

A pin a full **major** behind is a different thing and worth flagging: nothing on
the producer's current line can resolve, so it is a decision that has quietly
outlived whoever made it.

Release bumps: `MAJOR.MINOR` in `Directory.Build.props`, one line. `1.0 -> 1.1`
for additive features, `1.x -> 2.x` for breaking API changes.

## Workflow skeleton

`.github/workflows/dotnet.yml`, two jobs:

- **build** — `ubuntu-latest`; checkout, `setup-dotnet` (`10.0.x`), resolve version
  prefix, `dotnet restore`, `dotnet build -c Release --no-restore -p:Version=... -p:FileVersion=... -p:ContinuousIntegrationBuild=true`,
  `dotnet test`, upload `**/*.nupkg` as the `nuget-packages` artifact (5-day retention).
- **publish-nuget** — `needs: build`, gated `if: github.ref == 'refs/heads/main' && github.event_name == 'push'`;
  `permissions: id-token: write, contents: read`; downloads the artifact, logs in with `NuGet/login@v1`
  (`id: login`, `user: ${{ vars.NUGET_USER }}`), then runs
  `dotnet nuget push **/*.nupkg -s nuget.org -k "$NUGET_API_KEY" --skip-duplicate` with
  `NUGET_API_KEY: ${{ steps.login.outputs.NUGET_API_KEY }}` in that step's `env`. Lzip.Lib's
  `dotnet.yml` is the reference.

### Publishing through trusted publishing

The org holds no NuGet key (SharpAstro/.github#22; the org secret `NUGET_API_KEY` was deleted on
2026-12-13). The login step swaps the run's OIDC token for a key that lives one hour, and nuget.org
hands one out only when a **trusted publishing policy** matches the run. So a repo that starts
publishing needs, before its first publish:

- **A policy of its own** at <https://www.nuget.org/account/trustedpublishing>: owner `SharpAstro`,
  repository owner `SharpAstro`, the repository, workflow file `dotnet.yml`, no environment, package
  pattern `*`, scope "new packages and new versions". nuget.org requires the token's `repository`
  claim to equal the policy's, so there is no org-wide policy, and the token's `job_workflow_ref` must
  be the repo's own workflow file, so the login cannot move into a reusable workflow kept in this repo.
  Create it while signed in as the account `NUGET_USER` names. A console script that creates them in
  bulk: <https://gist.github.com/sebgod/d342ede5cca4b1496b2974c301734a7e>.
- **Nothing on GitHub.** The org variable `NUGET_USER` (every repo sees it) is the nuget.org account
  that created the policies, `sebgod`, not the `SharpAstro` organization: nuget.org looks a policy up
  by its creator.

Without a matching policy the job fails at the login step, and its message names the claim that did
not match. Log in right before the push: the key lasts an hour, and one OIDC token buys one key. A
policy with no environment accepts any run of `dotnet.yml`, a same-repo pull request's included (a
fork's gets no OIDC token); that is what the `publish-preview` jobs rely on. nuget.org accepts the
`pull_request` event: LAN.Lib#21 published `SharpAstro.LAN` `3.2.531-pr21` that way on 2026-12-23.

Publishing is artifact-mediated on purpose: packages are built once and pushed
unchanged, so what is tested is exactly what ships.

**A release job downloads by name or `pattern:`, never the whole run.** `download-artifact`
with no `name` or `pattern` fetches every artifact the run produced, and `merge-multiple`
flattens them into one directory, so `gh release create ... dist/*` attaches whatever a job
added later. openphd2-multiscope's release broke exactly that way (2026-11-05) once its
e2e job uploaded logs: an empty `xvfb.out` failed the asset upload with `HTTP 400: Bad
Content-Length`, after the version number was spent.

**A release need not wait for its Mac build.** GitHub does not always have a Mac free, and
cancels a job that got none within 15 minutes ("The job was not acquired by Runner of type
hosted even after multiple attempts"). On 2026-12-28 that was 6 of the 18 Mac jobs of
skyfi-forwarder and openphd2-multiscope, and 6 others waited 5 to 7 minutes. A release job that
`needs:` the whole matrix then holds up the archives for Windows and Linux too. The `dotnet.yml`
of skyfi-forwarder and openphd2-multiscope builds macOS in a job of its own (`publish-mac`, the
same steps through a YAML anchor), releases the others at once, and `release-mac` uploads the
macOS archive when it is there. "Re-run failed jobs" builds only that one, and finds the release
by the output of the `release` job, which a re-run keeps: skyfi-forwarder v2.0.13 went that way.
The release's `pattern:` must leave the macOS archive out, since it can be there first. A PR's
check on the Mac fails the same way, and needs the same re-run before the PR can merge. If pilot
had passed it by then and it is no flight's PR, pilot noted the failed check and leaves it alone:
put the label `pilot: recheck` on it (openphd2-multiscope #3). The node that reviewed it sees that
at its next read, by default up to 15 minutes later, or at once with
`pilot prs --refresh --node <node>`. With two Mac rows, as in Console.Lib's `mdcat-release.yml`, let
`release-mac` run with `if: ${{ !cancelled() && needs.release.result == 'success' }}`: without that,
one row that got no machine also keeps the other's archive out of the release. Build osx-x64 on
`macos-latest`, too. GitHub has retired `macos-13`, and a job that asks for it waits for 24 hours and
is cancelled: that is why the tag mdcat-v3.1.0 never became a release. Still waiting for its Mac
build: FC.SDK. tianwen waits on purpose, so that a release always carries its Mac installers.

### Testing against a real outside program

openphd2-multiscope's `e2e` job runs its proxy against a real PHD2 and gates publishing on it
(`tests/e2e/run.sh`). What it took, for the next repo that wants the same (tianwen's PHD2
driver, say):

- **Install from the vendor's Linux package** (PHD2: `ppa:pch/phd2`, plus `ppa:mutlaqja/ppa`
  for the `libindi1` it links).
- **Use a container when the runner's Ubuntu is too old for the packages.** The INDI PPA
  builds only for 26.04 now, so the job runs in `container: ubuntu:26.04` on `ubuntu-latest`,
  installing `software-properties-common`, `libicu-dev`, `git` and `python3` itself before
  `setup-dotnet`, and `clang` and `zlib1g-dev` to link the native program.
- **Run the native program, not the build.** What trimming left out by mistake is missed only
  when that runs, and nothing else in CI started one.
- **A desktop program runs on `Xvfb`**, with its settings written beforehand so it starts
  into its main window instead of a first-run wizard nobody can click.
- **Upload the program's logs and a screenshot of the virtual screen with `if: always()`**,
  so a dialog it stopped on can be seen. Name that artifact so the release job's `pattern:`
  excludes it (above).
- **Judge by events, not a state snapshot.** A simulator wanders (PHD2's lost its star and
  briefly reported `LostLock` while still guiding), so a check that reads one state at one
  moment is flaky; checking that the event that would mean failure never came is not. Then look
  in the program's own log for why it wanders: the star was lost to hot pixels, noise and being
  barely wide enough to count, and the settings in `tests/e2e/phd2-simulator.cfg` ended that.
- **Test with the client that people use, not only with your own.** openphd2-multiscope did not
  work with N.I.N.A., the first program its README names: the checks had only a client of their own.
  N.I.N.A. itself runs on Windows only, but the 34 files of its PHD2 client build on Linux with 200
  lines of stubs. `tests/e2e/nina/build.sh` fetches them at a given commit, for the release and for a
  nightly, so the repo holds no copy of them.
- **Run several such checks side by side**, each with a virtual screen, a home folder and ports of
  its own (`tests/e2e/run.sh`). Three of them take two minutes.
- **Read apt's lists again when a package is missing.** Ubuntu's servers do not all have an update at
  the same time: one listed a package that it answered with 404, an hour after that came out.

## Local sibling checkouts override packages

Eleven repos (`Console.Lib`, `DIR.Lib`, `FC.SDK`, `Fonts.Lib`, `LALR.CC`, `openphd2-multiscope`, `pilot`,
`SdlVulkan.Renderer`, `skyfi-forwarder`, `WebGl.Renderer`, `tianwen`) carry `UseLocal*` switches that self-enable
when a sibling clone is present:

```xml
<UseLocalLalrCc Condition="'$(UseLocalLalrCc)' == '' AND Exists('..\..\..\LALR.CC\LALR.CC\LALR.CC.csproj')">true</UseLocalLalrCc>
```

This makes the org-root layout load-bearing for builds, not just for git identity
— and it is why stale pins hide. With the sibling cloned you build against its
*source*, so a `3.1.*` pin that is four minors behind never shows up locally. It
only bites in CI and for outside consumers restoring from nuget.org. Treat
`local-src` in the `deps.sh` output as "this edge is untested locally", and set
`-c Release -p:UseLocalLalrCc=false` to reproduce what CI actually restores.

**Both halves of that command matter.** Dropping the switch tests nothing; dropping
`-c Release` tests the wrong thing, in a way that reads as a broken package. A published
package is built Release, so its `#if DEBUG` types are not in it — the debug-inspector
layer (`DIR.Lib.Diagnostics.DebugInspectorCore` and the `ConsoleDebugInspector` /
`DebugInspector` classes that consume it) is entirely gated that way. A **Debug** consumer
restoring that package therefore fails on `CS0234: the namespace 'Diagnostics' does not
exist in the namespace 'DIR.Lib'`, while the identical source builds fine against the
sibling. The message names a namespace, not a configuration, so the obvious conclusions —
the publish dropped files, the pin resolved something old — are both wrong. Same command,
`-c Release`, and it compiles.

Switches in use: `UseLocalAppShell`, `UseLocalConsoleLib`, `UseLocalDirLib`, `UseLocalFontsLib`,
`UseLocalLalrCc`, `UseLocalSerialLib` (skyfi-forwarder), `UseLocalShapingLib`, `UseLocalSharpAstroCodecs`,
`UseLocalSharpAstroPng`, `UseLocalSharpAstroRaster`, `UseLocalSharpAstroSvg`, `UseLocalSharpAstroVector`,
`UseLocalTianWen` (openphd2-multiscope) and `UseLocalUsbLib` (FC.SDK). The Codecs switches (Png, Raster, Svg, Vector) reach
`..\..\..\Codecs\src\<package>\<package>.csproj`, the usual `<repo>/src/<proj>/` depth.

tianwen, pilot and FC.SDK use one switch instead, `UseLocalSiblings` (in `src/Directory.Build.props`), for every
sibling. The one exception is USB.Lib in FC.SDK, which has its own switch, `UseLocalUsbLib`.
`-p:UseLocalSiblings=false` is their override for reproducing CI, and in FC.SDK it turns `UseLocalUsbLib` off too.

**Two path depths, easy to mix up.** A project at `<repo>/src/<proj>/` has
`..\..\..` = the org root, so it reaches a sibling as `..\..\..\DIR.Lib\src\...`. A
project one level shallower at `<repo>/<proj>/` — `LALR.CC/Tui` is the case in the
org — has `..\..\..` = `~/source/repos`, so it must name the org directory too:
`..\..\..\sharpastro\DIR.Lib\src\...`. Copying the wrong prefix produces a switch
whose `Exists()` never fires; it then fails silently by falling back to the package,
which is the failure mode hardest to notice because the build still succeeds.

## Package ids carry the `SharpAstro.` prefix

Every package this org publishes is `SharpAstro.<name>` (#20, 2026-12-13), so the `SharpAstro.*` prefix can be
reserved on nuget.org and a reader can tell an org package from a stranger's. **Repo names did not change**, and
neither did assemblies, csproj files or namespaces: a consumer edits package references and no code. The rule:

- Drop `.Lib` and `.Renderer`: `DIR.Lib` is `SharpAstro.DIR`, `SdlVulkan.Renderer` is `SharpAstro.SdlVulkan`.
- A wrapper of a vendor's SDK keeps `.SDK`: `SharpAstro.ZWOptical.SDK`. FC.SDK, which is pure managed code, is
  `SharpAstro.Canon.SDK`, named for what it drives.
- Acronyms stay upper case (`DIR`, `FITS`, `LAN`, `DAL`, `SDK`).
- A suffix follows its parent: `SharpAstro.DIR.Debug`, `SharpAstro.SdlVulkan.Inspector.Client`.
- Each move is a major release, except PlayerOne.SDK and SVBony.SDK, whose versions track the vendor's SDK.

| Repo | Old id | New id | First under the new id |
| --- | --- | --- | --- |
| Lzip.Lib | `Lzip.Lib` | `SharpAstro.Lzip` | 2.0.201 |
| SER.Lib | `SER.Lib` | `SharpAstro.Ser` | 2.0.281 |
| Serial.Lib | `Serial.Lib` | `SharpAstro.Serial` | 2.0.161 |
| LAN.Lib | `LAN.Lib` | `SharpAstro.LAN` | 3.0.361 |
| Node.Lib | `Node.Lib`, `Node.Lib.Hosting` | `SharpAstro.Node`, `SharpAstro.Node.Hosting` | 2.0.431 |
| FITS.Lib | `FITS.Lib` | `SharpAstro.FITS` | 7.0.651 |
| TianWen.DAL | `TianWen.DAL` | `SharpAstro.TianWen.DAL` | 5.0.571 |
| ZWOptical.SDK | `ZWOptical.SDK` | `SharpAstro.ZWOptical.SDK` | 7.0.1071 |
| QHYCCD.SDK | `QHYCCD.SDK` | `SharpAstro.QHYCCD.SDK` | 3.0.451 |
| ToupTek.SDK | `ToupTek.SDK` | `SharpAstro.ToupTek.SDK` | 2.0.361 |
| PlayerOne.SDK | `PlayerOne.SDK` | `SharpAstro.PlayerOne.SDK` | 3.15.281 |
| SVBony.SDK | `SVBony.SDK` | `SharpAstro.SVBony.SDK` | 1.17.161 |
| DIR.Lib | `DIR.Lib` and `.Debug`, `.Html`, `.IconBaker`, `.Shaping`, `.Testing` | `SharpAstro.DIR` and the same | 12.0.14821 |
| Console.Lib | `Console.Lib` and `.Debug`, `.Inspector`; `mdcat` | `SharpAstro.Console` and the same; `SharpAstro.Mdcat` | 6.0.3641 |
| SdlVulkan.Renderer | `SdlVulkan.Renderer` and `.Debug`, `.Inspector`, `.Inspector.Client`, `.WebView`, `.WebView.Native` | `SharpAstro.SdlVulkan` and the same | 8.0.6651 |
| WebGl.Renderer | `WebGl.Renderer` | `SharpAstro.WebGl` | 2.0.781 (2.1.801 serves its JS at `_content/SharpAstro.WebGl/`) |
| FC.SDK | `FC.SDK`, `FC.SDK.Raw` | `SharpAstro.Canon.SDK`, `SharpAstro.Canon.SDK.Raw` | 5.0.1701 |
| canon-edsdk | `Canon.EDSDK` | `SharpAstro.Canon.EDSDK` | not published |
| tianwen | `TianWen.Lib`, `TianWen.Devices.Native` | `SharpAstro.TianWen`, `SharpAstro.TianWen.Devices.Native` | still to come |

What a move touches, learned on the way:

- **A consumer moves a whole family in one commit.** A graph holding an old id beside a package that depends on the
  new one restores the same assembly twice (CS0433), which is also why each move is a major release.
- **Anything that names the id moves with it:** a buildTransitive targets file packed as `$(PackageId).targets`, a
  Razor library's static web assets (`_content/$(PackageId)/` by default), tests and tools that glob a `.nupkg`
  name, nuget.config source mappings, and scripts that find a package in the NuGet cache by its lower-case folder
  (tianwen's `tools/lzip-util.ps1` looked in `lzip.lib`).
- **tianwen's and pilot's `SiblingReference` default the repo and project from the id**, so a renamed id states them:
  `<SiblingReference Include="SharpAstro.DIR" Repo="DIR.Lib" Project="DIR.Lib\src\DIR.Lib\DIR.Lib.csproj" />`.
  `SiblingDebugTwinIds` lists the new plain ids; the twins are `%(Identity).Debug`.
- **Trusted publishing creates a new id with no policy change** (each policy covers every package).
- **The old ids are deprecated on nuget.org, not deleted**, with the new id as the alternate. The deprecation API is
  off for this account, so it goes through the web form or a console script on nuget.org.
- **Left on old ids on purpose:** LALR.CC's `Tui` (never published) and sebgod/filetreewalker use only old ids, so
  nothing mixes; moving either is an upgrade across many minors, not a rename.

## Known package-id collisions

Package ids are a global namespace, so two local project names collide with other
publishers on nuget.org. `deps.sh` labels these `foreign-id` by checking the
nuspec `<repository url>`; do not report them as version drift:

- `Canon.EDSDK` (repo `canon-edsdk`) — nuget.org's is authored by **Canon**. Resolved by the prefix: the repo's
  package is `SharpAstro.Canon.EDSDK`.
- `FreeTypeSharp.UWP` (repo `FreeTypeBindings`) — belongs to **ryancheung**, the
  upstream project this repo forked. The fork was archived on 2026-12-26 and its packages
  (`SharpAstro.FreeTypeBindings`, `SharpAstro.FreeType`) get no more updates: use upstream's
  `FreeTypeSharp`, or our own managed `SharpAstro.Fonts` (repo `Fonts.Lib`).

## SourceLink comes from the SDK, not a package

**Do not add `Microsoft.SourceLink.GitHub` to a repo here.** The .NET SDK has shipped SourceLink
in-box since .NET 8 and turns it on for any git checkout with a recognised host, so a
`PackageReference` buys nothing and costs the one thing the SDK's copy cannot: it is a RESTORED
package, so it is audited, pinnable, and free to go stale. That is exactly what happened on
2026-09-08, when CVE-2026-62900 (GHSA-23fw-v26w-5fgq) landed against `Microsoft.Build.Tasks.Git`,
which SourceLink depends on. Thirteen repos warned NU1902 on every build, spread across six pinned
versions (8.0.0, 10.0.200, 10.0.201, 10.0.203, 10.0.300, 10.0.301), while the four that had never
referenced it (`AppShell`, `LAN.Lib`, `Lzip.Lib`, `SER.Lib`) were untouched and needed no change.
All thirteen dropped the reference rather than bumping it.

What actually produces a deterministic, source-linked package is the list below, and the package is
not on it:

| setting | where | what it does |
|---|---|---|
| `ContinuousIntegrationBuild=true` | the workflow's build line | rewrites every source path to a `/_/` root, which is what "deterministic" means to NuGet Package Explorer |
| `EmbedUntrackedSources` | csproj | generated sources travel inside the PDB |
| `DebugType embedded` | csproj | the PDB rides in the DLL, so there is no separate symbol package to publish |
| `PublishRepositoryUrl` | csproj | takes the repository URL and branch from git instead of a hand-written `RepositoryUrl` |

Verify a package rather than assuming, by building it the way CI does and reading the result back:

```bash
GITHUB_ACTIONS=true dotnet build <proj> -c Release   -p:ContinuousIntegrationBuild=true -p:DebugType=portable -o out
```

The PDB must carry the document mapping and the nuspec the commit:

```
{"documents":{"/_/*":"https://raw.githubusercontent.com/SharpAstro/<repo>/<sha>/*"}}
<repository type="git" url="https://github.com/SharpAstro/<repo>.git" commit="<sha>" />
```

A repo with a lock file (`FITS.Lib`) needs `dotnet restore --force-evaluate` in the same commit:
locked-mode restore on CI fails NU1004 on a lock that still lists a reference the project dropped.

## Build outputs are hard links

Every repo's `Directory.Build.props` sets five MSBuild properties to `true`:
`CreateHardLinksForCopyLocalIfPossible`, `CreateHardLinksForCopyFilesToOutputDirectoryIfPossible`,
`CreateHardLinksForCopyAdditionalFilesIfPossible`, `CreateHardLinksForAdditionalFilesIfPossible` and
`CreateHardLinksForPublishFilesIfPossible`. A file a build copies into `bin` or a publish folder is
then a hard link to the file it came from: the project's own `obj` output, a referenced project's
`bin`, an item the project marks `CopyToOutputDirectory` (a test fixture, a font, a baseline, a native
library), or the file in the NuGet global packages folder. Where a link cannot be made (another volume,
a file system without links) MSBuild copies as before. The properties carry no comment, like the rest
of that file; the reasoning is here.

**The third and fourth differ by one word, and only the fourth links content.**
`CreateHardLinksForAdditionalFilesIfPossible` is the one the `CopyToOutputDirectory` copy reads
(`_CopyOutOfDateSourceItemsToOutputDirectory` and its `Always` and `IfDifferent` siblings, plus
`_CopyAppConfigFile` and `_CopyManifestFiles`); `CreateHardLinksForCopyAdditionalFilesIfPossible` covers
`AddModules`, COM wrappers and `NativeReferenceFile`, which no repo here has. The pattern set only the
latter until 2026-10-13, so every fixture and font was still a copy while this section said otherwise.
Measured with `fsutil hardlink list`: a `DIR.Lib.Tests` font fixture has two links (the source and
`bin`) when built with the property and one without, and so does a `tianwen` CR2 fixture.

The reason is disk. On 2026-10-09 `TianWen.Lib.dll` (65 MB) sat in 45 `bin` folders and `tianwen/src`
held 12.4 GB of `bin` and `obj`. Rebuilt clean in Debug and Release with links, the same outputs took
1.86 GB on disk against 6.6 GB as copies.

One file under several names is safe because nothing writes into one in place:

- **A rebuild makes a new file.** The compiler and MSBuild's `Copy` delete the old name before writing,
  so the other names keep the old file. Checked with the consuming app RUNNING and the library loaded:
  the library rebuilt, and the app's own copy failed with MSB3021 exactly as it does without links,
  only sooner (no MSB3026 retries). A link never crosses configurations, so a Release run holds no
  file a Debug rebuild writes.
- **A package file in `bin` IS the NuGet cache's file, and a content file IS the repo's tracked file.**
  Writing into either changes the cache or the source. Nothing does: `tianwen`'s `build-dmg.sh` signs a
  `cp -R` copy of the publish folder, its MSIX lane signs only the package, no repo's build runs an
  `Exec` over its output, no other workflow signs or strips, and the tests only read the fixtures they
  copy to output. The one write is a baseline re-bless (`DIR.Lib`, `Fonts.Lib`, the `Codecs` JPEG
  golden), which writes the source's own bytes, so a link only spares `bin` a stale copy. FITS.Lib's
  tests open `testdocs` files read-write and never write them; a test that changes a fixture copies it
  to a file of its own first, as `FitsReaderTest` does. **A new step that signs, strips or patches an
  output file must copy it first, and so must a test that writes a fixture.**

The saving arrives with a clean build: MSBuild skips a file whose size and time are unchanged, so a
copy already in `bin` stays a copy until it is written again. `LALR.CC` is left out (it is the shared
shape's deliberate exception), and so is `canon-edsdk`, which has no `Directory.Build.props` at all.

## Conformance checklist for a repo

- [ ] `<VersionMajorMinor>` in root `Directory.Build.props`, and CI reads it via
      `-getProperty:VersionMajorMinor` (not a hardcoded `VERSION_PREFIX:`)
- [ ] `DOTNET_NOLOGO: 1` in workflow `env`, plus the version shape check
- [ ] `setup-dotnet` at `10.0.x`; action majors consistent with the rest of the org
- [ ] `Directory.Packages.props` (central package management)
- [ ] no `Microsoft.SourceLink.GitHub` reference (the SDK supplies it), and
      `-p:ContinuousIntegrationBuild=true` on the CI build line
- [ ] the five `CreateHardLinksFor*IfPossible` properties `true` in `Directory.Build.props`, and no
      build, packaging or test step that writes into a `bin` or publish file in place
- [ ] `.slnx` rather than `.sln`
- [ ] a `dotnet test` step (several publishing repos still have none)
- [ ] publish gated on the default branch + `push`, pushing to `-s nuget.org`
- [ ] the publish job logs in through trusted publishing (`id-token: write`, `NuGet/login@v1` with
      `vars.NUGET_USER`), never a stored key, and nuget.org has the repo's policy
- [ ] every in-org `PackageReference` pinned to the producer's current `MAJOR.MINOR.*`
      (a minor behind is fine mid-release; a major behind needs a decision), checked in CI by the reusable
      `check-pins` workflow, which also catches a pinned library BUILT against an older major of a dependency
      the repo pins ([pinning.md](pinning.md))

## Only packable projects propagate

An edge held by a non-packable project — a demo `Exe`, a test project, a sample —
cannot reach any downstream consumer, so its pin matters only to that project.
`LALR.CC` is the case to know: its `Console.Lib` and `DIR.Lib` references live in
`Tui/LALR.CC.Tui.csproj`, which is `OutputType=Exe` and does not pack. Only
`LALR.CC/LALR.CC.csproj` ships. That is why the apparent `Console.Lib` ↔ `LALR.CC` ↔
`DIR.Lib` package cycle is not a real one, and why `worklist.sh` builds its publish
order from shipped edges alone.

Watch for the third case too: with central package management a
`<PackageVersion>` entry can outlive the last `<PackageReference>` that used it. No
csproj consumes it, so the version is decorative — delete the line rather than
bumping it. `deps.sh` marks these `unused`. Two live examples: `DIR.Lib` pins
`SharpAstro.Png` that nothing references, and `Codecs` still declares `NUnit` +
`NUnit3TestAdapter` for a vendored `StbImageSharp.Tests` whose csproj is gone (only
stale `bin`/`obj` remain — its real tests are xunit.v3). Always check for a
`<PackageReference>` before calling a pin out of date.

## Drift axes worth watching

Default branch is inconsistent — most repos are on `main`, but `Codecs`,
`FITS.Lib`, `LALR.CC` and `openphd2-multiscope` are on `master`, and the publish
gate is branch-literal, so it must match the repo's actual default.

`LALR.CC` is a deliberate exception: it publishes on **tag** (`v*`) with a guard
step failing the job when the tag disagrees with the csproj `<Version>`, rather
than on every push to the default branch.
