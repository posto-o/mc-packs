# Jolly Items 1.0.0

The SMP runs Minecraft Java 26.3 with Fabric Loader 0.20.1 and Fabric API 0.170.0+26.3. Players can join with a vanilla client and accept the required resource pack.

## Downloads

- [Server bundle](https://raw.githubusercontent.com/posto-o/mc-packs/main/releases/1.0.0/Jolly-Production-1.0.0-26.3.zip) includes the server mod, both disc datapacks, the resource pack and checksums.
- [Resource pack](https://raw.githubusercontent.com/posto-o/mc-packs/main/releases/1.0.0/Jolly-Resources-26.3.zip) is the exact ZIP served to players.

## Server setup

Back up the stopped server before installing. Copy the JAR from `mods/` to the server's `mods/` directory and the two ZIPs from `datapacks/` to `world/datapacks/`. Remove the legacy combined and recipe-command packs if present.

The resource pack is published. Use these settings in `server.properties`. The staging and rollback URLs in the bundled guide predate publication.

```properties
require-resource-pack=true
resource-pack=https://raw.githubusercontent.com/posto-o/mc-packs/main/releases/1.0.0/Jolly-Resources-26.3.zip
resource-pack-sha1=77edc275ec9dfefe3dc14f0f9c363cf11f09952e
```

Restart the server. Recipes unlock automatically. Operators can grant all 17 recipes to online players with `/function jolly:give_recipes`.
