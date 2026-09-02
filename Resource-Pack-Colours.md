Any block can be given a light colour with a JSON file, including blocks this mod has no knowledge of. The colours shipped for vanilla blocks live in a file of exactly the same kind and may be overridden the same way.

## File location

```
assets/<namespace>/contraptionlights/light_colors/<name>.json
```

Every namespace is scanned and every file in that directory is read, so a mod may ship one inside its own jar with no dependency on Contraption Lights and no coordination. The file name is not significant. Resource packs override in the usual order, and F3+T applies changes without a restart.

Each file is an object with a `values` array.

```json
{
  "values": [
    { "block": "#examplemod:cage_lamps", "color": "warm" },
    { "block": "examplemod:blue_cage_lamp", "color": "#30FFFF" },
    { "block": "examplemod:red_cage_lamp",
      "from_texture": "examplemod:block/cage_lamp/bulb_red" },
    { "block": "minecraft:trial_spawner", "state": { "ominous": "true" }, "color": "#33D9FF" }
  ]
}
```

That file gives a family of caged lamps a warm glow and then overrides two of them, one with an explicit colour and one by naming the texture of the bulb inside the cage for measurement. The final entry colours an ominous trial spawner without affecting an ordinary one.

## Fields

| Field | Required | Meaning |
| --- | --- | --- |
| `block` | yes, unless `behavior` | A block id, or `#namespace:tag` to match a block tag. An unknown block id is an error; an unknown tag is not, since the tag may belong to a mod that is absent. |
| `behavior` | instead of `block` | Colours a light originating from no block. See [lights with no block](#lights-with-no-block). |
| `color` | one of these two | `#RRGGBB`, the keywords `warm` or `white`, the keyword `rainbow`, or a cycle object. See [cycling colours](#cycling-colours). |
| `from_texture` | one of these two | A texture id to measure in place of an explicit colour, for cases where the emissive sprite is known but its colour is not. Averaged by the procedure in [derivation from a texture](How-Colours-Work#derivation-from-a-texture), so a largely grey sprite resolves to white. |
| `state` | no | Restricts the entry to blocks whose blockstate properties hold these values. Values are written as strings, numbers and booleans included. |
| `condition` | no | Restricts the entry to a setting being enabled. The only condition is `colorful_candles`. |
| `priority` | no | Breaks ties between entries of equal specificity. Higher wins, default 0. |

`#RRGGBB` must be exactly six hex digits. The leading `#` is optional.

Only the hue is used, and the value is normalised as it is read, so `#884422` and `#FF8844` are stored identically. See [a colour is a hue](How-Colours-Work#a-colour-is-a-hue-not-a-brightness).

## Entry precedence

Where several entries match one block, the most specific wins.

| Entry | Specificity |
| --- | --- |
| Block id with `state` | 3 |
| Block id | 2 |
| Tag with `state` | 1 |
| Tag | 0 |

This is what prevents the two named lamps above from being overridden by the tag they belong to. Entries of equal specificity are settled by the higher `priority`, and entries of equal priority by whichever loaded last, which follows resource pack order. A block matched by nothing falls through to texture derivation.

Specificity is determined by the shape of an entry, not by the number of properties `state` names. One property and four properties are equally specific, so `priority` is the only way to separate two entries that both name `state` on the same block.

## Cycling colours

A `color` of `rainbow` moves a block through the spectrum. An object defines an arbitrary cycle.

```json
{
  "values": [
    { "block": "examplemod:disco_lamp", "color": "rainbow" },
    { "block": "examplemod:hearth", "color": { "cycle": ["#FF7B2E", "#FF3C00"], "period": 60 } }
  ]
}
```

| Field | Default | Meaning |
| --- | --- | --- |
| `cycle` | required | The colours to move between, in order, looping back to the first. Two colours produce a fade back and forth. |
| `period` | 200 | Ticks per full loop. Must be at least 1. |

The colour is the only thing that moves. Brightness is constant, which is what allows the change with no chunk rebuild, and a cycling light blends with fixed lights and with the other cycle exactly as two fixed lights do.

**Two cycles may be loaded at once.** Any number of blocks may share either, and blocks sharing a cycle move together, in step. Two entries count as the same cycle when their colours and their period are both identical, so `rainbow` used a hundred times still occupies one slot. A third distinct cycle is loaded at the average of its own colours instead of moving, and a log line names the block it belonged to.

The `animatedLightColors` setting disables all of this, holding every cycling light at the average of its own colours.

## Lights with no block

A mod may light the world through LambDynamicLights with no glowing block behind it: a flashlight, a searchlight, a beam. These glow warm by default, and an entry with `behavior` in place of `block` assigns one a colour.

```json
{
  "values": [
    { "behavior": "*", "color": "#FFEEDD" },
    { "behavior": "com.example.mod.light.FlashlightBehavior", "color": "white" }
  ]
}
```

The target is `*` for every such light at once, or the fully qualified Java class name of one of them, which the mod that adds it will know. A named class takes precedence over `*`, and ties are settled by `priority` then load order.

Only `color` and `priority` apply. A behaviour entry may not use `from_texture`, there being no model to read, and may not also carry `block`. Cycles are available here and occupy the same two slots.

## Rejected entries

A rejected entry never fails the reload. It is skipped individually, the log names the file and the fault, and an on-screen message reports how many were dropped. A blockstate property or value that does not exist is reported the same way, with the valid names listed.

Rejection cases:

- An unknown block id, so that a typo does not silently do nothing.
- A `state` naming a property the block does not have, or a value that property cannot take.
- An entry with neither `color` nor `from_texture`.
- A `color` that is not six hex digits, a keyword, or a cycle object.
- A `period` of zero or less.
- An unknown `condition`.
- A `behavior` that is neither `*` nor a string containing a dot, since it cannot be a class name.
