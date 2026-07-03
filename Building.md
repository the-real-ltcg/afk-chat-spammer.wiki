# Building

Requires **JDK 25**.

```sh
git clone https://github.com/the-real-ltcg/afk-chat-spammer.git
cd afk-chat-spammer
./gradlew build
```

This builds both platform jars:

- `fabric/build/libs/afk-chat-spammer-fabric-<version>.jar`
- `neoforge/build/libs/afk-chat-spammer-neoforge-<version>.jar`

You can build a single platform with `./gradlew :fabric:build` or `./gradlew :neoforge:build`.

## Project layout

- `common/` — shared platform-agnostic logic (config, spam timer). Not a separate Gradle module;
  its sources are compiled directly into each platform jar.
- `fabric/` — Fabric Loom module: client tick hook, `/afkspam` command, Mod Menu integration.
- `neoforge/` — NeoForge ModDevGradle module: client tick hook, `/afkspam` command, native config
  screen registration.
