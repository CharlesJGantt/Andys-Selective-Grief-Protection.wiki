# Features and configuration

Explosion presets include Vanilla, Creeper Safe, Mob Explosion Safe, Survival Balanced, Build Safe and Full Protection. Choose source-specific block filtering, All/Critical/Storage/Redstone/Custom categories, and separate dimension rules. Optional entity damage prevention is off by default and depends on the hurt event's source. Beds/anchors without a source use Unknown.

<!-- screenshot:04:start -->
> **Screenshot 04 — Selective explosion protection**
>
> Pending capture: Protected construction beside explosion damage outside the footprint. Use Ward scope for this demonstration.
>
> File: `04-selective-explosions.png`
<!-- screenshot:04:end -->

Runes have square footprints with tier radius caps 16/32/64/128/256. Radius 16 means 33×33. Height is fixed at Y−20 through Y+20 inclusive. Tier II costs 1 Diamond Block, 8 Crying Obsidian and 8 Amethyst Blocks; Tier III costs 4 Netherite Ingots, 8 Diamond Blocks and 8 Echo Shards; Tier IV costs 1 Nether Star, 2 Netherite Blocks, 16 Diamond Blocks and 16 Echo Shards; Tier V costs 2 Nether Stars, 4 Netherite Blocks, 32 Diamond Blocks and 32 Echo Shards. Pay near the placed rune. Breaking resets the dropped block to Tier I.

<!-- screenshot:07:start -->
> **Screenshot 07 — Rune upgrades**
>
> Pending capture: Upgrade menu showing the next tier, maximum radius and material cost.
>
> File: `07-rune-upgrades.png`
<!-- screenshot:07:end -->

Default Base player protection restricts build, break, containers, item use, entity interactions and attacks; ordinary interaction and PvP remain open. Presets and custom restrictions are available. Visitor/Friend/Builder/Technician/Manager roles provide action permissions; only owner/operator can remove, transfer or change membership. A Manager can configure the rune. Membership uses the selected player's persistent identity.

<!-- screenshot:05:start -->
> **Screenshot 05 — Player protection**
>
> Pending capture: An outsider attempts to break or place a block; keep the denial feedback visible.
>
> File: `05-outsider-protection.png`
<!-- screenshot:05:end -->

<!-- screenshot:06:start -->
> **Screenshot 06 — Trusted players**
>
> Pending capture: Rune membership menu showing roles or individual permissions.
>
> File: `06-trusted-players.png`
<!-- screenshot:06:end -->

Grid toggles and 30-second previews show one-block cyan lines at rune height. Nearby tiles render with a world helper budget; preview geometry is shared and does not load chunks. Partial tiles fully collapse unused lines at the radius. Personal settings control feedback, warnings, and preview requests.

<!-- screenshot:02:start -->
> **Screenshot 02 — Protected footprint**
>
> Pending capture: Elevated view of a radius-16 grid, including its clean outer boundary.
>
> File: `02-grid-boundary.png`
<!-- screenshot:02:end -->

All four side faces carry distinct glowing glyphs. Floating Runes, Soul Flame and Soul-Flame Sounds are independent per-rune toggles, defaulting on. The floating glyphs use additive rendering and erupt from the flame's center, curving sharply outward near the top of their arc. The flame uses the animated vanilla soul-campfire atlas tile on crossed model planes. Effects and flame-state synchronization run only for loaded runes near a player and do not create ticking areas.

<!-- screenshot:09:start -->
> **Screenshot 09 — World and admin settings**
>
> Pending capture: AdminGriefControl menu showing individual world protection controls.
>
> File: `09-world-settings.png`
<!-- screenshot:09:end -->

Operators can enable/disable individual features and sources worldwide, set maximum tier/radius/count/members, overlap rules, upgrade cost/availability, dimensions, custom IDs and logs. `andys_sgp:admin list` prints all keys; `set KEY VALUE` writes a setting. `runes FILTER`, `inspect ID`, `enable ID`, `disable ID`, `transfer ID ONLINE_NAME`, and `remove ID` manage records. `reload` revalidates persisted state. `reset confirm` restores world defaults while retaining ownership records.
