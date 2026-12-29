# Third-party licenses

The [MIT license](LICENSE) covers this repository's original build scripts and documentation. The software distributed in the wheels retains its upstream licenses.

## dlib

[dlib](https://github.com/davisking/dlib) by Davis E. King and contributors is distributed under the [Boost Software License 1.0](https://github.com/davisking/dlib/blob/master/dlib/LICENSE.txt).

## macOS image libraries

The [macOS build](.github/workflows/build.yaml) targets Apple Silicon and statically links the following libraries. The build collects their notices in `LICENSE-image-libs.txt` for inclusion in the wheel.

| Library | Version | Upstream notices |
| --- | --- | --- |
| [giflib](https://giflib.sourceforge.net/) | 6.1.3 | MIT license in `COPYING` |
| [libpng](https://www.libpng.org/pub/png/libpng.html) | 1.6.59 | [PNG Reference Library License v2](https://github.com/pnggroup/libpng/blob/v1.6.59/LICENSE) |
| [libjpeg-turbo](https://libjpeg-turbo.org/) | 3.2.2 | [License overview](https://github.com/libjpeg-turbo/libjpeg-turbo/blob/3.2.2/LICENSE.md) and [IJG license](https://github.com/libjpeg-turbo/libjpeg-turbo/blob/3.2.2/README.ijg) |

This software is based in part on the work of the Independent JPEG Group.

Dependencies can vary by platform and release. This project is independent of the upstream maintainers.
