# Improved Itemization

## Stats

ToTdhi introduces several new stats to make finding items much more exciting:

- **True Damage Chance**

- **Critical Strike Chance** + **Critical Strike Damage** (%) [Default critical strike damage increase is 1.5x. With +100% Critical Strike Damage, this would become 2.5x]

- **Block Chance** + **Absorption Chance** [Absorption heals you for the damage you would have received]

- **Rage Gain** (%)

- **Fortune** (%) [Increases drop rate of all items. In order for Fortune to apply, 90% of your damage contribution needs to come from the exact amount of Fortune]

## New Tiers

UT gear has been separated into 4 tiers: Rare (green), Mythic (cyan), Fabled (purple), and Relic (orange).

## Stat Rolling

Modifiers on items can be set up to roll a random amount of a pool of stats.

This is most predominantly seen in tiered items, as every tiered item has been updated to roll a range (generally -2/+-2) of their pre-determined stats. On top of this, tiered items can roll additional stats depending on their tier.

See this table for what item can roll what:
| Item | Rolls | Skip | Max/stat | Attack | Defense | Vigor | Speed | MaxHealth | CritChance | TrueDamage | Block | CritDamage | RateOfFire | Absorption | Fortune | RageGain |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Heavy T1–T4 | 0 | — | — | — | -2–2 always | — | — | — | — | — | — | — | — | — | — | — |
| Heavy T5 | 1 | 35% | 1 | 1–3 | -2–2 always | -1–2 always | 1–3 | 10–20 | 2–5 | 2–5 | 1–3 | 3–7 | 1–2 | — | 2–5 | — |
| Heavy T6 | 1 | 35% | 1 | 1–3 | -2–2 always | -2–2 always | 1–3 | 10–20 | 2–5 | 2–5 | 1–3 | 3–7 | 1–2 | — | 2–5 | — |
| Heavy T7 | 2 | 35% | 1 | 1–3 | -2–2 always | -2–2 always | 1–3 | 10–25 | 2–6 | 2–6 | 1–4 | 3–9 | 1–2 | — | 2–7 | — |
| Heavy T8 | 2 | 35% | 1 | 1–4 | -2–2 always | -2–2 always | 1–4 | 10–30 | 2–8 | 2–8 | 1–5 | 4–12 | 1–2 | — | 3–8 | — |
| Heavy T9 | 3 | 35% | 1 | 2–5 | -2–2 always | -2–2 always | 2–5 | 20–45 | 4–12 | 4–12 | 2–7 | 6–16 | 1–3 | 1–3 | 4–9 | — |
| Light T1 | 0 | — | — | — | -2–2 always | — | -1–2 always | — | — | — | — | — | — | — | — | — |
| Light T2–T3 | 0 | — | — | — | -2–2 always | — | -2–2 always | — | — | — | — | — | — | — | — | — |
| Light T4 | 0 | — | — | -1–2 always | -2–2 always | — | -2–2 always | — | — | — | — | — | — | — | — | — |
| Light T5–T6 | 1 | 35% | 1 | -2–2 always | -2–2 always | 1–3 | -2–2 always | 10–20 | 2–5 | 2–5 | 1–3 | 3–7 | 1–2 | — | 2–5 | — |
| Light T7 | 2 | 35% | 1 | -2–2 always | -2–2 always | 1–3 | -2–2 always | 10–25 | 2–6 | 2–6 | 1–4 | 3–9 | 1–2 | — | 2–7 | — |
| Light T8 | 2 | 35% | 1 | -2–2 always | -2–2 always | 1–4 | -2–2 always | 10–30 | 2–8 | 2–8 | 1–5 | 4–12 | 1–2 | — | 3–8 | — |
| Light T9 | 3 | 35% | 1 | -2–2 always | -2–2 always | 2–5 | -2–2 always | 20–45 | 4–12 | 4–12 | 2–7 | 6–16 | 1–3 | 1–3 | 4–9 | — |
| Robe T1–T4 | 0 | — | — | -2–2 always | -2–2 always | — | — | — | — | — | — | — | — | — | — | — |
| Robe T5–T6 | 1 | 35% | 1 | -2–2 always | -2–2 always | 1–3 | 1–3 | 10–20 | 2–5 | 2–5 | 1–3 | 3–7 | 1–2 | — | 2–5 | — |
| Robe T7 | 2 | 35% | 1 | -2–2 always | -2–2 always | 1–3 | 1–3 | 10–25 | 2–6 | 2–6 | 1–4 | 3–9 | 1–2 | — | 2–7 | — |
| Robe T8 | 2 | 35% | 1 | -2–2 always | -2–2 always | 1–4 | 1–4 | 10–30 | 2–8 | 2–8 | 1–5 | 4–12 | 1–2 | — | 3–8 | — |
| Robe T9 | 3 | 35% | 1 | -2–2 always | -2–2 always | 2–5 | 2–5 | 20–45 | 4–12 | 4–12 | 2–7 | 6–16 | 1–3 | 1–3 | 4–9 | — |
| Rings T1 | 0 | — | — | 0–1 always (matching ring) | 0–1 always (matching ring) | 0–1 always (matching ring) | 0–1 always (matching ring) | — | — | — | — | — | — | — | — |
| Rings T2 | 0 | — | — | -1–1 always (matching ring) | -1–1 always (matching ring) | -1–1 always (matching ring) | -1–1 always (matching ring) | — | — | — | — | — | — | — | — |
| Rings T3 | 1 | 35% | 1 | -1–1 always (matching ring) / 1–2 (other rings) | -1–1 always (matching ring) / 1–2 (other rings) | -1–1 always (matching ring) / 1–2 (other rings) | -1–1 always (matching ring) / 1–2 (other rings) | 10–20 | 1–4 | 1–4 | 1–2 | 2–4 | 1–2 | — | 1–4 | — |
| Rings T4 | 2 | 35% | 1 | -1–1 always (matching ring) / 1–2 (other rings) | -1–1 always (matching ring) / 1–2 (other rings) | -1–1 always (matching ring) / 1–2 (other rings) | -1–1 always (matching ring) / 1–2 (other rings) | 10–20 | 1–6 | 1–6 | 1–3 | 2–5 | 1–2 | — | 1–5 | — |
| Rings T5 | 3 | 35% | 1 | -1–1 always (matching ring) / 1–3 (other rings) | -1–1 always (matching ring) / 1–3 (other rings) | -1–1 always (matching ring) / 1–3 (other rings) | -1–1 always (matching ring) / 1–3 (other rings) | 15–35 | 3–10 | 3–10 | 1–5 | 3–8 | 1–3 | 1–2 | 2–7 | — |
| Aldrite's Gamble | 3 | 0% | 2 | 3–6 | 3–6 | 3–6 | 3–6 | 20–40 | 5–12 | 6–12 | 2–5 | 5–12 | — | 1–2 | 3–6 | 1–2 |

## Scaling

Certain stats on items can also become stronger depending on the amount of a certain stat you have from equipped gear. For example, Ring of the Lonely Spirit gives you 3 Vigor for every 5 Attack from gear.
## Procs

True Damage, Critical Strike, Block, and Absorption are able to trigger procs (True Damage and Critical Strike can only proc on the frame their shots land; additionally, Critical Strike damage and True Damage are able to stack together if they trigger on the same shot).

These can either be set up to give you a flat amount of Rage or a temporary stat buff for a pre-determined amount of time. For example, upon a Critical Strike, Mezhier's Ring of Valor grants +20 Vigor for 5 seconds.

The same proc cannot double; if you wear a ring with a proc twice, the proc will not become twice as strong. This is intended to diversify ring choices.

## Resistances

Grounded & Knockback resistance have been added to help reduce the effects of these (very strong) status effects.

# New Items

As of now, there are ~40 new UT items added into the game, which includes items that existed in code but were never enabled. On top of this, every item in the game has been examined and reworked in some way.

See this table for info on every UT:
<details>
<summary>Rare</summary>
<table>
<thead><tr><th>Item</th><th>Slot</th><th>Stats</th><th>Damage</th><th>Range</th><th>Radius</th><th>Scaling</th><th>Proc</th><th>Drop / source</th></tr></thead>
<tbody>
<tr><td>Blue Mirage</td><td>Sword</td><td>4 RoF</td><td>Projectile 1: 130–150 (x2)<br>Projectile 2: 50–200</td><td>Projectile 1: 3.5<br>Projectile 2: 5</td><td>—</td><td>—</td><td>—</td><td>0.6% Barrens Golem, Barrens Iron Golem, Barren Tortoise, Ravine Raiding Shaman, Ravine Raiding Archer<br>3% Bhognin, Ancient Bone Worm</td></tr>
<tr><td>Ceremonial Bow</td><td>Bow</td><td>4.6 RoF</td><td>37–91 (x2)</td><td>5.5</td><td>—</td><td>—</td><td>—</td><td>10% Rictorn<br>2% Scout of Rictorn</td></tr>
<tr><td>Salt Water Elixir</td><td>Elixir</td><td>1.5 RoF</td><td>150–225</td><td>5</td><td>5</td><td>—</td><td>—</td><td>0.6% Warrior Zebt, Zebt of Zornan<br>3.5% Body of the Hydra</td></tr>
<tr><td>Chestplate of the Forest</td><td>Heavy Armor</td><td>+50 MaxHealth<br>+4 Vigor<br>+4 Defense</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>10% Rictorn<br>2% Mage of Rictorn</td></tr>
<tr><td>Dumirian Kilt</td><td>Light Armor</td><td>+3 Attack<br>+11 Defense<br>+3% RoF</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>5% Dumirian Chief<br>0.5% Dumirian Warrior, Dumirian War Mammoth, Brittlebone</td></tr>
<tr><td>Seafarer's Garb</td><td>Robe</td><td>+5 Defense<br>+50 MaxHealth<br>+5% CritChance<br>+50% GroundedRes</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>0.6% Warrior Zebt, Zebt of Zornan<br>3.5% Body of the Hydra</td></tr>
<tr><td>Cloak of Doom</td><td>Robe</td><td>+10 Defense<br>+5 Attack</td><td>—</td><td>—</td><td>—</td><td>Every 2 Speed, +1 Attack<br>Every 3 Speed, +1% Block</td><td>—</td><td>10% Grand Lich<br>0.5% Stranded Knight, Conjurer of Doom, Black Knight</td></tr>
<tr><td>Windward Cloak</td><td>Robe</td><td>+8 Defense<br>+5 Speed<br>+30% KnockbackRes</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>4% Dune Snake, Bubra Mule<br>3.5% Bhognin, Ancient Bone Worm</td></tr>
<tr><td>Firefly</td><td>Ring</td><td>+2 Vigor<br>+2% RoF</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>6% Guardian Ape<br>10% Rictorn</td></tr>
<tr><td>Quartz Ring</td><td>Ring</td><td>+3 Attack<br>+6% CritChance</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>8% Dune Snake<br>3.5% Bhognin, Ancient Bone Worm</td></tr>
<tr><td>Tear of Life</td><td>Ring</td><td>+2 Speed<br>+2 Vigor<br>+10% TrueDamage</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>8% Demon Brute, Forest Wanderer</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Mythic</summary>
<table>
<thead><tr><th>Item</th><th>Slot</th><th>Stats</th><th>Damage</th><th>Range</th><th>Radius</th><th>Scaling</th><th>Proc</th><th>Drop / source</th></tr></thead>
<tbody>
<tr><td>Oda's Transcendent Longbow</td><td>Bow</td><td>2.8 RoF</td><td>120–145 (x3)</td><td>5.5</td><td>—</td><td>—</td><td>—</td><td>2% Oda</td></tr>
<tr><td>Stormsong (Tehtman's Soulstring)</td><td>Bow</td><td>+10% TrueDamage<br>4.8 RoF</td><td>Projectile 1: 112–137 (x2)<br>Projectile 2: 167–185</td><td>Projectile 1: 5.5<br>Projectile 2: 6.5</td><td>—</td><td>—</td><td>—</td><td>1.4% Mannah</td></tr>
<tr><td>Bothmur's Zweihander</td><td>Claymore</td><td>2 RoF</td><td>Projectile 1: 400–520 (x2)<br>Projectile 2: 200–400 (x2)</td><td>Projectile 1: 3.4<br>Projectile 2: 4.4</td><td>—</td><td>—</td><td>—</td><td>2.5% Bothmur</td></tr>
<tr><td>Mannah's Soul Crux</td><td>Claymore</td><td>2 RoF</td><td>416–496 (x2)</td><td>4.3</td><td>—</td><td>—</td><td>—</td><td>1.4% Mannah</td></tr>
<tr><td>Elixir of Enigma</td><td>Elixir</td><td>0.8 RoF</td><td>700–925</td><td>—</td><td>1.5</td><td>—</td><td>—</td><td>1.4% Mannah</td></tr>
<tr><td>Mannah's Mop</td><td>Spear</td><td>2 RoF</td><td>60–210 (x4)</td><td>4.5</td><td>—</td><td>—</td><td>—</td><td>1.4% Mannah</td></tr>
<tr><td>Raeg's Ethereal Spear</td><td>Spear</td><td>1.5 RoF</td><td>330–375 (x3)</td><td>6.5</td><td>—</td><td>—</td><td>—</td><td>2% Raeg</td></tr>
<tr><td>Sword of Unknown</td><td>Sword</td><td>4 RoF</td><td>400–500</td><td>2.5s projectile lifetime</td><td>4</td><td>—</td><td>—</td><td>1.4% Mannah</td></tr>
<tr><td>Thumbor</td><td>Sword</td><td>3 RoF</td><td>Projectile 1: 210–275 (x2)<br>Projectile 2: 165–225 (x2)</td><td>Projectile 1: 4<br>Projectile 2: 5</td><td>—</td><td>—</td><td>—</td><td>2% Balun</td></tr>
<tr><td>Lifesource Chassis</td><td>Heavy Armor</td><td>+25 Vigor</td><td>—</td><td>—</td><td>—</td><td>Every 5 Attack, +1% Absorption</td><td>—</td><td>1.5% Valdok<br>1.5% Balun</td></tr>
<tr><td>Shining Armor</td><td>Heavy Armor</td><td>+18 Defense<br>+4 Vigor</td><td>—</td><td>—</td><td>—</td><td>—</td><td>On TrueDamage (10s CD): +8% RoF for 6s</td><td>0.25% Orc Bladesman, Orc Warrior, Orc Bruiser, Worgle Rider, Orc Beastmaster<br>0.2% Freagun Axe Thrower, Freagun Bowman, Bhaling Swordsman, Bhaling Axeman, Jyorgin Mammoth, Jyorgin Warrior</td></tr>
<tr><td>Valdok's Impervious Aegis</td><td>Heavy Armor</td><td>+24 Defense<br>+4 Attack<br>+20% CritChance<br>+15% CritDamage</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>2% Valdok</td></tr>
<tr><td>Empyrean's Guard</td><td>Light Armor</td><td>+10 Defense<br>+6 Attack<br>+8 Speed<br>+5% RoF</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>1% Mannah, Royal Advisor</td></tr>
<tr><td>Plague Hide</td><td>Light Armor</td><td>+16 Defense<br>+10% CritChance</td><td>—</td><td>—</td><td>—</td><td>Every 20 MaxHealth, +5% CritChance</td><td>—</td><td>0.25% Orc Bladesman, Orc Warrior, Orc Bruiser, Worgle Rider, Orc Beastmaster<br>0.2% Freagun Axe Thrower, Freagun Bowman, Bhaling Swordsman, Bhaling Axeman, Jyorgin Mammoth, Jyorgin Warrior</td></tr>
<tr><td>Archmage's Sibylline Vestment</td><td>Robe</td><td>+7 Defense<br>+5 Attack<br>+5 Vigor<br>+3% Absorption</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>2% Balun</td></tr>
<tr><td>Vestment of the Lich Queen</td><td>Robe</td><td>+11 Defense<br>+4 Attack</td><td>—</td><td>—</td><td>—</td><td>Every 2 Speed, +4% CritChance<br>Every 2% RoF, +2% CritChance</td><td>—</td><td>3% Grand Lich</td></tr>
<tr><td>Adorned Band</td><td>Ring</td><td>+4 Speed<br>+4 Attack<br>+2% Absorption</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>0.25% Balun, Beorn, Raeg, Yolma</td></tr>
<tr><td>Aldrite's Gamble</td><td>Ring</td><td>3 rolls, max 2/stat: Attack 3–6, Defense 3–6, Vigor 3–6, Speed 3–6, MaxHealth 20–40, CritChance 5–12, TrueDamage 6–12, Block 2–5, Absorption 1–2, Fortune 5–12</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>0.9% Valdok, Bothmur<br>0.25% Balun, Beorn, Raeg, Yolma<br>1.2% Mannah, Royal Advisor</td></tr>
<tr><td>Arcus's Nimble Circlet</td><td>Ring</td><td>+5 Speed<br>+5% RoF</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>0.25% Balun, Beorn, Raeg, Yolma</td></tr>
<tr><td>Band of Oceanic Radiance</td><td>Ring</td><td>+40 MaxHealth<br>+4 Vigor<br>+10% TrueDamage</td><td>—</td><td>—</td><td>—</td><td>—</td><td>On CriticalStrike (6s CD): +20% TrueDamage for 8s</td><td>3% Body of the Hydra</td></tr>
<tr><td>Corrupted Skull of Mezhier</td><td>Ring</td><td>-30 MaxHealth<br>-3 Attack<br>+15% RageGain</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>2% Rictorn</td></tr>
<tr><td>Desert Rose</td><td>Ring</td><td>+3 Defense<br>+15% TrueDamage<br>+3% Block</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>1.2% Bhognin, Ancient Bone Worm</td></tr>
<tr><td>Mannah's Capstone</td><td>Ring</td><td>+30 MaxHealth<br>+3 Speed<br>+3 Attack<br>+3 Defense<br>+3 Vigor</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>2% Mannah</td></tr>
<tr><td>Mezhier's Ring of Valor</td><td>Ring</td><td>+4 Attack<br>+4 Vigor</td><td>—</td><td>—</td><td>—</td><td>—</td><td>On CriticalStrike (8s CD): +20 Vigor for 5s</td><td>1.2% Mannah, Royal Advisor</td></tr>
<tr><td>Ring of Sinful Beauty</td><td>Ring</td><td>-60 MaxHealth<br>+4 Attack<br>+4 Defense<br>+4 Vigor<br>+12% TrueDamage</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>2% Yolma</td></tr>
<tr><td>Ring of Stalwart Vitality</td><td>Ring</td><td>+4 Defense<br>+4 Vigor<br>+4% Block</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>0.9% Valdok, Bothmur</td></tr>
<tr><td>Ring of the Blood Moon</td><td>Ring</td><td>-5 Vigor<br>-3 Defense<br>+5 Attack<br>+15% CritDamage</td><td>—</td><td>—</td><td>—</td><td>—</td><td>On TrueDamage (10s CD): +20% CritChance for 5s</td><td>1.2% Mannah, Royal Advisor</td></tr>
<tr><td>Ring of the Lonely Spirit</td><td>Ring</td><td>+4 Speed<br>+4 Defense<br>+4 Vigor</td><td>—</td><td>—</td><td>—</td><td>Every 4 Attack, +2 Vigor</td><td>—</td><td>0.25% Balun, Beorn, Raeg, Yolma</td></tr>
<tr><td>Skyjewel</td><td>Ring</td><td>+15% TrueDamage<br>+5% RoF<br>-5% Block</td><td>—</td><td>—</td><td>—</td><td>Every 4 Speed, +2% RoF<br>Every 2 Speed, +2% TrueDamage</td><td>—</td><td>0.9% Valdok, Bothmur<br>0.25% Balun, Beorn, Raeg, Yolma</td></tr>
<tr><td>Studded Bangle</td><td>Ring</td><td>+40 MaxHealth<br>+15% TrueDamage</td><td>—</td><td>—</td><td>—</td><td>Every 1% Absorption, +5% TrueDamage</td><td>On TrueDamage (10s CD): +50% Block for 3s</td><td>0.9% Valdok, Bothmur<br>0.25% Balun, Beorn, Raeg, Yolma</td></tr>
<tr><td>Tehtman's Brutal Band</td><td>Ring</td><td>+5 Attack<br>+5% RoF</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>0.9% Valdok, Bothmur</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Fabled</summary>
<table>
<thead><tr><th>Item</th><th>Slot</th><th>Stats</th><th>Damage</th><th>Range</th><th>Radius</th><th>Scaling</th><th>Proc</th><th>Drop / source</th></tr></thead>
<tbody>
<tr><td>The Big Bang</td><td>Heavy Armor</td><td>+20 Defense<br>+5% Block</td><td>—</td><td>—</td><td>—</td><td>Every 10% TrueDamage, +2% Block</td><td>On CriticalStrike (20s CD): +50% Absorption for 5s</td><td>0.3% Mannah</td></tr>
<tr><td>Dark Matter</td><td>Light Armor</td><td>-50 MaxHealth<br>+15% Block<br>+20% CritChance<br>+20% TrueDamage</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>0.3% Mannah</td></tr>
<tr><td>The Malevolant Eye</td><td>Ring</td><td>+4 Speed<br>+40 MaxHealth<br>+4% RoF</td><td>—</td><td>—</td><td>—</td><td>Every 10% CritChance, +5% TrueDamage</td><td>On TrueDamage (10s CD): 3 tile AoE at target, 400 damage, DefenseMinus 30 for 5s</td><td>0.3% Mannah</td></tr>
<tr><td>Sadder Star</td><td>Robe</td><td>+10 Defense<br>+10% CritChance<br>+5% Block</td><td>—</td><td>—</td><td>—</td><td>Every 20 MaxHealth, +1 Attack<br>Every 20 MaxHealth, +3% CritChance</td><td>—</td><td>0.3% Mannah</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Relic</summary>
<table>
<thead><tr><th>Item</th><th>Slot</th><th>Stats</th><th>Damage</th><th>Range</th><th>Radius</th><th>Scaling</th><th>Proc</th><th>Drop / source</th></tr></thead>
<tbody>
<tr><td>Mania Plate</td><td>Heavy Armor</td><td>+10 Defense<br>+10% RageGain</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>Nexus: 450 souls</td></tr>
<tr><td>Breastplate of Soulless Vigor</td><td>Heavy Armor</td><td>+2 Speed<br>+2 Attack<br>+18 Defense<br>+2 Vigor</td><td>—</td><td>—</td><td>—</td><td>—</td><td>Every 10s: heal 10% of missing health</td><td>Nexus: 450 souls</td></tr>
<tr><td>Mortal Coil</td><td>Light Armor</td><td>+10 Defense</td><td>—</td><td>—</td><td>—</td><td>Every 20 MaxHealth, +1% RageGain</td><td>While Rage is above 50 (10s CD): +8 Attack for 5s</td><td>Nexus: 450 souls</td></tr>
<tr><td>Tunic of Soulless Wraith</td><td>Light Armor</td><td>+4 Speed<br>+4 Attack<br>+12 Defense<br>+4 Vigor</td><td>—</td><td>—</td><td>—</td><td>—</td><td>Every 10s: heal 10% of missing health</td><td>Nexus: 450 souls</td></tr>
<tr><td>Dragonfly</td><td>Ring</td><td>+4 Vigor<br>+4% RoF</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>Nexus: 450 souls</td></tr>
<tr><td>Map of the Stars</td><td>Ring</td><td>+4 Speed<br>+4 Defense</td><td>—</td><td>—</td><td>—</td><td>—</td><td>While Health is above 80%: +10% RageGain</td><td>Nexus: 450 souls</td></tr>
<tr><td>Decadence</td><td>Ring</td><td>-8 Vigor<br>+4 Attack<br>+40 MaxHealth</td><td>—</td><td>—</td><td>—</td><td>—</td><td>While Health is below 50%: +30% CritChance</td><td>Nexus: 450 souls</td></tr>
<tr><td>The Promise Ring</td><td>Ring</td><td>+30 MaxHealth</td><td>—</td><td>—</td><td>—</td><td>—</td><td>While Health is above 80%: +8 Attack</td><td>Nexus: 450 souls</td></tr>
<tr><td>Fortis Fortuna</td><td>Ring</td><td>+15 Fortune</td><td>—</td><td>—</td><td>—</td><td>—</td><td>—</td><td>Nexus: 450 souls</td></tr>
<tr><td>Nymph's Cloak</td><td>Robe</td><td>+8 Defense</td><td>—</td><td>—</td><td>—</td><td>—</td><td>While Rage is above 50 (5s CD): +15% TrueDamage and +5 Attack for 5s</td><td>Nexus: 450 souls</td></tr>
<tr><td>Sage Cloak</td><td>Robe</td><td>+120 MaxHealth</td><td>—</td><td>—</td><td>—</td><td>—</td><td>While Health is above 50%: +10 Vigor</td><td>Nexus: 450 souls</td></tr>
<tr><td>Robe of Soulless Rejuvenation</td><td>Robe</td><td>+6 Speed<br>+6 Attack<br>+6 Defense<br>+6 Vigor</td><td>—</td><td>—</td><td>—</td><td>—</td><td>Every 10s: heal 10% of missing health</td><td>Nexus: 450 souls</td></tr>
</tbody>
</table>
</details>

# Dungeon Keys

Dungeon keys can be looted from gate bosses at a common rate, which open instances to gates.

# Waypoints

<img src="https://github.com/gandhicus/ToTdhi/blob/main/Images/Waypoint.png" width="200">

Waypoints have been added to the overworld. You can teleport to them by clicking on their icon in the minimap.

The biomes that have waypoints include: **Weeping Wilderness**, **Desolate Dunes**, **Sanguine Shallows**, **Treacherous Tundra**, and **Perilous Peaks**.

To see the exact coordinates of waypoints, you can use the `/waypoints` command in the chat.

# Equipment Reworks

Classes have had their armor slot reworked:

- All classes (except Bladeweaver) can now equip Light Armor

- Nomad, Lancer, Alchemist, and Brewer can now also equip Robes

# Todo List

ToTdhi is by no means finished, and there are several things that could be added/changed:

**Zornan:** Zornan was never added (in fact, he was never even started on). His absence isn't terribly felt, but adding his overworld fight and gate would be great, albeit a large commitment.

**MaskTitan:** In the files, there is an .ase for a creepy, robotic looking titan sprite. Bringing this enemy back as a boss for an endgame dungeon could be interesting.

**Sharpshooter:** There is a class called "Sharpshooter" in the files that was supposed to yield crossbows, which was quite early in development, only really receiving animations and a few weapon sprites. Still, this was a class definitively planned to release shortly after the game's release, even showing up on tooltips, which would be cool to see. Crossbows themselves could be very interesting as a sort of claymore equivalent for bows.

**Beautifying:** ToT is overall a visually appealing game, but it can still sorely lack in detail, including but not limited to the variety of decor in the Nexus and Overworld, the detail of these decorations, setpiece variety, etc.