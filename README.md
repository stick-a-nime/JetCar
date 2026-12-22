# Flipping jet roadster

A small white electric roadster for a 3D printer. It drives on a 3 V motor, its four show jets tilt, and a hand-held handle with a thumb wheel flips it in the air.

**Status: a computer design. It has not been test printed yet.** Print the small test parts first (step 1), and have someone qualified check the design before you use it.

The jets are for show only: they make no thrust. Your hand does the lifting.

## Files

| Folder | What's inside |
|---|---|
| `plates/` | Four ready-arranged print plates (3MF) for a 180 × 180 mm bed |
| `stlfiles/` | Each part on its own, already turned the right way up. `x4` in a name means print four |
| `PRINT-CHECK.md` | Printability check: wall thickness, supports, clearances, and what is still untested |

## Print settings

| Plate | Material | Layer height |
|---|---|---|
| 1 and 2 | PLA | 0.16 mm |
| 3 | PETG | 0.12 mm |
| 4 | TPU | 0.20 mm |

- 0.4 mm nozzle. About 165 g of PLA, 4 g of PETG and 14 g of TPU, plus supports.
- Supports for the body, engine frame and cockpit only.
- 5 mm brim for the jet pods, jet pins, lamps, flip gear and motor pinion. The files don't set one. Leave it off the body on plate 1.

## Shopping list

| Item | Qty | Notes |
|---|---|---|
| 3 V DC motor, "130" size | 1 | Can about 25 × 20 mm, 2 mm shaft about 8 mm long. Measure yours before printing |
| Battery box for 2 AAA cells | 1 | Open type, about 52 × 25 × 12.5 mm, with leads |
| AAA cells | 2 | 1.5 V alkaline or 1.2 V rechargeable. **Never 3.7 V lithium cells** |
| Mini slide switch | 1 | Body about 8.5 × 4.3 mm, 3 pins, 1 A or more |
| Resettable fuse (PTC), 0.4 A hold | 1 | 6 V or more. Trips at about 0.8 A. Meant to trip if the wheels jam, but it takes some seconds, so switch off if they stick |
| 3 mm steel rod | 200 mm | |
| M3 × 16 mm pan head screw | 3 | Handle |
| M3 × 10 mm countersunk screw | 2 | Chassis to body |
| M3 × 4 mm pan head screw | 1 | Locks the handle rod |
| Wire, 26 to 28 AWG | 20 cm each | Red and black |
| Heat-shrink tube, solder, super glue, plastic-safe grease | a little | |

Tools: hacksaw, metal file, soldering iron, wire cutters, Phillips screwdriver, 3 mm drill bit turned by hand.

## Build steps

1. **Test the fit.** Measure your motor. Print one rim, the pinion, one jet pin and one jet pod. The rim should press firmly onto the rod, and the pinion onto the motor shaft.
2. **Cut the rods.** Wear eye protection. Cut two pieces 74 mm long and two 18 mm long. File the ends smooth.
3. **Tires and first wheels.** Stretch the tires over the rims. Press one wheel onto each 74 mm axle.
4. **Motor.** Press the pinion onto the shaft. Solder about 12 cm of wire to each tab, fold the tabs flat, and set the motor in the chassis with the pinion toward the car's right side.
5. **Middle gear.** Lower it in until the teeth mesh, then slide an 18 mm pin through.
6. **Axles.** Hold the axle gear in its slot, small side toward the right wheel, and push the rear axle through it. Slide in the front axle.
7. **Last wheels.** Press them on. Both axles must spin freely. Put a tiny dab of grease on the gear teeth.
8. **Battery box and wiring.** Leave the cells out. Glue the switch into the slot at the back of the floor. Wire it: battery red → fuse → middle pin of the switch; outer pin of the switch → motor; other motor wire → battery black. Cover every joint, and glue the wires down away from the gears.
9. **First test.** Put in the cells, lift the car, and switch it on. If the wheels turn backwards, swap the two motor wires. Never hold the wheels still: the motor gets hot.
10. **Lamps.** Six clear ones in the nose, four red ones in the tail, with a tiny drop of glue each.
11. **Jets.** Put a small drop of glue in each jet's hole, not on the car. Push the pin through from inside the body. The jet should swing stiffly.
12. **Cockpit.** Slide in the windscreen, then glue the cockpit under its rim. Glue the engine frame on behind it.
13. **Close the car.** Lower the chassis into the upside-down body, check that no wire is pinched, and drive in the two M3 × 10 screws. Take them out again to change the cells.
14. **Handle gears.** Slide the other 18 mm pin through the thumb wheel. Mesh the flip gear with it and lower both into the rear handle half. Push the hex rod into the flip gear with glue **inside the gear only**.
15. **Close the handle.** Lay the thin seam spacer on the grip, add the front half, and use the three M3 × 16 screws. The one beside the gears sets the flip brake: tighten it a little at a time until the car stays at any angle, but your thumb can still roll the wheel. Keep grease off this part.
16. **Fit the handle.** Push the hex rod into the car's right side. Turn the M3 × 4 screw in from below until it just touches the rod.

## Safety

- Small parts and open gears: keep it away from young children.
- Don't shake or swing the car hard by its handle. The rod's strength was only estimated on a computer, for a gentle lift.
- Take the cells out when you store it.
