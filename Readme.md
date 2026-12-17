# OpenCircuitDesign Wheels for LibreLane

Unofficial wheels for [Magic](https://github.com/rtimothyedwards/magic) and
[Netgen](https://github.com/rtimothyedwards/netgen) in batch mode.

This repository just builds the latest version every Monday (or on-demand)
using GitHub Actions and pushes it to PyPI.

## Requirements

* Any of:
    * macOS 11 or later  (arm64)
    * GNU/Linux with Glibc 2.27 or later (x86_64 or aarch64)
* Python 3.8 or later

## Installation

```bash
pip3 install --upgrade lln-magic-vlsi lln-netgen
```

## Usage

```bash
magic -dnull -noconsole
```

## Caveats

* The GUI is not supported for either tool, you must pass `-dnull -noconsole`
  for Magic and `-noconsole -batch` for Netgen.

## Usage for maintainers

To build a certain version:

```
GH_REPO=librelane/ocd-wheels\
    gh workflow run ci.yml -f magic_vlsi_version=8.3.706 -f netgen_version=1.5.333
```

You can omit one of the inputs to build the latest version. If a version is
already on PyPI, it won't be built.
