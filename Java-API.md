[Resource pack entries](Resource-Pack-Colours) match on ids, tags and blockstates. A colour held anywhere else, such as a dyed bulb in a lamp's block entity, a tint stored on an item, or the kind of fire an entity is burning in, is supplied from Java through this API. The same API also reads colours back out, so a mod can reuse the palette instead of keeping its own copy.

The API is the package `xyz.atmerek.contraptionlights.api`. Nothing outside it is API, and anything else may change without notice.

The API is client side. Nothing in it may be reached from a dedicated server, where the classes behind it do not exist.

Coloured light is off by default, and providers are consulted only while it is on. Testing one starts with `enableColoredLight`, in `config/contraptionlights-client.toml` or in Sodium's Video Settings.

## Overview

| Call | Purpose |
| --- | --- |
| `registerLightColor(Block, LightColorProvider)` | Colours a placed block. See [block colours](#block-colours). |
| `registerLightColor(LightColorProvider)` | The same, for every light-emitting block. |
| `lightColorChanged(Level, BlockPos)` | Reports that a placed block's colour has changed. See [colour changes](#colour-changes). |
| `registerItemLightColor(Item, ItemLightColorProvider)` | Colours an item held, worn, dropped or framed. See [item colours](#item-colours). |
| `registerItemLightColor(ItemLightColorProvider)` | The same, for every item. |
| `registerEntityLightColor(EntityType, EntityLightColorProvider)` | Colours the light of an entity. See [entity colours](#entity-colours). |
| `registerEntityLightColor(EntityLightColorProvider)` | The same, for every entity. |
| `lightColorOf(BlockState)` | Reads the colour of a blockstate. See [reading colours](#reading-colours). |
| `lightColorOf(ItemStack)` | Reads the colour of an item. |
| `isColoredLightEnabled()` | Whether coloured light is currently drawn. |
| `onColorsChanged(Runnable)` | Runs a callback whenever colours may have changed. |

Every provider returns a colour as `0xRRGGBB`, or `PASS` to decline. `PASS` is -1, outside the colour range, so every `0xRRGGBB` value is usable, black included. It was 0 in the 1.5.0 betas, and a mod compiled against one of those must be rebuilt, since the constant is inlined at compile time.

Only the hue of a returned colour is used. It is normalised so its brightest channel is full, and the light level alone determines how bright and how far the light reaches. A returned colour is authoritative: it skips the saturation boost applied during [texture derivation](How-Colours-Work#derivation-from-a-texture).

Within one kind, providers registered for a specific block, item or entity type are consulted before catch-all ones, and among each group the most recently registered comes first. The first answer other than `PASS` wins. There is no means of unregistering; a provider registered during client setup lasts for the session.

## Depending on the API

The jar comes from the Modrinth maven and is needed at compile time only.

```gradle
repositories {
    exclusiveContent {
        forRepository {
            maven {
                name = "Modrinth"
                url = "https://api.modrinth.com/maven"
            }
        }
        filter {
            includeGroup("maven.modrinth")
        }
    }
}

dependencies {
    compileOnly "maven.modrinth:contraption-lights:1.6.2"
}
```

The version is the version number as it appears on the [versions page](https://modrinth.com/mod/contraption-lights/versions).

The dependency is declared optional, with a lower bound on the version:

```toml
[[dependencies.yourmod]]
modId = "contraptionlights"
type = "optional"
versionRange = "[1.6.2,)"
ordering = "NONE"
side = "CLIENT"
```

The lower bound matters. Item and entity providers, the read calls and `onColorsChanged` were added in 1.6.2, and calling one against an older release fails with `NoSuchMethodError` at the point of use. With `versionRange` set, NeoForge refuses to load the combination and names the version required instead. Block providers and `lightColorChanged` date from 1.5.0, so a mod using only those may set `[1.5.0,)`.

Every reference to the API must be confined to a single class in the dependent mod, reached only after a presence check. Loading a class links the types it names, so a check written inside the class that uses the API runs too late and fails with `NoClassDefFoundError` first.

The examples on this page use two classes belonging to the dependent mod. `MyLightColors` is the isolated class, the only one that names an API type. `ModCompat` holds the presence check and must not mention the API at all, since it is read whether Contraption Lights is installed or not.

```java
public final class ModCompat {

    public static final boolean CONTRAPTION_LIGHTS = ModList.get().isLoaded("contraptionlights");
}
```

```java
if (ModCompat.CONTRAPTION_LIGHTS) {
    MyLightColors.register();
}
```

`register()` is called from `FMLClientSetupEvent`, by which point the registries are populated. It is the guarded call above that goes there, not the isolated class itself.

## Block colours

```java
int lightColor(BlockGetter level, BlockPos pos, BlockState state);

default int lightColor(BlockState state, @Nullable CompoundTag nbt) {
    return PASS;
}
```

A `LightColorProvider` colours a placed block from data a blockstate cannot hold, typically its block entity.

```java
public final class MyLightColors {

    public static void register() {
        ContraptionLightsApi.registerLightColor(MY_LAMP.get(), (level, pos, state) -> {
            if (level.getBlockEntity(pos) instanceof MyLampBlockEntity lamp) {
                return lamp.getGlowColor();
            }
            return LightColorProvider.PASS;
        });
    }

    public static void colorChanged(Level level, BlockPos pos) {
        ContraptionLightsApi.lightColorChanged(level, pos);
    }
}
```

The second method is used instead of the first while the block is riding a Create contraption, where there is no live block entity and only its saved data is available. It defaults to `PASS`, so a block on a moving contraption falls back to its palette colour unless the method is implemented.

A [cycling entry](Resource-Pack-Colours#cycling-colours) for the same block outranks a block provider, since the cycle is resolved before any provider is consulted. Every other palette entry ranks below the provider. See [resolution order](How-Colours-Work#resolution-order).

### Provider contract

**Called from the chunk building threads.** A block provider must be thread safe, must not modify the world, and must return quickly. It runs once per light-emitting block per section rebuild, so it is a hot path: a map lookup and a field read is the right shape, traversing a structure is not.

**The position may not be loaded.** Reading a block entity that another thread is replacing can throw. A provider that throws is logged once and treated as `PASS` for that block, so a fault shows up as a wrong colour rather than a crash. That is a backstop, not a substitute for handling the case.

**The colour must be stable.** A colour that changes on its own has to be reported at every step, and each report rebuilds the surrounding sections. A colour that moves continuously belongs in a JSON [cycle](Resource-Pack-Colours#cycling-colours), which changes with no rebuild at all.

**Colour only.** A provider decides the colour of a light, never its brightness or whether it exists. A light level held in block entity data is a separate mechanism, handled by the auxiliary light manager rather than by this API.

### Colour changes

A change to block entity data is not a block change. Nothing marks the surrounding sections for redrawing, so a light whose colour lives in block data keeps its old colour until something unrelated rebuilds the section, which on a settled base can take a very long time.

**Reporting the change is the job of the mod that owns the block.** Nothing is polled, and a provider that starts returning a new colour without reporting it is simply not asked again.

`lightColorChanged(level, pos)` marks the surrounding sections for redrawing. The reach comes from the block's own light level, and a block riding a Sable sub-level is covered too. A call where the colour turns out unchanged costs nothing, so the call belongs at every site that might have altered the colour, not only the one that certainly did. `onDataPacket` is the usual site, since a colour usually arrives from the server.

```java
@Override
public void onDataPacket(Connection connection, ClientboundBlockEntityDataPacket packet, HolderLookup.Provider registries) {
    super.onDataPacket(connection, packet, registries);
    if (ModCompat.CONTRAPTION_LIGHTS) {
        MyLightColors.colorChanged(level, worldPosition);
    }
}
```

The block entity names no API type, so it calls `MyLightColors` rather than the API itself, behind the same presence check.

A colour that depends only on the blockstate needs none of this. A blockstate change is a block change and redraws on its own, which covers a light level driven by `Properties.lightLevel` and any colour written as a blockstate property.

## Item colours

```java
int lightColor(ItemStack stack, @Nullable Entity holder);
```

An `ItemLightColorProvider` colours an item from its stack, typically from a data component. It applies wherever an item is a light source on its own: held in either hand, worn in an armour, Curios or Accessories slot, lying on the ground, or shown in an item frame. Without one, an item takes its colour from an [item entry](Resource-Pack-Colours#entities-and-items) or from the palette colour of its block form, so a block whose colour lives in its data would glow its palette colour while carried.

```java
ContraptionLightsApi.registerItemLightColor(MY_LAMP_ITEM.get(), (stack, holder) -> {
    DyeColor dye = stack.get(MY_DYE_COMPONENT.get());
    return dye == null ? ItemLightColorProvider.PASS : dye.getTextureDiffuseColor() & 0xFFFFFF;
});
```

`holder` is the entity the stack belongs to: the living entity holding or wearing it, the `ItemEntity` of a dropped stack, or the `ItemFrame` showing it. It is `null` when the colour is read through `lightColorOf(ItemStack)`. The holder allows a colour that depends on use rather than on the stack, such as a bow that another mod lights up while it is drawn, coloured by the arrow nocked:

```java
ContraptionLightsApi.registerItemLightColor(Items.BOW, (stack, holder) -> {
    if (holder instanceof LivingEntity living && living.isUsingItem() && living.getUseItem() == stack
            && living.getProjectile(stack).is(Items.SPECTRAL_ARROW)) {
        return 0xFFE14D;
    }
    return ItemLightColorProvider.PASS;
});
```

An item provider outranks every palette entry for the item, cycles included.

When an entity carries several lit items, the one with the highest emission decides its colour. For an item answered by a provider, the emission is that of its item entry, or else the light level of its block form, or else 8, the default of an item entry.

A provider is asked about every stack an entity with a light holds or wears, lit or not, so it returns `PASS` for any stack that is not a light source of its own. Otherwise an ordinary item in the off hand could recolour the torch in the main hand. Item providers are called on the client thread once per tick for each entity that has a light, and from `lightColorOf(ItemStack)` on whichever thread calls it, so they follow the same rules as block providers: thread safe, quick, and with no side effects. A provider that throws is logged once and is not consulted again for the rest of the session.

No change needs reporting. A carried item's colour is read afresh every tick, so a change to the stack or to the holder shows on the next tick.

## Entity colours

```java
int lightColor(Entity entity);
```

An `EntityLightColorProvider` colours the light that travels with an entity: a projectile carrying a lit block, an entity burning in a modded fire, a creature whose glow depends on its data.

```java
ContraptionLightsApi.registerEntityLightColor(MY_PROJECTILE.get(), entity -> {
    if (entity instanceof MyProjectile projectile) {
        return ContraptionLightsApi.lightColorOf(projectile.getCarriedItem());
    }
    return EntityLightColorProvider.PASS;
});
```

An entity provider is consulted before everything else about the entity, including the [`burning`](Resource-Pack-Colours#lights-with-no-block) colour, so a mod with its own fire types can return the colour of the fire an entity is in and `PASS` the rest of the time. After a `PASS` the usual order applies: `burning`, then the carried or contained item, then the entity type's entry.

Entity providers are called on the client thread once per tick for every entity that has a light. No change needs reporting, since the next tick reads the colour afresh. The cost rule still holds: a field read, not a search. A provider that throws is logged once and is not consulted again for the rest of the session.

A provider only colours a light. The entity must already be a light source to LambDynamicLights, which decides whether and how brightly it glows; an entity without a light is never passed to a provider.

## Reading colours

```java
int lightColorOf(BlockState state);
int lightColorOf(ItemStack stack);
boolean isColoredLightEnabled();
void onColorsChanged(Runnable listener);
```

`lightColorOf` returns the colour Contraption Lights would give a blockstate or an item, as `0xRRGGBB` with the brightest channel at 255, or `PASS` when there is none. The answer takes [resource pack entries](Resource-Pack-Colours), player settings such as colourful candles, and [texture derivation](How-Colours-Work#derivation-from-a-texture) into account.

- **Blockstates.** Block providers are not consulted, since a blockstate alone has no position or block entity to pass them. A blockstate that emits light, or that a palette entry names, is answered whether lit or not, so the lit and unlit forms of a candle can both be asked. Any other blockstate returns `PASS` rather than a guessed colour.
- **Items.** Item providers are consulted first, with no holder. An item with no provider answer, no item entry and no light of its own returns `PASS`. Called from inside an item provider, `lightColorOf(ItemStack)` skips item providers and returns the resource pack colour alone, so a provider can fall back to it or adjust it.
- **Cycles.** A cycling entry returns the colour of the cycle at the moment of the call.

Both calls are cheap and safe from any client thread, including inside a provider. Both return `PASS` while coloured light is off.

`isColoredLightEnabled()` reports whether coloured light is currently drawn. It is false on a dedicated server, while the option is off, and while an Iris shader pack is in use. A mod can check it to skip colour work of its own.

`onColorsChanged(listener)` registers a callback for any change that may alter the colours above: a resource reload, a tag reload, a change to a colour setting, coloured light being switched on or off, and an Iris shader pack being loaded or unloaded while it is on. It runs on the client thread, during the client tick that follows the change, once per tick however many changes happened. A mod that caches the results of `lightColorOf` clears its cache here. A listener that throws is logged once and keeps being called.

```java
ContraptionLightsApi.onColorsChanged(CANDLE_COLORS::clear);
```

## Limits

- **Block providers apply to placed blocks only,** plus blocks on Create contraptions through the second method. The same block carried as an item is coloured by an item provider, not a block provider, so a block whose colour lives in its data needs both to look the same in hand and in place.
- **Entity and item providers only colour existing lights.** What emits light, and how much, is decided by LambDynamicLights and by the block or item itself.
- **No unregistering.** Providers and listeners last for the session.
