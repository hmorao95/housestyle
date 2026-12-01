# House style rules

The style comes from the mshipping replication scripts (`regen_wcbaseline.m` and its
siblings). The `housestyle` package applies most of these rules for you; the rest are
choices you make in each figure script.

## Pipeline

1. The compute script writes the plotted arrays, and only those, to a tidy CSV: one
   row per point, ISO dates `YYYY-MM-DD`.
2. One figure script per paper figure reads the CSV and draws it with `housestyle`.
3. The script ends with `hs.export(fig, "<paper file name>")` and returns or prints
   the path written, so a batch run shows which figures finished.
4. Every plotted number comes from the compute script and also appears in the paper or
   its appendix. Where an area or a bar stands for a number the text reports, the
   compute script checks that the two agree and fails if they do not.

## Message

- One message per figure: a reader states it from the figure and its notes alone.
- Mark the quantity the text argues from (shade it, dot it or label it) and make it
  large enough to see. An effect drawn as a sliver argues against the text.
- Compare competing policies or cases on one scale, with the benchmark at zero and the
  reference optimum at one. Say in the notes when panels have their own units or scales.
- Where a key input is not identified, plot the result against it and mark the
  thresholds, instead of reading it at one value.
- Link panels by construction: a shared axis, or a line in one panel that is a quantity
  from another.

## Figure and panels

- Figure: 1180 MATLAB pixels wide, `30 + 285*rows` tall (`hs.figure(rows, cols)`).
- Default grids: `hs.figure(1, 4)` and `hs.figure(2, 4)`. One wide panel:
  `hs.figure(1, 1, 460)`. These suit landscape pages and slides. For a portrait paper
  page, see Print size.
- Every panel: grid on, box on, inward ticks on all four sides (set by `hs.figure`).
- No overall title. The LaTeX caption carries the explanation.

## Print size

- A 1180 px figure placed at a 6.5 in text width is scaled to 0.53, so its 10 pt tick
  labels print at about 5 pt.
- For a figure at text width, use `width=860` and at most two panels across:
  `hs.figure(2, 2, width=860)` or `hs.figure(1, 2, 420, width=860)`. Tick labels then
  print at about 7 pt. Four panels in a row become two by two.
- Set the legend at `size=8` on these figures.
- Read every figure on the compiled page: nothing is clipped, no labels collide, and
  no legend, note or arrow covers a curve.

## Marks

- Point estimate, baseline or model line: black, solid, 2 pt (`hs.line(ax, x, y, 1)`),
  drawn before its band.
- Band: `[0 0.5 1]` at alpha 0.5, no edge (`hs.band`). The black line reads navy
  through it. `hs.irf` draws line, band, zero line and labels in one call.
- Band of a second series (two models in one panel): its lower and upper bounds as thin
  lines, 0.9 pt, in that series' color and dash (`hs.bounds(ax, x, lo, hi, 2)`). Only
  the first series is shaded.
- One observed series on its own: MATLAB blue, 1.5 pt (`hs.line(ax, x, y, "data")`).
- Several series: black solid, then orange `--`, green `-.`, purple with small dots
  (`hs.line(ax, x, y, k)`). Line style as well as color tells series apart, so the
  figure survives grey print and colorblind readers. No dotted lines: they vanish in
  print. More than four series: use small multiples.
- Zero line: black `--`, 0.5 pt, only when 0 lies inside the y-limits, under the data
  (`hs.zero`, or `hs.finish` by default).
- Shaded episode (a war, a recession): grey at alpha 0.15, under the data (`hs.shade`).
- Event marker: black dot, size 4, label in 8 pt text (`hs.event`).
- Stacked bars (historical decompositions): `hs.bars` with `hs.STACK`, touching, no
  edges, the total as a black line on top. The five colors pass a colorblind
  separation check; the yellow is faint on white, so keep the legend.
- Gain and loss areas between two curves: gain as the blue band, loss in orange
  (`hs.band(ax, x, lo, hi, color=..., alpha=0.45)` with the second-series orange). Do
  not rely on red against green: many readers cannot separate them.
- Grouped bars (policies side by side by category): the `hs.STACK` colors, zero as the
  benchmark, a thin black whisker for a range. The package has no helper for these yet.

## Text

- Titles: short, plain, bold, sentence case, no units, no LaTeX.
- Every panel carries a y label with units, drawn as LaTeX text: `"Std"`, `"%"`,
  `"USD/t, 2016 $"`, `"$100\times\log$"`, `"Mt"` (`hs.finish`).
- Tick labels 10 pt, written as MATLAB writes numbers. More than five y ticks: drop
  every other one, keeping 0 (`hs.finish`).
- Legend in one panel only, `loc="best"` (`hs.legend`). For stacked bars,
  `outside="south"`.

## Axes

- Impulse responses: x is the horizon with 0 = impact, x label `"Months"`, so text
  that quotes h = 0, 6, 12 matches the axis. (The original mshipping figures count
  from 1.)
- Time axes: dates on x, `ax.set_xlim(first, last)`, year tick labels (`hs.finish`
  or `hs.years`).
- Right-hand y axes: avoid them where two panels would do.

## Output

- PNG at 300 dpi on a white background, cropped to the content (`hs.export`).
- Where a journal asks for more for line art, pass it: `hs.export(fig, name, dpi=1000)`.
- Set the folder once per script or session with `hs.outdir`.
- A redrawn figure updates its notes, alt text and any reply letter that reproduces it.
