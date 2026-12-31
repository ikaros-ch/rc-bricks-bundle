# RC Bricks Bundle

26 parts and 6 kinds of cable and hose for building petrol RC cars in [BrickCraft](https://github.com/ikaros-ch/brickcraft):
two TOYAN four-stroke petrol engines, the two-cylinder FS-L200GC of 7 cc and the V8 FS-V800G of 28 cc, with everything to
run them in a car of bricks or liftarms.

**[Download rc-bricks.brick](https://github.com/ikaros-ch/rc-bricks-bundle/releases/latest/download/rc-bricks.brick)**, then
double-click it or drop it on BrickCraft's window. It needs **BrickCraft 7.10.0** or later: older versions can't run a petrol
engine and don't install it. From BrickCraft 7.13.0 the disc brakes work, the V8 sounds like one, and the clutch suits both
engines. The parts are in the palette *Mini petrol engines*, the cables in the *Flexible* tool.

Fan-made. Not made or endorsed by TOYAN or the LEGO Group. All parts were drawn for BrickCraft; no files of the maker are in it.

**New here? [How to connect the engine](GUIDE.md): a guide with a picture for every cable.**

## What is in it

| Part | What it is for |
|---|---|
| TOYAN FS-L200GC engine | Its flywheel, belts, belt wheels, fan, starter pulley and throttle arm move. The cover takes the colour you choose: red, black, blue and silver are the real ones |
| TOYAN FS-V800G V8 | Water-cooled. Its flywheel, belts, five belt wheels, starter gears, distributor and throttle arm move. The eight spark plugs and their leads are already on it |
| Engine mount for the V8, 9 x 13, two high | A studless frame for liftarms with 66 pin holes: to the side, upright and at the ends |
| Gearbox, 9 x 3 studless | As wide as the engine mounts and in line with their holes: one straight liftarm holds both |
| Radiator, 7 x 5 | The V8's cooling water, with pin holes on three sides |
| Engine mount, 8 x 9 studs | Studs on top, tubes below, seven Technic holes in each side |
| Engine mount, 9 x 9 studless | For liftarms: pin holes to the side at the height of the drive axle, and upright ones between them |
| Shaft adapter | From the engine's shaft straight to a Technic axle, slowed to 2,480 rpm at most |
| Centrifugal clutch | For both engines. Grips from 5,000 rpm and holds fast from 7,500 on the FS-L200GC; 3,600 and 5,400 on the V8 |
| Gearbox | Forward, neutral, reverse (12 : 1) and a brake; a Technic axle goes through it |
| Gearbox, studless, 3 x 3 | The same one, as small as its gears allow, with 18 pin holes on four sides |
| Steering servo RC 12 V | 5 x 5 studless with 20 pin holes on five sides; a Technic axle goes into its shaft. Two power sockets, so that a lead can go on from it |
| Brake disc and brake caliper | The disc goes on the wheel's axle in place of its bushes, the caliper on the liftarm beside it with two pins. The brake then slows that axle |
| Steering hub with caliper | The same for a front wheel |
| Rack 9 x 4 | Two storeys for a studless frame: the battery below, the ignition box and both switches above. Half as long as the trays |
| Trays 9 x 3, 9 x 5 and 9 x 7 | Liftarm sides and studs on top, on a studless frame. The fuel tank fits on the smallest |
| Fuel tank, spark plug, ignition box, ignition switch, start switch, 11.1 V battery | What it needs to run |
| Exhaust with muffler, air filter | |
| Fuel hose, water hose, spark plug lead, power lead, starter lead, sensor lead | In the Flexible tool |

## A car with it

1. Put the mount on the frame and the engine on the mount.
2. Put the clutch on the engine's shaft and the gearbox behind it, with an axle through it that turns the wheels.
3. In Play, press **E** (or press in the left stick) to start the engine. Then drive as with any car.

On a studless frame, two liftarms with 9 studs between them hold the studless mounts, the rack and the trays, all with their
pin holes in one line. The 9 x 3 gearbox pins straight onto them too. The 3 x 3 gearbox and the servo are narrower: beams between them and the frame fill the rest. [`examples/petrol-car-liftarm.io`](examples/petrol-car-liftarm.io) is such a car: front wheels that
swivel, steered by the servo, disc brakes on all four, and half of its weight on each axle.
[`examples/v8-car-liftarm.io`](examples/v8-car-liftarm.io) is the same with the V8. `examples/petrol-car.io` is one with studs.

In a Realistic project it only starts with everything connected: [the guide](GUIDE.md) shows each cable in a picture.

## How exact it is

Sources: the [shop page](https://shop.toyanengine.com/products/brand-new-toyan-fs-l200gc-four-stroke-twin-cylinder-gasoline-engine)
and the [manual of its sister engine FS-L200AC](https://vortrixe.com/cdn/shop/files/Vortrixe_Toyan_FS-L200AC-OT.pdf).

From the maker's page and manual: 7 cc, 4,000 to 12,000 rpm, 728 g, 11.1 V for the starter. The torque (48 N cm) is worked out
from the stated power. Sizes were measured from pictures and a drawing, so the bolt spacing and the shaft are estimates:
don't make real parts from them. For the V8, from [its page](https://www.toyanengine.com/toyan-four-stroke-eight-cylinder-tappet-water-cooled-gasoline-engine-p00123p1.html):
28 cc, 1,950 to 8,650 rpm, 4.8 kg, 177 x 173 x 154 mm. The page leaves the shaft's thickness empty; here it is the same as
the small engine's, so that the same clutch fits. The mounts, adapter, clutch, gearboxes, brakes, radiator, servo, trays, tank, boxes and exhaust are
designs of our own.
