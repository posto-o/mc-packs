# Jolly Items 1.0.3

The SMP runs Minecraft Java 26.3 with Fabric Loader 0.20.1 and Fabric API 0.170.0+26.3. Use Minecraft 26.3. In Modrinth, open profile settings, select Installation, Edit, then 26.3. Go back and select Update all. Players can join with a vanilla 26.3 client and accept the required resource pack.

## Downloads

- [Server bundle](https://raw.githubusercontent.com/posto-o/mc-packs/main/releases/1.0.3/Jolly-Production-1.0.3-26.3.zip) includes the server mod, both disc datapacks, the resource pack and checksums.
- [Resource pack](https://raw.githubusercontent.com/posto-o/mc-packs/main/releases/1.0.3/Jolly-Resources-26.3.zip) is the exact ZIP served to players.

## Server setup

Back up the stopped server before installing. Copy the JAR from `mods/` to the server's `mods/` directory and the two ZIPs from `datapacks/` to `world/datapacks/`. Remove the legacy combined and recipe-command packs if present.

The resource pack is published. Use these settings in `server.properties`. The staging and rollback URLs in the bundled guide predate publication.

```properties
allow-flight=true
require-resource-pack=true
resource-pack=https://raw.githubusercontent.com/posto-o/mc-packs/main/releases/1.0.3/Jolly-Resources-26.3.zip
resource-pack-sha1=e7aa249783265a02c145967e2bd936df6569faa3
```

Restart the server. Recipes unlock automatically. Operators can grant all 17 recipes to online players with `/function jolly:give_recipes`.

