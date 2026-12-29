# dlib Wheels

Unofficial [dlib](https://github.com/davisking/dlib) wheels for Windows, macOS, and Linux. Install with pip or uv without a C++ compiler or CMake.

**[Download wheels](https://github.com/ZeroReiNull/dlib-wheels-multiplatform/releases)** · [Build history](https://github.com/ZeroReiNull/dlib-wheels-multiplatform/actions/workflows/build.yaml) · [Windows archive](archive/windows-amd64/)

## Choose a wheel

Match the filename to your Python interpreter and platform. Builds target standard **CPython 3.10–3.15** with the GIL enabled. For example, Python 3.12 uses `cp312-cp312`.

| Platform | Architecture | Look for |
| --- | --- | --- |
| Windows | x86-64 | `win_amd64` |
| macOS | Apple Silicon | `macosx_*_arm64` |
| Linux (glibc) | x86-64 or ARM64 | `manylinux` with `x86_64` or `aarch64` |
| Linux (musl, e.g. Alpine) | x86-64 or ARM64 | `musllinux` with `x86_64` or `aarch64` |

**On macOS**, the filename gives the minimum OS version. New builds target macOS 11 (`macosx_11_0_arm64`). The [20.0.1 release](https://github.com/ZeroReiNull/dlib-wheels-multiplatform/releases/tag/wheels-v20.0.1) requires macOS 14 (`macosx_14_0_arm64`).

## Install

Open a terminal in the download folder and use the exact filename. This example is for CPython 3.12 on Windows x86-64.

```sh
python -m pip install ./dlib-20.0.1-cp312-cp312-win_amd64.whl
# Or with uv
uv pip install ./dlib-20.0.1-cp312-cp312-win_amd64.whl
```

Check the installed version in the same environment.

```sh
python -c "import dlib; print(dlib.__version__)"
```

## Build details

The [workflow](.github/workflows/build.yaml) builds headless wheels from official dlib releases, tests each wheel, and publishes `SHA256SUMS.txt` alongside the downloads. Run it manually to check for a new release. Use `force` to rebuild an existing version under a separate tag.

The macOS job builds giflib, libpng, and libjpeg-turbo from source, links them statically, and tests GIF, PNG, and JPEG decoding. It also checks the wheel tags and linked libraries before upload.

## Credits and licenses

Independent project inspired by [alesanfra/dlib-wheels](https://github.com/alesanfra/dlib-wheels). See the [MIT license](LICENSE) for this repository and [third-party notices](THIRD_PARTY_LICENSES.md) for dlib and its dependencies.
