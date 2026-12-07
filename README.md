# Tianwen-2 · mission reconstruction and visual display

## Descent rehearsal at Kamoʻoalewa, 2026-11-20

**Interactive 3D page: <https://exoplanet5.github.io/tianwen-2/>**

[![Interactive reconstruction of the Tianwen-2 descent rehearsal](docs/figures/page_preview.png)](https://exoplanet5.github.io/tianwen-2/)

A 3D shape model of asteroid 469219 Kamoʻoalewa (2016 HO3), its tumbling
state, and the probe's trajectory through the whole descent rehearsal,
reconstructed from the 548 camera frames in the rehearsal video CNSA released
on 2026-12-05.

This is version 2 (2026-12-06), rebuilt from the 2048 px release of the video;
version 1 used the 1080 px release.

The page is one self-contained file of about 25 MB, so the first load takes a
few seconds. It needs WebGL 2.

### Using the page

- **3D scene:** drag to rotate, Shift-drag or right-drag to pan, wheel to zoom,
  double-click or "Reset view" to restore. Buttons switch between the inertial
  and the asteroid-fixed frame and choose what the view centres on.
- **Legend:** click an entry to show or hide the probe path, the line of
  sight, the Sun direction, the angular momentum or the body axes. The ▾ button
  in its title row folds the list away.
- **Readout:** time and playback speed, range to the centre of mass, altitude,
  radial velocity, inertial speed, surface-relative speed, sub-probe latitude
  and longitude, solar phase angle, asteroid spin rate. The ▾ button folds
  everything below the time row away.
- **Right column:** the camera frame, and the shape model rendered from the
  reconstructed camera pose with the fitted Sun direction.
- **Bottom row:** the distance timeline with descent and ascent rates (click or
  drag to move in time), and a shape-and-rotation panel: the asteroid at one
  fixed instant in the inertial frame, with its dimensions, angular momentum
  and rotation periods. Drag in it to turn the view about the body centre,
  double-click to restore it.
- **Deep links:** `#t=13480&target=probe&dist=24&az=0.3&el=0.6&frame=body`
  (`t` is seconds after the first frame; `target` is `both`, `asteroid` or
  `probe`; `hide=los,axes,legend` hides overlays).

### Results

| Quantity | Value |
|---|---|
| Size along principal axes | 29.8 × 19.6 × 13.5 m |
| Volume, surface area | 2564 m³, 1299 m² |
| Equal-volume sphere diameter | 17.0 m |
| Rotation state | non-principal-axis, long-axis mode (tumbling) |
| Precession period (long axis about the angular momentum) | 27.83 min |
| Period of rotation about the long axis | 49.67 min |
| Long axis to angular momentum | 59°–67° |
| Inertia ratios from the tumbling fit, I₁ : I₂ : I₃ | 0.401 : 0.827 : 1 |
| Inertia ratios from the shape, uniform density | 0.400 : 0.826 : 1 |
| Camera field of view | 6.46° across the 2048 px frame (self-calibrated) |
| Closest approach | ≈ 3.6 m above the surface at about 12:43:23, 8.1 m from the centre of mass, body lat/lon ≈ +67°, −70° |

The two inertia estimates are independent and agree to better than 0.3%, so
the shape, the rotation fit and a homogeneous interior are mutually
consistent. The 27.8 min precession period is what ground-based lightcurves
saw as the ~28 min "rotation period".

### Timeline

Times are those printed on the frames; the overlay gives no time zone.

| Phase | Time | Distance to centre | What the probe does |
|---|---|---|---|
| Hover 300 m | 08:57–09:57 | 297–300 m | fixed in inertial space, phase angle 30° |
| Descent | 09:58–10:30 | 292 → 101 m | straight inertial line, 0.10 m/s |
| Hover 100 m | 10:31–11:49 | 96–101 m | fixed in inertial space, phase angle 36° |
| Descent | 11:49–12:10 | 96 → 35 m | 0.05 m/s |
| Hover 34 m | 12:10–12:39 | 34–35 m | 25–28 m above the surface |
| Final descent | 12:39–12:43 | 33 → 8 m | co-rotates with the surface, 0.09 m/s |
| Ascent | 12:43–12:58 | 8 → 264 m | 0.29 m/s |
| Hover 270 m | 12:58–13:01 | 270 m | phase angle 55° |

### Figures

**Shape model, six principal views**
![Shape model](docs/figures/fig1_shape_views.png)

**Camera frames (top) and the model rendered from the reconstructed pose (bottom)**
![Model versus camera frames](docs/figures/fig2_model_vs_frames.png)

**Distance from the asteroid through the rehearsal**
![Descent profile](docs/figures/fig3_descent_profile.png)

**Rotation state and camera attitude**
![Rotation](docs/figures/fig4_rotation.png)

**Sub-probe ground track in body-fixed coordinates**
![Ground track](docs/figures/fig5_ground_track.png)

**Probe trajectory in the inertial frame**
![Inertial trajectory](docs/figures/fig6_inertial_trajectory.png)

**Version 1 and version 2 of the shape under one grazing light, with the camera frame**
![Version 1 and version 2 relief](docs/figures/fig7_v1_v2_relief.png)

The grazing light exaggerates relief. The thin crease lines and stepped ledges
were tested as possible artefacts and are, for the most part, real: surfaces
built separately from the 300 m and the 100 m frames show the same lines, and
the crease in the bottom row is a crack visible in the frame.

### How it was done

1. The video is a slideshow of 548 camera frames. The telemetry printed on
   each frame (sequence number, focus gear, exposure, distance, time) was read
   by OCR and checked for consistency.
2. Structure from motion (COLMAP) treats the tumbling asteroid as a static
   scene with a moving camera; 527 of the 548 frames register.
3. Dense stereo between neighbouring views (1361 depth maps) is fused with
   silhouettes into a watertight mesh of 5.73 million facets on a 2.6 cm grid.
   The page shows a 445,000-facet version.
4. The distance printed on the frames turns out to be the distance to the
   centre of mass; it sets the metre scale.
5. The Sun direction in each frame comes from a photometric fit. Euler's
   torque-free equations are then fitted to the Sun's path in the body frame,
   which gives the tumbling state without assuming anything about the probe's
   attitude.
6. Each frame's camera position gives the sub-probe point and altitude; the
   rotation model carries it into an inertial frame.

### Limits

- Size scales inversely with the camera focal length, which is self-calibrated
  from perspective. A few percent is a plausible uncertainty. The longest chord
  (29.7 m) agrees with a 29.0 m outline measured from CNSA's July 2026 image.
- The 21 defocused frames nearest the surface (12:42:27–12:44:29) could not be
  registered. Their poses are a smooth interpolation, so the closest-approach
  altitude, time and location are good to roughly a metre and ten degrees. The
  altitude is that of the camera, not of the lowest part of the probe.
- The inertial frame is defined by the angular momentum and the Sun. The pole
  direction in ecliptic or ICRF coordinates is not determined.
- The probe in the page is a schematic model to scale (15 m span). Its
  orientation (boresight on the asteroid, arrays facing the Sun) is assumed.
- Mesh detail is about 5–10 cm where the 100 m or 34 m frames cover the
  surface and coarser elsewhere; 7% of the surface has no stereo depth. The
  albedo shading is relative, not calibrated reflectance.
- Version 2 starts from version 1 (camera poses and a smoothed surface as
  starting values), so it is a refinement, not an independent reconstruction.

### In this repository

```
docs/index.html      the interactive page (served by GitHub Pages)
docs/figures/        the seven figures and the page preview
```

The analysis scripts, the mesh files and the intermediate data are not part of
this repository.

### Sources and credits

- Camera frames: CNSA, from the descent-rehearsal video released on
  2026-12-05. They remain CNSA's; the MIT license here covers the page, the
  figures and the text.
- CNSA announcement of the 2026-12-05 sampling, as carried by
  [The Paper](https://www.thepaper.cn/newsDetail_forward_34633875),
  [Jiemian](https://www.jiemian.com/article/15412685.html) and
  [IT之家](https://www.ithome.com/1/037/487.htm).
- Ground-based rotation periods near 28 min:
  [arXiv 2606.25512](https://arxiv.org/pdf/2606.25512).
- Illustration: Mickey.
