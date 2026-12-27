# BMO Magnetic Articulated Figure

A 3D printed, hand-painted figure of BMO from *Adventure Time*. The face plate and buttons are separate parts held on with 4 x 2 mm neodymium magnets, and the arms and legs move on printed hinges.

I built this to practice two things: designing parts around paint (every color is its own part, so no masking is needed) and getting tolerances right for press-fit magnets. The limbs ended up too thin for magnets, so I switched them to printed hinges.

## Bill of Materials

| Item | Qty | Source | Price (USD) |
|------|-----|--------|-------------|
| PLA filament (Bambu PLA Matte) | 1 spool, small amount used | [Bambu Lab](https://us.store.bambulab.com/products/pla-matte) | ~$20 |
| 4 x 2 mm N52 neodymium disc magnets (250 pack) | 1 pack | [Total Element](https://totalelement.com/products/4mm-x-2mm-neodymium-rare-earth-permanent-disc-magnets-n52-250-pack) | $24.99 |
| Acrylic paint set with brushes (24 colors) | 1 set | [Walmart](https://www.walmart.com/ip/seort/5051001000) | ~$21 |
| 3M Wetordry sandpaper, assorted grit | 1 pack | [Ace Hardware](https://www.acehardware.com/departments/paint-and-supplies/painting-tools-and-supplies/sandpaper/12502) | $7.59 |
| Loctite Super Glue Gel Control (optional, for loose magnets) | 1 | [Ace Hardware](https://www.acehardware.com/p/1024413) | $4.99 |
| **Total** | | | **~$79** |

Tool used: Bambu Lab A1 mini ([link](https://bambulab.com/en-us/a1-mini)). Most of the paint, magnets and sandpaper are left over after one build. The BOM is also in [`BOM.CSV`](BOM.CSV).

## 3D model

<img width="450" alt="BMO CAD model" src="https://cdn.hackclub.com/019dd19c-fef1-7b4b-9400-36fe88db9133/Screenshot%202026-04-27%20at%205.35.35%E2%80%AFPM.png" />

## Files

- `CAD/step/` - STEP file for every part
- `CAD/stl/` - print-ready STL for every part

## Printing

- PLA, 0.2 mm layer height, standard profile
- Supports only where the slicer asks for them
- Print at 100% scale, otherwise the magnet pockets and hinges won't fit

## Assembly

1. Print every part in `CAD/stl`.
2. Remove supports and sand anything that doesn't sit flush. I had to sand a few spots on mine.
3. Press a magnet into each pocket. If one is loose, add a small drop of super glue.
4. Before gluing, check polarity so each magnet on the body attracts its matching magnet on the face or button. Marking the outward side with a marker helps.
5. Paint each part its color and let it dry fully.
6. Attach the face plate and buttons, then fit the arms and legs on their hinges.

## Images

<img width="657" height="898" alt="BMO" src="https://github.com/user-attachments/assets/4afe45ee-5f8b-4911-b8bc-4130b66d44b1" />
<img width="627" height="822" alt="BMO" src="https://github.com/user-attachments/assets/37a1732c-a31c-4065-bfac-f79d1350587a" />
<img width="602" height="513" alt="BMO" src="https://github.com/user-attachments/assets/e02b23d8-70a6-43cd-8a2a-c8e23b80d5d6" />
<img width="643" height="658" alt="BMO" src="https://github.com/user-attachments/assets/fad7c0fc-3ba0-47cc-aa04-9481be5f80ea" />
<img width="415" height="520" alt="BMO" src="https://github.com/user-attachments/assets/8ed63931-20d3-4f46-b5fe-27950cf7a2a0" />
<img width="685" height="923" alt="BMO" src="https://github.com/user-attachments/assets/dcf33939-1a9b-40dd-bc98-078ba058796f" />
<img width="916" height="683" alt="BMO" src="https://github.com/user-attachments/assets/073cffd9-4f46-4515-873d-c539687e2b3d" />
<img width="686" height="932" alt="BMO" src="https://github.com/user-attachments/assets/2075bdb0-ac5a-4d49-b227-cb6a48346998" />
