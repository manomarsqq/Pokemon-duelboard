# Pokémon Battle Screen Builder

Make Pokémon battle screens for your AO3 or fiction.live story by clicking and typing — no code to write.

**Open the builder:** https://manomarsqq.github.io/Pokemon-duelboard/

## What it does

- Shows a battle the way the games do: each trainer's name and party Poké Balls, the field, HP boxes with name, gender, level and an HP bar that turns yellow and red, status tags (PAR, BRN, PSN, TOX, SLP, FRZ, FNT) and the message box ("What will Pikachu do?").
- **Singles, doubles and triples:** one to three Pokémon on each side, set separately, and an empty slot keeps the space when a Pokémon has left the field.
- **Look up** fills in a Pokémon's types, abilities, gender, max HP for its level and its sprite by name, from [PokéAPI](https://pokeapi.co/)'s free database. Type a move's name and it fills in the move's type and PP.
- **Sprites:** animated (Pokémon #1–649) or still, front view for the opponent and back view for your side, shiny and female versions included. You can paste your own picture link instead.
- **Move panel:** four move buttons coloured by type, with PP, and one can be highlighted as the chosen move.
- **Field:** eleven backgrounds, weather that tints the scene (sun, rain, sandstorm, snow, hail, fog, strong winds), terrain, other effects such as Trick Room, and the turn number.
- Stat changes and effects show as tags under the HP bar ("Atk +2" in red, "Spe −1" in blue), and a gold arrow marks the target.
- **Info panels:** pointing at (or tapping) a Pokémon shows its types, HP, ability, item, moves and your notes over the message box.
- **Battle log line** for the story between screens: who used what, a critical hit, how effective it was, and the HP change. One button applies the change to the HP bar.
- **Copy battle code** gives you HTML to paste into your chapter (in AO3's HTML mode, or fiction.live's Source view). Paste a battle back in to keep editing it next turn.
- **Where you're posting** (AO3 or Fiction.live) at the top of the builder changes the battle code and the steps to suit that site.

## Using it on AO3

1. **Once per work:** copy the Work Skin (the button in the builder, or `ao3-work-skin.css`), create it under *Dashboard → Skins → My Work Skins → Create Work Skin*, and select it on your work's Edit page.
2. Build your battle, press **Copy battle code**, and paste it into your chapter with the editor in **HTML** mode.

## Using it on fiction.live

1. Set **Where you're posting** to **Fiction.live** in the builder.
2. **Once per story:** turn on **scripting** in your story's Story Settings (fiction.live only uses a story's CSS while it's on). Open your story's CSS page by adding `/css` to the end of the story's address, press **Copy the story CSS** in the builder, and paste it into the box. It saves by itself.
3. Build your battle, press **Copy battle code**, click **Source** in the update editor's toolbar, paste, click **Source** again, and post the update.

Fiction.live's editor breaks tables apart and merges identical tags that sit side by side, and it cleans HTML out of a story's CSS. So its battle code builds the screen from divs, and its stylesheet has no comments. Use the builder's fiction.live versions rather than the AO3 ones.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The builder. Everything it needs is inside this one file. |
| `ao3-work-skin.css` | The AO3 Work Skin, with comments explaining every part. The builder makes fiction.live's copy from it. |

`index.html` carries its own copy of the Work Skin in the `<script type="text/plain" id="skin-css">` block, and writes sections 13 and 14 (the size classes) itself. If you change the skin, change it there, then copy it from the builder into `ao3-work-skin.css`.

## Pictures

AO3 and fiction.live link to pictures hosted elsewhere. **Look up** fills in each Pokémon's sprite from [PokéAPI's sprite collection](https://github.com/PokeAPI/sprites) on GitHub.

To use a different picture, upload it to an image host and paste the **direct** link (it usually ends in `.png` or `.gif`).
