# RC Bricks Bundle

18 parts and 5 kinds of cable for building petrol RC cars in [BrickCraft](https://github.com/ikaros-ch/brickcraft): the
TOYAN FS-L200GC, a two-cylinder four-stroke petrol engine of 7 cc, with everything to run it in a car of bricks or liftarms.

**[Download rc-bricks.brick](https://github.com/ikaros-ch/rc-bricks-bundle/releases/latest/download/rc-bricks.brick)**, then
double-click it or drop it on BrickCraft's window. It needs **BrickCraft 7.10.0** or later: older versions can't run a petrol
engine and don't install it. The parts are in the palette *Mini petrol engines*, the cables in the *Flexible* tool.

Fan-made. Not made or endorsed by TOYAN or the LEGO Group. All parts were drawn for BrickCraft; no files of the maker are in it.

## What is in it

| Part | What it is for |
|---|---|
| TOYAN FS-L200GC engine | Its flywheel, belts, belt wheels, fan, starter pulley and throttle arm move. The cover takes the colour you choose: red, black, blue and silver are the real ones |
| Engine mount, 8 x 9 studs | Studs on top, tubes below, seven Technic holes in each side |
| Engine mount, 9 x 9 studless | For liftarms: pin holes to the side at the height of the drive axle, and upright ones between them |
| Shaft adapter | From the engine's shaft straight to a Technic axle, slowed to 2,480 rpm at most |
| Centrifugal clutch | Grips from 5,000 rpm, holds fast from 7,500 |
| Gearbox | Forward, neutral, reverse (12 : 1) and a brake; a Technic axle goes through it |
| Gearbox, studless | The same one with liftarm sides, as wide as the studless mount |
| Steering servo RC 12 V | 9 x 7 studless; a Technic axle goes into its shaft, two holes on each side carry the front hubs. Two power sockets, so that a lead can go on from it |
| Trays 9 x 5 and 9 x 7 | Liftarm sides and studs on top, for the battery, tank and boxes on a studless frame |
| Fuel tank, spark plug, ignition box, ignition switch, start switch, 11.1 V battery | What it needs to run |
| Exhaust with muffler, air filter | |
| Fuel hose, spark plug lead, power lead, starter lead, sensor lead | In the Flexible tool |

## A car with it

1. Put the mount on the frame and the engine on the mount.
2. Put the clutch on the engine's shaft and the gearbox behind it, with an axle through it that turns the wheels.
3. In Play, press **E** (or press in the left stick) to start the engine. Then drive as with any car.

On a studless frame, two liftarms with 9 studs between them hold the studless mount, gearbox, servo and trays, all with their
pin holes in one line. [`examples/petrol-car-liftarm.io`](examples/petrol-car-liftarm.io) is such a car: front wheels that
swivel, steered by the servo, and half of its weight on each axle. `examples/petrol-car.io` is one with studs.

In a Realistic project it only starts with everything connected:

- fuel hose: tank to carburettor
- two spark plug leads: each spark plug to the ignition box
- sensor lead: the sensor by the flywheel to the ignition box
- power leads: battery to ignition switch to ignition box, and battery to start switch
- starter lead: starter motor to start switch
- the servo needs power too: ignition switch to servo to ignition box

## How exact it is

Sources: the [shop page](https://shop.toyanengine.com/products/brand-new-toyan-fs-l200gc-four-stroke-twin-cylinder-gasoline-engine)
and the [manual of its sister engine FS-L200AC](https://vortrixe.com/cdn/shop/files/Vortrixe_Toyan_FS-L200AC-OT.pdf).

From the maker's page and manual: 7 cc, 4,000 to 12,000 rpm, 728 g, 11.1 V for the starter. The torque (48 N cm) is worked out
from the stated power. Sizes were measured from pictures and a drawing, so the bolt spacing and the shaft are estimates:
don't make real parts from them. The mounts, adapter, clutch, gearboxes, servo, trays, tank, boxes and exhaust are
designs of our own.
