# MAX HEADROOM - BLENDER BUILD CHECKLIST
## White Tux / White Sunglasses / Green Hex Wireframe
### Companion to max-headroom-spec.md v1.3

Build in this order. Do not start animation until Steps 1-5 pass still-frame test.

---

## STEP 0 - SCENE SETUP
[ ] New file, delete default cube / light / camera
[ ] Render Engine: Eevee
[ ] Resolution: 1440 x 1080, 100%
[ ] Frame Rate: 25 fps
[ ] Color Management: Standard, Look: Medium High Contrast
[ ] Units: Metric, 1 unit = 1m
[ ] Collections: 01_MAX, 02_HEX_BG, 03_CAMERA_LIGHT, 04_GUIDES
[ ] Save as: max_headroom_v01.blend

Pass test: Empty black render, correct aspect.

---

## STEP 1 - CAMERA + FRAMING GUIDES
[ ] Camera at (0, -3.2, 1.45), rotation 90deg X, facing +Y
[ ] Focal Length: 45mm
[ ] Lock camera location / rotation in N-panel
[ ] Add guide plane / empties for framing:
    - Head top at upper third
    - Sunglasses line at 66% frame height
    - Shoulders fill bottom third, edge to edge
[ ] Add reference image plane behind camera view if available
    - White tux, white sunglasses reference only, opacity 0.3

Pass test: Framing grid matches spec Section 5.

---

## STEP 2 - TORSO / WHITE TUX WEDGE
Build torso FIRST. It never moves, it defines scale.

[ ] Cube, scale to wedge: Width 1.15m, Height 0.65m, Depth 0.35m
[ ] Bevel modifier: Width 0.02, Segments 2, limit by angle
    - Sharp squared shoulders, not rounded pillow
[ ] Taper bottom slightly narrower than shoulders
[ ] Flatten front plane, slight angle back at top
[ ] Material: White Tux
    - Principled BSDF, Base #F2F2EC, Roughness 0.35, Specular 0.6
    - No texture, no bump
[ ] Lapel piping: Thin black curve / thin box strips on inner lapel edge
    - Material Black #111111, Roughness 0.5
[ ] Shirt placket: Center plane, width 0.16m, in front of torso
    - Material with procedural horizontal stripes
    - Shader: Texture Coordinate > Separate XYZ > Math Sine / Wave
      > Color Ramp grey #9AA0A8 / #4A5058
    - Stripe scale: approx 18-22 stripes visible in frame
[ ] Bowtie: Two flattened cones / custom mesh + center knot box
    - Width total approx 0.38m, Height 0.11m
    - Material Black #0A0A0A, Roughness 0.6
    - Position at neck center, in front of placket top
[ ] Parent all torso parts to Empty: TORSO_LOCKED
[ ] Lock TORSO_LOCKED transforms. Never keyframe it.

Pass test: White wedge + bowtie + striped placket reads at thumbnail size.

---

## STEP 3 - HEAD SCULPT
[ ] Start: UV Sphere / subdivided cube, scale long: Width 0.42m, Height 0.58m, Depth 0.48m
[ ] Sculpt / model squared jaw, flat cheeks, heavy brow ridge
[ ] Flatten sides of head, narrow temples
[ ] Nose: Separate wedge mesh or sculpted, straight, narrow
[ ] Ears: Small flattened half-spheres, tight to head, minimal detail
[ ] Mouth cavity: Dark inset plane / sculpted mouth line
    - Upper teeth: White box strip with slight tooth separations
      Material #FFFFFF, Roughness 0.25
[ ] Skin Material:
    - Base #D99A6C, Roughness 0.55, Subsurface 0.05 max
    - No pore texture, no freckles, smooth prosthetic look
[ ] Hair Cap: Duplicate top of head, offset outward 0.015m, solidify
    - Cover top / back / sides above ears, hard hairline edge
    - Material Platinum Blonde #E8D9A8, Roughness 0.45
    - Carve 3-4 grooves on top center with sculpt / displacement lines
    - No hair particles, no strands
[ ] Parent head parts to Empty / Bone: HEAD_CTRL
    - Pivot at base of skull / top of neck, NOT center of head
    - This pivot is critical for Pose F tilt and Pose G throw back

Pass test: Silhouette alone reads as Max: long head, blonde cap, squared jaw.

---

## STEP 4 - WHITE SUNGLASSES
[ ] Frame front: Custom mesh / beveled curve, Wayfarer shape
    - Width approx 0.44m, Height 0.14m
    - Thick frame, exaggerated
[ ] Lenses: Two flat planes inside frame
    - Material Black #050505, Roughness 0.1, Specular high
    - Opaque, no transparency
[ ] Temple arms: Thin white boxes from frame sides back to ears
    - Straight, horizontal, visible in profile
[ ] Frame Material: Gloss White #F5F5F5, Roughness 0.25
[ ] Parent sunglasses to HEAD_CTRL, rigid, no secondary motion
[ ] Position high on nose bridge, straight, check Pose E profile

Pass test: White frames pop against skin and green hex. Profile turn readable.

---

## STEP 5 - LIGHTING
[ ] Key Light: Area Light, camera-left front
    - Position (-1.2, -2.0, 2.0), Power tuned to clip whites slightly
    - Size small for hard shadow
[ ] Fill Light: Very low, camera-right, or none
[ ] No HDRI, World Background Black #000000, Strength 0
[ ] Check shadow: Hard shadow on camera-right face / neck
[ ] Check torso highlight: One specular streak camera-left chest
[ ] Lock lights. Do not animate.

Pass test: Still frame matches spec lighting, whites clip, blacks crush.

---

## STEP 6 - HEX BACKGROUND SPHERE
[ ] UV Sphere, Radius 10m, Segments 64, Rings 32
[ ] Location (0, 0, 1.45), camera inside sphere
[ ] Flip normals inward: Scale X -1, or Material > Settings > Backface Culling OFF
[ ] Collection: 02_HEX_BG, exclude from Max lighting
[ ] Material: Hex Emission, see Step 7

Pass test: Sphere surrounds camera, no seam visible in frame center.

---

## STEP 7 - HEX SHADER
Node order:

[ ] Texture Coordinate (Object) 
[ ] Mapping, Scale tuned for 12-16 cells across frame
[ ] Procedural Hex Tiling node group
    - Output: Edge mask, line = 1, interior = 0
    - If no hex node group: Use Brick Texture rotated / Voronoi F2-F1
      as temporary stand-in, replace before final
    - Line thickness control: Color Ramp tight threshold
      Thickness target 0.015-0.025 relative to cell
[ ] Color Ramp: Black interior > Green line
[ ] Mix with Highlight Color #C6FF4A using warp noise mask, low factor
[ ] Emission Shader: Color #39FF3A, Strength 1.5
[ ] Mix Shader / Alpha: Interior pure black, no emission
[ ] Material Output, Blend Mode Opaque, Shadow Mode None

[ ] Eevee Bloom ON:
    - Threshold 0.8, Radius 3-4, Intensity 0.35
    - Bloom affects hex lines, not white tux blowout

Pass test: Green hex lines on black, large center cells, compressed edges.

---

## STEP 8 - HEX MOTION
[ ] Animate Hex Sphere Rotation Z / Y: 0.5-1.0 degrees per second
    - At 25fps: approx 15-25 degrees over 25 seconds
    - Use linear keyframes, no easing, Cycles modifier for loop
[ ] Rotation X drift: 0.2 degrees per second
[ ] Warp Pulse: Mapping Scale keyframed sine, period 8-12 seconds
    - Amplitude +/- 3% scale only
    - Use Graph Editor > F-Curve Modifier > Built-in Function Sine
[ ] Noise Warp: Optional, low frequency, very slow, low amplitude

Pass test: Background moves slowly, never distracts, never freezes.

---

## STEP 9 - RIG / POSE CONTROLS
Keep rig minimal. No full body rig.

[ ] HEAD_CTRL Empty / Bone at skull base pivot
    - Rotation X: Nod / throw back Pose G, range -35 to +10 deg
    - Rotation Y: Tilt Pose F, range -45 to +45 deg
    - Rotation Z: Turn Pose D/E, range -90 to +90 deg
[ ] JAW_CTRL: Jaw mesh / shape key
    - 3 shape keys: Jaw_Closed_Grin, Jaw_Half, Jaw_Wide
[ ] BROW_CTRL: Shape keys
    - Brow_Relaxed, Brow_Furrowed
[ ] Mouth / Teeth parented to jaw where needed
[ ] Create Pose Library / Asset poses:
    [ ] Pose A Host Grin
    [ ] Pose B Serious Freeze
    [ ] Pose C Talking (3 jaw keys)
    [ ] Pose D 3/4 Turn
    [ ] Pose E Full Profile
    [ ] Pose F Head Tilt Laugh
    [ ] Pose G Head Throw Back
    [ ] Pose H Stutter (Pose A/C + micro tilt)

Pass test: Snap between poses in viewport, torso never moves.

---

## STEP 10 - ANIMATION / FRAME TREATMENT
[ ] Animate in Pose Mode with Constant interpolation
    - Graph Editor > Keyframe Interpolation: Constant
    - NO Bezier easing on head snaps
[ ] Hold poses: Duplicate keyframes to hold, irregular timing
[ ] Effective 10-15fps: Hold each pose 2-4 frames, vary pattern
[ ] Hex background: Smooth linear motion, separate from Max holds
[ ] Stutter Pose H: Repeat same 2 keyframes 3-5 times
[ ] Freeze Pose B: Hold 50-100 frames, hex continues

Pass test: Playback stutters irregularly, background smooth slow.

---

## STEP 11 - GLITCH LAYER
[ ] Duplicate hex sphere / material as HEX_GLITCH, hide by default
[ ] Glitch material emission #C6FF4A yellow-green
[ ] Offset glitch sphere rotation 1-2% from main hex
[ ] Keyframe visibility / render hide:
    - ON for 2-3 frames on Pose E, F, H
    - OFF otherwise, Constant interpolation
[ ] Optional: Max whole-frame roll 2-4 frames on laugh
    - Camera roll keyframe, snap back, use sparingly

Pass test: Glitch jump visible, no rainbow RGB split, returns clean.

---

## STEP 12 - VOICE SYNC / EDIT
[ ] Import voice WAV mono 48kHz to Video Sequencer / timeline
[ ] Mark stutter repeats, align Pose H jaw repeats to audio slices
[ ] Mark freeze silences, align Pose B holds
[ ] Jaw flap Pose C on syllables, 3 jaw shapes only
[ ] No lip sync phoneme rig needed

Pass test: Stutter audio + jaw + head + hex all hit same frames.

---

## STEP 13 - RENDER / POST
[ ] Render Eevee, Motion Blur OFF (motion blur kills snap poses)
[ ] Film Transparent OFF, background is hex sphere
[ ] Compositor:
    [ ] Glare / Bloom node if not using Eevee bloom, low intensity
    [ ] Slight sharpen / softness balance, SD feel, not 4K clean
    [ ] Optional light noise, very low, over full frame
[ ] Output: PNG sequence or ProRes / MP4, 1440x1080, 25fps
[ ] Test render 5 second timing example from spec Section 10

Pass test: 5s test matches timing example, readable thumbnail.

---

## STEP 14 - FINAL QA CHECKLIST
[ ] White sunglasses, not black
[ ] White tux wedge, shoulders locked, bowtie centered
[ ] Striped placket visible
[ ] Blonde sculpted hair cap, no strands
[ ] Green hex only, no color cycling, no square grid
[ ] Hex slow, Max stutter irregular
[ ] Freeze pose with moving background
[ ] Profile snap with no in-between turn
[ ] Head tilt laugh exaggerated 30-45deg
[ ] No hands, arms, body, legs
[ ] No visible eyes
[ ] Thumbnail test: Reads as Max at small size

## END OF BLENDER BUILD CHECKLIST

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
