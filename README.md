# Strange skies

A side-scrolling arcade shooter for the browser, for one or two players. You fly left to right in a very wide view, low over the ground of alien planets. Close, middle and far landscapes scroll at different speeds under the planet's sky.

All graphics are generated in code, and all sounds and music are synthesised. The whole game is in `index.html`: no build step and no dependencies.

## Planets and guardians

| Planet | Guardian | Take it apart in this order |
| --- | --- | --- |
| Ember canyon | Strip unit 04 | Cutter, two guns, core |
| Glass tundra | Cold battery | Two silos, two coolant tanks, main gun, core |
| Spore forest | Sterilizer | Outer injectors, inner injectors, core |
| Prism flats | Lens array | Three emitters, three more, core |
| The furnace | Crucible chain | Wagons in pairs from the tail, locomotive |
| Drowned ruins | Monolith | Two guns, two coils, core |

White brackets mark the parts that can be damaged. Everything else is armoured until its turn comes.

From planet 7 they come round again, stronger and with extra attacks.

## The fleet

Eleven classes of enemy craft, two ground vehicles, missiles and mines, all wingless and each with its own behaviour: interceptors, swarm drones, gunships, coilgun snipers, foil spheres, tri-boom spinners, armoured rams, gun spires, relay dishes, ring ships, and container haulers, with tanks and missile trucks on the ground. Each planet has its own mix.

## Weather

Each planet has its own forecast, which changes from wave to wave: haze, fog banks, overcast, rain, thunderstorms, dry lightning, high wind, dust storms, snow, blizzards and ash fall. Wind pushes the ships and storms shake them. In thick air your ship switches on a headlight and enemy craft show their lights. The sky lightning is harmless; only the bolts fired by the Monolith do damage.

## Controls, one player

| Action | Keyboard | PS4 DualShock 4 | Tablet joystick |
| --- | --- | --- | --- |
| Move | Arrows or WASD | Left stick or D-pad | Left thumb |
| Fire | Space | ✕, □, R1 or R2 | Fire button |
| Bomb | B | ○ or △ | Bomb button |
| Pause | P or Esc | OPTIONS | Pause button |

On touch screens you can also choose "Drag the ship" in the menu. With a mouse, drag to fly and right click for a bomb.

## Controls, two players

| Connected | Player 1 | Player 2 |
| --- | --- | --- |
| Two controllers | First controller | Second controller |
| One controller | Keyboard | Controller |
| None | WASD, Space, E for bomb | Arrows, Enter, right Shift for bomb |
| Tablet | Stick and bomb button on the left | Stick and bomb button on the right |

To practise a guardian, start at its planet: add `#planet-4` to the address, then press Play.

## Put it online with GitHub Pages

In the repository, go to Settings > Pages, choose "Deploy from a branch", then `main` and `/ (root)`. The game will be at `https://pellarin.github.io/strange-skies/`.
