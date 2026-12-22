# MAX HEADROOM'S APPENDIX !!!
## v1.4 - Anti-Perfection, Reference, Test Script, Delivery
### Companion to max-headroom-spec.md + max-headroom-blender-build.md

LOL. This is the most important part.
Do NOT make him perfect. Perfect = wrong.

---

## A. ANTI-PERFECTION LOCK
### He Must Look Super Fake and Rubbery

Core Appeal:
- He is NOT a realistic digital human
- He is a rubber prosthetic head on a fiberglass suit
  pretending to be a computer
- The fakeness IS the character

### Frame Rate Lock
- Effective performance rate: approx 12 frames per second
- Irregular 10-15fps, target feel 12fps
- Render timeline 25fps, hold poses 2-3 frames
- Never smooth 24/25/30fps head movement
- Never motion blur. Motion blur makes him real.
- Never ease in/out. Snap, hold, snap.
- If it looks like smooth animation, it is WRONG. Add holds.

### Rubbery Rules
- Skin: Smooth rubber / foam latex, slight sheen
- No pores, no stubble, no wrinkles, no skin texture
- Cheeks do NOT deform naturally when he grins
- Brow furrows too deep, jaw opens too wide
- Head tilt goes too far for a human neck
- Hair is a solid cap, like a helmet
- Sunglasses are rigid, glued to head
- Torso is a plastic wedge, shoulders never move
- Teeth too white, too big, grin too wide

### Fake Computer Rules
- Freeze completely while background keeps moving
- Repeat exact same frame during stutter
- Snap to profile with no turn in between
- Glitch jump, then act like nothing happened
- Background hex is clean CGI, Max is rubber practical FX
  That mismatch is correct. Do not blend them.

### Quality Control - Reject If:
[ ] He looks handsome / realistic / cinematic
[ ] Skin looks like real skin
[ ] Hair looks like real hair
[ ] Movement looks smooth / natural / mocap
[ ] Suit wrinkles like cloth
[ ] Lighting looks soft / pretty / filmic
[ ] Render looks 4K clean

### Quality Control - Approve If:
[ ] He looks like a rubber mask talking
[ ] 12fps stutter is obvious
[ ] White tux looks like plastic
[ ] White sunglasses look like a toy prop
[ ] Grin is slightly disturbing
[ ] Freeze pose feels like computer paused
[ ] Thumbnail reads instantly

Rule: When in doubt, make it faker, stiffer, and hold the frame longer.

---

## B. REFERENCE SHEET DESCRIPTION
One page. Print it. Pin it. Build to this, not to realism.

Layout: 3 rows

Row 1 - Head:
[ ] Pose A Front Grin, white sunglasses, white tux
[ ] Pose B Serious Freeze, brow furrow, mouth flat
[ ] Pose E Full Profile, white temple arm visible

Row 2 - Signature Poses:
[ ] Pose F Head Tilt Laugh, 30-45deg tilt, jaw wide
[ ] Pose G Head Throw Back, chin up
[ ] Pose D 3/4 Turn

Row 3 - Details:
[ ] White Wayfarer sunglasses close-up, thick frame, black lens
[ ] Blonde hair cap top view, 3-4 carved grooves
[ ] Bowtie + striped placket close-up
[ ] Green hex background sample, cell density 12-16 across
[ ] Color swatches:
    Skin #D99A6C / Hair #E8D9A8 / Tux #F2F2EC
    Bowtie #0A0A0A / Hex #39FF3A / Hex Highlight #C6FF4A / Black #000000

Notes on sheet, big text:
- RUBBERY NOT REAL
- 12 FPS NOT SMOOTH
- TORSO NEVER MOVES
- GREEN HEX ONLY

---

## C. TEST SCRIPT - 5 SECOND ACCEPTANCE TEST
Use this exact line to test build. If this works, Max works.

Script:
"Hi! I'm M-M-Max Headroom. Catch the wave!"

Timing / Pose Map:
0.0s  Pose B  Freeze serious, silence, hex moving
0.7s  Snap Pose A  Grin
      Voice: "Hi!"
1.2s  Pose C  Talking jaw flap
      Voice: "I'm"
1.6s  Pose H  Stutter loop x3, jaw repeat, head micro-tilt, hex jump
      Voice: "M-M-Max"
2.6s  Pose C  Talking, grin
      Voice: "Headroom."
3.4s  Pose E  Full profile snap, hold 5 frames, no voice
3.8s  Snap Pose A  Front grin
      Voice: "Catch the wave!"
4.6s  Pose F  Head tilt laugh, jaw wide, freeze peak
5.2s  Snap Pose A  Grin hold, end

Audio Notes:
- Mono, bright announcer, heavy compression
- Stutter is hard-cut repeat, same pitch
- Freeze at start has no breath sound
- Laugh is short manic burst, not natural

Pass Test:
[ ] Stutter sync: voice + jaw + head + hex same frames
[ ] Freeze feels like computer pause
[ ] Profile snap has no in-between turn
[ ] Tilt laugh is too far, rubbery, funny
[ ] Whole thing feels approx 12fps, super fake

Fail Test:
- Smooth head turns, realistic lip sync, natural laugh timing
- Fix by adding frame holds and exaggerating poses

---

## D. DELIVERY EXPORTS

Master:
- 1440 x 1080, 4:3, 25fps timeline, 12fps performance feel
- ProRes 422 or PNG sequence for archive
- Audio: Mono voice, 48kHz, centered

Delivery Versions:
[ ] 9:16 Vertical: 1080 x 1920
    - Center crop, head top third, shoulders bottom third
    - Hex fills full frame, no black bars
    - Safe area: Keep sunglasses and bowtie center-safe
[ ] 16:9 Wide: 1920 x 1080
    - Max centered, hex extends sides
    - Do not stretch Max wider
[ ] 1:1 Square: 1080 x 1080
    - Tightest crop, shoulders edge to edge
[ ] 4:3 Original: 1440 x 1080
    - Reference / archive version

File Naming:
- max_poseA_grin_v01.mp4
- max_test_5sec_v01.mp4
- max_hex_loop_60sec_v01.mp4
- Version up, never overwrite final

Audio Delivery:
- Voice mono, loud, broadcast compressed
- No stereo widening on voice
- Music / FX stereo if added later, voice stays center mono

---

## E. FINAL LOCK STATEMENT

White tux. White sunglasses. Black bowtie. Striped placket.
Blonde rubber hair cap. Green hex wireframe slowly moving.
12fps irregular stutter. Snap poses. Freeze. Tilt laugh.
Super fake. Rubbery. Perfectly imperfect.

That is Max.

## END OF MAX HEADROOM'S APPENDIX !!!

## CORRECTION v1.4 - BACKGROUND PLANE FORMULA
### Overrides all previous tunnel / sphere descriptions

- Background graphics do NOT come from the center.
- No tunnel, no vanishing point, no flying through, no radial expansion.
- Background is a FLAT / slightly curved PLANE slightly behind Max.
- Depth: Shallow. Plane is close behind shoulders/head,
  approx 0.5-1.5m behind Max in scene scale.
- Max is in front of a graphic wall, not inside a computer volume.
- Motion formula: Drift / rotate from RIGHT to LEFT.
  - Primary movement: Right-to-left pan / drift of the plane texture
  - Secondary: Very slow rotation / shear of the plane,
    still biased right-to-left
  - Speed: Slow, constant, never fast scrolling
  - Cells enter frame right, exit frame left
- Hex cells stay same scale across frame. No center-large / edge-small
  tunnel compression. Slight perspective bend at edges only if plane curves.
- Cell scale lock: 12-16 hex cells across frame width, thin lines.
- Background animates slowly even when Max freezes.
- Glitch: Plane jumps / offsets for 2-3 frames, then resumes right-to-left drift.

### Material Correction - ALL RUBBER
- Jacket: Rubber / molded fiberglass, not cloth
- Shirt placket: Rubber panel, not cloth
- Bowtie: Rubber, not satin cloth
- Hair: Rubber sculpted cap, short sides, higher top, no strands
- Skin: Rubber prosthetic
- RENDER RUBBER NOT CLOTH.

### Face / Hair Correction
- Face: Thinner, narrower, more Canadian (Matt Frewer), long head,
  slim cheeks, squared jaw but not thick/wide
- Hair: Shorter on sides, higher volume on top, slicked back,
  3-4 big carved grooves, straight hard hairline

This correction overrides Sections 4 and 12 tunnel/sphere language.

## CORRECTION v1.5 - BOX BACKGROUND + YOUNGER MAX
### Overrides v1.4 flat plane description

Background is a BOX, not a single plane and not a tunnel:
- Box planes: back wall, top plane, bottom plane, left side wall, right side wall
- Each wall / plane has a geometric pattern (hex in our version)
- Walls meet at visible corner edges behind / around Max
- Top plane pattern is foreshortened, bottom plane foreshortened,
  side walls angled in perspective
- Box is shallow: back wall slightly behind Max,
  side/top/bottom walls close around frame edges
- The whole BOX rotates slowly, biased RIGHT to LEFT
- Rotation reveals different walls over time, corner edge drifts across frame
- No center vanishing point tunnel, no radial expansion
- Pattern drifts right-to-left on back wall as box rotates
- Hex scale: 12-16 cells across back wall, thin lines, green on black

Character age:
- Max looks a little younger: late 20s / early 30s, smooth rubber skin,
  no aging, no wrinkles, youthful grin, same thinner Canadian face
- Younger does NOT mean realistic. Still rubber prosthetic, fake, 12fps.

All previous locks remain: white tux rubber, white sunglasses,
rubber hair short sides high top, all rubber not cloth.

## CORRECTION v1.6 - SHALLOW BOX DEPTH RULE
### Perfect background shape, TOO DEEP is wrong

Rule: Shallow depth between Max's back and the back wall. ALWAYS.

- Back wall is immediately behind Max, almost touching his shoulders/head
- Gap: approx 0.3-0.6m behind Max in scene scale, never a room depth
- Box depth is compressed / squashed front-to-back
- Side walls are SHORT in depth: narrow strips at frame edges,
  not long walls receding away
- Top plane is a SHORT ceiling strip, bottom plane a SHORT floor strip
- Corner edges stay close to Max, near his head/shoulders in frame
- No deep interior, no room, no tunnel, no space to walk behind him
- If you can imagine standing behind Max, depth is TOO DEEP. Reject.
- Correct feel: Max in front of a shallow graphic box / closet / backdrop,
  graphic walls hug him close on all sides
- Box still rotates slowly right-to-left, corner drifts, pattern on all walls
- Rotation must not reveal deep depth. Keep box squashed while rotating.
- Hex pattern scale unchanged: 12-16 cells across back wall, thin lines

Blender implementation:
- Build box, then scale box depth axis to 0.25-0.4 of its width
- Place back wall 0.3-0.6m behind torso wedge
- Camera locked chest-up, Max fills frame, box edges just outside shoulders

Test: Freeze Max, look at side walls. Side wall visible width in frame
should be a narrow angled strip, not a large receding plane.

## CORRECTION v1.7 - NO TOP PLANE, CLOSER, ALL RUBBER FACE
- Depth even closer: back wall almost touching Max, shallowest gap
- NEVER see the top of the cube / top plane in frame
  - Top edge is out of frame above head, or cropped
  - Visible planes: back wall + left side + right side + sometimes bottom strip
  - If top ceiling plane is visible, framing/box is wrong. Reject.
- Feel is tight / claustrophobic graphic box hugging Max, not a room
- Hair: sides less poofy, flat tight to head, short
  Top hair higher, taller crest, slicked back rubber cap
- Shoulders/jacket sides less poofy, flat wedge planes
- EVERYTHING rendered rubber, including face:
  No real skin, no pores, no skin sheen, matte rubber prosthetic face
  No real fabric anywhere: jacket, shirt, bowtie all rubber
  No satin, no cloth weave, no fabric folds
- No thick glowing box edges: corners are pattern bends only

## CORRECTION v1.8 - CUBE WIDTH 133% OF VIEWPORT
- Cube / box width = 133% of viewport width (33% larger than frame)
- Box extends beyond left and right frame edges, never fully visible
- You see a cropped section of back wall + one corner/side wall at a time
- As box rotates right-to-left, corner enters right, drifts left across frame
- Cube height also exceeds viewport: top plane out of frame, never seen
- Depth remains shallow: back wall close behind Max
- This cropping is what makes it feel like a graphic environment,
  not a small box set sitting behind him
- Blender: frame width at back wall plane = W, box width = 1.33 x W
  Center box approx on Max, offset as it rotates
- Reject if both left and right corners are visible with margin,
  or whole cube fits in frame. That is too small.
