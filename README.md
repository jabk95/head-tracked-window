# Head-tracked hologram (web)

A browser version of a glasses-free "hologram stage" for a folded iPhone Duo: the upright half and the flat half are each drawn for where your eye is, so an object appears to stand on the phone in the corner between the two screens.

Open it at https://jabk95.github.io/head-tracked-window/ (Safari, https). For the best fit, use Share → Add to Home Screen and open it from there: full screen lets it place the fold exactly.

## How it works

- three.js renders each half of the screen with its own off-axis (Kooima) projection.
- MediaPipe Face Landmarker finds your eyes through the front camera.
- The stage geometry, eye maths, tracking pipeline and floor look are ported from
  [Ghostlight](https://github.com/nyllon-software/ghostlight) by Nyllon LLC (MIT License):
  the Duo's physical panel size, the live fold angle, the seated auto-center that tracks only
  your movement from a resting viewpoint, one-euro plus spring smoothing, viewpoint limits,
  the safe sculpture envelope, and the dotted deep-room floor with pedestal ring.
  Ghostlight is a native Swift/Metal app; this is an independent JavaScript port of its approach.
