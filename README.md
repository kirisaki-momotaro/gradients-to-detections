# From Image Gradients to Sign and Face Detection

**Technical University of Crete (TUC) · Spring 2021**<br>
MATLAB lab exercise 3 · [Original report in Greek](Report.pdf)

We studied how to describe the edges in a photograph and use those descriptions to locate street signs and faces. The figures below come from our lab report.

## Street sign detection

<p align="center">
  <img src="docs/street-signs.png" width="76%" alt="Four boxes in a street scene. Two frame signs, one frames a utility pole and one frames the background.">
</p>

The detector found the pedestrian crossing sign and the arrow below it. The other two boxes are false matches. Look at the orange box around the utility pole and overhead wires. Those lines also stand out in the edge measurements below.

## Sobel edge detection

We used two small filters called **Sobel filters** to measure changes in brightness. One compares neighboring pixels from left to right, the other from top to bottom. Together, the two measurements describe the local change in brightness at each pixel.

For example, crossing the vertical edge of the signpost produces a large change from left to right. Moving along the post produces a smaller change.

[Horizontal and vertical filters](mygradient.m#L9-L15)

## Gradient magnitude and orientation

<p align="center">
  <img src="docs/magnitude.png" width="48%" alt="Gradient magnitude. The borders of both signs stand out against a dark background.">
  <img src="docs/orientation.png" width="48%" alt="Gradient orientation. Colors represent the direction of brightness change in the street scene.">
</p>

**Magnitude** (left) measures how sharply brightness changes. **Orientation** (right) describes the direction of that change. Two sides of the diamond-shaped sign can look equally bright on the left but have different colors on the right because they slope in different directions.

[Gradient calculation](mygradient.m#L22-L27) · [Display script](test.m#L6-L11)

## Histograms of oriented gradients (HOG)

<p align="center">
  <img src="docs/hog.png" width="60%" alt="A grid of short lines showing the distribution of gradient directions across the street scene">
</p>

We divided the image into **8 × 8 pixel cells**. Within each cell, we counted how many directions fell into each of nine 20° ranges. We divided the counts by their total so they describe the share of each direction in that cell. Empty cells stayed at zero.

The short lines above show how those directions vary across the scene. The diamond sign and the arrow remain visible even after the original brightness values are gone.

[Histogram calculation](hog.m#L10-L55) · [Drawing the histograms](hogdraw.m#L23-L35)

## Template matching

<p align="center">
  <img src="docs/sign-examples.png" width="48%" alt="Four example patches containing the pedestrian sign or arrow">
  <img src="docs/background-examples.png" width="48%" alt="Six example patches showing the pole, buildings and background">
</p>

*Street sign examples on the left and background examples on the right.*

We selected small image regions by hand and averaged the HOG features for each group. Subtracting the background average from the target average gave us a **template**, a pattern to look for in another image.

The [matching function](detect.m#L22-L86) compared the template with the image across all nine directions. It ranked the locations and skipped candidates too close to a previous match.

## Face detection

<p align="center">
  <img src="docs/faces-with-background.png" width="48%" alt="With background examples, all four boxes frame faces.">
  <img src="docs/faces-target-only.png" width="48%" alt="With face examples alone, three boxes frame faces and one falls on a shirt.">
</p>

*The same photograph with four candidate boxes in each experiment.*

- **With background examples** ([page 7](Report.pdf#page=7)), all four boxes landed on faces.
- **With face examples alone** ([page 14](Report.pdf#page=14)), the detector missed the person on the far left and placed a box on a white shirt.

The [final MATLAB script](detect_script_FINAL.m#L12-L113) uses four target patches and six background patches. Each patch spans 16 × 16 cells, or 128 × 128 pixels. The script requests eight candidates. The comparison above uses the two four-candidate results from the report.

## Working with the scripts

[`test.m`](test.m) displays the gradients and histograms. [`detect_script_FINAL.m`](detect_script_FINAL.m) runs the interactive exercise. Both use MATLAB’s Image Processing Toolbox.

The original input JPEGs are absent from this repository. To try the exercise with your own RGB images, update the `imread` paths and choose regions far enough from the edges to fit the full template.
