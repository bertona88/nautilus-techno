# Build guide

**Nobody has built this machine yet.** It comes from a CAD model and calculations. Have someone qualified check the design before you make or use it.

Sizes are in millimetres. The finished machine is about 475 × 436 × 216 mm and works out near 9 kg.

## Before you start

- **Check your bed size.** The longest printed part is about 247 mm, so you need a 256 mm bed. The files are laid out for a Bambu A1.
- **Print one pod gear first** and push a 22 mm bearing (608) into it. It should go in by hand and stay. If it's too tight or too loose, change your slicer's hole compensation and try again. The 28 mm bearings and the pins depend on it too.
- **Measure your motor** before you order the motor plate, and your speed control and stop button before you order the deck. Their outlines are typical sizes only.

## What to buy

### Bearings, pins and drive

| Qty | Item | For |
|---|---|---|
| 8 | Ball bearing 8 × 22 × 7 (608) | Two in each pod gear |
| 2 | Ball bearing 12 × 28 × 8 | Bearing tower |
| 2 | Ball bearing 8 × 16 × 5 | Drag wheel |
| 4 | Ball bearing 3 × 10 × 4 | Hammer rollers |
| 4 | Steel dowel pin 3 × 13 | Roller axles |
| 4 | Steel dowel pin 4 × 30 | Hammer hinges |
| 4 | 3 mm steel pin with ring, 30 mm | Mute pins |
| 4 | Compression spring, 8 mm outside, 0.7 mm wire, 3 coils, 20 mm free, about 0.4 N/mm | Hammers |
| 1 | Shaft collar, 12 mm bore, 20 mm outside, 4 mm wide | Main shaft |
| 1 | Wool felt ring 60 × 21 × 1.5 | Slip clutch, below the sun gear |
| 1 | Wool felt ring 30 × 13 × 1.5 | Slip clutch, above the sun gear |

### Screws and bolts

| Qty | Item | For |
|---|---|---|
| 4 | M8 × 80 low-head socket screw with washers, 8 mm bore spacer tubes and dome nut | Gear posts |
| 1 | M8 × 45 low-head bolt with spacer tubes and lock nut | Drag wheel post |
| 4 | M6 × 25 low-head bolt with M6 nut | Pod clamps |
| 4 | M6 × 20 countersunk (ISO 10642) with washer and thin lock nut | Pod guide bolts |
| 4 | M6 × 25 countersunk bolt | Legs |
| 5 | M5 × 16 countersunk screw | Deck to horn. They cut their own thread in the plastic |
| 4 | M4 × 16 bolt, washer and nut | Drum bowl to sun gear |
| 1 | M4 × 6 grub screw | Main shaft to motor |
| 8 | M3 × 25 bolt with nut | Lugs round the horn |
| 14 | M3 × 16 countersunk screw | Eight for the cams, three for the drag wheel, three for the snare's feet |
| 6 | M3 × 12 screw | Snare hoop |
| 4 | M3 × 12 bolt with nut | Bearing tower to deck |
| 9 | M3 × 10 screw | Three for the motor plate, six for the tongue disc |
| 6 | M3 × 6 screw | Motor to its plate |
| 3 | M3 × 4 grub screw | One for each mallet |
| 14 | M3 and M6 felt washers | |

### Electrical

| Qty | Item |
|---|---|
| 1 | 37 mm metal gearmotor, 12 V, about 40 rpm, 6 mm D shaft (JGB37-520 size) |
| 1 | 12 V DC motor speed controller with knob shaft, 3 A, current limit |
| 1 | Latching emergency stop button, 16 mm panel hole, with a normally closed contact |
| 1 | 12 V 3 A plug-in power supply with socket. A sealed, certified one: nothing in the machine carries mains voltage |
| 1 | 3 A inline fuse and holder |
| 2 m each | 0.75 mm² wire, red and black |

### Sound and materials

| Qty | Item |
|---|---|
| about 2.3 kg | PETG or ABS filament, plus supports: about 1.6 kg coral, 630 g cream, 22 g dark teal |
| 1 | Polyester drum film 0.25 mm, 90 mm disc (upper head) |
| 1 | Polyester drum film 0.25 mm, 83 mm disc (lower head) |
| 1 | Snare wires: 8 steel strands on two clips, 70 mm |
| 1 | EVA foam disc 66 × 8 mm, for the kick paddle |
| about 600 mm | Beech, 30 mm square, for four legs |
| 9 | Stick-on felt pads: four 16 mm for the legs, five 25 mm for the horn's feet |
| | Thick epoxy, contact glue, thin superglue, silicone sealant, retaining glue, thin leather |
| | Primer and dark teal paint for the deck, light oil for the tongue disc, double-sided tape |

### Tools

3D printer, soldering iron, hex keys (1.5 to 5 mm), taps (M3, M5 and M6), 10 and 13 mm wrenches, drill with 2 to 8 mm bits, countersink bit, files and sandpaper, clamps and tape, and a phone with a tuner app.

## Print the plastic parts

The STLs in `print/stl/` lie the way up they should print. The 3MF files in `print/plates/` are the same parts laid out for a Bambu A1, with these settings already in them. Layer height is 0.2 mm.

| Part | File | Qty | Colour | Walls | Infill | Supports |
|---|---|---|---|---|---|---|
| Horn, eight different pieces | `horn-*.stl` | 1 of each | Coral | 4 | 20% | Yes |
| Sun gear | `sun-gear.stl` | 1 | Cream | 6 | 100% | Yes |
| Pod gear, 24 teeth | `pod-gear-24-teeth.stl` | 3 | Coral | 4 | 30% | No |
| Snare gear, 48 teeth | `snare-gear-48-teeth.stl` | 1 | Coral | 4 | 30% | No |
| Kick saucer | `kick-saucer.stl` | 1 | Cream | 4 | 30% | No |
| Tongue drum saucer | `tongue-drum-saucer.stl` | 1 | Cream | 4 | 30% | No |
| Snare saucer | `snare-saucer.stl` | 1 | Cream | 4 | 30% | No |
| Hat saucer | `hat-saucer.stl` | 1 | Cream | 4 | 30% | No |
| Hammer yoke | `hammer-yoke.stl` | 4 | Cream | 5 | 40% | No |
| Hammer | `hammer.stl` | 3 | Coral | 6 | 50% | Yes |
| Kick hammer | `kick-hammer.stl` | 1 | Coral | 6 | 100% | Yes |
| Tongue drum bowl | `tongue-drum-bowl.stl` | 1 | Cream | 4 | 20% | No |
| Snare shell | `snare-shell.stl` | 1 | Coral | 4 | 20% | Yes |
| Bearing tower | `bearing-tower.stl` | 1 | Cream | 5 | 40% | Yes |
| Clamp knob | `clamp-knob.stl` | 4 | Dark teal | 4 | 40% | No |

Three parts are best in nylon (PA12) from an SLS print service. Send the STLs. You can print them in PETG with 6 walls and 60% infill, but expect to replace the cams as they wear.

| Part | File | Qty |
|---|---|---|
| Ramp cam | `ramp-cam.stl` | 3 |
| Ramp cam with two hits | `ramp-cam-two-hits.stl` | 1 |
| Drag wheel pinion | `drag-wheel-pinion.stl` | 1 |

## Order the laser-cut parts

Send the DXF files in `laser/` to a cutting service. The SVGs are the same shapes laid out on a 1000 × 500 mm sheet.

| Part | Files | Material | Afterwards |
|---|---|---|---|
| Deck | `deck-4mm-steel` | 4 mm mild steel | See below |
| Tongue disc | `tongue-disc-1.5mm-steel` | 1.5 mm mild steel, flat, burrs off | Take every sharp edge off with a file, as this disc turns near your hands. Wipe with a thin coat of oil. Tuning comes last |
| Drag wheel | `drag-wheel-10mm-steel` | 10 mm mild steel | Countersink the three small holes on one side for M3 heads. File the rim: fingers rest on it, so no burr may stay |
| Motor plate | `motor-plate-3mm-aluminium` | 3 mm aluminium | Open the holes to 3.2 mm if the laser left them tight |

The laser files leave out countersinks and bevels, so those are done by hand.

**Deck, in order**

1. Countersink nine screw holes from the top. Five fit an M5 countersunk head and four fit an M6. Stop when a head sits flush, or the saucers catch on it.
2. File the rim, the slots and the big holes until a finger runs along them freely. Hands slide over this all the time.
3. Degrease, prime, then spray two thin coats of dark teal. Keep paint out of the slots.

The notches round the rim mark the sixteenths. The deep ones are the beats.

## Order the turned parts

Send the STEP files in `machine/` to a turning shop. The threads are part of the job.

| Part | File | Qty | Material | Notes |
|---|---|---|---|---|
| Main shaft | `main-shaft.step` | 1 | Steel | One piece. The 12 mm end must slide through the bearings by hand. 6 mm hole for the motor's shaft with an M4 thread in the side, M12 × 1.5 on the top end |
| Slip clutch nut | `slip-clutch-nut.step` | 1 | Brass | M12 × 1.5 |
| Volume screw | `volume-screw.step` | 4 | Brass | M5. Or print it in PLA |
| Hat stand | `hat-stand.step` | 1 | Stainless steel | M6 on both ends |
| Hat nut | `hat-nut.step` | 1 | Brass | M6 |
| Snare hoop | `snare-hoop.step` | 1 | Brass | Or print it: 5 walls, 60% |
| Tempo knob | `tempo-knob.step` | 1 | Brass | Or print it: 4 walls, 60% |
| Brass dome | `brass-dome.step` | 1 | Brass | Or print it |
| Spring cap | `spring-cap.step` | 4 | Brass | Or print it solid |
| Mallets | `mallet-snare.step`, `mallet-tongue-drum.step`, `mallet-hats.step` | 1 of each | Brass head on a 3 mm spring steel rod | The file draws head and rod as one. Drill the head 3 mm, epoxy the rod in and leave it overnight. Glue thin leather on the tongue drum's head, or it clanks |
| Leg | `leg.step` | 4 | Beech | 118 mm tall, all exactly the same. Drill 5 mm, 30 mm deep, down the wide end and tap M6. Soak the thread with thin superglue, let it dry and run the tap through again. No lathe? Print them in PETG: 4 walls, 25% |
| Hats | `brass-hat.step` | 2 | 0.8 mm brass | For a metal spinner. Or buy two small 80 mm brass cymbals with a 6 mm hole |

`machine/` also has STEP files of the four laser-cut parts, with their countersinks.

## Put it together

1. **Glue the bottom of the horn.** Dry-fit the four flat-bottomed pieces (`horn-low-*`) first. Spread thick epoxy on both faces, press them together on a flat table, and tape. Leave it a day.
2. **Glue the top of the horn.** Do the four pieces with the columns and the chimney (`horn-top-*`) the same way. Their joints fall in other places than the bottom's: that is right.
3. **Close the horn with eight bolts.** Epoxy all along both halves' edges, inner walls too, then lower the top on. Put M3 × 25 bolts through the lugs, snug, not tight. Next day, blow in the chimney with a hand over the bell: any hiss is a leak that costs bass. Seal it. Stick a large felt pad under each of the five feet.
4. **Bolt the four legs on.** M6 × 25 countersunk bolts go down through the deck, with a leg spun up on each. Stick small felt pads underneath: with a hard shove the machine is meant to slide, not tip.
5. **Press the bearings in the tower.** One 28 mm bearing goes in from above and one from below, right up to the step. Press on the outer ring only.
6. **Drop in the main shaft.** From above, down through both bearings. Push the collar on from below, right up to the bearing, and tighten it through the side window. The shaft should spin freely with no up-and-down play.
7. **Hang the motor under the tower.** Six M3 × 6 screws hold the motor to its plate. Slide its shaft into the main shaft, then drive three M3 × 10 screws up into the tower. Tighten the grub screw onto the flat, through the window.
8. **Drop the tower through the deck.** Motor first, down the middle hole. Four M3 × 12 bolts and nuts.
9. **Fit the speed control and stop button.** Both hang under the front edge and are held by their own nuts. Push the tempo knob on with a dab of glue on the shaft.
10. **Wire it up.** See Wiring below.
11. **Stand a post in each saucer.** The M8 screw comes up from below, with its head in the pocket. Slide the short spacer over it.
12. **Fit the saucers to the deck.** Glue an M6 nut in each clamp knob first. Each saucer has a guide bolt near the middle, with a washer and lock nut below, and a clamp bolt that comes up from below into its knob. Leave the guide bolts just loose, so the saucers slide. The kick's, beside the big hole, stays put, so tighten both of its bolts.
13. **Press two bearings in each pod gear.** Stack them flush with the gear's underside. If one is loose, a tiny drop of retaining glue on its outer ring holds it.
14. **Screw a ramp cam onto each gear.** Two M3 × 16 screws go up from below, through any two of the gear's eight holes that fit. You set the timing later. The cam with two ramps is for the tongue drum's gear.
15. **Put the drag wheel together.** Press one 16 mm bearing into the pinion from below and one from above, with a spacer tube between them. Three M3 × 16 countersunk screws go up through the wheel.
16. **Bolt the drag wheel to the deck.** M8 bolt up from below, spacer, wheel, washer, lock nut. The bolt stays still and the wheel spins on it.
17. **Lower the deck onto the horn.** This takes two people: one watches the motor go down the horn's hollow middle. The chimney comes up through the big hole without touching it. Drive five M5 × 16 screws into the columns. Slide the saucers aside to reach them. Then clip the motor's wires flat along the underside of the horn.
18. **Bolt the drum bowl to the sun gear.** Four M4 × 16 bolts go up through the gear, with the nuts inside the bowl.
19. **Lower the sun gear into place.** Put the wide felt ring on the steel flange first, then the gear, with its teeth in the drag wheel's. The small felt ring is next, then the slip clutch nut. Tighten it only until the shaft carries the gear round. It is meant to slip when you hold the gear by hand.
20. **Drop the gears on their posts.** From above, each beside the sun gear. Wiggle it until the teeth mesh. The wide gear goes on the snare's saucer. Each should spin freely. This is also how you swap one later for a new rhythm.
21. **Screw on the tongue disc.** Six M3 × 10 screws, tight: the middle must hold still so the tongues ring. Stick the dome over them with double-sided tape.
22. **Put the snare drum together.** Glue the 83 mm film under the ledge inside, then tape the wires' clips under it. Lay the 90 mm film on and push the hoop over it. Tighten its six M3 × 12 screws a little at a time, across and across, until it is tight.
23. **Screw the snare to its saucer.** Three M3 × 16 countersunk screws up from below. Swing the saucer to the deck's edge to reach them, or take it off for a moment.
24. **Stand the hats on their saucer.** Tap the hole M6 and screw the stand in, dead upright. Put on the lower hat upside down, a felt washer, the upper hat and the nut. Leave them loose enough to hiss.
25. **Build the four hammers.** Slide a roller between the two ears and push a 3 mm pin through. Tap the small hole on top of each of the three small hammers M3 and pinch a mallet in it with a grub screw. The longest is for the snare, the shortest for the hats. Glue the foam pad flat under the kick hammer's paddle.
26. **Hinge each hammer in its yoke.** Push a 4 mm pin through both. The hammer must fall by its own weight. Put a drop of glue where the pin enters the yoke, and none near the hammer.
27. **Fit the springs and volume screws.** Tap the hole on top of each yoke M5. Put a spring in the hammer's hollow and a cap on the spring, then turn the screw down until it touches. Park a mute pin in the side hole.
28. **Slide the yokes onto the posts.** Long spacer first, then the yoke, then an M8 dome nut, tight. The tongue drum's yoke points inward. The other three point sideways, over their drums.
29. **Time each drum.** Turn the sun gear by hand, counterclockwise from above, until its arrow points along the kick's saucer. Move that cam to other holes until its hammer has just dropped. Do the same for the snare and the tongue drum, each at its own saucer. For the hats, go two rim notches past their saucer first, so they fall between the beats. Then the arrow plays each drum as it passes.

## Wiring

Keep the power supply unplugged until the first run.

| From | To |
|---|---|
| Supply plus (red) | Fuse, then the stop button's normally closed pair, then the speed control's plus input |
| Supply minus (black) | Speed control's minus input |
| Speed control output, both wires | Motor |

Leave the motor's wires long enough to run under the horn, and clip every wire flat. The horn only goes on in step 17, so clip those wires then.

## First run

1. Push all four mute pins in under raised hammers, and turn the sun gear one full turn by hand. Nothing may catch.
2. Plug in at the lowest speed. The sun gear must turn counterclockwise from above. If not, unplug it and swap the motor's two wires.
3. Press stop: it should halt.
4. Hold the gear by its rim: it should slip. If it drags your hand round, unplug it and loosen the slip clutch nut. That nut is under the tongue disc.
5. Pull the mute pins one at a time.

## Tune the tongues

Unplug it. Tap each tongue with a mallet and read a tuner app. File a tongue's tip to raise its note, or stick a small magnet under the tip to lower it. Go slowly: filed steel doesn't grow back.
