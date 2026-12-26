# Chain Conveyor Chunk Loader

A small NeoForge 1.21.1 mod for [Create](https://modrinth.com/mod/create) 6 that keeps package networks running when nobody is nearby.

It keeps loaded:

- the chunks each **chain conveyor chain** actually passes through (not a big square around every conveyor), and
- the chunk of every **Frogport / package port** on those chains, plus the chunks right next to it, so the Packager or container it feeds stays loaded across chunk borders.

Existing conveyors are picked up the first time their area loads; new ones as soon as they're placed. Added or removed links and ports are picked up within about 5 seconds, broken conveyors release their chunks, and everything is remembered across restarts. Because the chunks are force-loaded through NeoForge, the world keeps ticking even when no players are online.

## Configuration

Server config `chain_conveyor_chunkloader-server.toml` (in each world's `serverconfig` folder):

| Setting | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Turn the chunk loading on or off. |
| `includePorts` | `true` | Also load the chunks of Frogports / package ports on the chains. |

## Requirements

- Minecraft 1.21.1, NeoForge 21.1.x
- Create 6 (optional at load time; without it the mod does nothing)

It only needs to be on the server. Installing it on clients is harmless and makes it work in single-player.

## Building

```
./gradlew build
```

The jar ends up in `build/libs/`.

## License

MIT
