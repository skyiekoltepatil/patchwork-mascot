# Living 3D Patchwork Mascot

*Patchwork Prompt Pattern — Source: `Living 3D Patchwork Mascot — Prompt Pattern` (`@dhakrey.ai`)*

> Make me my own living 3D mascot: a chunky stuffed creature sewn from patchwork cloth, as if someone cut up their grandmother’s old quilt, filled it with cotton, and it woke up. It lives on a web page, watches my mouse and reacts to me.

---

<!-- COPY FROM HERE -->

## 1. ASK ME FIRST

Send me these five questions in one short message, with the examples, then stop and wait for my answers. No code yet.

- What should it be? (an animal, a letter, a food, an object, something made up)
- Which two or three colors?
- What mood is it in? (sleepy, cheeky, grumpy, shy, hyper)
- What makes it special? (huge ears, one tooth, a fluffy tail, or nothing)
- What goes on the little cloth label on its side? (a letter, a name, or nothing)

If I say "you choose", pick something charming and a bit weird, not the first idea everybody has.

## 2. DESIGN

- A shape I would recognize from its shadow alone: one fat body, short stubby legs or none, one or two big features. Nothing thin, because a cushion can't be thin. A letter becomes a fat balloon letter with a face. It stands flat on the floor.
- Two very big eyes, close together, each about a fifth as wide as the body. A small soft nose, beak or mouth only if it suits the character.
- Eight cloths: plain, tiny flowers, polka dots, thin grid, stripes, corduroy ribs, little crosses and gingham, all in my colors plus cream. My main color covers about a third of the patches, so it still reads as one character. The same cloth never sits next to itself.
- One fluffy part where it makes sense: inner ears, belly, tail tip or hair.
- It should look like a photo of an expensive handmade toy. Not a flat cartoon, not shiny plastic, not a few balls stuck together.
- It is its own character. Don't copy a known cartoon or a company's mascot.

## 3. BUILD

One HTML file with everything in it, compact, around 600 lines, so it doesn't get cut off. The only thing it loads is three.js r128:

```text
https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js
```

No images, no 3D models, no other libraries. You make everything in code.

### Body

- Write one distance function, `body(x, y, z)`, from fat rounded shapes (ellipsoids, capsules, rounded boxes) joined with a smooth minimum of about 0.2. The whole character fits in a box 2.8 wide, 2.8 high and 1.6 deep, centered on 0, 0, 0.
- Turn it into one closed, indexed mesh with surface nets: grid step about 0.022, typed arrays, empty space all around. Pull every point exactly onto the surface along the gradient. Flip every triangle that faces inward.

### Padding

- Cut it into diamonds as seen from the front: `a = (x + y) * 0.7071`, `b = (x - y) * 0.7071`, with a seam at every multiple of 0.45 in both directions.
- Slide points that are within half a grid step of a seam exactly onto it, still on the surface, and split the squares there along the seam, so the seams come out clean.
- Fill every diamond like a small cushion: move each point outward along its normal by `0.1 * (1 - exp(-5 * abs(sin(PI * a / 0.45) * sin(PI * b / 0.45))))`, then calculate the normals again.
- Soft shadow in the folds: for every point compare `body(point + normal * 0.2)` with 0.2. The smaller it is, the darker the vertex color, down to about half.

### Cloth

- Lay the cloth on from the front: `u = (x + 1.7) / 3.4`, `v = (y + 1.7) / 3.4`, using each point's position before the padding.
- Draw two 2048 x 2048 canvases that follow the same diamonds, with 0, 0 in the middle.
  - **Color:** every patch with its crisp print, and a soft darker line along every seam.
  - **Height, used as the bump map:** short folds that start at the seams and fade toward the middle of the patch, the corduroy ribs, and a faint weave with threads about 10 pixels wide (draw one small tile and repeat it, only about a tenth of the black-to-white range).
- `MeshPhysicalMaterial`, roughness 0.9, no metalness, a little sheen (in r128 sheen is a Color). In r128 `bumpScale` is a real height, so keep it around 0.02.
- Real stitches beside every seam: an `InstancedMesh` of small stretched spheres, about 0.055 long and 0.016 thick, in a light thread color, half sunk into the padded surface. Find the surface by marching `body()` from the front. Keep them away from the eyes and the nose.
- The fluffy part: about 5,000 thin cones in an `InstancedMesh`, rooted in the skin, each leaning a little differently, dark at the root and light at the tip.
- The label: a small woven tag with my text, sewn into its side. It swings a little when the character moves.

### Face

- The eyes are glossy white balls, sunk halfway into the cloth. The pupil is a black cap that rolls around the ball, never a flat disc. A small white highlight stays at the upper left.
- The eyelids are cloth half-spheres in the main color, slightly bigger than the ball. The mood decides how low they rest.

### Light and camera

- Light it like a photo studio. Build a small scene of glowing panels and turn it into the environment with `THREE.PMREMGenerator`, so the eyes and nose get real window reflections. Add one warm key light from the upper left with soft shadows, and a soft dark shadow right under the character.
- Use `sRGBEncoding` for the output and the color canvas, and `convertSRGBToLinear()` on every other color, so lids, stitches and fluff match the cloth. No ACES tone mapping, it turns the cloth gray. Even the cream cloth still shows its weave and never burns out to white.
- Field of view about 24 degrees, slightly from above. Work out the distance from the shape of the window, so nothing is cut off on a phone or a wide screen.
- Keep the canvas transparent and put one calm background color on the page behind it, so I can use the mascot on any website. Set `preserveDrawingBuffer` to true, so I can right-click it and save it as a picture.

## 4. BRING IT TO LIFE

Everything moves on springs. Nothing snaps, nothing slides at a constant speed. The mood shows in how fast it reacts and how high it jumps.

- The eyes find my mouse first. The body follows a moment later, turns up to 22 degrees and leans a little. Never turn it further, the pattern is made for the front.
- On a phone it follows my finger. When nothing moves, it looks around by itself and sometimes straight at me.
- It breathes all the time and blinks every 2 to 5 seconds, sometimes twice.
- When I click or tap it, it ducks, jumps and lands softly, with squash and stretch.
- After 10 seconds alone it falls asleep: the lids sink and the breathing slows down. When I come back, it wakes up with a small start.
- If someone's device asks for less motion, keep only the eyes and the blinking.

## 5. CHECK BEFORE YOU SHOW ME

- r128 has no `CapsuleGeometry`, no `OrbitControls` and no `RoomEnvironment`. Don't use them.
- One closed body, puffy patches with clear seams, stitches lying on the cloth, both eyes looking at the same spot, nothing floating, nothing cut off, no errors.
- 60 frames a second on a normal laptop: pixel ratio 2 at most, and every shape is made once at the start.
- If you can open the page yourself, look at it and fix what looks wrong.

Then show me the finished page, running if you can, without a long explanation, and ask me what I want to change. If something looks broken, ask me for a screenshot and fix it from that.
