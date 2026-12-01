# 鸡兔塞笼 art credits

## Used in this build

### Generated game art
Character parts, the cage, and the farm backdrop were drawn for this prototype
(GenerateImage) to match the requested 2D cartoon / slight 2.5D farm style, then
sliced into the `ASSETS` manifest names.

- `farm_bg.jpg` — sky-blue farm with red barn, windmill, trees, and a wooden counter
- Chicken parts: `chicken_body.png`, `chicken_head.png`, `chicken_comb.png`,
  `chicken_beak.png`, `chicken_eye.png`, `chicken_leg_fl.png`, `chicken_leg_fr.png`
- Rabbit parts: `rabbit_body.png`, `rabbit_head.png`, `rabbit_ear_l.png`,
  `rabbit_ear_r.png`, `rabbit_eye.png`, `rabbit_nose.png`, `rabbit_tail.png`,
  `rabbit_leg_fl.png`, `rabbit_leg_fr.png`, `rabbit_leg_bl.png`, `rabbit_leg_br.png`
- Farmer customer: `customer_head.png`, `customer_body.png`,
  `customer_arm_l.png`, `customer_arm_r.png`
- Cage: `cage_back.png`, `cage_bar.png`, `cage_frame.png`

Wood / cream HUD chrome (title sign, order plate, counters, tray, 交货 button)
is CSS, not an external pack.

## Open-source packs reviewed (not used in the shipped sprites)

Listed so the research in the design docs is recorded. These packs are
license-safe but did not match the reference closely enough, or could not be
split into the required head / body / leg_* animation parts.

### Kenney Animal Pack Redux — CC0 1.0
- Author: Kenney Vleugels (Kenney.nl)
- License: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
- Source: https://kenney.nl/assets (also https://opengameart.org/content/animal-pack-redux)
- Mentioned in `design/chicken-rabbit-packing-spec.md` (“Kenney 动物多是静态”).
- Includes whole-body chicken and rabbit sprites in several flat styles.
  Not used: static (not split into manifest parts) and flatter than the target look.

### Kenney Background Elements — CC0 1.0
- Author: Kenney Vleugels (Kenney.nl)
- License: CC0 1.0
- Source: https://opengameart.org/content/background-elements
  (zip: https://opengameart.org/sites/default/files/kenney_backgroundElements.zip)
- Trees / hills / clouds. Not used: the generated farm backdrop better matches
  the reference (soft sky, red barn, windmill, wooden counter).

### Kenney UI Pack — CC0 1.0
- Author: Kenney Vleugels (Kenney.nl)
- License: CC0 1.0
- Source: https://opengameart.org/content/ui-pack
  (zip: https://opengameart.org/sites/default/files/kenney_ui-pack.zip)
- Generic blue/grey UI. Not used: the HUD is wood/cream CSS to match the farm.

### Also noted in the idea-digests docs (not downloaded into this game)
- [Kenney Furniture Kit](https://kenney.nl/assets/furniture-kit) (CC0) — listed in
  `design/top-games-research.md` for a different prototype.
- [Calinou/awesome-gamedev](https://github.com/Calinou/awesome-gamedev)
  (CC-BY-SA-4.0 as a directory) — catalog pointer, not an art pack.
- Kenney Toon Characters 1 (CC0, OpenGameArt) — considered for a farmer; the
  generated straw-hat / plaid / overalls customer matches the reference more closely.
