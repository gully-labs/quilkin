<!-- gully-header:start (generated: gully-labs/.github brand/readme, do not edit by hand) -->
<a href="https://gullystudio.xyz">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/quilkin-dark-narrow.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/quilkin-light-narrow.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/quilkin-dark.svg">
    <img alt="Gully Studio: quilkin. UDP proxy for game servers. The UDP proxy for Gully Studio game servers." src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/quilkin-light.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://gullystudio.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/studio/site-dark.svg"><img alt="Website: gullystudio.xyz" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/studio/site-light.svg" height="40"></picture></a>
  <a href="https://docs.gullystudio.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/studio/docs-dark.svg"><img alt="Gully Studio docs" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/studio/docs-light.svg" height="40"></picture></a>
  <a href="https://github.com/gully-labs"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/studio/github-dark.svg"><img alt="Gully Labs on GitHub" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/studio/github-light.svg" height="40"></picture></a>
</p>

<p align="center"><sub>A Gully Studio fork of <a href="https://github.com/EmbarkStudios/quilkin">EmbarkStudios/quilkin</a>, maintained by <a href="https://gullylabs.xyz">Gully Labs</a>. Used under its Apache-2.0 licence; the upstream LICENSE, copyright and attribution notices are kept unchanged. The upstream README follows below as published. Not affiliated with or endorsed by EmbarkStudios.</sub></p>

---
<!-- gully-header:end -->

<p  align="center">
    <img src="./docs/logos/logo-white.png" alt="Quilkin logo" height="220">
</p>

[![GitHub](https://img.shields.io/github/license/EmbarkStudios/quilkin)](./LICENSE)
[![Container image](https://img.shields.io/badge/ghcr.io-embarkstudios%2Fquilkin-2496ed)](https://github.com/EmbarkStudios/quilkin/pkgs/container/quilkin)
[![Release](https://img.shields.io/github/v/release/EmbarkStudios/quilkin)](https://github.com/EmbarkStudios/quilkin/releases)
[![Discord](https://img.shields.io/discord/773975408265134100)](https://discord.gg/mfBNZjBDnc)

Quilkin is a non-transparent UDP proxy specifically designed for use with large scale multiplayer dedicated game
servers deployments that ensures security, access control, telemetry data, metrics and more without the end user
having to custom build and integrate this functionality into their game clients and servers directly.

## Announcements

* [Embark Studios: Say hi to Quilkin, an open-source UDP proxy](https://medium.com/embarkstudios/say-hi-to-quilkin-an-open-source-udp-proxy-88577c795204)
* [Google Cloud: Introducing Quilkin: open-source UDP proxies built for game server communication](https://cloud.google.com/blog/products/gaming/introducing-quilkin)

## Project State

Project is currently in *beta* status, meaning that it is being actively developed, and being used in production
systems, but that the API may break and functionality may be changed or removed between releases.

## Documentation

### Development

> This documentation is for the development version of Quilkin, currently active on the `main` branch. To view the
> documentation for a specific release, see `https://embarkstudios.github.io/quilkin/<tag>/book/`.

* [Guide](https://embarkstudios.github.io/quilkin/main/book/)
* [Api](https://embarkstudios.github.io/quilkin/main/api/quilkin/)
* [Macros](https://embarkstudios.github.io/quilkin/main/api/quilkin_macros/)

## Code of Conduct

Participation in this project comes under the [Contributor Covenant Code of Conduct](code-of-conduct.md)

## Development and Contribution

Please read the [contributing](CONTRIBUTING.md) guide for directions on writing code and submitting Pull Requests.

Quilkin is in active development - we would love your help in shaping its future!

## Community

There are lots of ways to engage with the Quilkin community:

* Here on [Github](https://github.com/EmbarkStudios/quilkin) via
  [issues](https://github.com/EmbarkStudios/quilkin/issues) and
  [pull requests](https://github.com/EmbarkStudios/quilkin/pulls).
* Join our [Discord chat server](https://discord.gg/mfBNZjBDnc).

## Credits

Many concepts and architectural decisions were initially inspired by [Envoy Proxy](https://www.envoyproxy.io/).
Huge thanks to that team for the inspiration they provided with all their hard work.

## Licence

Apache 2.0

<img src="./docs/logos/mascot.png" alt="Quilly, the Quilkin mascot" height="200" align="right">


<!-- gully-footer:start -->
---

<p align="center">
  <a href="https://gullylabs.xyz">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/gully-labs-powered-by-dark.svg">
      <img alt="Powered by Gully Labs" src=".github/assets/gully-labs-powered-by-light.svg" width="256" height="88">
    </picture>
  </a>
</p>
<!-- gully-footer:end -->
