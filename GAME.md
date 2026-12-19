# Snowboarding Game

A 3D snowboarding game that runs in a browser. You ride a terrain park from top to bottom and land big tricks for points.

## Goal

Get the highest score you can in one run, then try to beat your best.

It should feel similar to the game CORK7. The best parts to borrow are:

- The map: an urban winter town feel, with turns
- Controlling your character in the air with WASD

## The run

- One set course, about 1 minute long
- You can ride in any direction: across the hill, back up it, or backwards
- A winding street through a winter town, with shops, street lamps, parked cars and strings of lights
- 22 features, many side by side so you can pick your own line
  - Jumps: regular, kicker, tabletop, gap and rollers
  - Rails: stair handrail, straight, double, kink, rainbow and log
  - Boxes: concrete ledge, wide box and peak box
- Your final score shows at the bottom, and your best score is saved

## Tricks

- Spins, flips, grabs, and grinds on rails and boxes
- The way your board hits a rail picks the grind: 50-50, Nosepress, Tailpress, Crooked, Feeble, Smith, Boardslide, Lipslide, Noseslide or Tailslide, with Frontside or Backside for most
- Tricks use real snowboard names: Tamedog, Wildcat, Supercat, Rodeo, Misty, Cab, Frontside, Backside and Switch
- Grabs: Indy, Melon and Truck Driver. Holding longer scores more, but you crash if you don't let go before landing
- Simple tricks take one key press
- Holding a key makes a bigger trick worth more points, but you have to let go in time to land it
- Linking tricks together gives a small bonus, but it isn't the main way to score

## Crashing

- You lose the points for that trick, get back up and keep riding

## Controls

| Key | On snow | In the air |
|---|---|---|
| A / D | Steer | Spin left / right |
| W / S | Speed up / brake | Tamedog (front flip) / Wildcat (backflip) |
| Space | Jump, also off rails | - |
| I / K | - | Also Tamedog / Wildcat |
| J / L | - | Indy / Melon grab (both together: Truck Driver) |
| R (hold 2 seconds) | Restart | Restart |

On a touch screen:

- Left thumb: a stick that does the same as WASD
- Right thumb: tap to jump, or hold the Indy or Melon button to grab
- Restart button: hold for 2 seconds

## Look

- Camera follows from behind the rider in 3D
- A little cartoony, but leaning more realistic: softer colors and real shadows
- The snow on the ground moves: your board digs tracks and pushes up piles that stay there until falling snow fills them in
- Snow sprays up when you turn, brake, land and crash
- The weather changes as you play: clear, cloudy, snow, blizzard, snow, fog, then clear again
- The light changes gradually during the run: day, then sunset, then night with the moon, stars, street lamps and floodlights

## Tech

- Plain HTML and JavaScript in one file, `index.html`
- Three.js (a 3D library) loads from the web, so you need internet to play

## Maybe later

- Halfpipes
- Timed mode
- Endless mode
- Game controller support

## Not decided yet

- Music and sound effects
