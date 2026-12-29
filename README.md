# dlib Wheels

Unofficial headless [dlib](https://github.com/davisking/dlib) wheels for CPython 3.10–3.15.

## Choose a wheel

Match your Python version (`cp312` for 3.12) and platform.

| Platform | Architecture | Wheel tag |
| --- | --- | --- |
| Windows | x86-64 | `win_amd64` |
| macOS | Apple Silicon | `macosx_*_arm64` |
| Linux (glibc) | x86-64, ARM64 | `manylinux_*_x86_64`, `manylinux_*_aarch64` |
| Linux (musl) | x86-64, ARM64 | `musllinux_*_x86_64`, `musllinux_*_aarch64` |

On macOS, `macosx_11_0_arm64` requires macOS 11 or later.

## Install

Replace the example filename with yours.

```sh
python -m pip install ./dlib-20.0.1-cp312-cp312-win_amd64.whl
# or
uv pip install ./dlib-20.0.1-cp312-cp312-win_amd64.whl
```

## Builds

The [workflow](.github/workflows/build.yaml) tests wheels and publishes SHA-256 checksums.

## Credits and licenses

Inspired by [alesanfra/dlib-wheels](https://github.com/alesanfra/dlib-wheels). [MIT license](LICENSE) · [Third-party notices](THIRD_PARTY_LICENSES.md)
