# Libre Closet for old CPUs

Fork of [Lazztech/Libre-Closet](https://github.com/Lazztech/Libre-Closet) because the official Docker image does not start on x86-64 CPUs without SSE4.2.

## Customizations

On these CPUs (for example Core 2 or Pentium Dual-Core) the official image crashes at startup:

```
Illegal instruction (core dumped)
exited with code 132
```

The crash comes from `sharp`, the image processing library. Its prebuilt binaries use SSE4 instructions.

This fork adds `docker/Dockerfile.legacy-cpu`, with these differences from the official Dockerfile:

- the base image is Alpine instead of Debian, because Alpine packages support old CPUs
- `sharp` is compiled against the `libvips` package from Alpine
- the prebuilt `sharp` binaries are removed

The application code is the same as the official `v0.6.1` release. The image uses the same port, environment variables and data folder, so it can replace the official image and be replaced by it without changes to the data. When going back, use the same official version or a newer one.

If your CPU supports SSE4.2, use the official image. To check:

```sh
grep -m1 -o sse4_2 /proc/cpuinfo
```

No output means that you need this fork.

## Deploy

Build and push the image:

```sh
git clone -b legacy-cpu https://github.com/Favo02/Libre-Closet.git
cd Libre-Closet
docker build -f docker/Dockerfile.legacy-cpu -t ghcr.io/favo02/libre-closet:0.6.1-legacy-cpu .
docker push ghcr.io/favo02/libre-closet:0.6.1-legacy-cpu
```

Then change the image in your docker compose file:

```yaml
image: ghcr.io/favo02/libre-closet:0.6.1-legacy-cpu
```
