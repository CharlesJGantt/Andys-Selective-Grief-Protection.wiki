# Getting started

Download version 0.1.7 from the [official CurseForge project](https://www.curseforge.com/minecraft-bedrock/addons/andys-selective-grief-protection) or the [public GitHub storefront](https://github.com/CharlesJGantt/Andys-Selective-Grief-Protection), back up the world, import the `.mcaddon`, and enable its Behavior and Resource Packs. Use Bedrock 26.30+, with cheats and experiments off. Achievement eligibility remains a retail test gate.

Rename a vanilla stick PlayerGriefControl and interact with a block. Operators use AdminGriefControl; no self-grant is possible through an item name. Craft the rune in rows C-D-C / A-S-A / C-R-C: Copper Ingot, Diamond, Amethyst Shard, Chiseled Deepslate, Redstone Block. Place and crouch + interact.

<!-- screenshot:08:start -->
> **Screenshot 08 — Personal settings**
>
> Pending capture: Player settings menu opened using the PlayerGriefControl stick.
>
> File: `08-player-settings.png`
<!-- screenshot:08:end -->

<!-- screenshot:03:start -->
> **Screenshot 03 — Rune settings**
>
> Pending capture: Crouch-interact menu showing radius, protected Y limits and effect controls.
>
> File: `03-rune-settings.png`
<!-- screenshot:03:end -->

Default Hybrid scope protects Creeper/Ghast block damage globally and uses rune rules locally. Choose Ward scope to limit explosion filtering to placed runes. Player permissions stay local in every scope.

<!-- screenshot:10:start -->
> **Screenshot 10 — Dedicated-server console**
>
> Pending capture: Successful andys_sgp:admin list output or a settings command in BDS; crop private server details.
>
> File: `10-bds-console.png`
<!-- screenshot:10:end -->

On BDS, install the inner BP/RP packs and register the manifest UUIDs/versions in the world lists. Console: `andys_sgp:admin help` or `andys_sgp:admin list`; no leading slash, no player form and no cheats required. Settings persist immediately.
