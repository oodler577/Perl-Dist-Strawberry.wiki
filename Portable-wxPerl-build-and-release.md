# Portable wxPerl build and release

This fork builds two Windows x64 portable editions from matching official Strawberry Perl archives. The standard edition adds wxPerl to Strawberry Portable. The combined edition adds the same wxPerl binaries to Strawberry's Portable PDL edition, including its existing scientific modules and native libraries. Both retain Strawberry Perl's compiler, Perl configuration, portable shell and directory layout. These are community builds based on the upstream release.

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
# git switch --detach 26c4237fed4cee591f105127ea91f636f52aaf31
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

`C:\wxpair\out` contains the two ZIPs and validation transcripts. Script output names are generic. Use the names below to stage both versions side by side. Set `$wxVersion` to the version checked out and tested.

```powershell
$wxVersion = '3.011' # use '3.010' if that is the build you just verified
$prefix = 'strawberry-perl-5.42.3.1-64bit'
$staging = 'C:\wx-release'
New-Item -ItemType Directory -Path $staging -Force | Out-Null
Copy-Item "C:\wxpair\out\$prefix-wx-portable.zip" "$staging\$prefix-wx-$wxVersion-portable.zip"
Copy-Item "C:\wxpair\out\$prefix-wx-pdl-portable.zip" "$staging\$prefix-wx-$wxVersion-pdl-portable.zip"
Get-ChildItem "$staging\*.zip" | Sort-Object Name | ForEach-Object {
    '{0}  {1}' -f (Get-FileHash -LiteralPath $_.FullName).Hash.ToLowerInvariant(), $_.Name
} | Set-Content "$staging\SHA256SUMS.txt" -Encoding ascii
```

The recipe pins the inputs and defines the runtime and functional checks. Fresh compilation and ZIP creation can produce different bytes because the build does not normalize timestamps or all compiler metadata. Use the published checksum file to verify the published downloads.

## What the two scripts do

1. **Build against the shipped Strawberry toolchain.** `build.ps1` unpacks upstream Portable, limits `PATH` to the target Perl, its bundled compiler and Windows system tools, and clears inherited Perl and Wx overrides. It prints Perl's configuration and compiler version. MakeMaker distributions run `Makefile.PL`, `gmake`, `gmake test` and `gmake install`. XSpp uses Module::Build and is exercised by the Wx build and test suite. It does not run the separate XSpp test suite.
2. **Build wxWidgets and Wx in the same environment.** Alien builds the pinned wxWidgets tarball with `--wxWidgets-build --wxWidgets-version=3.2.8 --wxWidgets-source=tar.bz2 --wxWidgets-build-opengl --wxWidgets-portable`. The script runs Alien's build, tests and install before compiling Wx. It keeps wxWidgets license notices in `licenses\wxWidgets`. 7-Zip expands the bzip2 stream before Windows tar reads the uncompressed archive for those notices.
3. **Verify the standard portable image.** The script writes `README-wx.txt` and `verify-wx.pl` to the bundle, archives it with 7-Zip, relocates the working image and resets `PATH` to Windows system directories. It tests and re-extracts the ZIP to `Fresh Strawberry Perl` and runs the installed `portableshell.bat` with the standard-edition smoke argument.
4. **Apply the Wx build to the matching PDL base.** `pair.ps1` extracts the verified standard ZIP and fresh copies of the exact upstream Portable and PDL assets. It compares the standard ZIP with pristine Portable and copies the added or changed files from `perl\site` and `licenses\wxWidgets` into the PDL tree. Files of equal length are compared by SHA-256 before they are skipped. It leaves the upstream PDL interpreter, compiler, vendor libraries, PDL shell and native scientific stack in place. It adds the combined edition's verification script and README. Only matching Strawberry releases and architectures should be paired this way.
5. **Verify the combined archive.** The pairing script tests the standard artifact again, exercises the combined image before packaging, moves the working tree, and tests a fresh extraction from the final ZIP. Its smoke command has a 90-second limit. The output folder includes the original verified standard ZIP and the newly assembled PDL ZIP.

[Initial locked scripts](https://github.com/oodler577/Perl-Dist-Strawberry/tree/community-wx-5.42.3.1-1/portable-wx) · [Wx 3.011 scripts](https://github.com/oodler577/Perl-Dist-Strawberry/tree/26c4237fed4cee591f105127ea91f636f52aaf31/portable-wx)

## Verify a download

Verify the archive's SHA-256 against the checksum file from its release. Extract each ZIP to its own directory. From the extracted root, run `portableshell.bat` for an interactive shell or run the applicable smoke command in PowerShell.

```powershell
# Standard build
.\portableshell.bat verify-wx.pl wx

# Combined build
.\portableshell.bat verify-wx.pl wx-pdl
```

Both tests confirm that the extracted tree supplies `perl.exe`, confirm the Perl architecture and Wx stack versions, open a real frame and close it on a Wx timer event. The standard edition confirms that PDL is absent. The combined edition loads `PDL::LinearAlgebra` and sums a PDL vector in the same process as the GUI. This checks coexistence of the native stacks and exercises the supplied PDL core. The validation target for these builds is Windows Server 2022 x64. Windows 10 and 11 desktop acceptance is a separate test.

## CI and publication

| Build | Evidence |
| --- | --- |
| Wx 3.010 standard ZIP | [Windows job](https://github.com/oodler577/Perl-Dist-Strawberry/actions/runs/48033197574/job/147363212321) |
| Wx 3.010 combined ZIP and initial publication | [Pairing and release workflow](https://github.com/oodler577/Perl-Dist-Strawberry/actions/runs/48040416585) · [Initial release](https://github.com/oodler577/Perl-Dist-Strawberry/releases/tag/community-wx-5.42.3.1-1) |
| Wx 3.011 comparison release | [Four-archive workflow source](https://github.com/oodler577/Perl-Dist-Strawberry/blob/26c4237fed4cee591f105127ea91f636f52aaf31/.github/workflows/portable-wx-versions.yml) |

The initial pairing workflow downloaded the standard ZIP from an earlier CI run. The four-archive workflow compiles Wx 3.011 and prepares both editions in the same Windows job. Its Ubuntu publish job runs only after success and checks the two smoke logs. It downloads the published 3.010 assets, verifies the original hashes, copies those bytes under versioned names, and calculates a single SHA-256 manifest for all four archives. It uploads the files to a draft, checks that all five assets are present, and publishes the release. The publish job uses repository-scoped `contents: write`. The original release and its filenames remain available.

## Updating Wx or Strawberry

Johan Vromans's Wx 3.011 release addresses stricter C++ toolchains, particularly on newer macOS. It requires wxWidgets 3.2 or newer. This fork changes the Wx version, source asset, its expected hash and the verification expectation in one build. It keeps Alien 0.73, wxWidgets 3.2.8 and Strawberry 5.42.3.1 fixed so maintainers can compare the Wx update on its own. Each job starts with pristine Strawberry archives so no existing Alien configuration can be selected accidentally.

For a later update, review the Wx and Alien release notes, then update the exact source URL, version, digest, README text and test expectations in the three scripts. If upgrading Strawberry, choose a published release with matching Portable and PDL ZIPs. Update both input hashes and the expected Perl version, architecture and toolchain records. Rebuild Wx against the new Portable tree and rerun both ZIP tests. Review changes in Perl's build configuration and native runtime dependencies before carrying binaries across editions. Publish a new tag for changed archives, with both Wx and Strawberry versions in the asset names.

For an upstream integration, the existing Portable and PDL output stages in the Strawberry job recipe provide the insertion points. Build Wx against the newly installed Strawberry Perl, then either package Wx as an optional edition at those stages or build the two additional ZIPs from the upstream outputs. This fork uses the latter approach. Each edition retains the portable shell and package set of its own upstream base.
