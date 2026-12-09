Welcome to the Perl-Dist-Strawberry wiki!

[Portable wxPerl build and release](Portable-wxPerl-build-and-release) covers how this fork builds and tests the two portable editions, which upstream archives and compiler are used, and how maintainers can reproduce and update the build.

- [Maintaining portable-wx](Maintaining-portable-wx) explains how to follow Strawberry upstream, update the build inputs, verify both editions, and publish new ZIPs.
- [Building a custom portable distribution](Building-a-custom-portable-distribution) shows how to extend a stock ZIP or start from the upstream source build.

## Packaging an application

The portable wxPerl ZIPs give the developer a Strawberry Perl and wxPerl environment. Open its `portableshell.bat` to work in that Perl. Martha documents how to use a wxPerl-enabled Strawberry environment to build an application EXE and an Inno Setup installer. For the historical workflow using Citrus Perl and Cava, see the recovery guide. [Martha packaging workflow](https://github.com/The-Perl-Cottage-Guild/Martha/blob/standalone-strawberry/README.md) · [Citrus Perl and Cava recovery guide](https://github.com/oodler577/Cava-Packager-2/wiki/Citrus-Perl-and-Cava)

Dootson's 2011 Citrus Perl announcement also offered a Citrus Pack for Strawberry Perl users who wanted its common wxPerl components. [Original announcement](https://www.nntp.perl.org/group/perl.wxperl.users/2011/02/msg7832.html)

## Warranty

The software and prebuilt portable ZIPs are provided “as is”, without warranty of any kind, express or implied, including the implied warranties of merchantability and fitness for a particular purpose. See the [repository license](https://github.com/oodler577/Perl-Dist-Strawberry/blob/master/LICENSE) and the applicable component licenses for the full terms.
