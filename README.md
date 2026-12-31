# dlib wheels

[![Build dlib Wheels](https://github.com/ZeroReiNull/dlib-wheels-multiplatform/actions/workflows/build.yaml/badge.svg)](https://github.com/ZeroReiNull/dlib-wheels-multiplatform/actions/workflows/build.yaml)

Unofficial [dlib](https://github.com/davisking/dlib) wheels for Windows, macOS and Linux. No CMake or C++ compiler required.

## Installation

[Download a wheel](https://github.com/ZeroReiNull/dlib-wheels-multiplatform/releases) that matches your Python version and platform. Under **Assets**, look for `cp312` for CPython 3.12, `cp313` for 3.13, and so on.

| Platform | Look for in the filename |
| --- | --- |
| Windows x64 | `win_amd64` |
| macOS on Apple Silicon | `macosx_*_arm64` (`11_0` means macOS 11 or later) |
| Linux with glibc (Ubuntu, Debian, Fedora) | `manylinux` with `x86_64` or `aarch64` |
| Linux with musl (Alpine) | `musllinux` with `x86_64` or `aarch64` |

From the download directory, install the wheel with pip or uv. This example uses Python 3.12 on Windows x64.

```sh
python -m pip install ./dlib-20.1.0-cp312-cp312-win_amd64.whl
```

```sh
uv pip install ./dlib-20.1.0-cp312-cp312-win_amd64.whl
```

---

The [build workflow](.github/workflows/build.yaml) compiles dlib without GUI. Inspired by [alesanfra/dlib-wheels](https://github.com/alesanfra/dlib-wheels).

[MIT license](LICENSE) · [Third-party licenses](THIRD_PARTY_LICENSES.md)
