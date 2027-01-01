# Custom Sound Effect Overhaul



Standalone audio overhaul mod for **Ascension Sandbox `0.14.19`**, built for **Meridian Loader `0.3.8`** (Android & PC). Replaces the game's soundtrack and combat/world sound effects with **17 looping Xianxia BGM tracks** and **67 custom-synthesized DSP sound effects**.







## Highlights

- **17 looping OGG Vorbis BGM tracks** routed across **22 location, biome, combat, and tribulation slots**.
- **67 custom synthesized `.wav` SFX** covering weapons, elemental techniques, cultivation breakthroughs, beasts, instruments, formations, talismans, and world events.
- **Open button-click slot:** `audio/sfx/click.wav` is intentionally left out so you can drop in your own preferred UI click sound (or keep the native feel).
- **Standalone Meridian zip:** Only contains `manifest.json`, `Meridian.CustomSoundOverhaul.dll`, `audio/`, and `CREDITS.txt` (~35.9 MB). Zero game DLLs or loader files bundled.

---

## Installation

1. Install **Meridian Manager `0.3.8`** with **Ascension Sandbox `0.14.19`**.
2. Download `Meridian-CustomSoundOverhaul-v0.2.1.zip` from [Releases](https://www.google.com/search?q=..%2F..%2Freleases).
3. Import the `.zip` directly into Meridian Manager (no manual extraction required on Android).
4. Enable **Custom Sound Effect Overhaul** and launch the game.

> **Compatibility:** Use **only one** audio overhaul mod at a time. If you also run **Immortal UI**, disable its built-in audio option so BGM/SFX hooks do not conflict.

### Adding Your Own `click.wav`
To customize the UI button click sound, place a mono or stereo `.wav` file at:
```text
audio/sfx/click.wav
```
inside the mod folder (or zip) and reload the game.

---

## BGM Tracklist (`audio/music/*.ogg`)

| File | Track Title | Source / Artist | ISRC |
| --- | --- | --- | --- |
| `bgm_title.ogg` | *Steps Among the Clouds* | Original instrumental (Lyria AI) | — |
| `bgm_peace_overland.ogg` | *Ishikari Lore* | Kevin MacLeod (`incompetech.com`) | `USUAN1100192` |
| `bgm_mortal_market.ogg` | *Shenyang* | Kevin MacLeod (`incompetech.com`) | `USUAN1600066` |
| `bgm_sect_hall.ogg` | *Eastminster* | Kevin MacLeod (`incompetech.com`) | `USUAN1100719` |
| `bgm_cultivation.ogg` | *Ripples* | Kevin MacLeod (`incompetech.com`) | `USUAN1100691` |
| `bgm_clan_estate.ogg` | *Guzheng City* | Kevin MacLeod (`incompetech.com`) | `USUAN2100001` |
| `bgm_spirit_vein.ogg` | *Eastern Thought* | Kevin MacLeod (`incompetech.com`) | `USUAN1100682` |
| `bgm_romance_night.ogg` | *Nu Flute* | Kevin MacLeod (`incompetech.com`) | `USUAN1100680` |
| `bgm_ruins.ogg` | *Himalayan Atmosphere* | Kevin MacLeod (`incompetech.com`) | `USUAN1100204` |
| `bgm_nether_demon.ogg` | *Asian Drums* | Kevin MacLeod (`incompetech.com`) | `USUAN1100396` |
| `bgm_deep_sea.ogg` | *Cambodian Odyssey* | Kevin MacLeod (`incompetech.com`) | `USUAN1100585` |
| `bgm_spar.ogg` | *Lotus* | Kevin MacLeod (`incompetech.com`) | `USUAN1900019` |
| `bgm_combat.ogg` | *Volatile Reaction* | Kevin MacLeod (`incompetech.com`) | `USUAN1400039` |
| `bgm_boss_realm.ogg` | *Black Vortex* | Kevin MacLeod (`incompetech.com`) | `USUAN1300037` |
| `bgm_tribulation.ogg` | *Strength of the Titans* | Kevin MacLeod (`incompetech.com`) | `USUAN1900052` |
| `bgm_victory.ogg` | *Finding Movement* | Kevin MacLeod (`incompetech.com`) | `USUAN1100693` |
| `bgm_defeat.ogg` | *Hero Down* | Kevin MacLeod (`incompetech.com`) | `USUAN1100880` |

---

## Included SFX (`audio/sfx/*.wav` — 67 Files)

| Category | Sound Files |
| --- | --- |
| **Weapons & Swings** | `bow`, `loose`, `swing_blade`, `swing_fist`, `swing_heavy`, `swing_spear`, `swords`, `throw`, `whip`, `whiff` |
| **Impacts & Hits** | `bite`, `claw`, `heavy`, `hit_beast`, `hit_blade`, `hit_blunt`, `hit_fist`, `hit_pierce`, `hit_qi`, `hit_soul`, `hit_sound`, `sever` |
| **Elements & Techniques** | `detonate`, `earth`, `fire`, `ice`, `lightning`, `metal`, `thunder`, `water`, `wind`, `wood` |
| **Cultivation & Spiritual** | `aura`, `beast_shape`, `cast`, `chant`, `domain`, `formation`, `insight`, `natal`, `perfection`, `puppet`, `sense`, `soul`, `summon`, `talisman`, `words` |
| **Movement & Defense** | `dodge`, `feint`, `flee`, `guard`, `shift`, `step`, `swap`, `yield` |
| **Instruments, Items & Events** | `call`, `coin`, `cough`, `death`, `event`, `fan`, `flute`, `heal`, `image`, `pill`, `strings`, `success` |

*(All `.wav` files are located under `audio/sfx/`. `click.wav` is intentionally omitted.)*

---

## Credits & Licensing

- **Original Title Theme (`bgm_title.ogg`):** *"Steps Among the Clouds"* — original instrumental generated with Lyria (AI).
- **16 BGM Tracks:** Music by **Kevin MacLeod** ([incompetech.com](https://www.google.com/search?q=https%3A%2F%2Fincompetech.com)), licensed under **Creative Commons: By Attribution 4.0 / 3.0** ([creativecommons.org/licenses/by/4.0](https://www.google.com/search?q=http%3A%2F%2Fcreativecommons.org%2Flicenses%2Fby%2F4.0%2F)).
- **67 SFX:** Synthesized procedurally via Python DSP.
- Full license details are also included in `CREDITS.txt` inside the mod archive.
- **Game:** [Ascension Sandbox](https://ascensionsandbox.itch.io/ascension-sandbox) · **Loader:** Meridian Loader `0.3.8`.
