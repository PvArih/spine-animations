# Gummy Bonanza: animated art (Spine 4.2)

Everything from the four art packages (CHARACTER, FRAMES, LOGO, SYMBOLS), animated from code and exported as Spine 4.2 skeletons: 24 of them. Each sits in its own folder with `NAME.json`, `NAME.atlas` and `images/` (one picture per atlas page, so pack them however your pipeline wants).

```
character/bear                 the gummy bear       idle 6 s, intro, outro, happy, win, laugh, wave, dance 4 s, excited, sad
frames/frame_base, frame_bonus the reel frames      idle 6 s, win 1.2 s, intro 0.9 s
symbols/pink_heart, yellow_star, jelly, crown, cola
symbols/green_bear, blue_bear, orange_bear, pink_bear, red_bear
symbols/wild, scatter, clover, gold_clover, bolt, wheel, golden_wheel, bear_symbol
symbols/grey_heart, grey_clover
                               idle 4 s, land 0.6 s, win 1.3-2.1 s, destroy 0.5 s
logo/logo                      intro 2.4 s, idle 6 s, outro 0.6 s
viewer/index.html              opens every element in the browser (no server needed); the pictures are in it at full size
source/                        the scripts that build all of it from the layered PNGs
```

Sizes are the artist's: symbols on a 1240 x 1240 canvas with the skeleton's origin in its middle, the character 1440 x 1440, the logo 2000 x 2000, the frames 3840 x 2160.

## How the animations join

* **Symbols**: `land`, `win` and `destroy` all start from the idle's first frame; `land` and `win` end in it, so `idle` can follow with mix 0. `destroy` ends in nothing (the symbol squashes, swells and pops: for games where winning symbols go).
* **Character**: every animation starts and ends on the same resting picture (the idle's first frame), so any of them can follow any other with mix 0. `intro` starts from nothing, `outro` ends in nothing. `dance` and `excited` can be looped.
* **Frames**: `win` and `intro` end in the idle's first frame; `win` also starts from it.
* **Logo**: intro -> idle (loop) -> outro, mix 0. To leave, let the running idle loop finish, then play the outro.

Events: `land` (symbols, character, logo board), `hit` (the accent of a symbol's win), `spin` (a wheel starts turning), `destroy`, `jump` (character), `pop` (the first bear comes up in the logo), `frame_win`, `frame_in`.

## Everything is jelly

Pieces are soft bodies, not rigid stickers. A candy is a mesh on a base bone and a top bone: it squashes when it lands, stretches when it jumps, and its top lags and wobbles after every move (the pudding is flicked and wobbles on its base). The bears (the five symbol bears, the big bear in its box, the three bears of the logo and the character) are each one flat picture, rigged as one mesh whose points follow, softly blended, the bones of the parts they lie in: head, face, muzzle, two ears, two arms, two feet, body. Nothing is cut, so nothing can tear:

* the **head turns**: the face slides over the head (the muzzle, which stands out, a little further; the ears, which are behind, the other way), so a bear looks to one side and to the other;
* the bears **blink**: they have no eyelids in the art, so lids were grown from the skin around each eye, with a lash line; the blue bear's eyes are painted shut and stay so;
* ears, arms and feet wobble after every move.

Which part a point of a bear belongs to is read from the picture itself: the solid picture inside a limb's outline is that limb and moves as one piece, the place where it joins the body bends softly over a wide band, and the empty space and the glow round a limb go with that limb (between two limbs, evenly from one to the other). So a foot keeps its outline while it kicks, the glow stays on it, and the notch between a paw and a cheek can close without anything folding over.

Each symbol wins in its own way: the heart beats, the star spins once, the pudding wobbles, the crown hops and tilts, the cola is shaken and pops up, the bolt charges and strikes, the clovers swell and rock, the gem spins about its upright axis, the cup leaps out of its tile, the wheels really spin (two turns, the golden one three; the pointer ticks over every peg, slower and slower), the big bear pops up out of its box; green bounces for joy, blue giggles, orange wags its head and waves, pink is startled, red swells with rage and stamps.

## Where the light comes from

All light is made of the art itself: a piece flashes by drawing its own picture once more as light, a soft glow in its own shape swells behind it, and a smooth band of light crosses it, made of its own picture cut into strips 8 to 16 pixels wide (on these large canvases that is narrow enough to read as one light, not as tiles). Nothing round is laid over anything: no rings, no discs of light, no ray wheels, no flying sparks. The round wheels get no glow behind them at all. The only sparkles are the artist's own (the PARTICLES layers), taken apart into single stars that wink in place. On the symbols each star is drawn again with a sharp edge, in the shape, size, place and colour the artist gave it, on top of the painted soft star, which stays as its glow; an additive copy (`star_N_glow`) lights up at the peak of the wink. Painted soft only, a star went to mush the moment it grew. In a wink a star dips, swells by about a quarter, tilts 16 degrees and settles. The stars of the logo are the painted ones, untouched.

## What was checked, and how

All 24 skeletons load in the Spine 4.2 runtime (spine-core 4.2); every animation was compared with the idle's first frame at the ends that must join (all join); stills of every element were looked at. For every bear, every triangle of its mesh was followed through every animation, 120 samples a second: none turns over, and none that shows anything is squeezed below a quarter of its area (character 0.26 at the worst, symbol bears 0.43, logo bears 0.63). Not checked: the Spine editor, motion itself (stills only), a game engine, a phone.

One limit worth knowing: the character is one flat picture, so its paw can swing out and wiggle but cannot be lifted high (a mesh cannot slide one part of a picture over another). With the arm on a layer of its own, and what it covers painted in, it could wave properly. For the same reason its head cannot hang far over the paw under its cheek: in `sad` the whole body sinks and the paws sink with it.

## Changed in version 2

* **Stars on the symbols** (bolt, clover, gold_clover, wild, scatter, wheel, golden_wheel, bear_symbol): sharp instead of soft, no longer greyed or turned 45 degrees in the wink. Each of these skeletons has three new slots, `star_1_glow` to `star_3_glow`; the star pictures are new.
* **The bears' limbs** (character, five symbol bears, bear_symbol, the three logo bears): bound to the bones by the picture's own outlines, as described above. In version 1 the character's foot folded over in `sad` (a straight cut across it) and outlines smeared where a limb met the body; the same check now finds no fold in any bear. The character's picture and glow are cut to one box and share one mesh, so the glow follows the bear point for point (`bear.png` and `bear_glow.png` are new, same art).
* **Character**: in `sad` the head hangs less and the body sinks more; in `dance` the paw on the side the head leans to gives way. Nothing else in the timing changed.
* Unchanged, byte for byte: pink_heart, yellow_star, jelly, crown, cola, grey_heart, grey_clover, frame_base, frame_bonus.
* **Viewer**: the pictures are in it at full size (they were at half size), so it is sharp on dense screens too.

## Rebuilding

```
uv run --with opencv-python-headless --with numpy python source/gummy_build.py <folder with CHARACTER, FRAMES_2, LOGO_4, SYMBOLS_5 unpacked> <out dir> [names ...]
```
