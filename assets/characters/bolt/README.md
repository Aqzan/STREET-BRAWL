# Bolt sprite assets

Place the generated atlas at:

`assets/characters/bolt/bolt_atlas.png`

The game renderer expects a 768 × 1536 PNG atlas with 6 columns and 12 rows of 128 × 128 frames. Rows, top to bottom:

0 idle, 1 walk, 2 run, 3 jump, 4 crouch, 5 block, 6 punch, 7 hit, 8 special, 9 victory, 10 defeat, 11 recover.

The renderer has a vector fallback if the PNG is absent. The generated ZIP supplied with this project contains the atlas and extracted frames; copy `bolt_atlas.png` into this folder to activate the sprite renderer.

Note: the current atlas uses the punch sequence as a temporary visual for kick; a dedicated kick row will be added later.
