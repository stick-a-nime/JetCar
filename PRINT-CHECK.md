# Printability check (DFAM) for the jet roadster

Printer: a small printer with a bed of 180 × 180 × 180 mm, 0.4 mm nozzle.
Every figure below was measured on the CAD model or on the plate files. **Nothing has been printed yet.**

**Result:** after the fixes below, every part fits the bed and every wall is at least 0.8 mm (two nozzle lines). One exception is on purpose: the seam spacer, a 0.6 mm flat sheet printed as five layers. Three parts still need supports.

## Results per part

| Part | Qty | Material | Size on the bed (mm) | Thinnest wall (mm) | Bed contact (mm²) | Supports |
|---|---|---|---|---|---|---|
| Body shell | 1 | PLA | 165 × 79 × 35.6 | 0.90 | 1955 | Yes, 652 mm² underneath |
| Chassis | 1 | PLA | 148 × 45 × 23 | 0.90 | about 6175 | No |
| Cockpit | 1 | PLA | 46 × 37 × 21.4 | 0.87 | 1251 | Yes, only 28 mm² |
| Engine frame | 1 | PLA | 59 × 46 × 13.5 | 1.08 | 225 | Yes, 503 mm² underneath |
| Handle half | 2 | PLA | 105 × 47 × 12.7 | 1.30 | about 2340 | No, bridges up to 10 mm |
| Hex rod | 1 | PLA | 58 × 8 × 7 | 7.0 | 239 | No |
| Thumb wheel | 1 | PLA | 40 × 40 × 8 | 2.42 | 870 | No |
| Flip gear | 1 | PLA | 17.5 × 17.5 × 17.8 | 1.28 | 49 | No |
| Middle gear | 1 | PLA | 27 × 27 × 11 | 1.07 | 382 | No |
| Axle gear | 1 | PLA | 25.4 × 25.3 × 5.5 | 1.35 | 349 | No |
| Motor pinion | 1 | PLA | 9.8 × 9.4 × 5 | 1.07 | 44 | No |
| Wheel rim | 4 | PLA | 24 × 24 × 15 | 1.40 | 238 | No |
| Jet pod | 4 | PLA | 14.2 × 13 × 22 | 0.85 | 29 | No, use a brim |
| Jet pin | 4 | PLA | 8.5 × 8.5 × 9 | 1.40 | 57 | No, use a brim |
| Windscreen | 1 | PETG | 41 × 18 × 1.5 | 1.50 | 650 | No |
| Seam spacer | 1 | PETG | 76 × 21 × 0.6 | 0.60 | 1546 | No |
| Lamp | 10 | PETG | 4.6 × 4.6 × 5.2 | 1.20 | 12 | No, use a brim |
| Tire | 4 | TPU | 32 × 32 × 10 | 4.0 | 264 | No |

## What failed, and what changed

| Problem found | Fix |
|---|---|
| Half of each handle's seam sat 0.25 mm above the bed, so it would have printed in the air | Both halves are now flat. A thin new seam spacer makes the gap that the flip brake needs. The handle went from 306 mm² of supported area to none |
| Cockpit wall only 0.2 mm thick beside the dashboard | Reshaped: now 0.87 mm |
| Chassis wall only 0.5 mm beside the gear slot, then 0.65 mm at the lock-screw hole | Now 0.90 mm |
| Cockpit rim overhung its tub by 3.7 mm | Added a 45° flare and a matching seat in the body: supported area fell from 172 to 28 mm² |
| Gear teeth had 0.115 mm of clearance, which a printer's usual error could close | Drive gears now have 0.19 mm |
| Hex rod had only 0.05 mm of clearance per side in the flip gear, and 0.1 mm in the car | Now 0.15 mm in the gear, where it's glued, and 0.2 mm in the car |
| Jet pins and lamp pegs were near-zero fits that could jam or crack | Holes opened by 0.15 to 0.2 mm, and each pin has a slit so it can squeeze. They're now glued |
| Windscreen slot had 0.1 mm of clearance per side | Now 0.15 mm |
| Layer heights were mixed on the same plate | One height per plate: 0.16 mm for PLA, 0.12 mm for PETG, 0.2 mm for TPU |

## Orientation and strength

- The hex rod lies flat, so its layers run along its length. That is the strong direction for lifting the car.
- The rod test is an estimated pass at a 10 N load: safety factor 5.8, against a target of 3. The whole model, handle included, weighs about 2.4 N in the simulation.
- At the 45 N load that was set in the page, the same rod **fails** the target: safety factor 1.28. Don't shake or swing the car hard by its handle.

## Plates

| File | What's on it |
|---|---|
| car-plate-1-pla.3mf | Body, one handle half, engine frame, 3 rims, 3 jet pods, 1 jet pin |
| car-plate-2-pla.3mf | Other handle half, chassis, cockpit, gears, thumb wheel, hex rod, 1 rim, 1 jet pod, 3 jet pins |
| car-plate-3-petg.3mf | Windscreen, seam spacer, 10 lamps |
| car-plate-4-tpu.3mf | 4 tires |

Parts are 6 mm apart and at least 5 mm from the bed's edge. Filament: about 165 g of PLA, 4 g of PETG and 14 g of TPU, plus supports.

## Set these in the slicer

1. Choose your printer, a 0.4 mm nozzle, and the filament for that plate.
2. Turn on a 5 mm outer brim for the jet pods, jet pins, lamps, flip gear and pinion. The files don't set one. On plate 1 the body is about 5 mm from the bed's edge, so leave the brim off the body.
3. Check that supports are on for the body, engine frame and cockpit only.
4. Each plate prints in one color. For white, gray and teal parts, print by color, or assign colors in the slicer if you have a multicolor unit.

## Not verified

- No plate has been sliced, so print times, support shapes and preview warnings are unknown.
- No fit has been tried. Print a rim, the pinion, a jet pin and a jet pod first.
- The rims and the pinion are tight press fits (0.05 mm), so they're the likeliest to need a size change.
- Motor size and shaft length vary by maker. Measure yours before printing the chassis.
- The flip brake's grip, warping, drops, heat and long-term wear are untested.
- Have someone qualified check the design before it's used.
