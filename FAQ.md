# Wpt and WLab: questions and worked answers

Short answers to the questions most often asked about Wpt (Waypoint) and WLab (Waypoint Lab), with numbers you can
check. The full explanation is the guide, [*Wpt and WLab: Color Without the Fine Print*](WLab-Color-Without-the-Fine-Print.md)
(also as [PDF](WLab-Color-Without-the-Fine-Print.pdf)); every equation and constant is in its Technical annex.

## What are Wpt and WLab?

Coordinates for the color of a **material** (a paint, an ink, a fabric) rather than for how it measures under one
light for one observer. An *observing condition* is an observer (three sensitivity curves: a standard observer's
color-matching functions, a person's cone fundamentals, or a camera's sensors) under a light.

- **Wpt** turns a condition's three responses (XYZ, cone responses or camera RGB) into W, p and t with one 3 × 3
  matrix, the condition's *Wpt normalization*. W is linear lightness (white 100), p runs green to red, t blue to
  yellow. The matrix is built so that the same materials land in nearly the same place whatever the light and the
  observer. Wpt is linear: no curves.
- **WLab** reshapes Wpt so that a straight-line distance, ΔE<sub>WLab</sub>, works as a color difference of about the
  size of familiar ΔE values. Its coordinates are L<sub>w</sub>, a<sub>w</sub>, b<sub>w</sub>, read like L\*, a\*, b\*.
  WLab keeps Wpt's hue angle.
- **A MAT** (material adjustment transform) carries color values from one condition to another through Wpt: the
  source's normalization in, the destination's run backwards out.

## How do I get WLab from XYZ?

1. Compute XYZ (or any three responses) with white's Y = 100.
2. Multiply by the condition's Wpt normalization: (W, p, t) = A · (X, Y, Z).
3. Convert Wpt to WLab (annex A.5: a cube root on W, as CIELAB does for L\*, and a hue-dependent logarithm on chroma).

**Worked example.** Munsell 5PB 5/6 (one of the 40 base samples; its reflectance is in the companion package,
`toolbox/wpt_base_munsell40.csv`), CIE 1931 (2°) observer under D65, 380 to 780 nm every 5 nm:

| Step | Color values |
| --- | --- |
| XYZ | (18.9333, 19.8096, 37.8300) |
| Wpt | (19.77, 2.45, −27.13) |
| WLab | (51.57, 2.06, −22.79) |
| CIELAB, for comparison | (51.62, 0.54, −24.01) |

The Wpt normalization of CIE 1931 under D65 (rows W, p, t; to six decimals):

```
 0.029644   0.974870  -0.002796
 4.785328  -4.678583   0.119825
 0.606181   1.244432  -1.672083
```

Under D65 its white is X, Y, Z = (95.0430, 100, 108.8801), and the matrix takes it to (100, 0, 0). For any other
observer or light the matrix is built in four steps from the responses of a perfect white and of 40 Munsell colors
(annex A.3); the implementations below build it for you.

```ts
// TypeScript, wlab (github.com/waypointcolor/wlab, src/index.ts)
import { apply, wptNormalization, wptToWlab } from 'wlab';
const d65 = wptNormalization('cie1931', 'D65');
const wlab = d65.wlabOf(reflectance);              // 81 values, 380 to 780 nm every 5 nm
const fromXyz = wptToWlab(apply(d65.toWpt, xyz));  // from XYZ instead
```

```python
# Python, the companion package (python/wptonramp.py)
import wptonramp as w
T = w.load_tables()
n = w.wpt_normalization(T.observer['1931'], T.illuminant['D65'])
wlab = w.wpt_to_wlab(n.xyz2wpt @ xyz)
```

## How do I check my implementation?

- A spectrally flat 50% gray gives WLab (76.07, 0, 0) under every light, for every observer.
- White gives Wpt (100, 0, 0) in every condition.
- Munsell 5PB 5/6, CIE 1931 under D65, gives the values in the table above.
- `wlab`'s `test/vectors.json` holds reference values from the Python implementation: the normalization of every
  built-in observer and light, Wpt and WLab of 200 Munsell colors under D65 and A, MATs and CATs. The Octave,
  Python and TypeScript implementations agree to 10⁻⁹ on the matrices.

## How does WLab differ from CIELAB and ΔE<sub>00</sub>?

A CIELAB value describes a sample under one light for one standard observer; divide by white is exact only for grays,
so a change of light moves every other color by a different amount. A WLab value describes the material: values from
different lights and observers share one representation, and ΔE<sub>WLab</sub> between them is a difference between
materials, an estimate of what the CIE 1931 observer would see between them under illuminant C.

Against color-difference datasets, ΔE<sub>WLab</sub> was not statistically different from ΔE<sub>94</sub> or
ΔE<sub>00</sub>. Against the Munsell system (CIE 1931 under C, Value 5), the colors of one Munsell Hue spread in hue
angle by 1.7° in WLab, 1.3° in CIELAB and 1.0° in CAM16-UCS; a ring of one Munsell Chroma varies in chroma by 5% in
WLab, 18% in CIELAB and 8% in CAM16-UCS; equal steps of Munsell Chroma vary in size by 30%, 4% and 22%.

Keep CIELAB and ΔE<sub>00</sub> for work under one light and for contracts written in them. WLab is for comparisons
that cross lights, observers or devices.

## What does a MAT do that a chromatic adaptation transform (CAT) does not?

A CAT predicts what will *look the same* to one viewer after the light changes, from the two whites alone. A MAT
predicts what the *same material* will measure under another light, for another observer, or both, from how
materials respond in each condition.

- Over 1,600 Munsell colors (CIE 1931, illuminant A to D65), the MAT's predictions are off by ΔE<sub>00</sub> 1.09 on
  average, CAT02's by 2.26.
- Two lights with the same white: D65 against an LED of red, green and blue peaks mixed to give exactly D65's white.
  The Munsell colors move by ΔE<sub>00</sub> 4.1 on average and up to 13; a CAT sees only the white and predicts no
  change; the MAT's predictions are off by 1.2.
- A CAT is built for one viewer adapting, so it is not designed to bridge two observers; a MAT carries a change of
  observer as it carries a change of light. Applied to an observer's sensitivity curves, it converts the observer
  itself (exactly, between two forms of one observer such as its cone fundamentals and color-matching functions).

On corresponding-color data a CAT predicts appearance better: each is best at its own job.

## Does it work for cameras, custom observers, more than three sensors?

Yes. A Wpt normalization can be built for any three sensitivity curves under any light: the CIE 2006 observer for any
age and field size, the CIE 2015 observers, an individual's measured cone fundamentals, a camera's sensors. With more
than three sensors (a multispectral camera, cones plus rods) the normalization is a 3 × N matrix to Wpt, with no way
back and no MAT. Two forms of one observer (cone fundamentals and the color-matching functions made from them) give
identical Wpt.

## Is WLab a color appearance space?

No. Like CIELAB-based color differences, its distances correspond to perceived differences under a reference
condition (CIE 1931, illuminant C). How a scene looks to a viewer adapted to it is the job of a color appearance model
such as CIECAM02 or CAM16, which a MAT can feed.

## What is LSWLab?

A companion to WLab for large steps (Large-Scale Waypoint Lab): the same lightness and hue, with chroma counted as
ΔE\*<sub>ab</sub> counts it (scaled by 2.2 in `wlab`). WLab is for near matches and tolerances, LSWLab for even steps
along a scale; equal steps of Munsell Chroma vary in size by 10% in LSWLab. Implemented in `wlab` only.

## Where are the equations, the code and the tools?

- The equations: the guide's Technical annex (A.1 responses, A.2 CIELAB, A.3 the Wpt normalization, A.4 the reference
  p and t of the 40 base samples, A.5 WLab both ways and LSWLab, A.6 ΔE<sub>WLab</sub>, A.7 MATs and observer
  conversion, A.8 where each is implemented).
- The code: [`wlab`](https://github.com/waypointcolor/wlab) (TypeScript, no dependencies); the companion package,
  [`wpt-onramp`](https://github.com/waypointcolor/wpt-onramp) (Octave, Python, Excel workbooks).
- In a browser, nothing sent anywhere: the [Waypoint Labs](https://waypointcolor.github.io/wpt-onramp/labs/start.html)
  and the [robustness report](https://waypointcolor.github.io/wpt-onramp/WLab-robustness-report.html).

## Sources

1. Derhak MW, Berns RS. Introducing Wpt (Waypoint): a color equivalency representation for defining a material
   adjustment transform. *Color Research & Application* 2015;40(6):535–549. https://doi.org/10.1002/col.21928
2. Derhak MW, Berns RS. Introducing WLab: going from Wpt (Waypoint) to a uniform material color equivalency space.
   *Color Research & Application* 2015;40(6):550–563. https://doi.org/10.1002/col.21933
3. Derhak MW, Luo L, Berns RS. Waypoint shift manifolds for object color evaluation and comparison. *Color Research &
   Application* 2020;45(3):380–392. https://doi.org/10.1002/col.22477
4. Derhak MW, Luo L, Berns RS. Wpt (waypoint) shift manifold difference metrics for evaluation of varying
   observing-condition (observer + illuminant) metamerism and color inconstancy. *Color Research & Application*
   2020;45(6):1005–1022. https://doi.org/10.1002/col.22554
5. Derhak MW. *Spectrally Based Material Color Equivalency: Modeling and Manipulation.* PhD dissertation, Rochester
   Institute of Technology, 2015.

Licenses: the guide and this FAQ are CC BY 4.0 (`LICENSE-guide.md`), the code BSD 3-Clause (`LICENSE`); the data's sources and
licenses are in `DATA.md`. To cite the guide and package: DOI [10.5281/zenodo.25260993](https://doi.org/10.5281/zenodo.25260993), which always points to the latest version; details in
`CITATION.cff`.
