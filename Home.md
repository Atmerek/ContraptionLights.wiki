# Light colours

Contraption Lights can make every glowing block light the world in its own colour. A torch glows warm, a soul lantern blue, a redstone torch red, and overlapping lights blend. This wiki documents how a colour is decided and the three ways to give a block one of your own.

Coloured light is off by default. Turn on `enableColoredLight` in the client config, or in Video Settings if you use Sodium.

## Which method do I need

| You want to | Use |
| --- | --- |
| Colour a block, or a whole family of blocks, by id or block tag | [Resource pack colours](Resource-Pack-Colours) |
| Colour a blockstate differently from its neighbours in the same block | [Resource pack colours](Resource-Pack-Colours), `state` field |
| Make a block fade between colours over time | [Resource pack colours](Resource-Pack-Colours), `cycle` |
| Colour a light that has no block behind it, such as a flashlight from another mod | [Resource pack colours](Resource-Pack-Colours), `behavior` |
| Colour a block whose colour lives in block entity data, an item it holds, or a machine it is attached to | [Java API](Java-API) |
| Understand why a block already glows the colour it does | [How colours work](How-Colours-Work) |

The resource pack route needs no dependency on this mod, no Java, and no coordination: a mod can ship the file inside its own jar and it is picked up if a player happens to install both. Reach for the Java API only when the colour cannot be written down as a function of the blockstate.

## Pages

- **[How colours work](How-Colours-Work)** covers what a colour actually means to the mod, the order every source is consulted in, how a colour is guessed for blocks nothing has claimed, and the settings that change all of it.
- **[Resource pack colours](Resource-Pack-Colours)** is the full reference for the JSON format: every field, how competing entries are resolved, cycling colours, behaviour lights, and what happens to a broken entry.
- **[Java API](Java-API)** is the reference for supplying a colour from code.

## Reporting a wrong colour

Open an issue at [Atmerek/ContraptionLights](https://github.com/Atmerek/ContraptionLights/issues) with the block and a screenshot. If a block from another mod looks wrong rather than every block looking wrong, the mod most likely has no colour on file for it and is guessing from its texture, which [How colours work](How-Colours-Work) explains.
