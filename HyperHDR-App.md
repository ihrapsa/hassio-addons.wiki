# HyperHDR App

**Folder:** [`app-hyperhdr`](https://github.com/ihrapsa/hassio-addons/tree/master/app-hyperhdr)

## What it is

[HyperHDR](https://github.com/awawa-dev/HyperHDR) is an open-source, lightweight ambient-lighting implementation — it captures your screen or video output and drives addressable LEDs (e.g. behind a TV) to match the on-screen colors in real time, similar to Philips Hue Ambilight or Hyperion.

This app packages HyperHDR as a Home Assistant Supervisor app so it can be installed and run directly on a Home Assistant host.

## Supported architectures

| Architecture | Supported |
|---|---|
| aarch64 | ✅ Yes |
| amd64 | ✅ Yes |
| armv7 | ❌ Not supported |

## Installation

Follow the general steps in [Installation](Installation), then install the **HyperHDR** app from the store once the repository has been added.

## Credits

This app build is based on work from several upstream projects/maintainers:

- [awawa-dev](https://github.com/awawa-dev/HyperHDR) — HyperHDR itself
- [bradsjm](https://github.com/bradsjm/hassio-addons) — original hassio-addon template this repository is forked from
- [appleimperio](https://github.com/appleimperio/docker-hyperhdr) — HyperHDR Dockerfile this app is based on
- [jessica12ryan](https://github.com/jessica12ryan) — maintains HyperHDR updates for this repository

## Notes

- The repository's Dockerfile-based build is the sole language in the repo (100% Dockerfile), meaning configuration/build logic is expressed via Docker rather than a separate app language.
- For detailed HyperHDR runtime configuration (LED layout, capture device, effects, etc.), refer to the [HyperHDR project documentation](https://github.com/awawa-dev/HyperHDR) itself — this repo only handles packaging/installation for Home Assistant.