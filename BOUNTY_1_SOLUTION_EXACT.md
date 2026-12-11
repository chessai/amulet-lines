# Bounty 1 Solution: 1 Spelunking, 0 Amulet, 5-Land Scapeshift

## Deckbuilding Changes (3 swaps, within the 3-card limit)

- **Removed (3):** `1 Vexing Bauble`, `2 Arboreal Grazer`
- **Added (3):** `1 Ghost Quarter`, `1 Colossal Skyturtle`, `1 Snow-Covered Forest`

*(Why `Snow-Covered Forest`: keeps the starting battlefield exact — `1 Simic Growth Chamber` + `4 Forest` — while guaranteeing a fetchable basic land in the library for `Ghost Quarter` regardless of whether the base list's `3 Forest` represents library or full-deck count.)*

---

## Starting Conditions

- **Battlefield:** `1 Spelunking`, `0 Amulet of Vigor`, `1 Simic Growth Chamber`, `4 Forest`
- **Hand:** `Scapeshift` *(being cast)*
- **Graveyard:** Empty
- **Floating mana:** `1` *(valid even in the worst case where this floating mana is colorless `{C}`)*
- **Land drop available:** No

---

## Line

1. **Resolve `Scapeshift`**, sacrificing `1 Simic Growth Chamber` and `4 Forest` (`5` lands -> Graveyard).  
   Search for `2 Crumbling Vestige`, `1 Ghost Quarter`, `1 Simic Growth Chamber`, `1 Tolaria West`. All `5` enter **untapped** via `Spelunking`.
   - Tap `2 Crumbling Vestige` (both ETB triggers + taps -> `2{U} + 2{C}`), `Simic Growth Chamber` (`{G}{U}`), and `Tolaria West` (`{U}`).
   - Resolve `Simic Growth Chamber`'s bounce trigger returning `Tolaria West` to hand.  
   **State:** `8` mana floating (`4{U} 1{G} 3{C}`); `Tolaria West` in hand; Graveyard: `Scapeshift`, `Simic Growth Chamber`, `4 Forest`.

2. **Tap and sacrifice `Ghost Quarter`** targeting one of your `Crumbling Vestige`s (`Ghost Quarter` + `Crumbling Vestige` -> Graveyard). Search for `Snow-Covered Forest` (enters **untapped** via `Spelunking`) and tap it for `{G}`.  
   **State:** `9` mana floating (`4{U} 2{G} 3{C}`); `7` lands in graveyard.

3. **Transmute `Tolaria West`** (`{1}{U}{U}`, `Tolaria West` -> Graveyard) for `Summoner's Pact`. Cast `Summoner's Pact` (`0`) searching for `Aftermath Analyst`. Cast `Aftermath Analyst` (`{1}{G}`) and activate its ability (`{3}{G}`, sacrificing it).  
   **State:** `0` mana floating; `Aftermath Analyst`, `Summoner's Pact`, `Tolaria West` in graveyard (`8` lands total in graveyard).

4. **`Aftermath Analyst` resolves**, returning all `8` lands from graveyard **untapped** via `Spelunking`: `4 Forest`, `1 Simic Growth Chamber`, `1 Crumbling Vestige`, `1 Ghost Quarter`, `1 Tolaria West`.
   - Tap all returned lands (`4 Forest` -> `4{G}`, `Simic Growth Chamber` -> `{G}{U}`, `Crumbling Vestige` ETB + tap -> `{U}{C}`, `Tolaria West` -> `{U}`, `Ghost Quarter` -> `{C}`).
   - Resolve `Simic Growth Chamber` bounce trigger returning `Tolaria West` to hand.  
   **State:** `10` mana floating (`5{G} 3{U} 2{C}`); `10` lands on battlefield; `Tolaria West` in hand.

5. **Transmute `Tolaria West`** (`{1}{U}{U}`, `Tolaria West` -> Graveyard) for `Summoner's Pact`. Cast `Summoner's Pact` (`0`) searching for `Colossal Skyturtle`.  
   Channel `Colossal Skyturtle` (`{1}{G}`, discarding it -> Graveyard) returning `Scapeshift` to hand.  
   Cast `Scapeshift` (`{2}{G}{G}`), sacrificing all `10` lands on battlefield (`10` lands -> Graveyard).  
   **State:** `1` mana floating (`{G}`); `11` lands in graveyard (`4 Forest`, `Snow-Covered Forest`, `2 Simic Growth Chamber`, `2 Crumbling Vestige`, `Ghost Quarter`, `Tolaria West`).

6. **Resolve the second `Scapeshift`**, searching for `10` lands (all enter **untapped** via `Spelunking`, with `Echoing Deeps` copying a `Crumbling Vestige` in graveyard):
   - `Shifting Woodland` (`{G}`)
   - `Simic Growth Chamber` (`{G}{U}`)
   - `2 Gruul Turf` (`2{R}{G}`)
   - `Crumbling Vestige` (`{U}{C}`)
   - `Echoing Deeps` as `Crumbling Vestige` (`{U}{C}`)
   - `Urza's Cave` (`{C}`)
   - `Urza's Saga` (`{C}`)
   - `Otawara, Soaring City` (`{U}`)
   - `Mirrorpool` (`{C}`)
   Tap all `10` lands (`+15` mana -> `16` total: `5{G} 4{U} 2{R} 5{C}`) and bounce `2 Gruul Turf` and `Otawara` to hand.  
   **State:** `16` mana floating; Graveyard has `Scapeshift` (Sorcery), `Summoner's Pact` (Instant), `Aftermath Analyst` & `Colossal Skyturtle` (Creature), `Tolaria West` & other lands (Land) -> **Delirium is active (4 types)**.

7. **Activate `Shifting Woodland`** (`{2}{G}{G}`) targeting `Aftermath Analyst`, then activate Woodland-as-Analyst (`{3}{G}`, sacrificing `Shifting Woodland`).  
   `Analyst` returns all `12` lands from graveyard untapped (`Shifting Woodland`, `Tolaria West`, `2 Simic Growth Chamber`, `2 Crumbling Vestige`, `Ghost Quarter`, `Snow-Covered Forest`, `4 Forest`).
   - Tap returned lands (`+17` mana -> `25` mana floating) and bounce `Tolaria West` with a `Simic Growth Chamber` trigger.
   - Transmute `Tolaria West` (`{1}{U}{U}`, `22` mana left) for `Zuran Orb` (`0`) and cast `Zuran Orb`.  
   *(At this point you control `Zuran Orb`, `Urza's Saga`, `Shifting Woodland`, `Urza's Cave`, `Mirrorpool`, `Echoing Deeps`, and all mana lands with `22` floating mana.)*

8. **Deterministic Loop:**
   - Sacrifice `Urza's Saga` (Enchantment + Land) and all mana-producing lands (leaving `Shifting Woodland` on battlefield) to `Zuran Orb`. Graveyard always holds `Sorcery` (`Scapeshift`), `Instant` (`Summoner's Pact`), `Creature` (`Aftermath Analyst`), `Enchantment` (`Urza's Saga`), and `Land` (`5` card types -> Delirium is permanently active).
   - Activate `Shifting Woodland` (`{2}{G}{G}`) targeting `Aftermath Analyst`, then crack it (`{3}{G}`) to return `Shifting Woodland`, `Urza's Saga`, and all sacrificed lands **untapped** via `Spelunking`.
   - Tap the returned lands (`+18+` mana vs `8` spent -> nets `+10+` mana of every color per iteration), repeat for infinite mana, infinite life, and infinite `Primeval Titan` / `Hanweir Battlements` / `Mirrorpool` haste kills.
