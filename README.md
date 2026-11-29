# JohnCore v3.4.1

Ashe · Blitzcrank · Caitlyn · Corki · Draven · Ezreal · Graves · Jinx · Kai'Sa · Kalista · Katarina · Kayle · Kindred · Kog'Maw · Lulu · Master Yi · Miss Fortune · Orianna · Samira · Senna · Sivir · Syndra · Tristana · Twisted Fate · Twitch · Varus (broken)· Viktor · Xerath · Yone · Yunara · Zeri · + JohnWalker (universal)

Orbwalker, TobyEvade™, prediction and utility.

---
**Installation is at the bottom. Read the rest first, or you will not get support.**
---

## Before you load
**Maokai R is still yours to dodge.** When Maokai is in your game, set `Spell threat | Maokai R` to `1 - Do not dodge` in `johncore_evade`.

- Load all **4** core files (`johncore_core.core`, `johncore_evade.core`, `johncore_prediction.core`, `johncore_utility.core`) plus **1** champion file (`johncore_<champion>.core`, or `johnwalker_champ.core` for anyone without a dedicated script). Everything sits in one folder in the archive.
- **Coming from v2.x:** delete every old `.core` first (`farming_orbwalker.core`, `target_selector.core`, `evade.core`, `prediction.core`, `utility.core`, and old unprefixed champion files). Target selection lives inside `johncore_core.core`. Your menu settings reset once.
- **Coming from v3.x:** replace every JohnCore file; don't mix versions.
- **In LoLcore settings:**
  - Built-in LolCore features ** OFF**. JohnCore walks you out (`Evade | Lua evade walking`).
  - In **`johncore_core`**, tick **`Use API for onCombo`**, **`Use API for onOrbwalk`** and **`Use API for onCustomLasthit`** (or disable LoLcore's orbwalker). One driver, no fighting over your mouse.
- **In League settings: "Target Champions Only as toggle" OFF.** New in v3.4.1: JohnCore holds League's Target Champions Only key (`` ` ``, above Tab) for its own moves and champion clicks, so they never land on a minion under your cursor, and lets go of it for minion, ally and Smite clicks. In toggle mode every press flips it and it breaks. Don't want it? Untick `Input | Use Target Champions Only` in `johncore_core`. LoLcore's own Target Champions Only is switched off while JohnCore runs.

---

## Default keys
| Action | Key | What it does |
| --- | --- | --- |
| Orbwalk / Combo | `Space` | Attack, kite, cast. Everything. |
| Last-hit | `C` | Every last hit, on time |
| Clear (Wave & Jungle) | `V` | Wave and camps, gone |
| Focus enemy target | `Mouse1` | Click him. He's the target now. (`Target selection \| Use mouse1 to focus enemy`) |
| Harass | Unbound (`0`) | Optional key in `johncore_core` |
| Toggle evade walking | Unbound (`0`) | Optional quick toggle in `johncore_evade` |

---

## The core
- **`johncore_core.core`**: the engine. Orbwalker, predicted last-hit and waveclear, target selector, gapcloser handling, and the shared engine every champion runs on.
  - `Input | Cursor lock (ms)` (`0–200`, default `0`): a short hold on casts before your cursor comes back. Raise it if fast flicks eat clicks. The cursor always comes back after a locked cast.
  - `Input | Use Target Champions Only` (default on): see *Before you load*.
  - `Farm | Clear speed (%)` (`0–100%`, default `0%`): `0%` never risks a last hit; toward `100%` it pushes at full attack speed and still takes the last hits first.
  - `Orbwalk | Safety on top of ping ms` (`0–150`, default `0`): raise it if your ping cancels autos.
  - `Orbwalk | Movement vs DPS ms` (`-50–50`, default `0`): negative hits earlier, positive moves more.
  - `Orbwalk | 25 ms input jitter pad` (default off): turn it on if an auto sometimes follows your last move too late.
  - `Execute | Overshoot` (`0–25%`, default `5%`): how much damage above an enemy's health every execute wants before it fires.
  - `Target selection`: `Use mouse1 to focus enemy` & `Use priority list`.
- **`johncore_evade.core`**: path-aware dodging. Walks you out, uses your champion's dash when walking isn't enough, Flash on threat level 5 if you allow it (`Dodge only the most dangerous spells` for a calmer game). Per enemy spell, `Spell threat` lets you raise, lower or ignore it.
- **`johncore_prediction.core`**: line, circle and dash prediction plus damage modelling, shared by every script. New in v3.4.1: it knows when an enemy's Flash is up, clips aims at walls, solves dashes, times stasis and Guardian Angel, reads jukes, and can place one cast to hit several enemies (Xerath, Miss Fortune, Yone).
- **`johncore_utility.core`**: Auto Smite (`Dragon`, `Baron`, `Rift Herald` on; `Void grubs`, `Scuttle Crab`, buffs and camps optional; `Every monster while an enemy is in range` within `1000`; `Predict my own hits`). It also runs on its own, with no menu: item actives (Zhonya's, Locket, Mikael's, potions, wards and more) and summoners (Heal, Barrier, Ignite, Exhaust). Cleanse only removes an enemy Ignite or Exhaust when you're at 40% HP or lower. **QSS and hard-CC Cleanse are gone in v3.4.1**: those are yours again. Smite keeps working even with the Utility toggle off.

---

## Champions

### Universal controller
- **`johnwalker_champ.core`**: any champion, no script needed. Orbwalking, last-hitting, clearing, target selection, evade and utility. No champion spells, just clean fundamentals. Steps aside the second a dedicated `johncore_<champion>.core` loads.

### Dedicated champion scripts
- **Ashe** (`johncore_ashe.core`): `Q` & `W` in combat, `Anti-gapclose R` (range slider, `500`), manual predicted `R` near cursor (`T`).
- **Blitzcrank** (`johncore_blitzcrank.core`): predicted `Q` hook with minion collision (from `250` range), `E` after a landed hook and as an auto reset, `R` when enough enemies are in range (`R minimum enemies in range`, default `1`). Works without Space and while farming (toggles); `Only use Q while holding Space` if you want hooks on your terms. `W` is yours.
- **Caitlyn** (`johncore_caitlyn.core`): isolated `Q` (refuses with an enemy closer than `400`), predictive `W` traps + instant `W` on immobilized targets, `E` combat & anti-gapclose, `E W Auto Q Auto` sequence, `Q` waveclear that keeps CS (off by default), lethal `R` (`1350+` min distance).
- **Corki** (`johncore_corki.core`): `Q`, `E` and `R` in combat, `R` execute, `W` dash when walking can't dodge.
- **Draven** (`johncore_draven.core`): `E` anti-gapclose (range slider, `500`), catches dashes and blinks with no key. **`Q`, `W`, `R` and catching axes are yours.**
- **Ezreal** (`johncore_ezreal.core`): predicted `Q` & `W`, harass mana reserve, `E` escape when walking can't dodge.
- **Graves** (`johncore_graves.core`): `Q` combat (+ optional fast wall-return filter) & jungle `Q`, `W` on close/casting/CC'd targets or during reload, `E` reload toward cursor in combat and lane clear + Evade `E`, semi-manual `E` (`A`) and `R` (`T`).
- **Jinx** (`johncore_jinx.core`): Minigun / Fishbones switching, auto `E` on CC, `E` on an enemy within `300` (anti-gapclose: `Off` by default, `Combo only` or `Always`), auto `W` on CC & `W` poke outside AA range on `Space`.
- **Kai'Sa** (`johncore_kaisa.core`): `Q` & `W` in combat + `Use R for evade`.
- **Kalista** (`johncore_kalista.core`): `Q` between autos, `E` execute (also without a combat key), jump after every auto, jump during `Q`, evade with the auto-attack jump (lowest danger slider).
- **Katarina** (`johncore_katarina.core`): **Space uses every spell**: Dagger `E`, side `E` (drops the next Dagger toward the next enemy), `W`, `Q` (also at a minion to set up Daggers), Dagger hop (`E` onto a Dagger to reach an enemy up to `700` past `E` range), and **`R` last**, once `Q` and `W` are down. Auto `W` after your manual `E`, evade off during `R`, `R` cancels when no enemy is left within `550`, no `E` into enemy turret range unless all-in.
- **Kayle** (`johncore_kayle.core`): `Q` combo/harass, `E` reset after attack, `E` execute, `E` last-hit & jungle, `W` chase/kite & heal sliders (`35%` self, `30%` allies), `R` save under HP % (`20%`, optional self-only), harass/last-hit mana floor.
- **Kindred** (`johncore_kindred.core`): `Q` weave toward cursor + gapclose + clear + Evade `Q`, `W` uptime, `E` outside windup, `R` self/ally save, stays inside `R`, holds fire under the health floor (`12%`) until `R` ends, then bursts, jungle `Q`/`W`/`E` (`V`).
- **Kog'Maw** (`johncore_kogmaw.core`): combo `Q` & `W`, `AUTO Q` with no key (mana floor `35%`), `R` kills outside AA range, `R` on CC (`Space`), `R` under HP % (`20%`), non-lethal `R` mana floor & outside-AA-only, `R` timing after Zhonya's/GA. Aims with the shared prediction.
- **Lulu** (`johncore_lulu.core`): `Q` on `Space`, auto `E` shield for allies & self (threat level `3+`, optional `Space`-only), auto `W` on an allied Kog'Maw `W`, `R` anti-gapclose (minimum enemies slider) & low-HP save (`20%`), Superman key (`T`: `W+E`), semi-manual `W` & `E` on ally.
- **Master Yi** (`johncore_masteryi.core`): `Q` on dashes, `Q` dodges danger `4+` & turret shots, jungle `Q` after auto, `W` reset & `W` to tank hard hits, `E` combo & jungle, `R` dangerous-only evade, semi-manual `Q` near cursor (`T`).
- **Miss Fortune** (`johncore_missfortune.core`): `Q`, `W` and `E` in combat; `E` is placed to hit several enemies.
- **Orianna** (`johncore_orianna.core`): tracks the ball, `Q` from the ball, `W` when enemies reach it, `R` on enemy count (`2`) or kill, `E` shield on dangerous spells and burst, auto poke toggle (`N`), clear & jungle.
- **Samira** (`johncore_samira.core`): `Q` combat & auto `Q` on champions, `Q` waveclear that keeps CS, `W` spin & projectile block, `E` chain & gapclose, `R` at S grade, melee magnet (`< 200`).
- **Senna** (`johncore_senna.core`): `Q` through aligned units, `Q` ally heal toggle, heal key (`H`), `W` with collision, predicted `R` execute (off-key execute optional), auto soul pickup.
- **Sivir** (`johncore_sivir.core`): `Q` & `W` in combat + `E` spell shield on dangerous spells instead of dodging, optional `Q` waveclear.
- **Syndra** (`johncore_syndra.core`): spells before autos, `Q` combo & harass, `W` grabs a sphere (else a minion) and throws it, `E` stuns through spheres (picks the push that stuns the most), `QE` combo + semi-manual `QE` at the enemy nearest the cursor (`T`), `R` execute counting spheres (optional 15% execute).
- **Tristana** (`johncore_tristana.core`): `Q` Rapid Fire, `E` bomb in range, `R` lethal execute counting bomb stacks + the follow-up auto.
- **Twisted Fate** (`johncore_twistedfate.core`): auto Gold card on `Space`, Gold card on `R` before the teleport, card keys: Gold (`W`), Red (`T`), Blue (`E`), `Q` only on stunned/slowed targets.
- **Twitch** (`johncore_twitch.core`): `W` & `E` in combat, `E` execute, harass mana reserve.
- **Varus** (`johncore_varus.core`): pick a `Mode`: **AP** (`E` / `Q` pop 3 Blight) or **On-hit** (autos first, `E` slows a fleeing enemy, `Q` pops Blight out of auto range). Kills with `E` or `Q` (+ `W`), releases your own `Q` charge at the enemy nearest the cursor, `R` at the enemy nearest the cursor (`T`), `R` anti-gapclose (`500`).
- **Viktor** (`johncore_viktor.core`): `Q` with the empowered auto, `E` laser on the best line (semi-manual `T`), `W` anti-gapclose (combo `W` trap is off by default), `R` on kill or hard CC.
- **Xerath** (`johncore_xerath.core`): `Q` charge release on aligned targets (+ deadline fallback), center `W` + waveclear `W` (`minimum minions hit`, `3`), `E` on dashes, Artillery `R` key (`T`) on `Target selector` or `Closest to cursor`. `Q`, `W` and `R` can be placed to hit several enemies.
- **Yone** (`johncore_yone.core`): `Q` & `W` in combat, `Q` placed to hit several enemies, auto `R` on CC'd enemies (`Space`), semi-manual `R` (`T`), `Q` in lane clear (`Q3` optional), `Q3` / `E` evade dashes.
- **Yunara** (`johncore_yunara.core`): `Q` in range, predicted `W` between autos, `E` while moving & fleeing, `R` on `Space`, Evade `R + E` on level-5 danger, flee key.
- **Zeri** (`johncore_zeri.core`): semi-manual `W` (`H`), direct `W` in combat (off by default), harass mana reserve, `E` escape when walking can't dodge, `Q` on turrets in push (`V`), `Q` weaving & charged attacks.

---

## How to install the `.core` files
1. Download the archive and extract it.
2. Delete any old `.core` files: v2.x (`farming_orbwalker.core`, `target_selector.core`, `evade.core`, `prediction.core`, `utility.core`, old unprefixed champion files) and older JohnCore versions.
3. Copy the 4 core files and your champion file into your LoLcore scripts folder and load them.
4. Built-in LolCore **features** off. In **`johncore_core`** tick **`Use API for onCombo`**, **`Use API for onOrbwalk`** and **`Use API for onCustomLasthit`**. In League, **"Target Champions Only as toggle" off**.

Then hold Space.

<img width="387" height="261" alt="image" src="https://github.com/user-attachments/assets/74371ebd-09fd-45e1-b850-b2f5f93caae5" />
