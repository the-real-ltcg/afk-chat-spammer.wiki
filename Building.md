# Building

Requires **JDK 25**.

```sh
git clone https://github.com/the-real-ltcg/afk-chat-spammer.git
cd afk-chat-spammer
./gradlew build
```

This builds all four platform/version combinations:

- `fabric-26.2/build/libs/afk-chat-spammer-fabric-26.2-<version>.jar`
- `fabric-26.1/build/libs/afk-chat-spammer-fabric-26.1-<version>.jar`
- `neoforge-26.2/build/libs/afk-chat-spammer-neoforge-26.2-<version>.jar`
- `neoforge-26.1/build/libs/afk-chat-spammer-neoforge-26.1-<version>.jar`

Build just one with, e.g., `./gradlew :fabric-26.2:build` or `./gradlew :neoforge-26.1:build`.

## Project layout

- `common/` — shared platform-agnostic logic (config, spam timer). Not a Gradle module; its
  sources are compiled directly into every platform jar.
- `fabric/` — shared Fabric source + `fabric.mod.json` template, identical across both MC
  versions. Not a Gradle module.
- `neoforge/` — shared NeoForge source + `neoforge.mods.toml` template, identical across both MC
  versions. Not a Gradle module.
- `fabric-26.2/`, `fabric-26.1/`, `neoforge-26.2/`, `neoforge-26.1/` — the actual buildable Gradle
  modules. Each is just a `build.gradle` pointing its source sets at the shared folders above,
  with that version's dependency coordinates (Minecraft, Fabric API / NeoForge, Cloth Config, Mod
  Menu). Adding a new Minecraft version means adding one more of these small build.gradle files —
  no source duplication needed, since the Fabric/NeoForge API surface used by this mod is
  identical across 26.1.2 and 26.2.

## Adding a Minecraft version

1. Add a `mcXXX_*` block of dependency coordinates to the root `gradle.properties` (Minecraft
   version, Fabric API version, NeoForge version, Cloth Config version, Mod Menu version — check
   each on Modrinth's API directly, e.g.
   `api.modrinth.com/v2/project/fabric-api/version?game_versions=["26.x"]`, since WebSearch
   summaries for brand-new Minecraft versions are unreliable).
2. Copy `fabric-26.2/build.gradle` and `neoforge-26.2/build.gradle` into new `fabric-XX.X/` and
   `neoforge-XX.X/` folders, swapping the property prefix.
3. Add both to `settings.gradle`.
