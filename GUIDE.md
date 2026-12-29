# How to connect the engine

**In a hurry?** You don't need any cables for a normal drive. They only matter when *Realistic* is ticked in *Play*. Or start
from the [example car](examples/petrol-car-liftarm.io): everything in it is already connected.

- [1. Put the parts together](#1-put-the-parts-together)
- [2. Lay a cable](#2-lay-a-cable)
- [3. The nine cables, one by one](#3-the-nine-cables-one-by-one)
- [4. Start it](#4-start-it)
- [5. The V8](#5-the-v8)

## 1. Put the parts together

Build it in the order of the numbers. Everything snaps on.

![The parts pulled apart, numbered from 1 to 7](guide/parts-apart.png)

This is how it looks when it is done:

![Engine, clutch and gearbox on two liftarms](guide/parts-together.png)

The parts are in the palette *Mini petrol engines*. Building with studs? Take the mount and the gearbox with studs instead.

## 2. Lay a cable

1. In *Build*, press **Flexible**.
2. Choose the cable in the list at the top left.
3. Click the mark where it starts, then the mark where it ends.

![The Flexible button, the list of cables and the marks](guide/flexible.png)

You can't mix them up: a cable only fits its own sockets.

## 3. The nine cables, one by one

All of them together. Below, each one has its own picture.

![All nine cables with their numbers](guide/cables-all.png)

### Fuel

**Cable 1: Fuel hose.** From the nipple on the **tank** to the nipple on the **carburettor**.

![Cable 1](guide/cable-1.png)

### Spark

**Cable 2: Spark plug lead.** From the top of **spark plug 1** to an outlet of the **ignition box**.

![Cable 2](guide/cable-2.png)

**Cable 3: Spark plug lead.** From the top of **spark plug 2** to the other outlet of the **ignition box**.

![Cable 3](guide/cable-3.png)

**Cable 4: Ignition sensor lead.** From the **sensor** by the flywheel to the small white socket of the **ignition box**.

![Cable 4](guide/cable-4.png)

### Power

**Cable 5: Power lead (T plugs).** From the **battery** to the **ignition switch** (green).

![Cable 5](guide/cable-5.png)

**Cable 6: Power lead (T plugs).** From the other side of the **ignition switch** to the **servo**.

![Cable 6](guide/cable-6.png)

**Cable 7: Power lead (T plugs).** From the other socket of the **servo** to the red socket of the **ignition box**.

![Cable 7](guide/cable-7.png)

No servo in your car? Then leave out cable 7, and lay cable 6 from the ignition switch straight to the red socket of the
ignition box.

### Starter

**Cable 8: Power lead (T plugs).** From the other socket of the **battery** to the **start switch** (red).

![Cable 8](guide/cable-8.png)

**Cable 9: Starter lead.** From the end of the **starter motor** to the other side of the **start switch**.

![Cable 9](guide/cable-9.png)

## 4. Start it

1. Choose **Play** at the top left (press *Build*, then *Play*).
2. Press **E**, or press in the left stick of a controller.
3. Wait a second until it runs, then drive with **W A S D**.

**It doesn't start?** With *Realistic* ticked, *Play* tells you what is missing:

| It says | Look at |
|---|---|
| The carburettor gets no fuel | Cable 1 |
| A spark plug is missing or gets no spark | Both spark plugs, cables 2 and 3, and the power: cables 5, 6 and 7 |
| The ignition box does not know when to fire | Cable 4 |
| The starter motor has no power | Cables 8 and 9 |

## 5. The V8

![A car with the V8, everything connected](guide/v8-car.png)

It uses the same clutch, gearbox, tank, battery, ignition box and switches. It needs its own mount and a **radiator**. The
[example car](examples/v8-car-liftarm.io) has everything connected.

| Cable or hose | From | To |
|---|---|---|
| Fuel hose | Fuel tank | Brass nipple of the carburettor, below the air filter |
| Spark plug lead (only one) | The middle of the orange distributor cap | Ignition box |
| Water hose, twice | A nipple on the radiator | The front nipple on each side of the engine |
| Power leads | The same as cables 5, 6, 7 and 8 above | |
| Starter lead | The two pins on top of the starter motor, behind the carburettor | Start switch |

There is no sensor lead: the V8's distributor does that job.
