# Strange skies

By Rick and Dave Pellarin.

A side-scrolling arcade shooter for the browser, for one or two players. You fly left to right in a very wide view, low over the ground of alien planets. Close, middle and far landscapes scroll at different speeds under the planet's sky.

All graphics are generated in code. Sounds and music come from real recordings (see [Sound](#sound)). The whole game is in `index.html`: no build step and no dependencies.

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

Eleven classes of enemy craft, four ground machines, missiles and mines, all wingless and each with its own behaviour: interceptors, swarm drones, gunships, coilgun snipers, foil spheres, tri-boom spinners, armoured rams, gun spires, relay dishes, ring ships, and container haulers, with six-wheeled rovers, rolling hoops, floating pylons and a few tanks on the ground. Each planet has its own mix.

## Weather

Good and bad weather come at random: haze, fog banks, overcast, rain, thunderstorms, dry lightning, strong wind, rough air, dust storms, snow, blizzards and ash fall. Each planet has its own mix, and bad weather is more likely on later planets. A headwind pushes you back, a tailwind pushes you towards the enemy, and turbulence throws every craft up and down: ships, enemies and guardians, light ones further than heavy ones. Inside bottlenecks the air is calmer.

The panel at the top shows the current weather and what comes next, with a countdown. Its right half flashes red before bad weather. The bar below it shows the live wind: to the left it is against you, to the right it comes from behind.

In thick air your ship switches on a headlight and enemy craft show their lights. Every planet has its own electricity, with its own colors and way of branching: ragged trees, snowflake needles, curling tendrils, split spectrums, fans that rise from the ground, crawlers along the clouds, broken halos and ball lightning. This lightning is harmless; only the bolts fired by the Monolith do damage.

## Weapons

| Weapon | What it does |
| --- | --- |
| Main gun | Upgrades from level 1 to 4. From level 2 it also drops ground bombs |
| Seekers | Homing rockets, more of them at each level |
| Lance | A beam that goes through everything in its line and wipes out enemy shots |
| Arc | Lightning that jumps from one target to the next, short range |
| Bomb | Clears the screen |

Seekers, lance and arc go up to level 4 and share an energy bar that refills by itself. Pick-ups fit and upgrade them.

Every wreck leaves a cloud of black dust that slowly thins out, with sparkles that keep glittering after it has gone. Ships stir it up and wind carries it.

## Enemy fire

Nine kinds of rounds, matched to the machine that fires them: orbs, small quick pellets, very fast thin tracers, sniper rails, spinning shards, big slow heavies, surges that speed up, weavers that snake, and clusters that split into three pellets. Fast rounds are small, big ones are slow.

## Sound

Every effect is mixed from real recordings: rifles and shotguns with their outdoor echo, fireworks, thunder, falling and scraping metal, hydraulics, machines, wind and rain. There are about 120 takes. The same take never plays twice in a row, and pitch, distance and position change each time. The music is played on recorded bass guitar, drums, iron, piano and bowed metal. The sounds are stored inside `index.html`.

Sources:

- [Free Firearm Sound Library](https://github.com/buddingmonkey/FreeFirearmsSFXLibrary), CC0
- [OpenGameArt sound effects](https://opengameart.org) by rubberduck, qubodup, Blacklodge Games and others, CC0
- Thunder, wind, rain and fire clips by [Freesound](https://freesound.org) users, only those marked CC0, taken from the [ESC-50](https://github.com/karolpiczak/ESC-50) collection
- [Versilian Community Sample Library](https://github.com/sgossner/VCSL), CC0
- [Meta Open Sound](https://github.com/facebookincubator/Meta-open-sound) bass and piano, CC0
- "Oculus Audio Pack 01" by Oculus VR, LLC (https://developers.meta.com/vr/downloads/package/oculus-audio-pack-1/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Edited and mixed for this game.

## Bottlenecks

Twice on each planet the rock closes in from above and below. Scraping along a wall for more than half a second costs a shield or a life, and so does flying into a gate. A gate's lights turn red and blink when it is closing.

## Controls, one player

| Action | Keyboard | PS4 DualShock 4 | Tablet joystick |
| --- | --- | --- | --- |
| Move | Arrows or WASD (ZQSD on a French keyboard) | Left stick or D-pad | Left thumb |
| Fire | Space | ✕, R1 or R2 | Fire button |
| Bomb | B | ○ | Bomb button |
| Seekers | R | □ | Button |
| Lance | F | △ | Button |
| Arc | G | L1 or L2 | Button |
| Pause | P or Esc | OPTIONS | Pause button |

With "Drag the ship" on a touch screen, firing is automatic and the special weapons go off when the energy bar is full.

## Controls, two players

| Connected | Player 1 | Player 2 |
| --- | --- | --- |
| Two controllers | First controller | Second controller |
| One controller | Keyboard | Controller |
| None | WASD, Space, E bomb, R seekers, F lance, G arc | Arrows, Enter, right Shift bomb, J seekers, K lance, L arc |
| Tablet | Stick and buttons on the left | Stick and buttons on the right |

To practise a guardian, start at its planet: add `#planet-4` to the address, then press Play.

## Put it online with GitHub Pages

In the repository, go to Settings > Pages, choose "Deploy from a branch", then `main` and `/ (root)`. The game will be at `https://pellarin.github.io/strange-skies/`.
