# MAX HEADROOM SPEC v1.3
## White Tux / White Sunglasses / Hex Wireframe

### 1. CORE LOCK
- Character: Max Headroom, Coke-promo version
- Costume: White tuxedo, white sunglasses
- Background: 3D hexagonal wireframe tunnel, green on black
- Framing: Chest-up, centered, locked camera
- Performance: Head and jaw only. Torso never moves.
- Look: 1985 prosthetic + fiberglass suit, NOT realistic CGI
- Aspect Ratio: 4:3 master, center-safe for 9:16 and 16:9 crop
- Frame Rate: Render 25fps, performance treated to irregular 10-15fps

### 2. CHARACTER GEOMETRY

#### Head
- Shape: Long, narrow, squared jaw, heavy brow ridge
- Skin: Smooth, orange-tan, no pores, no wrinkles except brow furrow
- Skin Color: #D99A6C base, #B8734A shadow side
- Hair: Solid sculpted cap, not strands
- Hair Color: Platinum blonde #E8D9A8 to #CBB26A in shadow
- Hair Style: Slicked straight back, 3-4 carved grooves on top center
- Hairline: High, straight, hard edge, no baby hairs
- Ears: Small, flattened against head, minimal detail
- Nose: Straight, narrow, hard shadow on camera-right side
- Mouth: Wide, teeth visible when grinning
- Teeth: Upper teeth only, bright white #FFFFFF, slightly oversized
- Chin: Squared, cleft shadow under lower lip

#### Sunglasses - SIGNATURE PROP
- Style: Wayfarer
- Frame Color: Gloss white #F5F5F5
- Frame Thickness: Thick, exaggerated, readable in profile
- Lens Color: Opaque black #050505
- Lens: No eyes visible, no transparency
- Specular: One tiny white highlight dot per lens
- Position: Sits high on nose bridge, straight, never slips
- Temple Arms: White, straight back to ears, defines profile turn

#### Torso / White Tux
- Form: One rigid molded shell, like fiberglass
- No cloth wrinkles, no fabric texture, no shoulder movement
- Shoulder Width: 2.5x head width
- Shoulder Shape: Squared wedge, sharp corners, flat top plane
- Jacket Color: Blown-out white #F2F2EC
- Highlight: One hard specular streak on camera-left chest
- Lapel: Thin black piping line #111111 along inner edge
- Shirt Placket: Center vertical panel, grey with thin horizontal stripes
- Placket Color: #9AA0A8 base, #4A5058 stripes
- Stripe Pattern: Horizontal, evenly spaced, moire-friendly
- Bowtie: Black #0A0A0A, wide, flat, centered at neck
- Bowtie Width: Approx 0.9x head width
- Neck: Short, mostly hidden by bowtie and jacket

### 3. LIGHTING
- Key Light: Front, camera-left, hard TV studio light
- Fill: Minimal
- Shadow: Hard shadow falls on camera-right side of face and neck
- Contrast: High, whites clip slightly, blacks crush
- No rim light from background. Max is lit separately from hex world.
- No interaction between background color and skin.

### 4. BACKGROUND - 3D HEX WIREFRAME

#### Geometry
- Type: Hexagonal wireframe mesh forming a tunnel / curved interior sphere
- Not a flat plane. Cells distort with perspective.
- Cell Size: Large in center behind head, smaller / compressed at frame edges
- Line Weight: Thin, 1-2px at 1080p, slightly glowing
- Background Void: Pure black #000000
- No floor, no horizon, no stars, no additional objects

#### Color
- Primary Line: Lime green #39FF3A
- Secondary / Fold Highlight: Yellow-green #C6FF4A
- Deep Shadow Line: Dark green #0E5A1E
- Color Mode: GREEN ONLY. No color cycling.
- Glow: Subtle bloom on lines, not neon tube thickness

#### Motion - SLOW
- Base Motion: Very slow rotation / drift of hex tunnel
- Speed: One full subtle shift over 20-30 seconds
- Warp: Gentle pulsing distortion, cells stretch and relax
- Parallax: Center moves slower than edges
- No fast scrolling, no zoom rush, no strobing
- Background moves even when Max freezes

#### Glitch Interaction
- On head snap / laugh / stutter: Hex mesh jumps for 2-3 frames
- Effect: Re-tessellation, cell offset, brief double-line offset in yellow-green
- Then returns to slow drift. No color change.

### 5. CAMERA
- Position: Locked, eye-level, straight on
- Lens Feel: Flat TV lens, minimal perspective distortion
- Composition:
  - Head in top third
  - Sunglasses at upper third line
  - Shoulders fill bottom third, edge to edge
  - Small black/hex margin above hair
- No camera pan, tilt, zoom, or shake
- All movement is Max or background

### 6. PERFORMANCE / ANIMATION

#### Allowed Motion
- Head tilt left / right, snap pose, hold
- Head turn to 3/4, snap to full profile, snap back
- Head throw back laughing, chin up
- Brow furrow
- Jaw open / close for speech, exaggerated
- Grin hold, teeth showing
- Freeze hold 1-3 seconds while background continues

#### Forbidden Motion
- No walking, no hands, no arm movement
- No torso sway, breathing, or shoulder shrug
- No smooth natural head turns
- No eye movement, eyes are covered

#### Frame Treatment
- Shoot / animate smooth, then drop / repeat frames irregularly
- Effective rate: 10-15fps, irregular pattern
- Example pattern: hold, hold, snap, hold, snap-snap, freeze
- Never clean 12fps. Irregularity = computer malfunction.
- Occasional whole-frame roll / tilt for 2-4 frames on laugh

### 7. POST / RENDER LOOK
- Resolution Master: 1440x1080 (4:3) or 1080x1080 center crop
- Sharpness: Slightly soft, SD video feel, not 4K clean
- Edge: Slight dark key halo around white jacket against hex
- Noise: Very light analog video noise, optional
- Color: Saturated greens, warm skin, clipped whites
- No film grain, no cinematic LUT

### 8. NEGATIVE SPEC - DO NOT DO
- No black sunglasses
- No black suit
- No square grid background
- No pink / blue / yellow grid color cycling
- No realistic hair strands
- No realistic fabric, wrinkles, or cloth sim
- No visible eyes
- No hands, body, legs
- No fast background movement

### 9. ONE-LINE PROMPT VERSION
White tuxedo Max Headroom with thick white Wayfarer sunglasses,
black bowtie, striped shirt placket, sculpted blonde hair cap,
rigid squared shoulders, chest-up centered locked camera,
slowly rotating green 3D hexagonal wireframe tunnel on black
background, hard TV lighting, irregular frame-drop stutter,
1985 prosthetic computer host look.

## 10. ANIMATION POSES v1.1
### Locked Pose Set - White Tux / White Sunglasses Max

General Rules:
- Torso, shoulders, bowtie: NEVER move in any pose
- All poses are head + jaw + brow only
- Transitions are SNAPS, not smooth turns
- Hold each pose longer than feels natural
- Background hex keeps slowly moving during all holds
- Frame treatment: irregular hold / repeat, 10-15fps effective

### POSE A - HOST DEFAULT / GRIN
Use: Opening, addressing camera, punchline delivery
- Head: Front, level, chin slightly down
- Tilt: 0 degrees
- Turn: 0 degrees, both white temple arms equally visible
- Brow: Relaxed, slight raise
- Jaw: Closed grin, upper teeth showing
- Mouth: Wide, corners up
- Hold: 1-3 seconds
- Hex: Normal slow drift

### POSE B - SERIOUS / FREEZE
Use: Deadpan, pause, computer processing, threat
- Head: Front, level, chin level
- Tilt: 0 degrees
- Turn: 0 degrees
- Brow: Furrowed deep, vertical crease between brows
- Jaw: Closed, mouth flat line, no teeth
- Mouth: Tight, slight frown
- Hold: 2-4 seconds, longer than comfortable
- Hex: Continues moving, Max completely frozen
- Note: This contrast sells the effect. Do not add micro-movement.

### POSE C - TALKING / JAW FLAP
Use: Normal speech
- Head: Front, small nods only, max 5 degrees
- Tilt: -5 to +5 degrees, snap between
- Turn: 0 to 15 degrees left/right, snap
- Brow: Alternates relaxed / furrowed on emphasis words
- Jaw: Open-close exaggerated, 3 positions only:
  1. Closed grin
  2. Half open, teeth showing
  3. Wide open, dark mouth cavity
- Hold: Each jaw position 2-4 frames, irregular
- Hex: Normal slow drift
- Note: No lip sync accuracy. Jaw flap on syllables is enough.

### POSE D - 3/4 TURN
Use: As if listening, reacting, side comment
- Head: Turned 30-40 degrees to camera-left or camera-right
- Tilt: 5-10 degrees toward turn
- Turn: One temple arm prominent, other hidden
- Brow: One brow raised, asymmetrical
- Jaw: Half open or grin
- Hold: 0.5-1.5 seconds, then snap back to Pose A
- Hex: Slight jump on snap in / out

### POSE E - FULL PROFILE SNAP
Use: Glitch, look at something off-screen, joke beat
- Head: Full 90 degree profile, left or right
- Tilt: 0 degrees, chin level
- Turn: Only one white temple arm visible, nose silhouette sharp
- Brow: Furrowed
- Jaw: Open mid-speech or grin, teeth in profile
- Hold: 3-8 frames only. Very short.
- Transition: Instant cut from Pose A. NO turn in between.
- Hex: Re-tessellate jump for 2-3 frames

### POSE F - HEAD TILT LAUGH
Use: Signature laugh, manic, malfunction
- Head: Tilted 30-45 degrees sideways, ear toward shoulder
- Tilt: Extreme, unnatural for a human neck
- Turn: Front, sunglasses diagonal across frame
- Brow: Raised
- Jaw: Wide open, full laugh, upper teeth + dark mouth
- Mouth: Maximum wide
- Hold: 0.5-1 second, freeze at peak tilt
- Transition: Snap in, snap out to Pose A or B
- Hex: Warp pulse, cells stretch on tilt side
- Note: This is THE Max pose. Exaggerate it.

### POSE G - HEAD THROW BACK
Use: Big laugh, shouting, system overload
- Head: Thrown back, chin up to camera, nostrils visible
- Tilt: Back 25-35 degrees
- Turn: Front, sunglasses foreshortened
- Brow: Raised, forehead smooth
- Jaw: Wide open, teeth, throat shadow
- Hold: 0.5-1 second
- Transition: Snap in from Pose F or A, snap back down
- Hex: Slow drift, no change. Contrast with violent head move.

### POSE H - STUTTER / GLITCH LOOP
Use: C-C-C-Catch, repeated syllable, signal error
- Head: Front, same as Pose A or C
- Tilt: Micro snap left-right, 3-5 degrees each repeat
- Turn: 0 degrees
- Brow: Furrowed on each repeat
- Jaw: Same open position repeated, does not progress
- Loop: Repeat same 2-3 frames 3-5 times, irregular timing
- Hex: Double-line offset / jump on each repeat
- Audio Sync: Jaw repeat matches vocal stutter repeat

### TRANSITION RULES
- A <-> B: Snap, or 2-frame brow/jaw change only
- A <-> C: Continuous jaw flap, head stays front
- A -> D -> A: Snap turn, hold, snap back
- A -> E -> A: Hard cut, no in-between frames
- A -> F -> A: Snap tilt, freeze, snap upright
- F -> G -> A: Laugh escalation sequence
- Any Pose -> H -> A: Glitch interrupt, then resume

### FORBIDDEN TRANSITIONS
- No smooth 180 degree head turns
- No slow tilt into Pose F. It must snap.
- No easing in/out. Linear snap or cut.
- No secondary motion in hair, glasses, bowtie, or shoulders.
  Glasses are rigidly attached to head.

### TIMING EXAMPLE - 5 SECOND LINE
0.0s Pose B Freeze serious
1.0s Snap to Pose C Talking
2.5s Snap to Pose D 3/4 Turn
3.0s Snap back to Pose C
3.8s Pose H Stutter loop x3
4.4s Snap to Pose F Head Tilt Laugh
5.0s Snap to Pose A Grin hold

## 11. VOICE / STUTTER SPEC v1.2

### Voice Character
- Persona: Smug TV host, computer-generated, too confident
- Age Feel: 30s male, announcer, not natural conversation
- Accent: Transatlantic / heightened American announcer, slight British bite
- Pitch: Mid, slightly high for a male host, never deep / gravelly
- Energy: Always selling, always grinning even when serious
- Pace: Fast patter, then sudden freeze pause

### Vocal Processing
- Base: Clean close-mic voice, dry, no room reverb
- Compression: Heavy broadcast compression, loudness constant
- EQ: Bright top end, cut low rumble, telephone-TV presence boost
- Effect: Very slight digital / broadcast chain feel
- Forbidden: No robot vocoder, no deep pitch shift, no echo monster voice
- Note: He sounds human, but edited like a computer

### Delivery Rules
- Lines are short. Punchy. Host patter.
- Emphasis on first word of sentence
- Grin audible in voice during Pose A, C, F
- Dead flat during Pose B Freeze, then snap back to grin
- Laugh: Short, manic, "ha" bursts, matches Pose F / G jaw wide open
- No whispering, no mumbling, no natural hesitation

### Stutter System - Pose H Sync
- Type: Digital repeat, NOT human stammer
- Trigger: First consonant of a key word, or whole syllable
- Pattern: 3-5 repeats, irregular, accelerating slightly
- Example: C-C-C-Catch / M-M-Max / W-W-Wave
- Timing: Each repeat 80-150ms, not perfectly metronomic
- Pitch: Same pitch each repeat, no rise/fall like a human
- Edit Style: Hard cut repeat of same audio slice
- Jaw Sync: Jaw repeats exact same open frame on each repeat
- Head Sync: Micro tilt snap left-right 3-5 degrees per repeat
- Hex Sync: Hex double-line jump on each repeat
- Release: After final repeat, line continues at full speed, no pause

### Silence / Freeze
- Freeze pauses: 0.5-2 seconds, complete silence
- No breath sounds during freeze
- Background hex continues, voice and head stop
- Resume: Snap in mid-energy, no ramp up

### Audio Spec for Reproduction
- Sample Rate: 48kHz
- Channels: Mono voice, centered. Mono = TV host.
- Loudness: Consistent, broadcast loud, no dynamic whispers
- File Naming: 1.wav, 2.wav, 3.wav per line for stacking / editing

## 12. HEX SHADER SPEC v1.3
### For Blender / Shader / Procedural Background

### Geometry Approach - Preferred
- Object: Large sphere or cylinder interior, camera inside looking at back wall
- Radius: 10m sphere, camera at center, Max plane at 0m
- Max is separate foreground element, NOT inside hex mesh lighting
- Hex Pattern: Procedural hexagonal tiling on sphere interior
- Alternative: Flat plane with hex texture + barrel distortion warp
  Sphere method preferred for true 3D parallax at edges

### Hex Tiling Parameters
- Cell Shape: Pointy-top hexagon
- Cell Scale: Approx 12-16 hex cells across frame width at center
- Cell Size Feel: Large behind head, compressed at edges by sphere curvature
- Line Thickness: 0.015 - 0.025 relative to cell size
- Line Softness: Slight anti-alias / glow, not razor sharp vector
- Fill: None. Cell interiors pure black #000000, transparent void
- Variation: No random cell colors, no filled cells

### Material / Shader
- Type: Emission only, unlit. No diffuse, no shadows.
- Primary Emission Color: #39FF3A lime green
- Emission Strength: 1.2 - 1.8
- Secondary Highlight: #C6FF4A yellow-green
  - Appears on fold / warp areas and glitch offset copy
- Deep Line Color: #0E5A1E for far / edge cells, fades to black
- Bloom: Low threshold bloom / glare, radius small
  - Lines glow slightly, do not become thick neon tubes
- Background: #000000 pure black

### Motion Parameters - SLOW LOCK
- Rotation Y: 0.5 - 1.0 degrees per second, constant
- Rotation X: 0.2 degrees per second, subtle drift
- Warp Pulse: Sine wave scale distortion, period 8-12 seconds
  - Amplitude: Low, cells stretch max 5-8%
- Noise Warp: Very low frequency, slow, organic cell distortion
  - No fast noise, no water ripple
- Parallax: Natural from sphere geometry, edges move faster visually
- Loop: Motion should not obviously loop under 30 seconds

### Glitch Parameters
- Trigger: Pose E, F, H, or vocal stutter
- Duration: 2-3 frames at 25fps
- Effect 1: UV / mesh offset jump, 1-2% of frame width
- Effect 2: Duplicate hex layer offset in yellow-green #C6FF4A
  - Offset copy visible only during glitch frames
- Effect 3: Cell scale snap, +3% then back
- Forbidden: No RGB split rainbow, no VHS tracking bars,
  no color cycling, no pixel sorting
- Return: Hard snap back to normal slow drift

### Compositing Order
1. Hex sphere background render
2. Max foreground, keyed / alpha, hard edge with slight dark halo
3. Bloom / glow pass on hex only, not on Max white tux
4. Frame-drop / hold treatment applied to Max layer only
   - Hex layer stays smooth slow motion
   - IMPORTANT: Max stutters, background does not freeze
5. Light analog noise over full frame, optional, very low

### Blender Quick Build Notes
- Sphere: UV Sphere, scale -1 on X to flip normals inward,
  or material Backface Culling off
- Hex Texture: Procedural hex tiling node group / brick-like hex
  shader driving Emission mask: line = 1, interior = 0
- Wireframe Alternative: Hex grid mesh + Wireframe modifier +
  Emission material. Heavier, but true geometry parallax.
- Camera: 35-50mm feel, locked, inside sphere center
- Max Plane / Rig: At origin, facing camera, unlit / studio lit separately
- Render: Eevee preferred for emission + bloom speed,
  Cycles acceptable if emission only

### Performance Targets
- Hex background must render real-time / near real-time
- No volumetrics, no reflections, no raytraced shadows on hex
- If shader is heavy, pre-render 60s hex loop plate and reuse

## 13. COMPLETE BUILD CHECKLIST

Character:
[ ] Head sculpt, blonde cap, heavy brow, squared jaw
[ ] White Wayfarer sunglasses, opaque black lens
[ ] Rigid white tux wedge, black bowtie, striped placket
[ ] 3 jaw shapes, 2 brow shapes
[ ] 8 poses A-H, snap transitions

Background:
[ ] Green hex wireframe sphere / tunnel, black void
[ ] Slow rotation 0.5-1.0 deg/sec, warp pulse 8-12s
[ ] Emission #39FF3A, highlight #C6FF4A, low bloom
[ ] Glitch offset layer for Pose E/F/H

Animation:
[ ] Locked camera, chest-up framing
[ ] Irregular 10-15fps hold treatment on Max only
[ ] Freeze poses with background continuing
[ ] Stutter loop sync: voice + jaw + head + hex

Voice:
[ ] Bright announcer delivery, heavy compression, mono
[ ] Digital stutter repeats, hard-cut audio slices
[ ] Freeze silence, no breath

Post:
[ ] Slight SD softness, clipped whites, crushed blacks
[ ] Dark key halo on white jacket
[ ] No color cycling, no square grid, no black sunglasses

## END OF SPEC v1.3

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
