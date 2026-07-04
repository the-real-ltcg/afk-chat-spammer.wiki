# Installation

1. Install the matching mod loader for your Minecraft version — **26.2** or **26.1.2**:
   - [Fabric Loader](https://fabricmc.net/use/)
   - [NeoForge](https://neoforged.net/)
   - [Forge](https://files.minecraftforge.net/)

   Quilt is **not currently supported** on either version: as of this release, neither Quilt
   Loader nor Quilted Fabric API (QSL) has a build for Minecraft 26.2 or 26.1.2 yet, so there's no
   way to run Quilt on these Minecraft versions at all right now, independent of this mod.
2. Download the release jar matching your Minecraft version and loader from the
   [Releases](https://github.com/the-real-ltcg/afk-chat-spammer/releases) page and drop it in
   your `mods` folder:
   - `afk-chat-spammer-fabric-26.2-*.jar` / `afk-chat-spammer-neoforge-26.2-*.jar` / `afk-chat-spammer-forge-26.2-*.jar` for MC 26.2
   - `afk-chat-spammer-fabric-26.1-*.jar` / `afk-chat-spammer-neoforge-26.1-*.jar` / `afk-chat-spammer-forge-26.1-*.jar` for MC 26.1.2
3. Install the required dependencies for the config screen (matching the same Minecraft version):
   - [Cloth Config](https://modrinth.com/mod/cloth-config) — **Fabric and NeoForge only**. Cloth
     Config dropped Forge support in late 2024, so the Forge build has its own built-in config
     screen and needs no extra dependency for it.
   - [Fabric API](https://modrinth.com/mod/fabric-api) (Fabric only)
   - [Mod Menu](https://modrinth.com/mod/modmenu) (Fabric only, optional but recommended for the config screen)
4. Launch the game. The mod is client-only — it does not need to be installed on a server.
