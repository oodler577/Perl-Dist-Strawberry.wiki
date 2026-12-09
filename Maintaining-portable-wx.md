# Maintaining the portable-wx branch

[`portable-wx`](https://github.com/oodler577/Perl-Dist-Strawberry/tree/portable-wx) is the fork's long-lived integration branch. It follows [Strawberry Perl upstream](https://github.com/StrawberryPerl/Perl-Dist-Strawberry) and carries the recipes for packaging wxPerl with the upstream Portable and PDL editions. Each published release tag records the exact recipe used at the time. The [build and release guide](Portable-wxPerl-build-and-release) reproduces the first four ZIPs from their pinned source, and the [custom distribution guide](Building-a-custom-portable-distribution) describes starting from upstream binaries or building a different distribution from source.

## Review each upstream change

Check upstream `master` and the official release list when Strawberry Perl ships an update or changes its build tooling. Review the ancestry and changes on a working branch before merging. A source change by itself is a reason to review the fork's recipes. A new binary build needs a matched pair of official Portable and Portable PDL ZIPs for the desired Strawberry version, architecture and CRT. Use the upstream release tag for input provenance even if the latest upstream branch has newer source commits.

```sh
git clone --branch portable-wx https://github.com/oodler577/Perl-Dist-Strawberry.git
cd Perl-Dist-Strawberry
git remote add upstream https://github.com/StrawberryPerl/Perl-Dist-Strawberry.git
git fetch upstream --tags
git fetch origin
git switch -c update-strawberry-portable origin/portable-wx
git log --oneline HEAD..upstream/master
git diff --stat HEAD...upstream/master
git merge upstream/master
```

If `upstream` already exists, reuse it. Review any merge conflict against the upstream build and packaging behavior. Keep upstream history in the merge so the next review can identify what's new. Verify the intended upstream commit is an ancestor of the work branch with `git merge-base --is-ancestor upstream/master HEAD`. Push the working branch and review it relative to `portable-wx` before merging.

## Update the recipe and verify the pair

1. Record the upstream Strawberry tag, both asset URLs and SHA-256 digests, the Strawberry distribution and interpreter versions, and the bundled compiler, architecture and CRT. Verify both downloads independently against the intended release. If an input asset is missing, retain the last verified combination and record the gap.
2. Review changes in the upstream portable directory layout, shell startup and module install paths. In `portable-wx/build.ps1`, update the base URLs and hashes, the name generated from the Strawberry version, and any reviewed changes to the Alien, wxWidgets, Wx and prerequisite pins. Update the corresponding inputs and output names in `portable-wx/pair.ps1` and the expected runtime versions in `portable-wx/smoke.pl`. Check both scripts for pinned values. The first release's `stage-versions.ps1` reproduces its four-file release and is specific to that release.
3. Compile Wx from source against the updated Strawberry bundle. Compare its portable Wx additions with a pristine copy of the same upstream ZIP before applying them to the matching PDL bundle. This avoids replacing the PDL edition's Perl or scientific libraries. Rebuild after changes to Perl or the native toolchain and verify both editions again.
4. Use [Build and verify the portable Wx pair](https://github.com/oodler577/Perl-Dist-Strawberry/actions/workflows/portable-wx.yml) for the review branch once the workflow is registered on the repository's default branch. Select the branch containing the update when dispatching it. The workflow uses the same PowerShell steps as the local recipe, runs the Windows relocation tests, and uploads the two ZIPs, validation logs, and their checksums as an Actions artifact. Local builds remain available through the commands in the [build guide](Portable-wxPerl-build-and-release#reproduce-either-pair-on-windows).
5. Read the transcript for the actual Perl and Wx versions and compiler. Confirm the final ZIPs work from fresh paths containing spaces and that the PDL edition runs its numerical test in the same process as Wx. If the upstream base or installed-file layout changes, review the archive inventory against both upstream bases. Keep the test evidence with the release.

## Publish a new set of ZIPs

After review and successful tests, merge the update into `portable-wx`. Use a new release tag that points to the exact commit tested. If the merge changes the tested source, test the merge commit. The verification workflow uploads artifacts for review. Publishing those files is a separate release step.

Name each release asset with the Strawberry version, Windows architecture, Wx version and PDL variant where applicable. Use `strawberry-perl-<Strawberry version>-64bit-wx-<Wx version>[-pdl]-portable.zip` for the current x64 layout. Regenerate `SHA256SUMS.txt` against the final names. Create the GitHub release with both files and the manifest, and record the upstream release, build commit, wxWidgets and Alien pins, and test run. Check the published asset digests against the manifest. Keep historical release tags and downloads available.

[Upstream Strawberry releases](https://github.com/StrawberryPerl/Perl-Dist-Strawberry/releases) · [Original four-ZIP release](https://github.com/oodler577/Perl-Dist-Strawberry/releases/tag/community-wx-5.42.3.1-2)
