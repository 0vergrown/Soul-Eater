# Soul Eater (data pack)

A Soul Eater data pack for Apoli and Origins. You play a Demon Weapon, a human who can turn into a weapon, or a Meister who fights with one. A Demon Weapon picks one of twelve weapon forms. In a Meister's hands it becomes that weapon, and the Meister gets eight techniques for it, picked with three left and right clicks. The weapon keeps playing while it is held: it answers its Meister's attacks in a timing panel, and each catch fires a Weapon Art or a Soul Resonance. Partners whose soul wavelengths match sync easily. Partners whose wavelengths clash hurt each other every time they fail. Names, moves and colours follow the anime and the manga.

All ids use the `soul_eater` namespace. Each form has its own folder of powers, so the Scythe's techniques are in `data/soul_eater/powers/scythe/`.

## Requirements

| | Version |
| --- | --- |
| Minecraft | 1.20.1 or 1.21.1 |
| Loader | Fabric (1.20.1, 1.21.1) or NeoForge (1.21.1) |
| Apoli | 1.150.0 or newer |
| Origins | 1.55.0 or newer |
| Origins: Classes | the data pack, for the Class layer that holds the Meister |

## Installing

The folder is both a data pack and a resource pack.

1. Put it (or a zip of it) in the world's `datapacks` folder, next to Origins: Classes.
2. Put the same folder in `resourcepacks` and enable it. It holds the weapon, arm and soul models, the particles, the screens and the translations. Without it every weapon is a plain echo shard and players see raw translation keys.

The pack adds its own damage types, and Minecraft counts that as an experimental setting. A singleplayer world with the pack shows the experimental settings warning and offers a backup each time it loads. Dedicated servers only note it in the log.

## Origins

| Layer | Choice |
| --- | --- |
| Origin | Demon Weapon |
| Weapon Form | Scythe, Gun, Sword, Shuriken, Spear, Bo Staff, Ninja Sword, Smoke Bomb, Uncanny Sword, Chain Sword, Trident or Bow. Random, the last option in the menu, gives you one of the twelve by chance. Only Demon Weapons get this layer. |
| Class | Meister. Demon Weapons can't pick it. |

## Demon Weapon

A Demon Weapon uses the two Origins keys, Active Power (Primary) and Active Power (Secondary). They are G and H by default.

| Keys | As a human | While your Meister holds you |
| --- | --- | --- |
| G | transform your right arm, or turn it back | Soul Guard: your Meister gets Resistance II for two and a half seconds |
| Sneak and G | transform both arms | |
| H | your form's arm attack while an arm is transformed, otherwise your Soul Bond panel | Amplify: your Meister hits 40% harder for five seconds |
| Sneak and H | jump into your Meister's hands | |
| Sneak | | turn back into a human |
| Use on a soul | eat it | |

Your Meister needs an empty main hand and has to be within eight blocks. Without one nearby, Sneak and H opens your Soul Bond panel instead. While you are a weapon your body is hidden and you see through your Meister's eyes, and the hearts on your screen are theirs. Their hands don't show. Only rejection damage, the void and `/kill` can still hurt you.

Sneak starts turning you back once you have been a weapon for three seconds, so pressing it again right after you transform does nothing. If you use toggle sneak, the press that stands you up doesn't count.

### Partial transformation

You don't need a Meister to fight. A transformed arm carries part of your weapon form, such as the Scythe's crescent blade growing from the shoulder or the Gun's barrel in place of a forearm. One transformed arm adds 35% of your form's damage to your attacks, both arms add 49%, and either way you get the form's arm attack. With both arms transformed the arm attack changes, for example the Scythe's single arc becomes a cross cut with both blades.

The arms get stronger once you have a Meister, even while you fight apart. A partnered arm adds another 60% of that bonus, and every arm attack is followed by a pale blue cut of soul wavelength. A Death Weapon's arms hit half as hard again.

### Souls and becoming a Death Weapon

Kishin eggs leave their soul behind when you or your Meister kill them. In this pack the Kishin eggs are zombies and their variants, skeletons and their variants, illagers and piglin brutes. Their soul is a red flame with a tail that floats where they died, and a witch leaves a violet soul with a witch's hat. Use a soul to eat it. A Kishin egg soul fades after a minute and a half, a witch's soul after two minutes.

Eat 99 Kishin egg souls and then one witch's soul, in that order, to become a Death Weapon. A witch's soul eaten too early is rejected, and you lose every Kishin egg soul you had. A Death Weapon's techniques hit 20% harder and its Soul Resonance changes to a stronger one, such as Kishin Hunter for the Scythe.

The counter in the bottom left corner shows how many souls you have eaten.

## Meister

A Meister uses only the mouse buttons while holding a partner: left is L and right is R. Three clicks pick one of eight techniques, so LLR means left, left, right. A panel on the right side of the screen lists your partner's techniques and dims the ones your clicks have ruled out. Below it are your sync bar, your strikes and your combo count.

| Keys | What it does |
| --- | --- |
| Three clicks | one of your partner's eight techniques |
| RRR | Soul Resonance, if your sync is at least 30 and you aren't desynced |
| Five hits in a row | your partner gets the chance to fire their Weapon Art |
| Sneak | Kishin eggs within 24 blocks glow red, witches violet and other players pale blue |
| Sneak and use on a player | read their soul, ask them to be your partner, sync again or end the partnership |
| Use on your partner | take them up as your weapon |
| Sneak and attack with an empty hand | Soul Menace, a hit of pure wavelength that ignores armour, every eight seconds |

### Techniques by form

| Form | LLL | LLR | LRL | LRR | RLL | RLR | RRL | RRR | Weapon Art |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Scythe | Reaper Combo | Hook Reap | Vault Kick | Reaper Spin | Rising Reap | Crescent Wave | Reaper's Guard | Witch Hunter | Blade Eye |
| Gun | Rapid Fire | Piercing Shot | Gun Kata Spin | Pistol Whip | Ricochet Shot | Upside-Down Barrage | Backstep Shot | Death Cannon | Soul Bullet Storm |
| Sword | Black Blood Slash | Piercing Thrust | Cross Slash | Blood Spikes | Rising Slash | Screech Wave | Black Blood Harden | Screech Alpha | Scream Resonance |
| Shuriken | Shuriken Toss | Twin Stars | Ricochet Star | Spinning Guard | Grind Dash | Star Rain | Homing Star | Hundred Star Barrage | Shadow Star |
| Spear | Triple Thrust | Charging Lance | Spear Sweep | Pole Vault | Javelin Throw | Lightning Stab | Brace | Thunder Lance | Chain Lightning |
| Bo Staff | Staff Flurry | Leg Sweep | Overhead Smash | Windmill | Staff Vault | Extending Strike | Pillar Guard | Sky Pillar | Ruyi Extension |
| Ninja Sword | Iaido Draw | Shadow Step | Crescent Moon | Whirlwind Cut | Hidden Blade | Kunai Volley | Smoke Vanish | Assassin's Star | Shadow Clone |
| Smoke Bomb | Smoke Toss | Blinding Burst | Smoke Escape | Shadow Double | Ambush Dash | Caltrop Cloud | Smoke Screen | Smoke Ambush | Smoke Pillar |
| Uncanny Sword | Uncanny Cut | Shadow Bind | Black Tendrils | Life Drain | Shadow Leap | Darkness Wave | Shadow Mantle | Enchanted Sword Mode | Grudge |
| Chain Sword | Whip Lash | Chain Snare | Serpent Coil | Grapple Line | Chain Bind | Lash Flurry | Chain Guard | Chain Storm | Execution Coil |
| Trident | Trident Thrust | Riptide Lunge | Impale | Tidal Sweep | Trident Toss | Storm Call | Undertow | Maelstrom | Tidal Burst |
| Bow | Quick Shot | Triple Shot | Piercing Arrow | Limb Strike | Arrow Rain | Homing Arrow | Backflip Shot | Soul Arrow Storm | Hunter's Volley |

Each Demon Weapon's origin screen lists its techniques with a line about each one.

## Soul wavelengths and sync

A player's soul gets one of twelve wavelengths when they become a Demon Weapon or a Meister. The wavelengths sit on a ring: Crimson, Ember, Amber, Gold, Verdant, Jade, Teal, Azure, Cobalt, Violet, Orchid and Rose. It also gets a tolerance of 0, 1 or 2, and most souls have 0. How well two souls match depends on how far apart their wavelengths sit on the ring, minus both tolerances.

| Match | Chance a partner request holds | Rejection damage on a failure | Starting sync |
| --- | --- | --- | --- |
| Harmonious | 85% | 2 | 50 |
| Compatible | 60% | 4 | 40 |
| Discordant | 35% | 8 | 30 |
| Clashing | 15% | 16 | 20 |

A failed request hurts both of you. Rejection damage of 16 is eight hearts, so a clashing pair can kill each other.

Sync runs from 0 to 100. Higher sync makes every technique hit harder, up to 25% more at 100, and recharge faster, up to 25% sooner.

### The resonance panel

When the Meister lands five hits in a row, or calls RRR, a resonance panel opens on the weapon's screen. A pulse of the Meister's wavelength travels toward the weapon's soul, and the weapon presses Resonate when it reaches the ring. A press counts if it lands within 3 ticks of the pulse reaching the ring at low sync. Every 30 sync adds a tick, and a harmonious pair gets one more, up to 7 ticks either side. The ring on screen grows to match.

| | Beats | Needs | Success | Failure |
| --- | --- | --- | --- | --- |
| Weapon Art | 1 | 1 | Weapon Art fires, sync up 4 | sync down 5 and a strike |
| Soul Resonance | 3 | 2 | Soul Resonance fires, sync up 5, or up 10 with strikes cleared if all three are caught | sync down 12, a strike and half rejection damage |

### Desync and syncing again

Three strikes, or sync falling to 0, desync the pair. A desynced pair loses its Weapon Arts and Soul Resonance, its techniques hit 30% softer and recharge 50% slower. To sync again the Meister reads the weapon's soul and picks Re-sync, or the weapon picks it in its Soul Bond panel. The two have to be within eight blocks of each other. Every try starts 15% above the request chance and adds 12% for each failed try before it, up to 95%. A failed try deals half rejection damage to both. A clashing pair starts at 30% and reaches 95% after six failed tries, and a harmonious pair starts at 95%.
