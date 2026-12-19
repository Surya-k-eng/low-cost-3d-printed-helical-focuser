# low-cost-3d-printed-helical-focuser

**A low-cost 3D-printed helical focuser for finite-conjugate microscopy with RMS mount integration.**
Interactive 3D viewer + STL models + design data for a field-deployable plankton / marine-microbe imaging platform
(Planktoscopy project; Smart India Hackathon 2025 national finalist; feedback from scientists at CMLRE, Ministry of Earth Sciences, Government of India).

![Isometric view: the thread turns and the objective moves away from the fixed specimen](images/isometric_focus_travel.gif)

*Isometric render of the model. The thread turns 2 turns (11 mm) down and back; the slide / flow cell stays fixed, so the objective-to-specimen gap changes. Source: `models/`.*

**Live viewer:** `https://Surya-k-eng.github.io/low-cost-3d-printed-helical-focuser/` (the same file as [`index.html`](index.html); rotate, zoom, cut a cross-section, toggle parts, turn the thread).

---

## Why this design: fixed camera, objective on the thread, locked focus

The camera and the specimen slide are fixed. The RMS objective rides on the helical thread. Turning the thread therefore changes two distances at once:

- **Objective to specimen.** This is the focus adjustment (modelled working distance 0.6 mm, depth of field ≈ 1.3 µm, see [section 3](#3-optical-specification-from-the-paper-table-i)).
- **Objective to camera.** This is the **tube length**: the distance from the objective shoulder to the image plane (the sensor). A finite-conjugate objective such as this 45× / 0.65 NA, 160 / 0.17 lens is designed for a tube length of 160 mm.

In a commercial microscope a rigid body tube holds the tube length and focusing moves the stage or the whole tube. A home-built tube can't hold that distance precisely and tends to be uncalibrated. This focuser is therefore used as a **one-time adjustment**: turn the thread to find best focus, then **lock the adjuster with glue** (743 Flex Instant Glue at the nut-base interface; no axial drift detected after locking under manual handling, see [section 4](#4-fabrication-paper-table-ii-and-section-iii)). Once locked, the optical path stays fixed, which suits a field-deployable instrument, and the whole fix costs only printed parts and a drop of glue.

Because the camera is fixed, the tube length changes by the same amount as the focusing travel. Measured tube-length shift over the working focus range: _to be added_.

Model-versus-paper points to verify are listed in [`docs/DESIGN_NOTES.md`](docs/DESIGN_NOTES.md).

---

## 1. Component index

All coordinates are millimetres in the viewer's assembly frame: **z is up and along the thread axis; the optical axis is x = 0, y = 3**. Sizes are measured from the meshes.
STL files in `models/` are exported **in the assembled pose at 0 turns**, so they drop into one scene together.

| # | Component | File | Role | Size X × Y × Z (mm) | Key dimensions (mm) | Triangles | Viewer colour |
|---|-----------|------|------|---------------------|---------------------|-----------|---------------|
| 01 | Base | [`models/01_base.stl`](models/01_base.stl) | Holds the threaded nut / guide discs; carries the back plate | 100.0 × 62.0 × 119.0 | z −88 … +31 · bore axis x 0.04, y 2.99 · top boss inner R ≈ 13.6 · two internal guide discs at z ≈ −75 and −5 (hole R ≈ 11) · back plate x −49 … 51, y 30 … 34, z −87 … 13 | 83,790 | `#a3aab8` |
| 02 | Base extension | [`models/02_base_extension.stl`](models/02_base_extension.stl) | Vertical plate behind the base; flanking tabs grip the base sides | 150.0 × 5.0 × 217.35 | Plate 150 × 5 × 180 (x −74.3 … 75.7, y 30.38 … 35.38, z −18.34 … 161.66) · 2 tabs 25 × 5 × 40 (z −55.69 … −15.69; x −74.3 … −49 and 50.6 … 75.7) | 36 | `#8bc096` |
| 03 | Helical thread (focuser tube) | [`models/03_helical_thread.stl`](models/03_helical_thread.stl) | Turns to translate the objective along the axis | Ø52.0 × Ø52.0 × 80.0 | Length 80 (z 7.5 … 87.5 at 0 turns) · flange Ø52 × 3 (underside z 78.5, top 81.5) · shaft OD ≈ 29.9 (core Ø ≈ 26.7) · head bore Ø ≈ 20.1 · **pitch 5.5 mm / turn** | 90,192 | `#e8a947` |
| 04 | Slide / flow-cell holder | [`models/04_slide_flow_cell_holder.stl`](models/04_slide_flow_cell_holder.stl) | Holds the specimen (flow cell) plane; selects viewing vs flow-cell position | 85.0 × 37.7 × 50.0 | Circular opening Ø ≈ 29 on the optical axis · glass window ≈ 28 × 28 at **z = 132.5** · mounted over the extension, in front of it (y −15.5 … 22.2) | 37,400 | `#5bbcd6` |
| 05 | RMS objective (generated model) | [`models/05_rms_objective_model.stl`](models/05_rms_objective_model.stl) | 45× / 0.65 NA, 160 / 0.17 finite-conjugate objective, screwed into the thread head | Ø26.0 × Ø26.0 × 50.4 | Spigot Ø19.8 (z 81.5 … 87.5) · shoulder Ø26 at z 87.5 · barrel Ø23.2 · nose Ø10.8 · front lens at z 131.9 · **parfocal 45 mm** (shoulder to specimen) · working distance modelled 0.6 | 3,264 | `#7b8294` |

> Component 05 is a *simplified model* generated for the viewer (a solid of revolution), not a scan of a specific objective. Replace it with your lens's real dimensions if you need exactness.

## 2. Assembly and travel values

| Parameter | Value | Source |
|---|---|---|
| Thread pitch | 5.5 mm per turn (1 / 100 turn = 3.6° = 55 µm) | Viewer constant / paper |
| Thread-bottom start position (0 turns) | z = 7.5 (thread seated 87.5 mm up from its CAD origin) | Viewer constant |
| Base top (disc rests here) | z = 31 | Measured |
| Thread disc underside at 0 turns | z = 78.5 | Measured (local 166, seat −87.5) |
| Downward travel until disc meets base top | 47.5 mm = 8.63 turns | Computed |
| Viewer slider range | −8.63 … +3 turns (−47.5 … +16.5 mm) | Viewer |
| RMS parfocal distance | 45 mm | RMS standard |
| Specimen (glass) plane | z = 132.5 = 87.5 + 45 | Computed |
| Modelled working distance | 0.6 mm (front lens z 131.9) | Model assumption |
| Objective-to-specimen gap | 0.6 mm + downward travel | Computed |
| Focuser travel quoted in the paper | 72 mm (Hadley M56 × 5.5 focuser) | Paper |

Notes: with the slide held fixed, the objective reaches the specimen plane after about +0.11 turns (0.6 mm) of upward travel, so the viewer's +3 turn limit only makes sense with **Slide follows the screw** ticked.
See [`docs/DESIGN_NOTES.md`](docs/DESIGN_NOTES.md) for model-versus-paper points to verify.

## 3. Optical specification (from the paper, Table I)

| Parameter | Value |
|---|---|
| Objective magnification | 45× |
| Numerical aperture (NA) | 0.65 |
| Tube length | 160 mm (finite conjugate) |
| Coverslip correction | 0.17 mm |
| Theoretical resolution (Abbe), λ = 535 nm | ≈ 412 nm, d = λ / (2·NA) |
| Depth of field (air, n = 1.0) | ≈ 1.3 µm, DOF = λ·n / NA² |
| Thread standard | RMS, 0.7965″ × 1/36″ (20.32 mm) |
| Focuser thread | M56 × 5.5, 72 mm travel |

## 4. Fabrication (paper, Table II and Section III)

| Parameter | Value |
|---|---|
| Material | Black PLA (minimises internal scatter) |
| Nozzle / layer height | 0.4 mm / 0.2 mm |
| Infill / supports | 30 % / none |
| Thread tolerance variants | 0.25, 0.37, 0.50 mm per side |
| Optimal variant | 0.37 mm per side |
| Objective rotation during focus | none observed (slot-and-rib anti-rotation) |
| Focus locking | 743 Flex Instant Glue (Metlok), applied at the nut-base interface |
| Post-lock axial drift | not detected under manual handling |

## 5. Imaging hardware: Raspberry Pi 5 + camera

<!-- To add a photo later, save it as images/pi5_camera.jpg and uncomment the next line:
![Raspberry Pi 5 and camera](images/pi5_camera.jpg)
-->

| Item | Value |
|---|---|
| Computer | Raspberry Pi 5 |
| Camera model | picam HQ Camera |
| Camera connector on the Pi 5 | two connectors labelled CAM/DISP0 and CAM/DISP1; use either |
| Cable | Pi 5 uses the mini 22-pin connector, so a Standard–Mini camera cable is needed |
| Software | rpicam-apps / Picamera2 |

Official documentation: <https://www.raspberrypi.com/documentation/accessories/camera.html>

## 6. Figures from the paper

| Fig. | Image |
|---|---|
| 1 (a) Focuser base / tube (CAD) | <img src="images/paper/fig1a_focuser_base_tube_cad.png" alt="Fig. 1a Focuser base / tube (CAD)" width="220"> |
| 1 (b) Threaded focuser part (CAD) | <img src="images/paper/fig1b_threaded_focuser_part_cad.png" alt="Fig. 1b Threaded focuser part (CAD)" width="220"> |
| 1 (c) Slider / flow-cell holder (CAD) | <img src="images/paper/fig1c_slider_flow_cell_holder_cad.png" alt="Fig. 1c Slider / flow-cell holder (CAD)" width="220"> |
| 2 (a) Full assembly, printed | <img src="images/paper/fig2a_full_assembly_printed.png" alt="Fig. 2a Full assembly, printed" width="220"> |
| 2 (b) Slider / flow-cell holder, printed | <img src="images/paper/fig2b_slider_flow_cell_holder_printed.png" alt="Fig. 2b Slider / flow-cell holder, printed" width="220"> |

## 7. Repository layout

```
low-cost-3d-printed-helical-focuser/
├── index.html            interactive 3D viewer (GitHub Pages entry point)
├── README.md
├── LICENSE
├── .nojekyll
├── models/               five STL files, assembled pose at 0 turns
├── images/               isometric GIF + preview, paper figures
└── docs/DESIGN_NOTES.md  model-versus-paper checks
```

## 8. Using the viewer

Drag to rotate, scroll to zoom. **Turns** slider: the thread turns and moves 5.5 mm per turn. **Slide follows the screw** moves the slide with the thread; untick it to see the objective approach a fixed specimen. Tick **Enable cross-section** for a cut through the base hole, thread bore, objective and slide window.

## 9. Credits and licence

Adapted from the **Hadley** open-source telescope focuser by Maff (Printables model 224383) and the **non-rotating helical focuser remix** by ballanux (Printables model 265768), both CC BY-SA 4.0.
This repository is licensed **CC BY-SA 4.0** (share-alike), see [`LICENSE`](LICENSE).

Authors: _to be added_.
