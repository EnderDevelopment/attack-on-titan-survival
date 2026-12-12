# Attack on Titan: Survival (Minecraft Bedrock Add-on)

Attack on Titan: Survival is a Minecraft Bedrock Edition add-on (behavior pack + resource pack) that adds a giant custom Titan mob to your worlds. The behavior pack defines the `aot:titan` entity — 300 health, 15 attack damage, 4x scale, door-breaking pathfinding, full knockback resistance and player-hunting AI — together with natural surface spawn rules for night-time darkness on Easy difficulty or higher. The resource pack provides client-side rendering using vanilla humanoid geometry plus a custom-colored spawn egg. Titans detect players up to 48 blocks away, retaliate when hurt, and turn ordinary survival nights into a fight against towering monsters. Spawn them naturally, place them with the Creative-mode spawn egg, or summon them with `/summon aot:titan`.

## Install

1. Download the add-on package (`.mcaddon` file) from this build.
2. Open the `.mcaddon` file on a device running Minecraft Bedrock Edition. Minecraft starts and imports both the behavior pack and the resource pack automatically.
3. Create a new world or edit an existing one and open its settings.
4. Under Add-Ons, activate **both** packs for the world: the "Attack on Titan" behavior pack and the "Attack on Titan" resource pack.
5. Set the world difficulty to Easy, Normal or Hard — Titans never spawn naturally on Peaceful.
6. Optional: enable Cheats in the world settings if you want to summon Titans with commands.

## Use

- **Natural spawning:** Titans appear on the surface at light level 0-7 (rain and thunder count as darkness), in groups of 1-2, on Easy difficulty or higher, using the monster population pool. They despawn automatically when players move far away, like other monsters.
- **Spawn egg:** in Creative mode, use the Titan spawn egg (olive-green base, sand-colored overlay) from the creative inventory to place a Titan anywhere.
- **Command:** with cheats enabled, run `/summon aot:titan` to spawn a Titan at your position.
- **Combat:** Titans track players within 48 blocks with line of sight, strike for 15 damage with extended melee reach, resist all knockback, break wooden doors while chasing, and retaliate against anything that hurts them. Idle behavior includes strolling, watching nearby players and looking around.
- **Tuning:** edit health, damage, movement speed, scale and AI in `Attack_on_Titan_BP/entities/titan.json`; adjust spawn weight, herd size and conditions in `Attack_on_Titan_BP/spawn_rules/titan.json`; change rendering or egg colors in `Attack_on_Titan_RP/entity/titan.entity.json`.

## Notes

- The Titan reuses vanilla humanoid geometry and the vanilla zombie texture, scaled up by the entity's 4x scale, so no custom texture or geometry files are needed.
- All balance values are starting points — expect to playtest and fine-tune damage, health and spawn frequency.
- If you modify and repack the folders yourself, make sure each `manifest.json` keeps its own valid, unique UUIDs.

---

More Minecraft Bedrock add-on projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/f4a3172a-59dc-4772-9de4-185dc4db2260?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=f4a3172a-59dc-4772-9de4-185dc4db2260
