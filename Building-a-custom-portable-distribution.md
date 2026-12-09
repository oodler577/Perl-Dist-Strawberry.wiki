# Building a custom portable distribution

The [portable-wx branch](https://github.com/oodler577/Perl-Dist-Strawberry/tree/portable-wx) demonstrates adding compiled modules to a verified Strawberry Portable base. The same workflow applies to a different set of modules or native libraries. Choose the starting point according to what you need to change.

| Goal | Starting point | Work to do |
| --- | --- | --- |
| Reproduce the published wxPerl ZIPs | Two matching official Strawberry 5.42.3.1 ZIPs plus the pinned fork recipe | Follow the exact [Windows reproduction steps](Portable-wxPerl-build-and-release#reproduce-either-pair-on-windows), including the Wx build and PDL pairing. |
| Bundle a different set of Perl modules or native libraries | Official Strawberry Portable or Portable PDL for the target Perl and toolchain | Extend the unpacked image and package your own portable ZIP. |
| Change Perl itself, its compiler or build flags, or how the base environment is assembled | An upstream Perl-Dist-Strawberry release tag or a reviewed upstream commit | Build a new base from the upstream `share/*.pp` job recipe, then add and test your own modules against that base. |

## Extend an official portable ZIP

1. **Choose your base.** Record the exact upstream tag, ZIP name and SHA-256. Choose normal Portable for the standard environment or Portable PDL for the prebuilt scientific stack. Extract it to a clean, short working path on Windows. Keep a pristine copy for comparison.
2. **Use the target interpreter and toolchain.** Start its `portableshell.bat` and verify `where perl` and `where gcc`. For automation, use absolute paths or limit `PATH` to the image's `perl\site\bin`, `perl\bin` and `c\bin` plus the Windows system paths. Clear inherited Perl library overrides before building. Install prerequisites and modules with that same Perl so native XS extensions link to the intended Perl and compiler runtime.
3. **Pin and build your additions.** Record module and library URLs, checksums, build options and order. For pure Perl modules, run their tests and install into the image's site library. For XS or an external library, build or select a development kit compatible with the image's architecture, compiler ABI and CRT. Build, test and install the Perl binding after its native dependencies. The [wxWidgets build](Portable-wxPerl-build-and-release#how-wxwidgets-and-wx-are-built) is a concrete example of the Alien-first order.
4. **Inventory the installation.** Compare the image with the pristine base. Keep the installed modules, native runtime dependencies, development files needed by downstream builds, and applicable notices. Preserve `portable.perl`, `portableshell.bat` and the base directories. If you add the same compiled components to two editions, compare their Perl and native toolchain first and copy only the reviewed additions. When the bases differ, compile and test native additions for each.
5. **Verify the delivered ZIP.** Archive the contents at the portable root, move the working image away, and extract the new ZIP to a different path containing spaces. Start its portable shell and verify that the interpreter comes from that extraction. Load the newly installed modules and exercise a representative function for each native subsystem. For a GUI distribution, run a real window or event-loop test. For a scientific variant, run a numerical check as well.
6. **Publish with provenance.** Use a distinct distribution or edition name. Record the upstream base, Perl and compiler versions, input checksums, tested outputs and build commit. Generate checksums for the final ZIP names and preserve the relevant license notices.

## Build a new Strawberry base from source

Use the upstream tag for the version closest to your intended base. Read that tag's `script/perldist_strawberry` documentation and inspect its `share/*.pp` recipe. The [5.42.3.1 job](https://github.com/StrawberryPerl/Perl-Dist-Strawberry/blob/SP_54231_64bit/share/64bit-5.42.3.1.pp) is an example of a recipe with Portable and PDL stages.

1. Inspect the job's source Perl, compiler and library inputs and its build-step order. Set up the Windows build host and prerequisites described by the upstream builder. Keep an unmodified reference recipe alongside your custom one and record the upstream commit.
2. Copy the chosen job definition to a custom `.pp` file. Give it a distinct name and output identity. Modify only the inputs and steps your distribution needs. The job recipe is where you select Perl and compiler inputs, install modules and external libraries, configure the portable image, and choose which archive stages to run.
3. Run upstream's `perldist_strawberry` with `-job` pointing to your custom job definition. Use the setup and options from the same tagged upstream documentation. Build the stock job first when diagnosing an unfamiliar host or a compiler issue.

   After installing the upstream builder into your Windows build environment, the command has this form.

   ```cmd
   perldist_strawberry -job C:\strawberry-work\custom-64bit.pp
   ```
4. Add custom native modules against the Perl just built. You can add their installation before the desired archive stages in the custom job, or generate your bare Portable or PDL archive and apply the preceding procedure. Test the base build, then run the final archive's relocation and application checks. The CI evidence for this fork covers extending official ZIPs on Windows Server 2022. A from-source upstream build needs its own validation.

[Upstream build repository](https://github.com/StrawberryPerl/Perl-Dist-Strawberry) · [Upstream builder documentation](https://github.com/StrawberryPerl/Perl-Dist-Strawberry/blob/SP_54231_64bit/script/perldist_strawberry)
