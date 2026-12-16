# amiberry-docker-aarch64

> **Retired.** Amiberry and Amiberry-Lite no longer build with this image. Their CI uses the official `debian:<release>` images and installs the build dependencies in the job (the `build-debian` job in [Amiberry's workflow](https://github.com/BlitterStudio/amiberry/blob/master/.github/workflows/c-cpp.yml) and [Amiberry-Lite's](https://github.com/BlitterStudio/amiberry-lite/blob/master/.github/workflows/c-cpp.yml)). arm64 builds run natively on GitHub's arm64 runners. The image is no longer rebuilt.

A Dockerfile which creates an image with all requirements to cross-compile Amiberry for the `aarch64` platform (e.g. Raspberry Pi 64-bit) on an x86_64 host.

The image is based on Debian and includes all Amiberry dependencies (e.g. SDL2, SDL2-image, etc). Supported Debian versions: `bookworm`, `trixie` (see tags below).

The full image is available on DockerHub: <https://hub.docker.com/repository/docker/midwan/amiberry-debian-aarch64>

## Usage

To use the latest Trixie-based image:

```bash
docker run --rm -it -v <dir-you-cloned-amiberry-into>:/build midwan/amiberry-debian-aarch64:latest
```

To use a specific Debian version:

```bash
docker run --rm -it -v <dir-you-cloned-amiberry-into>:/build midwan/amiberry-debian-aarch64:bookworm

docker run --rm -it -v <dir-you-cloned-amiberry-into>:/build midwan/amiberry-debian-aarch64:trixie
```

Then you can proceed to compile Amiberry with the relevant toolchain file, e.g.:

```bash
cmake -DCMAKE_TOOLCHAIN_FILE=cmake/Toolchain-aarch64-linux-gnu.cmake -B build && cmake --build build
```

## Building the image locally

To build the image yourself for a specific Debian release:

```bash
docker build --build-arg debian_release=bookworm -t amiberry-debian-aarch64:bookworm .
```

## CI/CD

Images are automatically built and pushed to DockerHub via GitHub Actions on every push to `main` and on a daily schedule.
