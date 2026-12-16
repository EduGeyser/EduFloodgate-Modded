[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

# EduFloodgate-Modded

EduFloodgate-Modded is EduFloodgate for Fabric and NeoForge servers, forked from [Floodgate-Modded](https://github.com/GeyserMC/Floodgate-Modded). It lets Minecraft: Education Edition players join online-mode Java servers through [EduGeyser](https://github.com/EduGeyser/EduGeyser) and keeps what Floodgate does for Bedrock Edition players.

> [!WARNING]
> EduFloodgate-Modded is an independent fork of Floodgate-Modded. It isn't made by GeyserMC and isn't affiliated with GeyserMC or Microsoft. Please don't ask GeyserMC for help with EduFloodgate or EduGeyser, because they can't help you. Ask on the [EduGeyser Discord](https://edugeyser.org/discord) instead.

Website and documentation: [edugeyser.org](https://edugeyser.org)

## Platforms

EduFloodgate-Modded builds for Fabric and NeoForge. For Spigot, BungeeCord, and Velocity servers, use [EduFloodgate](https://github.com/EduGeyser/EduFloodgate).

## Downloads

Get `edufloodgate-fabric.jar` and `edufloodgate-neoforge.jar` from the [download page](https://edugeyser.org/download) or from [GitHub Releases](https://github.com/EduGeyser/EduFloodgate-Modded/releases).

## Setting Up

- [EduFloodgate Setup](https://edugeyser.org/wiki/floodgate/setup)
- [Education Players](https://edugeyser.org/wiki/floodgate/education) for Education usernames, UUIDs, whitelisting, and linking
- [Features](https://edugeyser.org/wiki/floodgate/features) and [Floodgate API](https://edugeyser.org/wiki/floodgate/api)
- [EduGeyser Setup](https://edugeyser.org/wiki/geyser/setup) for the EduGeyser side

The rest of the [EduFloodgate wiki](https://edugeyser.org/wiki/floodgate/) covers what EduFloodgate shares with upstream.

## Support

- Discord: https://edugeyser.org/discord
- Bug reports and feature requests: [GitHub Issues](https://github.com/EduGeyser/EduFloodgate-Modded/issues)

## Compiling

EduFloodgate-Modded resolves EduFloodgate's `core` and `api` artifacts (pinned in `gradle/libs.versions.toml`) from this repository's `maven-repo` branch, or from your local Maven repository first if you published local builds there.

1. Build with JDK 27: `./gradlew build` (on Windows `gradlew build`).
2. The jars are in `fabric/build/libs/edufloodgate-fabric.jar` and `neoforge/build/libs/edufloodgate-neoforge.jar`.

## Contributing

Contributions are welcome. Open an issue or a pull request on GitHub, or reach out on [Discord](https://edugeyser.org/discord).

## Credits

EduFloodgate-Modded is a fork of [Floodgate-Modded](https://github.com/GeyserMC/Floodgate-Modded), part of the [GeyserMC](https://geysermc.org) project.

EduFloodgate-Modded is licensed under the [MIT License](LICENSE).
