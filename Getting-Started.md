# Getting Started

> Applies to Vault Drawers 0.0.0-beta.9 for Minecraft 26.2 (NeoForge).

## Requirements

| | |
| --- | --- |
| Minecraft | **26.2** |
| Loader | NeoForge 26.2.0.57+ |
| Java | 25+ |
| **Required mods** | **none** |

Java 25 — note this is higher than the 1.21.1 line, because 26.2 requires it.

## What this mod is

A **faithful port of [Storage Drawers](https://www.curseforge.com/minecraft/mc-mods/storage-drawers)
by Texelsaur** to Minecraft 26.2 / NeoForge 26.2.0.57.

It is not a fork with new features. It is the same mod, adapted to a newer Minecraft. All original
assets, code logic and design belong to Texelsaur. See
[Credits and License](Credits-and-License).

## Install it

1. NeoForge 26.2.0.57 or newer.
2. Drop the JAR in `mods/`.
3. Nothing else is required. The five integrations are all optional.

## First drawer

**Craft a drawer: wood planks + chest → Basic Drawer.**

Then:

1. **Place it.** A drawer faces the player when placed, so put it down where you want to open it.
2. **Store items.** Right-click with the item, or feed it from hoppers and pipes.
3. **Upgrade it.** Right-click the drawer with an upgrade item.
4. **Trim it.** Craft trim and apply it for decoration.
5. **Scale up.** Place a Controller, link Controller Slaves, and connect your drawers to it.

## Why a drawer beats a chest

A chest tells you nothing until you empty it. A drawer shows its contents on the front face, one
compartment per item type, so a glance tells you what is there and what is running low.

That is the whole idea, and everything else — upgrades, controllers, compacting — extends it.

## Reading the front face

Each compartment displays **how full it is**, so you can spot the nearly-empty one without opening
anything. With many drawers in view that is the difference between finding the item in one second and
raiding four chests.

## The variants

There is more than one drawer. See [Drawer Blocks](Drawer-Blocks) for the full breakdown — 1, 2 and 4
compartment counts, full and half heights, all 11 wood types, plus trim.

## Scaling up

A single drawer is small. The **Controller** links up to **512** of them through Controller Slaves and
gives you one interface for the whole network. See [The Controller Network](The-Controller-Network).

## Configuration

```
<gamedir>/config/vault-drawers-common.v2.toml
<gamedir>/config/vault_drawers_client.toml
```

The naming of those two is inconsistent with each other, and the `.v2` in the first is part of the
filename. See [Configuration](Configuration).

Nothing needs changing. See [Configuration](Configuration) for every option.

## Uninstalling

Remove the JAR. **Before you do**, remember that any drawers you have placed, and any items inside
them, go with it. Empty the network first — there is no way to recover items from an orphaned drawer
after the mod is gone.
