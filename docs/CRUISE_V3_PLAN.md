# Cruise v3: a living, anime-inspired world

This plan combines the last two reviews: one hundred game frames (10 per chapter) checked as an animator would, and the empty-space and backdrop review. Status: built (road rules, middle ground, skies, world objects, rising transitions, one hero at a time, matching sound); all test suites pass. Every rule is a Classic Games prototype choice, and all art and sound stay our own, drawn and synthesised in code.

## Where we are: 64 / 100

| Chapter | /10 | Main problems |
|---|---|---|
| 1 Dawn Meadow | 7 | Road looks like it forks on S-bends; strong haze; bare grass inside bends |
| 2 Cherry Hills | 6 | Fork on S-bends; the steam train is a thin strip floating on the haze |
| 3 Desert Road | 5 | The freight train reads as a stripe; large empty sand areas; washed out |
| 4 Amber Valley | 6 | Windmills read as crosses; the giant wheel fades in early over the hills |
| 5 Sunset Coast | 6 | Ship sits on sand; the wheel is a fixed-size sticker; forks; the wheel ghosts over the city |
| 6 Dusk City | 7 | Works; the skyline and airship read well |
| 7 Neon Quarter | 8 | Best mood |
| 8 Storm Pass | 6 | Grey and murky; little happens |
| 9 Northern Lights | 6 | Snow wedge splits the road; dark |
| 10 Sunrise Coast | 7 | Nice coast; fireworks hard to see in daylight |

## Root causes

1. **Stickers, not objects.** The wheel, ship and trains are painted at a fixed screen size and place, so they never come closer. Something far away should start small, grow as you drive and pass by.
2. **Nothing is grounded.** The sea only exists beside the road, so the ship sits on sand at the horizon. Trains have no track or shadow. The wheel's pier stands on nothing.
3. **Cross-fades between chapters.** The next chapter fades in over the current one, so skylines and the wheel show through the hills as ghosts.
4. **Curves swing the road off-screen.** On sharp S-bends the middle of the road leaves the screen and the far part comes back from the other side, so it looks like two roads.
5. **Heroes collide.** The ship crossed the wheel, the balloon crossed the wheel, the title crossed the drones.
6. **Hairlines.** Wheel spokes and the distant freight train are too thin for a phone screen.
7. **An empty middle ground.** The ground is one colour fade. Scenery only stands in a thin strip beside the road; between it and the horizon there is nothing, so the inside of every bend is bare.

## The rules we build by (how game developers and animators do it)

1. **Three depth layers, and every object belongs to one:**
   - far, which never grows: sun, moon, aurora, distant mountains;
   - middle, which slides with the bends but does not grow: hills, skylines, the painted village or forest;
   - world, which grows and passes you: anything you could drive past.
2. **Grounding:** each object stands on the right surface with a small contact shadow, and far objects fade toward the fog colour.
3. **True scale:** compare against a car. A giant wheel is about 13 car-heights tall.
4. **Motion in perspective:** a train beside the road moves slowly on screen when far and fast when near, along its track.
5. **Change places through geography:** new things rise over the horizon or appear behind a crest, a bend or a fog bank. No fades of whole scenes.
6. **Road rules:** curvature capped so the road centre always stays on screen; bends ease in and out; one bend finishes before the next starts.
7. **Staging:** one hero at a time, in open sky or open sea, never under the score or the title.
8. **Phone readability:** minimum line thickness. Far objects are simple solid shapes; detail comes up close.

## The anime-inspired look (the style, not copied art)

- **A full middle ground:** patchwork fields, hedgerows, stone walls, footpaths, small farms, a river, a distant village.
- **Painterly skies:** tall cumulus clouds with lit tops and shaded bases, drifting slowly.
- **Light:** warm sun, long soft shadows, cloud shadows sliding over the fields, a golden rim at sunset.
- **Signature details:** telegraph poles with sagging wires along the road, small shrines, bus stops, fences, chimney smoke, grass rippling in the wind.
- **Soft and hand-painted:** gentle texture, few outlines, trees as clusters of round clumps with a lit side.

It will be anime-inspired, flat and painterly, not hand-painted film quality.

## Per chapter

| Chapter | Middle ground (fills the empty space) | Sky | Moment (as a world object) |
|---|---|---|---|
| Dawn Meadow | patchwork fields, hedgerows, a farmhouse with smoke, telegraph poles | tall morning cumulus | balloons lifting off from a field |
| Cherry Hills | terraced fields, a shrine gate, a stone path, a hill village | soft pink haze | steam train on a track beside the road |
| Desert Road | mesas and rock towers, dune ridges, scrub, a dry riverbed, an old gas station | huge sun, heat shimmer | freight train on a track, passing you |
| Amber Valley | golden wheat, hay bales, an orchard, a winding river | low warm sun, long shadows | geese flying over |
| Sunset Coast | sea to the horizon, a pier, a fishing village, rocks in the surf | glowing cloud bank | giant wheel on the pier that grows and passes; a liner on real water |
| Dusk City | streets fading into the distance, an elevated rail, layered lit windows | city glow under clouds | airship and searchlights |
| Neon Quarter | layered towers, signs fixed to buildings | glow and drones | drone light show |
| Storm Pass | pine forests in layers, a dam or a waterfall | dark rolling clouds | the storm breaks |
| Northern Lights | a frozen lake, cabins with lit windows, pine forest | big aurora | the aurora flares |
| Sunrise Coast | sea to the horizon, a harbour, a lighthouse | sunrise cloud bank | fireworks, brighter by day |

## Order of work (each step: build, one link, you test)

1. **Road rules:** cap the curves, which removes the forks in Dawn, Cherry, Sunset and Northern Lights.
2. **Mock first:** Dawn Meadow and Desert Road in the new style, before and after, from the real game. Nothing spreads to other chapters until you approve it.
3. **Middle ground and skies** for all 10 chapters: fields and land patches drawn on the ground, one painted middle layer per chapter, new clouds and cloud shadows, telegraph poles.
4. **Moments as world objects:** the wheel on a pier, the ship on a sea that reaches the horizon, trains on tracks.
5. **Transitions through geography** instead of cross-fades.
6. **One hero at a time:** a timing rule so set pieces never overlap.
7. **Sound to match:** wind through fields, surf at the pier, a faint fairground tune at the wheel, the train on its track passing in 3D.
8. **Final pass:** all tests once, docs, one link for a full playtest.

## Follow-up: haze, a steady view, and moments that move

Built after a playtest screenshot showed an empty haze band, a road that ended in a cut, and a world that jiggled.

- **One draw distance, ended in haze**, the way old open-world games hid theirs: road, scenery, traffic, coins and hearts all stop at the same limit and fade in over the last 90 m. The road and its lines melt into the land's haze colour, so the road has no visible end.
- **The haze band is filled**: rows of far trees and fields per chapter (blossom, dunes, orchard, pines, snowy pines, a low city), and open sea on the coast, so ships float on water.
- **Crests**: when the road comes back into view over a hill, the world eases back in instead of popping up.
- **A steadier view**: the camera rides a soft spring over the hills, the horizon eases instead of jumping with the hills ahead, the road width no longer changes with speed, and traffic is drawn between physics steps.
- **Moments run in clock time** and leave the screen: geese fly out, the ship sails across, kites drift past to the sides, balloons rise away. Everything on the horizon slides with the bends as one.
- **One hero at a time**: no stray balloon during the geese; the giant wheel appears only after the liner's moment, small in the haze, and grows from there. Train sounds with no train were removed.
- **Moments redrawn**: a sand-funnel dust devil with dust at its foot, kites held by children, a rocking liner with a spreading wake and funnel smoke, a storm that strikes every second or two with a forked bolt, aurora as curtains of light, and big fireworks that read in daylight.
- **Traffic**: no coloured underglow (it looked like floating), tail-light reflections lie flat on the road, brake lights only when braking, traffic keeps out of coin lanes, and a coin under a car is hidden. Coins turn slowly and never go edge-on. The box truck was redrawn with a roof, doors, lock rods, a stripe, mud flaps and an under-run bar. Your car is drawn a touch smaller with a soft shadow.
