# Portable wxPerl build and release

This fork builds two Windows x64 portable editions from matching official Strawberry Perl archives. The standard edition adds wxPerl to Strawberry Portable. The combined edition adds the same wxPerl binaries to Strawberry's Portable PDL edition, including its existing scientific modules and native libraries. Both retain Strawberry Perl's compiler, Perl configuration, portable shell and directory layout. These are community builds based on the upstream release.

Use the tagged recipes below to reproduce the published wxPerl ZIPs. For subsequent upstream updates, see [Maintaining portable-wx](Maintaining-portable-wx). To adapt the same process to another distribution, see [Building a custom portable distribution](Building-a-custom-portable-distribution).

## Supported build inputs

| Component | Pin |
| --- | --- |
| Strawberry Perl distribution | `5.42.3.1` x64 UCRT, upstream tag `SP_54231_64bit` |
| Interpreter | Perl `5.42.3`, `MSWin32-x64-multi-thread` |
| Native toolchain | Strawberry's bundled WinLibs GCC `13.2.0`, x86_64 UCRT POSIX SEH, r8, and bundled `gmake` |
| Wx bindings | `3.010` for the initial release, `3.011` for the follow-up build |
| GUI toolkit | wxWidgets `3.2.8`, built by `Alien::wxWidgets 0.73` with portable and OpenGL options |
| Build prerequisites added to Strawberry | `Module::Pluggable 6.4` and `ExtUtils::XSpp 0.19`. Module::Build comes from the Strawberry base. |
| PDL edition | Upstream PDL `2.104` and `PDL::LinearAlgebra 0.436`, as reported by the package test |
| CI host | GitHub-hosted Windows Server 2022 x64, runner label `windows-2022` |

[Strawberry release notes](https://strawberryperl.com/release-notes/5.42.3.1-64bit.html) · [Upstream Windows build recipe](https://github.com/StrawberryPerl/Perl-Dist-Strawberry/blob/SP_54231_64bit/share/64bit-5.42.3.1.pp) · [Alien::wxWidgets 0.73](https://github.com/sciurius/perl-Alien-wxWidgets/releases/tag/R0.73)

### Input hashes

The scripts fetch release archives over HTTPS and check SHA-256 before extracting or compiling. The pinned script snapshots record exact URLs, including the specific GitHub release assets for Alien and Wx.

| Input archive | SHA-256 |
| --- | --- |
| `strawberry-perl-5.42.3.1-64bit-portable.zip` | `6a081a811781c30aca51dbc036afd93092af91e3297901f02c17043795a10690` |
| `strawberry-perl-5.42.3.1-64bit-PDL.zip` | `a182372ce3d49b30d8a705082fe0359a14e1756ac463d57c85ce258c9021a2ef` |
| `Module-Pluggable-6.4.tar.gz` | `970fd13accd3d538e637db080ebbd9898020c8b5591837c8493a39edd737922d` |
| `ExtUtils-XSpp-0.19.tar.gz` | `00a7372695fc10f9f3a2fe3343ab758f3887ca35865520c2a2eb67b360c03d34` |
| `Alien-wxWidgets-0.73.tar.gz` | `4f230858ad7010c05f6bf9e111f686fe7ccc027be9826e9588a68640c3bd4872` |
| `wxWidgets-3.2.8.tar.bz2` | `c74784904109d7229e6894c85cfa068f1106a4a07c144afd78af41f373ee0fe6` |
| `Wx-3.010.tar.gz` | `02883c8bc82e5784f4a1e2ad53ba2ce704d3d5d6b67f200788263fdd0fdf7da8` |
| `Wx-3.011.tar.gz` | `70f54bdd3d5a67b1fe707631a5f1c147db7a8a53528e5ddb80591603f772777a` |

[Wx 3.010 release](https://github.com/sciurius/wxPerl/releases/tag/R3.010) · [Wx 3.011 release](https://github.com/sciurius/wxPerl/releases/tag/R3.011)

## Reproduce either pair on Windows

1. Use a clean Windows x64 session that can open GUI windows. Install Git for Windows, 64-bit PowerShell 7 and 7-Zip at `%ProgramFiles%\7-Zip\7z.exe`. The build also uses Windows `curl.exe` and `tar.exe`. Keep several gigabytes free on `C:` for the extracted toolchain, wxWidgets source and compiled files, and multiple extracted copies of Strawberry. Use short build paths. The recipient test deliberately uses a path with spaces.
2. Clone the fork and check out the snapshot for the Wx version to reproduce. Run from the checkout root. `C:\wxbuild`, `C:\wxout` and `C:\wxpair` should be unused for this run. For a second version, archive the previous outputs and use a fresh VM or move the work directories away first. `pair.ps1` uses a fixed root.

```powershell
git clone https://github.com/oodler577/Perl-Dist-Strawberry.git C:\strawberry-wx-src
Set-Location C:\strawberry-wx-src
git switch --detach community-wx-5.42.3.1-1         # Wx 3.010
# For Wx 3.011 instead:
# git switch --detach 67055bcd86355f9fbc0e771aa1ab0499e13b6b38
git rev-parse HEAD
```

3. Compile the Wx build, then pass its verified ZIP into the pairing script. The commands below use fresh PowerShell processes to isolate the compiler and Perl environment during compilation and testing. A fresh build from the pinned inputs works independently of the retention period for Actions artifacts.

```powershell
pwsh -NoProfile -File .\portable-wx\build.ps1 -Edition wx -WorkRoot C:\wxbuild -OutputDirectory C:\wxout
if ($LASTEXITCODE -ne 0) { throw 'The Wx build failed.' }

$verified = 'C:\wxout\strawberry-perl-5.42.3.1-64bit-wx-portable.zip'
pwsh -NoProfile -File .\portable-wx\pair.ps1 -VerifiedZip $verified
if ($LASTEXITCODE -ne 0) { throw 'The PDL pairing or validation failed.' }

Get-ChildItem C:\wxpair\out
Get-FileHash C:\wxpair\out\*.zip -Algorithm SHA256
Get-Content C:\wxpair\out\*-validation.txt
```

`C:\wxpair\out` contains the two ZIPs and validation transcripts. The 3.011 script produces the upstream-style ZIPs directly. To reproduce the four-asset release job from that same checkout and work tree, run the staging script below. It downloads the two public 3.010 ZIPs by their original names, checks their SHA-256 hashes, removes the two fork-specific top-level files, and retests those archives alongside the 3.011 builds. It writes all four final ZIPs to `C:\wx-release`. The directory must be unused.

```powershell
pwsh -NoProfile -File .\portable-wx\stage-versions.ps1 -OutputDirectory C:\wx-release
if ($LASTEXITCODE -ne 0) { throw 'The four-archive staging or test failed.' }

Get-ChildItem C:\wx-release\*.zip | Sort-Object Name | ForEach-Object {
    '{0}  {1}' -f (Get-FileHash -LiteralPath $_.FullName).Hash.ToLowerInvariant(), $_.Name
} | Set-Content C:\wx-release\SHA256SUMS.txt -Encoding ascii
```

The four filenames use the pattern `strawberry-perl-5.42.3.1-64bit-wx-<Wx version>[-pdl]-portable.zip`. The Windows job stages logs separately, outside the ZIPs.

The recipe pins the inputs and defines the runtime and functional checks. Fresh compilation and ZIP creation can produce different bytes because the build does not normalize timestamps or all compiler metadata. Use the published checksum file to verify the published downloads.

## What the two scripts do

1. **Build against the shipped Strawberry toolchain.** `build.ps1` unpacks upstream Portable, limits `PATH` to the target Perl, its bundled compiler and Windows system tools, and clears inherited Perl and Wx overrides. It prints Perl's configuration and compiler version. MakeMaker distributions run `Makefile.PL`, `gmake`, `gmake test` and `gmake install`. XSpp uses Module::Build and is exercised by the Wx build and test suite. It does not run the separate XSpp test suite.
2. **Build wxWidgets and Wx in the same environment.** Alien builds the pinned wxWidgets tarball with `--wxWidgets-build --wxWidgets-version=3.2.8 --wxWidgets-source=tar.bz2 --wxWidgets-build-opengl --wxWidgets-portable`. The script runs Alien's build, tests and install before compiling Wx. It keeps wxWidgets license notices in `licenses\wxWidgets`. 7-Zip expands the bzip2 stream before Windows tar reads the uncompressed archive for those notices.
3. **Verify the standard portable image.** The build archives the image with 7-Zip, relocates the working image and resets `PATH` to Windows system directories. The final four-archive recipe keeps the test script in the checkout and supplies its path through the stock portable shell. It tests and re-extracts the ZIP to `Fresh Strawberry Perl` and runs the installed `portableshell.bat` with the standard-edition smoke argument.
4. **Apply the Wx build to the matching PDL base.** `pair.ps1` extracts the verified standard ZIP and fresh copies of the exact upstream Portable and PDL assets. It compares the standard ZIP with pristine Portable and copies the added or changed files from `perl\site` and `licenses\wxWidgets` into the PDL tree. Files of equal length are compared by SHA-256 before they are skipped. It leaves the upstream PDL interpreter, compiler, vendor libraries, PDL shell and native scientific stack in place. In the four-archive recipe, the test script stays in the checkout. Only matching Strawberry releases and architectures should be paired this way.
5. **Verify the combined archive.** The pairing script tests the standard artifact again, exercises the combined image before packaging, moves the working tree, and tests a fresh extraction from the final ZIP. Its smoke command has a 90-second limit. The output folder includes the original verified standard ZIP and the newly assembled PDL ZIP.

[Initial locked scripts](https://github.com/oodler577/Perl-Dist-Strawberry/tree/community-wx-5.42.3.1-1/portable-wx) · [Wx 3.011 scripts](https://github.com/oodler577/Perl-Dist-Strawberry/tree/67055bcd86355f9fbc0e771aa1ab0499e13b6b38/portable-wx)

## How wxWidgets and Wx are built

wxWidgets is the native C++ GUI toolkit. Wx (wxPerl) is the Perl binding, with native XS extensions. `Alien::wxWidgets` builds and installs the toolkit and supplies the compiler flags, header paths and library names that the Wx build uses.

1. CI unpacks stock Strawberry Perl 5.42.3.1 Portable and uses its own Perl, GNU Make, and WinLibs GCC 13.2.0 x64 UCRT toolchain. The build clears inherited Perl and wxWidgets overrides, including `WXDIR`, `WXWIN` and `WX_CONFIG`.
2. CI verifies the SHA-256 of the wxWidgets 3.2.8 source archive and places it in the unpacked Alien::wxWidgets 0.73 source directory. It passes these options to Alien.

   ```cmd
   perl Build.PL --wxWidgets-build --wxWidgets-version=3.2.8 --wxWidgets-source=tar.bz2 --wxWidgets-build-opengl --wxWidgets-portable
   perl Build
   perl Build test
   perl Build install
   ```

   The installed `lib/build.cfg` records a 64-bit, shared, non-monolithic Unicode release build for the native Windows MSW toolkit (`SHARED=1`, `MONOLITHIC=0`, `UNICODE=1`, `BUILD=release`, `TOOLKIT=MSW`, `USE_OPENGL=1`). The resulting kit contains separate DLLs for the wxWidgets components.
3. CI then builds Wx 3.010 or 3.011 against that toolkit and Strawberry's own Perl. Wx runs `perl Makefile.PL`, `gmake`, `gmake test` and `gmake install`. The installed `Wx.xs.dll` imports `perl542.dll` and the bundled wxWidgets base and core DLLs. The archive keeps the toolkit's DLLs alongside Alien's configuration, and keeps the XS DLLs in Perl's normal `auto/Wx` tree.
4. For each Wx version, CI applies the same installed additions to the matching stock Strawberry PDL edition. The ordinary Portable and PDL editions use the same Strawberry release, Perl and native toolchain. Both resulting packages are extracted to fresh paths and tested using their own portable shells.

[Build script](https://github.com/oodler577/Perl-Dist-Strawberry/blob/community-wx-5.42.3.1-2/portable-wx/build.ps1) · [Pairing script](https://github.com/oodler577/Perl-Dist-Strawberry/blob/community-wx-5.42.3.1-2/portable-wx/pair.ps1) · [Windows CI](https://github.com/oodler577/Perl-Dist-Strawberry/actions/runs/48245173361)

## What is in the four release ZIPs

All four are complete Strawberry Perl 5.42.3.1 x64 UCRT portable environments. The Wx version and optional `-pdl` suffix identify the installed binding and the upstream base, respectively.

| Contents | Location inside the archive |
| --- | --- |
| Perl 5.42.3, bundled compiler, upstream libraries and portable launcher | `perl/`, `c/`, `portable.perl` and `portableshell.bat` |
| Alien modules and the generated wxWidgets configuration | `perl/site/lib/Alien/wxWidgets.pm` and `perl/site/lib/Alien/wxWidgets/Config/` |
| wxWidgets 3.2.8 DLLs and supporting GNU runtime DLLs | `perl/site/lib/Alien/wxWidgets/msw_3_2_8_uni_gcc_3_4/lib/`, including `wxbase32u_gcc_custom.dll`, `wxmsw32u_core_gcc_custom.dll`, `wxmsw32u_gl_gcc_custom.dll`, `libgcc_s_seh-1.dll` and `libstdc++-6.dll` |
| Native development files | Headers under that Alien tree's `include/wx/`, generated `lib/wx/setup.h`, `lib/build.cfg` and GNU `.a` files, including import libraries for linking against the DLLs |
| wxPerl modules and compiled XS bindings | `perl/site/lib/Wx.pm`, `perl/site/lib/Wx/`, `perl/site/lib/auto/Wx/Wx.xs.dll` and component XS DLLs under `auto/Wx/` |
| Build prerequisites installed into the portable tree | `perl/site/lib/ExtUtils/XSpp.pm` and `perl/site/lib/Module/Pluggable.pm`, with their supporting files |
| wxWidgets license notices | `licenses/wxWidgets/licence.txt`, `lgpl.txt` and `gpl.txt` |
| PDL 2.104, PDL::LinearAlgebra 0.436 and the upstream scientific stack | Present in the two `-pdl` ZIPs, inherited from the matching Strawberry PDL archive |

The four release assets passed SHA-256 verification against the published manifest. Comparing each ZIP's file entries with its stock base by file name, size and CRC shows 1,328 added files per archive and no removals. The standard ZIPs also update Perl's usual `perl/lib/perllocal.pod` installation record. Every pre-existing entry in the PDL base matches by size and CRC. For each Wx version, all 1,275 files in the Alien and Wx trees and their corresponding top-level modules had matching SHA-256 hashes between the standard and PDL editions.

The build scripts fetch the source tarballs separately. The temporary build directories stay on the runner. The release notes link to the external smoke script and CI logs, and `SHA256SUMS.txt` is a separate download.

[Four-archive release and checksum manifest](https://github.com/oodler577/Perl-Dist-Strawberry/releases/tag/community-wx-5.42.3.1-2) · [Upstream Strawberry release](https://github.com/StrawberryPerl/Perl-Dist-Strawberry/releases/tag/SP_54231_64bit)

## Starting from stock Strawberry Portable

| | Extract a Wx release ZIP | Install onto a stock Strawberry ZIP |
| --- | --- | --- |
| Starting point | Choose the Wx version and whether to include PDL. | Choose upstream Portable or upstream Portable PDL, then start its `portableshell.bat`. |
| wxWidgets build | Already built in CI with the Strawberry toolchain and packaged in the target Perl's Alien tree. | Install Alien::wxWidgets and let it compile wxWidgets, or configure it against a compatible native development kit. |
| Perl binding | The matching Wx modules and XS DLLs are already installed. | Install Wx after Alien so its XS extensions compile against that Perl and toolkit. |
| Local work | Verify the archive, extract it and open the portable shell. | Run the native build and module tests. For the exact versions, options and checksum checks used by CI, follow the pinned build recipe above. |
| Changing inputs | Choose a different published ZIP. | Select a different supported toolkit or binding release and test the resulting combination. |

For a conventional local install, open the unpacked stock ZIP's portable shell. Check that `where perl` and `where gcc` list that Strawberry tree first. In the resulting Command Prompt, the usual Alien-first install with the selected binding is:

```cmd
cpanm https://github.com/sciurius/perl-Alien-wxWidgets/releases/download/R0.73/Alien-wxWidgets-0.73.tar.gz
cpanm https://github.com/sciurius/wxPerl/releases/download/R3.011/Wx-3.011.tar.gz
perl -MWx -e "print $Wx::VERSION, qq(\n), Wx::wxVERSION_STRING(), qq(\n)"
```

This command-line route uses Alien's toolkit selection and build defaults. To reproduce the ZIP's wxWidgets 3.2.8 build, unpack Alien, supply the verified wxWidgets tarball and use the explicit `Build.PL` options above. Starting from the stock Portable PDL archive retains its PDL stack and follows the same Alien-then-Wx order.

Alien can also use a supplied wxWidgets development kit through `WXDIR`. Choose a compatible MinGW-w64 x64/UCRT kit with the headers, GNU import libraries and DLLs together, then build and test Wx against it. Check compiler and C++ ABI compatibility as well as the requested features before reusing a kit. The published ZIPs were tested with the source-built toolkit shown above. The local installation commands and the alternative development-kit route are documented for comparison.

[Alien::wxWidgets instructions for Strawberry Perl](https://github.com/sciurius/perl-Alien-wxWidgets/blob/R0.73/Strawberry.md)

## Verify a download

Verify the archive's SHA-256 against the checksum file from its release. Extract each ZIP to its own directory and run the stock `portableshell.bat`. The release ZIPs retain the upstream directory layout, README and portable launcher. The smoke script is available separately. The fork publishes filenames, checksums, build notes and test evidence outside the archives.

For a smoke check, download [the release's external smoke script](https://github.com/oodler577/Perl-Dist-Strawberry/blob/67055bcd86355f9fbc0e771aa1ab0499e13b6b38/portable-wx/smoke.pl) to a path outside the extracted tree. From the extracted root, run the command matching the edition. Use `3.010` in place of `3.011` for that version.

```powershell
# Standard build
.\portableshell.bat C:\tests\smoke.pl wx 3.011

# Combined build
.\portableshell.bat C:\tests\smoke.pl wx-pdl 3.011
```

The original two-asset release bundled `verify-wx.pl` and `README-wx.txt`. Those original downloads are retained for existing consumers. The four-asset release removes those files from the 3.010 archives and tests the new archives after removal.

Both tests confirm that the extracted tree supplies `perl.exe`, confirm the Perl architecture and Wx stack versions, open a real frame and close it on a Wx timer event. The standard edition confirms that PDL is absent. The combined edition loads `PDL::LinearAlgebra` and sums a PDL vector in the same process as the GUI. This checks coexistence of the native stacks and exercises the supplied PDL core. The validation target for these builds is Windows Server 2022 x64. Windows 10 and 11 desktop acceptance is a separate test.

## CI and publication

[Download the four-archive release](https://github.com/oodler577/Perl-Dist-Strawberry/releases/tag/community-wx-5.42.3.1-2) and its [SHA-256 manifest](https://github.com/oodler577/Perl-Dist-Strawberry/releases/download/community-wx-5.42.3.1-2/SHA256SUMS.txt). All four published ZIPs passed the Windows smoke test from fresh extractions. Both PDL editions reported PDL 2.104 and PDL::LinearAlgebra 0.436.

| Build | Evidence |
| --- | --- |
| Wx 3.010 standard ZIP | [Windows job](https://github.com/oodler577/Perl-Dist-Strawberry/actions/runs/48033197574/job/147363212321) |
| Wx 3.010 combined ZIP and initial publication | [Pairing and release workflow](https://github.com/oodler577/Perl-Dist-Strawberry/actions/runs/48040416585) · [Initial release](https://github.com/oodler577/Perl-Dist-Strawberry/releases/tag/community-wx-5.42.3.1-1) |
| Wx 3.010 and 3.011 with the upstream portable layout | [Passing Windows and publication jobs](https://github.com/oodler577/Perl-Dist-Strawberry/actions/runs/48245173361) · [Four-archive workflow source](https://github.com/oodler577/Perl-Dist-Strawberry/blob/67055bcd86355f9fbc0e771aa1ab0499e13b6b38/.github/workflows/portable-wx-versions.yml) |

The initial pairing workflow downloaded the standard ZIP from an earlier CI run. The four-archive workflow compiles Wx 3.011 and prepares both editions in the same Windows job. That job also downloads the original 3.010 assets, checks their hashes, removes the fork-specific README and smoke script and stages all four under versioned names. Every final ZIP is checked for the upstream portable layout and tested from a newly extracted path with spaces. Its Ubuntu publish job requires all four smoke logs and calculates a single SHA-256 manifest. It uploads the four ZIPs and checksum file to a draft, checks that all five assets are present, and publishes the release. The publish job uses repository-scoped `contents: write`.

## Updating Wx or Strawberry

Johan Vromans's Wx 3.011 release addresses stricter C++ toolchains, particularly on newer macOS. It requires wxWidgets 3.2 or newer. This fork changes the Wx version, source asset, its expected hash and the verification expectation in one build. It keeps Alien 0.73, wxWidgets 3.2.8 and Strawberry 5.42.3.1 fixed so maintainers can compare the Wx update on its own. Each job starts with pristine Strawberry archives so no existing Alien configuration can be selected accidentally.

For a later update, review the Wx and Alien release notes, then update the exact source URL, version, digest, test expectations and release notes where those values are pinned. If upgrading Strawberry, choose a published release with matching Portable and PDL ZIPs. Update both input hashes and the expected Perl version, architecture and toolchain records. Rebuild Wx against the new Portable tree and rerun both ZIP tests. Review changes in Perl's build configuration and native runtime dependencies before carrying binaries across editions. Publish a new tag for changed archives, with both Wx and Strawberry versions in the asset names.

For an upstream integration, the existing Portable and PDL output stages in the Strawberry job recipe provide the insertion points. Build Wx against the newly installed Strawberry Perl, then either package Wx as an optional edition at those stages or build the two additional ZIPs from the upstream outputs. This fork uses the latter approach. Each edition retains the portable shell and package set of its own upstream base.

## Warranty

The software and prebuilt portable ZIPs are provided “as is”, without warranty of any kind, express or implied, including the implied warranties of merchantability and fitness for a particular purpose. See the [repository license](https://github.com/oodler577/Perl-Dist-Strawberry/blob/master/LICENSE) and the applicable component licenses for the full terms.
