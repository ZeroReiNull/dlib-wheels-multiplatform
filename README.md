# dlib Wheels

Unofficial [dlib](https://github.com/davisking/dlib) wheels for Windows, macOS, and Linux. Install with pip or uv without a C++ compiler or CMake.

## Choose a wheel

In [Releases](https://github.com/ZeroReiNull/dlib-wheels-multiplatform/releases), choose a `.whl` matching your CPython version (`cp312` for 3.12) and platform. Each release includes `SHA256SUMS.txt`.

| Platform | Architecture | Look for |
| --- | --- | --- |
| Windows | x86-64 | `win_amd64` |
| macOS | Apple Silicon | `macosx_*_arm64` |
| Linux (glibc) | x86-64 or ARM64 | `manylinux` with `x86_64` or `aarch64` |
| Linux (musl, e.g. Alpine) | x86-64 or ARM64 | `musllinux` with `x86_64` or `aarch64` |

On macOS, `macosx_11_0_arm64` requires macOS 11 or later.

## Install

Replace the example filename with yours.

```sh
python -m pip install ./dlib-20.1.0-cp312-cp312-win_amd64.whl
# Or with uv
uv pip install ./dlib-20.1.0-cp312-cp312-win_amd64.whl
```

Check the installed version in the same environment.

```sh
python -c "import dlib; print(dlib.__version__)"
```

## Build details

The [workflow](.github/workflows/build.yaml) builds and tests headless wheels for the six most recent CPython 3 minor releases. Leave **Version** blank for the latest dlib release or enter a version such as `20.0.1`.

By default, only missing wheels are built. **Force rebuild** replaces wheels in that range under the same release tag and preserves wheels for older Python versions.

macOS wheels statically link giflib, libpng, and libjpeg-turbo. The workflow tests all three image formats.

## Credits and licenses

Independent project inspired by [alesanfra/dlib-wheels](https://github.com/alesanfra/dlib-wheels). See the [MIT license](LICENSE) for this repository and [third-party notices](THIRD_PARTY_LICENSES.md) for dlib and its dependencies.
