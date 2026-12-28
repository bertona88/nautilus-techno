# Nautilus Techno

A mechanical techno machine. One motor turns a sun gear once per bar, and real hammers around it play a kick, a snare, brass hats and a steel tongue drum. The kick is a 3D-printed nautilus: about 1.7 m of tube coiled flat, which is also the base of the machine.

There are no speakers, samples or sequencer. The gears are the pattern.

![The whole machine](docs/hero.jpg)

> **Status: designed, not built.** Everything here comes from a CAD model, with estimates and simulations. Nobody has built one or heard one yet. The video is a CAD render and its soundtrack is composed, not recorded. If you build it, please open an issue and say what happened.

**[Play it in your browser](https://bertona88.github.io/nautilus-techno/)** · [Launch video](docs/launch.mp4) · [Build guide](BUILD.md)

## How it works

**A drum's place around the gear is its place in the bar.** The sun gear turns once per bar, so 22.5° around it is one 16th note. Each drum rides on a pod that meshes with the gear and can slide around it. Slide the pod and its hits move by exactly that much, whatever its gear size.

| Voice | Gear teeth (sun: 96) | Hits per bar | What is struck |
|---|---|---|---|
| Kick | 24 | 4 | Foam paddle slaps the mouth of the nautilus horn |
| Snare | 48 | 2, on beats 2 and 4 | Film head with steel wires underneath |
| Hats | 24 | 4, on the off-beats | Two brass discs |
| Tongue drum | 24, two-step cam | 8 | Eight steel tongues that turn with the sun gear |

![The horn, opened](docs/horn.jpg)

A ramp cam on each pod gear lifts a sprung hammer and lets it drop.

### Playing it

- **Shift a drum:** loosen its star knob and slide the pod around the gear.
- **Change the pattern:** swap a pod's gear or cam.
- **Volume:** turn the brass knob above the hammer to set its spring.
- **Mute:** push the pin under a raised hammer.
- **Tempo:** turn the brass knob on the deck, or drag a finger on the small steel wheel.

## The numbers

| | |
|---|---|
| Size | about 475 × 436 × 216 mm |
| Weight | about 9 kg, mostly the steel deck |
| Horn note | about 57 Hz, calculated |
| Printed parts | all fit a 256 mm bed, about 2.3 kg of PETG plus supports |
| Drive | 12 V geared motor, about 40 rpm |

Known gaps: loudness and gear noise are unknown. A rough model of the horn puts its 57 Hz note below its higher notes, and the paddle lifts off after about 50 ms, so the real kick may be less bassy than in the video. The tongues will probably start about 9% flat before you file them to pitch. Also, the horn's glue joints must be airtight, and wear, vibration, screws and glue have not been tested. The motor and speed control are drawn from typical sizes, so measure yours before you order the metal plates.

## What's in here

| Folder | |
|---|---|
| `print/` | `plates/` laid out for a Bambu A1 (3MF), and `stl/` with each printed part |
| `laser/` | DXF and SVG for the sheet metal |
| `machine/` | STEP files for the turned parts, legs and hats |
| `cad/` | The whole assembly as STEP, and the editable source in Partdown, a text CAD language |
| `BUILD.md` | Shopping list, cutting, assembly and first run |

**Good first test:** make the horn and the kick's foam paddle, and slap the horn's mouth by hand, before anything else. If the kick sounds good, the rest is worth building.

## Before you build

This is an unbuilt design, shared as is. Have someone qualified check it before you use it.

- The gears are open. Keep fingers, hair and sleeves away while it runs, and don't leave it running near children.
- The slip clutch is meant to let the gears stall instead of pinching hard. That depends on how tight you set its nut: with the gear held by hand, the clutch must slip.
- Use a sealed, certified 12 V supply and the 3 A fuse in the build guide. Nothing in the machine should carry mains voltage.

## Credits

Designed by [Andrea Bertoncini](https://github.com/bertona88) with Claude. Graham Dunning's *Mechanical Techno* and Axel Bluhme's mechanical drum machine came first and are well worth watching.

## License

[CERN-OHL-S-2.0](LICENSE). You can make, change and sell it. If you share a changed version, share its source under the same license.
