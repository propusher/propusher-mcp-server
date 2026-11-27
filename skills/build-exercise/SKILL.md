---
name: build-exercise
description: Use when creating or editing an exercise's details in the coach's Propusher library (title, description, muscle groups, muscles, equipment). Covers finding an existing exercise first, seeing what it looks like, what each equipment value means, when to ask the coach, create_exercise and update_exercise, and reading the exercise's 3D animation for its equipment and the muscles that actually work. For writing the animation itself, use the animate-exercise skill.
---
# Build an exercise

## Find one first

`list_exercises` with `scope: "mine"`, then `scope: "library"`. `search`
matches every word in the title or description, so search one or two words
("squat", not "paused back squat"); `group` and `equipment` narrow it.
Library exercises can be used in workouts as they are. Create one only when
nothing fits, and say you did.

## See it first

To see what an existing exercise looks like, `get_exercise` and pass its
`animation.frames` to `preview_animation`, without `equipment`: the props come
back in the form the app stores them (`weightsbar`, `lweight`, `rweight`,
`cube`), which `preview_animation` does not take yet. The images show the
figure without its bar, dumbbells or box; say so. Never save those frames
back without the props: the exercise would lose them. An exercise with no
animation has nothing to preview; read its title and description.

## Ask the coach

Stop and ask, in one short question, when:

- you are about to create a new exercise because nothing in the library fits:
  say the name, equipment and muscles you would use, and wait for an OK;
- the name could mean different movements and there is no animation or
  description to settle it (a coach's own nickname, a variant you do not know);
- the equipment is not clear from the name, description and animation (a
  "split squat": bodyweight, dumbbells or a barbell?), or the animation and the
  name disagree;
- you cannot tell which muscles do the work and which assist.

Do not guess any of these and fix it later: a wrong exercise reaches every
workout that uses it.

## The details

- `title`: the name coaches and clients know it by.
- `description`: how to do it, in a few plain lines the client reads.
- `equipment`: what the movement needs, from the values in the tool schema
  (see Equipment below). Only what the movement needs, not what is in the room.
- `groupList`: the muscle groups it trains, from the values in the tool schema
  (`quads`, `glutes`, `upper-back`, ...). Prefer the specific groups; use
  `upper-body`, `lower-body` or `full body` only when the work really is that
  broad.

- `muscles`: the muscles it works, each with its role: `primary` does the
  work, `secondary` assists, `stabilizing` holds position. Slugs come from
  `list_muscles`, at any level: name a single muscle when you know it, a group
  or region when the whole of it works (`quadriceps`, not its four heads), and
  a broad part (`whole-body`) only when the work really is that broad. Each
  slug once. Separate from `groupList`: when you set one, set the other to
  match.

Sending `groupList`, `equipment` or `muscles` replaces the stored list, so send
the whole list you want. `get_exercise` answers `muscles: null` when they were
never set.

## Equipment

One value per piece a coach has to own:

Free weights
- `barbell`: a straight Olympic bar. `weight-plates`: plates used on their own
  (plate raises, pinches), not the ones loading a bar.
- `ez-bar`: the short bar with angled grips (curls, skull crushers). `hex-bar`:
  the trap bar you stand inside (deadlifts, shrugs, carries).
  `safety-squat-bar`: the padded yoke bar with forward handles.
- `landmine`: a bar anchored at one end on the floor. `t-bar-handle`: the
  V-handle on the landmine for T-bar rows; add `landmine` with it.
- `dumbbell`, `kettlebell`, `medicine-ball` (thrown, slammed or held),
  `sandbag`, `weight-vest` (worn to load a bodyweight movement).

Stations
- `rack`: a squat rack or power rack with J-hooks; any barbell taken off a rack.
- `bench`: a flat or adjustable bench on its own. `bench-press` /
  `bench-press-incline`: a bench built into uprights holding the bar.
- `slant-board`: the angled board under the heels or toes.
- `pull-up-bar`, `dip-bars` (parallel bars), `rings` (gymnastic rings),
  `suspension-trainer` (TRX-style straps).
- `box-solid`: a wooden or metal plyo box; `box-soft`: a foam one, only when
  the coach says so. `hurdles`: small hurdles to jump over or step through.

Small kit
- `bands`: long loop resistance bands (assisted pull-ups, banded presses);
  `mini-bands`: small loops around the legs (lateral walks, glute bridges).
- `mat`, `foam-roller`, `balance-pad` (a soft pad to stand on),
  `foot-trainer` (a device for foot and toe strength), `bosu` (the half ball),
  `swiss-ball` (the large gym ball), `sliders` (discs that glide on the floor),
  `jump-rope`, `battle-rope`, `flywheel` (a flywheel / isoinertial trainer).

Machines
- `cable`: any cable station or pulley machine, any attachment.
- `smith-machine`: the bar fixed on rails. `leg-press`. `leg-curl`: any leg
  curl machine, seated or lying. `hip-machine`: a hip abduction, adduction or
  multi-hip machine.
- `back-extension`: the 45-degree or horizontal hyperextension bench. `ghd`:
  the glute-ham developer. `sled`: a push or pull sled.

Cardio
- `treadmill`, `bike-stationary` (an upright or spin bike), `bike-assault`
  (the fan bike with moving arms), `rower`, `ski-erg`, `stepper` (a stair
  climber).

No equipment is an empty list.

## Equipment from the animation

When the exercise has an animation, check its props first: `get_exercise`
returns them as `animation.equipment` beside the frames, in the app's own
form. Map them to the `equipment` values:

- `weightsbar`: `barbell`.
- `lweight` and/or `rweight`: `dumbbell` (one or two, the same value).
- a `cube` (a box): from what the figure does with it. One the figure lies or
  sits on (long and about knee height) is a `bench`; one it steps or jumps onto
  is `box-solid` (or `box-soft` when the coach says so).
- `elastic`: `bands`. `swall` is wall bars, which have no value: tell the coach.

Then add what the animation cannot show from the title and description:
the animation has only bars, dumbbells and boxes, so kettlebells, cables,
bands, machines, a pull-up bar or a mat come from the name and text. If the
objects and the name disagree (a "dumbbell press" animated with a barbell),
tell the coach. Without an animation, take the equipment from the title and
description alone.

## Muscle groups from the animation

When the exercise has an animation, base `groupList` and `muscles` on what the figure
actually does, not only on the name. `get_exercise` returns it as `animation`
key poses: per frame, the `joints` that differ from standing and the `root`
(pelvis) position. Read as much out of it as you can:

1. **What moves.** Compare the frames: a joint whose pose changes between them
   is doing the work; one that stays put is at most holding position.
2. **Which way, against what.** Take the direction from the figure's axes
   (+Y up, +Z the way it faces) and the load from `equipment` (a bar or
   dumbbells in the hands) and gravity:
   - knees bending and straightening with the pelvis dropping and rising:
     `quads`, `glutes`;
   - hips hinging with the knees nearly straight and the torso tipping
     forward: `hamstrings`, `glutes`, `lower-back`;
   - hip bending to lift a knee or leg: `hip flexors`;
   - ankles pointing the foot to rise onto the toes: `calves`;
   - arms pressing away from the chest: `chest`, `shoulders`, `triceps`;
     pressing overhead: `shoulders`, `triceps`;
   - arms pulling towards the body or down from overhead: `upper-back`,
     `biceps`;
   - elbows alone bending under load: `biceps`; straightening: `triceps`;
   - spine joints (`vl2` to `vl5`) curling forward: `abs`; arching back:
     `lower-back`; a long still torso under load or on the floor: `core`.
3. **Check it against the name.** If the animation and the title disagree (a
   "row" that presses), say so to the coach instead of picking one quietly.

An animation shows motion, not effort: it cannot tell a slow eccentric from a
fast one or which of two muscles leads, and a hold (plank, wall sit) shows no
movement at all. Fill those gaps from the title and description. Without an
animation, tag from the title and description alone.

When you write or change an exercise's animation (the animate-exercise skill),
check its `equipment`, `groupList` and `muscles` against the new animation the
same way.

## Create

`create_exercise`: `title`, optional `description`, `groupList`, `equipment`,
`muscles`.
It is saved live straight away and starts without an animation.

## Edit

Only the coach's own exercises can be edited; a library one is read-only, so
create the coach's own version instead. `get_exercise` first, then
`update_exercise` with the `id` and only the fields that change. The edit is a
draft the coach applies on the exercise's page (the `url` in the answer).
`update_exercise` leaves the animation alone.
