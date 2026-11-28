# Design decisions

Chronological. Each entry: what was decided, what it replaced, why. When a
decision gets reversed, add a new entry — don't edit the old one.

## Stands

**Slot-wedge, not a cradle or tripod** (09-17). A straight groove holding a round
board contacts it on two lines and cannot rock; prints flat with no supports;
no snap features to fatigue; the round board rotates freely to put connectors
where you want. Replaced the "tripod" idea from the first brief.

**Prism construction** (09-17). One 2D side profile extruded across → trivially
watertight, every dimension is a number in a table. Pure standard library.
Limitation: nothing that varies along the extrusion. Worked around once (the
notch, as three slabs sharing a lower boundary); anything more → manifold3d.

**Groove grips the bare PCB rim** (09-17). The 1.28's 1.6 mm figure is the rim,
not the assembled board. Components are inboard; only the rim enters the groove.

**Two 1.46 variants, not one** (09-17). Waveshare sells the 1.46 with or without
cover glass: Ø44.77/12.30 vs Ø42.58/10.65. Grooves differ by 1.65 mm. Built both
rather than ask which he had; documented how to tell by eye. (He has cover glass
— confirmed from a photo 09-17.)

**Cable notch through the ridge** (09-17). Aaron asked for "notches to run USB-C
cables through". Centre slab is just the base floor; the two shoulders hold the
board. Also shed ~⅓ of the material. Then re-tuned so a cable actually fits under
the rim (4.1–5.4 mm) — the first cut left 2.4 mm.

**Front-elevation preview draws an ellipse** (09-17). A leaning disc projects
foreshortened; the first render drew a circle dipping below the desk. Preview
bugs are documentation bugs.

**Docks** (09-18). He printed the low stand, plugged in his straight cable,
photographed the board lying across it. A straight plug needs ~24 mm below the
rim; there were 5. Lifting the board is the only fix: ridge 16 → 38, notch
widened to 16, groove moved back 3 mm so the plug tip lands inside the base.
Low stands kept for battery / right-angle / side-port use.

**Header pins constrain seating** (09-18). Photo showed a 2×10 header fitted,
pins out the back. On the low stand the 20–50° band either side of bottom is a
hard clash; the dock's steep rear ramp clears everything. Natural orientation
(USB-C down) is safe on both.

## Button post

**Pad on a column, not a post along the board's normal** (09-18). At 20° lean the
normal is 20° below horizontal; a post along it exits the stand out the back
without touching it. Assert on buried length caught it.

**BOOT by default** (09-18). GPIO0 is what firmware reads as a user button;
RESET reboots. RESET twin generated anyway.

**Mechanics** (09-18). Badge leans on the groove's rear lip (5 mm up); switch is
7.7 mm up; a push at the top of the screen is levered ~11× onto the switch. Its
own weight → ~30 gf on the pad, under the ~160 gf a tactile switch needs.

**Switch positions measured from the drawing** (09-18). Disc fitted to R 18.25,
caps found by colour: BOOT back (−9.0, −8.3), RESET (+9.7, −8.3). Overlay saved
so the fit can be checked by eye. Ø3.2 pad forgives ±1 mm.

**1.28 groove 2.4 → 2.7** (09-18). First button-post print: the badge's groove
was slightly too small. Fit 0.8 → 1.1; shared with the plain 1.28 stand.

**…which was the wrong fix** (09-18). His photo shows the 1.28 in a case — the
rim is several mm thick, not 1.6. Fit gauge printed to measure it; the groove
gets the gauge's number, not another guess.

**1.28 groove 5.0, thick 4.7** (09-18). Gauge photo: no case — the display
module itself reaches the rim. Drops into the 5.0 slot. `thick` 4.7 moves the
button post back to meet the switch. Pod 1.28 cups: `seat_t` 1.6 → 4.7, so the
pocket is 7.7 deep (seat + ring) and the trim ring lands on the display module,
not 3 mm proud of it.

**1.28 groove 5.0 → 5.4; button pad placed from the front wall** (09-20). The
5.0 stand printed "just barely too narrow": the gauge's slots are vertical, the
stand's groove leans 20°, and leaned walls print as 0.3 mm stair-steps that each
reach ~0.1 into the slot. His worry — a wider slot lets the badge sink away from
the post — was wrong about height (the groove *floor* sets that) but found a real
hole: the pad was placed from the groove centre with nothing checking the badge
could rock far enough to click. At 5.0 it could not: **0.10 mm** of press travel
before the badge bottomed out on the front wall; a tact switch needs ~0.25. A
wider groove *helps*. Replaced: pad at `T/2 + CAP_H + REST_CLR` from the centre
→ `REST_CLR` clear of the cap with the badge upright against the front wall.
Now **0.8 mm** of travel, ≥0.7 for any rim 4.5–4.9 thick, and
`build_stand_button.py` asserts ≥ 2× switch travel.

**USB-C down, for the right-angle cable** (09-20). *Deleted 2026-11-22: the
L-shaped cable was dropped. The dock, `build_stand_usbdown.py` and its renders
are last in commit `1580ce5`; the history below stays.* He bought an L-shaped USB-C
lead and wanted the port facing down. Turning the badge over moves three things
at once, so this is a new part rather than a parameter:

- the **USB-C tab sticks 2.85 mm past the disc** (BOARDS.md), so tab-down the
  tab *and* the plug hang into the cable notch — the notch has to pass an
  **18.37 mm tab**, not a cable. 13 → **20 mm**, shoulders 6 mm each.
- **BOOT/RESET go to the top**, out of the groove entirely — the fault that
  broke the 20° stand cannot happen here.
- the **headers and the battery JST come down** toward the groove instead.
  `rear_lip` 2.5 keeps the rear wall below both.

**Leaning it 30° rather than 20° is what makes it work**, and it was his hunch.
The port then fires down-*and-forward*, so the plug tucks into the notch instead
of demanding headroom under the rim; the dock is 26 mm at the ridge instead of
the ~30 a 20° version would need. Push the lean much further and the plug walks
out of the front of the base — at 30° it ends 2.6 mm inside it.

Checked as **solids, not arithmetic**: `build_stand_usbdown.py` builds the
badge, tab, plug, both headers, the JST and both switches and asserts each has
**zero** overlap with the stand. That is what caught the plug's corner grazing
the notch floor, which the centreline arithmetic had passed.

Not verified against his actual cable: `plug_len` 12 mm is a generous guess for
a right-angle plug. It is one number in `BOARDS["1.28-usbdown"]`.

**The switches are at the rim, so the groove's rear wall had to go** (09-20).
The 5.4 stand seated the badge but BOOT would not click: the white switch
housing was hard against the groove's rear wall. Measured the switches off
Aaron's own back-view photo instead of the drawing — **r 15.5, only 2.7 mm in
from the rim**, where the drawing put them at r 12.2. At that radius the housing
sits *below* the rear lip, and since it stands ~1.7 mm off the PCB the badge is
~6.4 mm thick there: it cannot enter a 5.4 mm groove **at any depth**. The badge
was propped proud and pushed forward, which is why the post could not reach.

Fix: `rear_lip`, a new optional parameter that stops the groove's **rear** wall
short of the ridge (1.28: 3.0 mm, where the full wall would be 5.98). The front
wall is untouched, so the badge is still held 5 mm deep. This does two jobs —
the housings clear by 1.8 mm, and the **pivot drops**, which is what gives a
press travel at all: 0.02 mm at the old full-height lip, **1.33 mm** now, against
the ~0.25 mm a tact switch needs. Lever to the top of the screen ≈ 9×.

Why not just a shallower groove: the housing reaches down to 4.8 mm up the
board, so clearing it with depth alone means a ~2 mm groove — too little to hold
the badge. Lowering only the rear wall keeps the depth and buys the travel.

`width` 26 → 30 came with it: the post sits at |x| 11.45 and needed shoulder to
root in. `build_stand_button.py` now asserts both things that were silently
false before — that the housing clears the rear lip, and that a press has ≥ 2×
the switch's travel.

**Cup stand, and what it caught before printing** (09-18). A test of the pod's
cup at ~16 g: `cup()` pulled out of `pod()` (pod STL byte-identical after the
refactor), put on a 20° desk base, exported face-up. Rendering it against the
drawing showed two things that would have made the 1.28 un-seatable in the pod:
the **USB-C tab reaches r 21.1**, outside the Ø37.2 pocket — now notched, tab
down into the plug slot; and the **H1/H2 headers reach r ~17** against a 16.5
bore — now relieved through the shoulder, 10 mm deep. Both live in `cup()`, so
the pod has them too.

## Pod

**Cups on a spine, not a box with holes** (09-18, v2). v1 was a rectangular block
with cylinders subtracted. Zero pillar-pod character. Real pods: the cylinders
are the form, the body joins them.

**Spine on the monitor side, cups cantilevered outboard** (v2). The rail on the
spine's monitor-facing side mates the clip's outer face, so the pod faces you.
Wiring channel down the *back* of the spine. (v1 had the rail on the back and
the channel on the side — the pod would have faced away from the user.)

**Trim rings** (v3). Nothing in v2 stopped a gauge falling forward. Press-fit
ring in front of each gauge, flush with the cup face; also hides the PCB edge.
Standard gauge-pod construction.

**1.46 shoulder grips the glass** (v3). Its brass standoffs would foul a normal
shoulder. The glass overhangs the PCB by 1.1 mm; the shoulder grips that and a
snug Ø42.58+0.5 bore passes the whole stack. The 1.28's bore is Ø33 — past its
buttons, inside the PCB rim.

**Two clips, full-height rail** (v3). A 45 mm clip on a 209 mm cantilever would
rock. Two clips anywhere on the rail; pod slides to height.

**Adjustable clip, 8–32 mm** (v1→). Fixed front jaw with 6 mm bezel lip, sliding
rear jaw on a tongue, M3 lock through a slot in the *top* (the outer face is
taken by the dovetail socket). Spine 20 mm so tongue channel and socket root
have 4 mm between them (was 2 at 18).

**gap12 default** (09-18). Right-angle cables bought. 181 mm vs 209. Drop slot
widened 11 → 16 for the head; a pass-through from each drop slot into the wiring
channel so the lead tucks in whichever way the plug exits. gap26 kept.

**No fillets** (standing). manifold3d has no fillet op. Prints fine; looks
crisper than a moulded pod. Revisit only if he asks.

## Pocketwatch pendant

**The USB-C receptacle sticks out; no plug slot** (10-14). The crown boss put
3 mm of case in front of the port, so every plug's overmold had to fit a slot:
9.6 → 10.0 → 14.0 × 8.3, and Aaron still asked for 2 mm more. He preferred the
port sticking out, which removes the question for every cable. Case, back plate
and kid button now stop at one flat, `y = tip_y − RAD_CLR − PORT_OUT`. The
badge floats `RAD_CLR` (1.15) in y, and a plug pushes it down that far before
it seats, so the flat sits below the pushed-down mouth by `PORT_OUT` (0.5). The
boss stays below the flat for the wall beside the tab. Rotation still comes from
the tab sides in the slot; y and z from the disc in the bore and the lip.
Rejected: a 10.3-tall slot (leaves ~1 mm of case front and back of it, and the
next cable can still be bigger).

**Kids case: a flap in the back plate replaces the kid button** (10-14). The
twist-lock kid button did not fit on its first print. Aaron sketched the
replacement on the board (frame "Kid's case"): a case variant, a gap where the
post was, a pole that clicks BOOT, and a back piece that flexes. Built as two
parts, not three: a separate outer piece had nothing to snap into (a rigid disc
forced into the case would crack PLA; a skirt needs a wider pendant), so the flap
lives in the back plate and its outer end lands on the case step after the
click. An 8 x 26 flap, root at x +8, pole at BOOT, a 0.3 foot at its outer end,
a 0.3 relief in the case step so the tip never lands before the foot.
**Known weakness:** only a press at the flap's outer end is stopped; a press
over BOOT puts the press force into the switch, as every earlier plate does.
Rejected: the whole back piece rocking (what the kid button did).

**Battery pendant: v2's case, cell turned 26°, BOOT flap in the lid** (10-15).
Aaron has four of the same Makerfocus 1000 mAh cells (JST 1.25 plug, works with
the badge). The cell needs Ø48.7 inside, so the case is v2's Ø52.3 × 23.4.
Turning the cell 25.9° (the least that passes) lets the BOOT pole run beside it
without a bigger case; two ribs stop it turning and key the lid. The port still
sticks out: a 16-wide notch at 12 o'clock through the front, with the battery
section as an arched hood behind it (plugs up to 12.6 thick). The kids-case flap
moved into the lid, never over the cell; its Ø3 × 13.3 pole tips about 1 mm as
the flap bends. Unprinted. Rejected for now: keeping the Ø43.6 face with a
battery box behind (it would bulge past the circle).

**Pry notch at 345° on both pendant cases** (10-14). The USB-only 120° lands on
the corner of the 12 o'clock flat, where the kid button's fulcrum pad sits; 345°
is the middle of the only rim arc the lock grooves leave free. One
`U.pry_cut()` cuts every pry notch. Note: 120° is 10 o'clock seen from the
**back** (the badge frame's +x is right seen from the back), so the USB-only
notch is at 2 o'clock seen from the screen; the 10-14 print log says "front".

**Screen window cut flat at 12 o'clock** (10-15). The printed pendant's lip
bar over the USB-C tab (2.68 at its narrowest) was too thin. Aaron wanted it
longer in the face plane, not thicker (a 2.1 lip was built and reverted), and
chose to grow it down over the screen's black border rather than up past the
port (which would have stopped plugs over ~9.4 thick). `Pendant.WIN_FLAT` 0.9:
the window's top is a flat 0.9 below its circle, with the same bevel, so the
bar is 3.58. It clears the active display (an estimate scaled from Waveshare's
drawing) by 0.08 with the board centred; when the pendant hangs, the board
rides 1.15 up and about 1.07 of the picture's top hides behind the bar (the
round window already hid ~0.2). Pendant and kids case; the battery pendant's
top is closed by its hood, so it keeps the round window.

## Lowprofile clip

**XS clip for laptop lids; the spine bears 2 mm deep** (2026-11-28). A
colleague wants the badge on a 14" MacBook Pro lid, about 5 mm thick (not
measured); every band started at 8 mm. `SIZES` gains XS (4-8 mm), and every
check that hardcoded 8 or 32 mm now reads `EDGES`, derived from `SIZES`.
Three geometry changes, each forced by a check:

- `BEAR_D` 5.5 → 2.0. The spine's bearing band must sit inside the thinnest
  edge; it now spans y 1.0-3.3, 73 mm² (was 215). It is shared, so the
  housing changes for every band.
- The clip's saddle runs 1 mm past the shoe's back corner. The XS deck
  stopped at y 16.4 and the shoe runs to 20.1: the dovetail had no back stop
  and 14 mm² of shoe sat in the air.
- The lip is notched around the leaf at rest. The XS nub rests at y −1,
  inside the lip, and would print fused to it. A new as-printed check asserts
  the 0.6 slot. S, M and L clips are unchanged.

The fore/aft check had weighed the M clip on the S band's 8 mm edge. Each
band now weighs its own clip on its thinnest edge (XS on 4 mm: CG y 3.4 in
0.5-3.5, plug 2.3), and the dovetail checks run on every clip. **Open:** a
lid leans back 15-25°. That moves the weight line 3.5-6.1 mm forward and the
cable line 14-25 mm forward (XS at 20°: 1.4 and 17 mm in front of the lid).
The upright check cannot pass that and no housing position fixes the cable
line, so the script reports it (`Mount.TILT`) and does not assert it; the
clamp holds it, unchecked. Rejected: moving the housing forward for upright
margin (worse once the lid leans back); `DELTA0` 3.4 to keep the nub out of
the lip (XS clamp 2.5 N, friction SF 1.47 < 2).

## Not done / rejected

- **Headless slicing.** ElegooSlicer CLI: `type`/`from` fields and `inherits`
  resolution solved (`flatten_presets.py`, now in `tools/elegoo/`; see
  `docs/ELEGOO.md`), then exit 239 with no diagnostic.
  Dropped on Aaron's say-so; he slices in the GUI.
- **M2 screw retention for the 1.46** in the pod. Would be more robust than the
  ring; needs the three hole coordinates, which the drawing gives only
  partially (23.54 lower spacing). Trim rings chosen instead.
- **Mirroring the pillar's curve.** Explicitly ruled out: "adapted to a modern
  monitor, we don't have to mirror the angle of the pillar".
