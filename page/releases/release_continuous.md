---
layout: default
title: Continuous Release
parent: Releases
nav_order: 1
toc: false
summary: "Notes on the continuous release version of CREST"
permalink: /page/releases/release_continuous.html
---

# CREST Continuous Release
{: .no_toc }

---

The continuous release of CREST can be found at [**https://github.com/crest-lab/crest/releases/tag/latest**  {{ site.data.icons.github }}](https://github.com/crest-lab/crest/releases/tag/latest)

It is automatically built from the most current commit on the CREST master branch, in four variants:

| Platform | Compiler | Build system | Linking | File |
|---|---|---|---|---|
| Linux x86_64 | GNU 14 | CMake | static | `crest-gnu-14-linux-x86_64.tar.xz` |
| Linux x86_64 | Intel `ifx`/`icx` 2025.3 | Meson | static | `crest-intel-2025.3-linux-x86_64.tar.xz` |
| Linux aarch64 | GNU 14 | CMake | static | `crest-gnu-14-linux-aarch64.tar.xz` |
| macOS arm64 | GNU 14 | CMake | dynamic | `crest-gnu-14-darwin-arm64.tar.xz` |

A SHA256 checksum file (`<file>.sha256.txt`) is uploaded next to each tarball.

To use the program simply download the tar ball, unpack it
```bash
tar -xf crest-gnu-14-linux-x86_64.tar.xz
```
and add the binary to your program path (see [**here**]({{site.baseurl}}/page/installation/install_basic.html#option-1-installation-from-precompiled-binaries)). Being statically linked, the Linux binaries should not need any further dependencies at run time. The macOS binary is dynamically linked and requires Homebrew GCC and OpenBLAS.

