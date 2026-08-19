# Classification

Orbit classification from integrated + frequency-analysed orbits.

Following the standard picture (e.g. Carpintero & Aguilar 1998; Frigo et al.
2021), orbits are assigned to families from three cheap, already-reduced
per-orbit quantities:

* **Angular-momentum circulation.** A tube (loop) orbit circulates about one
  principal axis, so the corresponding component of angular momentum keeps its
  sign: `circ_a = |<L_a>| / <|L_a|>` is near 1. A box circulates about none
  (all `circ_a` small). The circulating axis names the tube: z -> short-axis
  tube, x -> long-axis tube, y -> (unstable) intermediate-axis tube.
* **Shape tensor.** Its smallest eigenvalue vanishes for a planar orbit in any
  orientation, identifying rosettes (2-D loops, typical of near-spherical
  potentials) and separating them from thick 3-D tubes.
* **Fundamental frequencies.** A low-order commensurability
  `n_x w_x + n_y w_y + n_z w_z ~ 0` among the axis fundamentals marks a
  resonant box (boxlet). Requires frequency data (`analyse_family()`).
* **Number of base frequencies.** An orbit whose spectrum needs more than three
  independent base frequencies is *irregular* (Frigo et al. 2021) – it is not
  confined to a regular 3-torus and is a likely-chaotic candidate. This label
  overrides the regular-family assignment and requires frequency data.

The classification runs on the compact arrays in an `OrbitResults`, so it
is trivially fast even for millions of orbits.

<a id="lanfear.classify.OrbitClass"></a>

### *class* OrbitClass

Bases: [`IntEnum`](https://docs.python.org/3/library/enum.html#enum.IntEnum)

Enumeration of orbit families assigned by [`classify_orbits()`](#lanfear.classify.classify_orbits).

<a id="lanfear.classify.OrbitFamily"></a>

### *class* OrbitFamily

Bases: [`IntEnum`](https://docs.python.org/3/library/enum.html#enum.IntEnum)

Condensed orbit families (box vs tube).

Produced by [`OrbitClassification.condense_families()`](#lanfear.classify.OrbitClassification.condense_families), which groups the
detailed [`OrbitClass`](#lanfear.classify.OrbitClass) subclasses into the fundamental box/tube
dichotomy.

<a id="lanfear.classify.OrbitClassification"></a>

### *class* OrbitClassification

Bases: [`object`](https://docs.python.org/3/library/functions.html#object)

Result of [`classify_orbits()`](#lanfear.classify.classify_orbits) (all arrays indexed like the orbits).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **labels** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) [`OrbitClass`](#lanfear.classify.OrbitClass) integer values. |
| **circulation** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) `\|<L_a>\| / <\|L_a\|>` per axis. |
| **tube_axis** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) index (0=x, 1=y, 2=z) of the dominant circulation axis. |
| **planarity** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) `lambda_min / lambda_max` of the shape tensor. |
| **resonance** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) primitive resonance vector (all zero if none found). |
| **resonance_order** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) L1 order `\|n\|_1` of the resonance (0 if none found). |
| **class_names** | [*dict*](https://docs.python.org/3/library/stdtypes.html#dict) *,* *optional* | Mapping from integer label to name, used by [`names`](#lanfear.classify.OrbitClassification.names) and [`counts()`](#lanfear.classify.OrbitClassification.counts). Defaults to the detailed `CLASS_NAMES`; a condensed result (from [`condense_families()`](#lanfear.classify.OrbitClassification.condense_families)) carries `CONDENSED_NAMES`. |
| **radius** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) characteristic radius of each orbit, in *physical* length units. This is the instantaneous snapshot radius (the orbit’s radius at integration start, measured from the galaxy centre) and is the default binning radius for [`plot_class_fractions()`](#lanfear.classify.OrbitClassification.plot_class_fractions). Recorded by [`classify_orbits()`](#lanfear.classify.classify_orbits); `None` when no radius is available. |
| **radius_orbit_averaged** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) time-averaged radius `r_mean` of each orbit, in *physical* length units. Pass this to [`plot_class_fractions()`](#lanfear.classify.OrbitClassification.plot_class_fractions) as `radius=` to bin on the orbit-averaged radius instead of the snapshot radius. Recorded by [`classify_orbits()`](#lanfear.classify.classify_orbits); `None` when not available. |
| **ids** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) particle ID of each orbit, recorded by [`classify_orbits()`](#lanfear.classify.classify_orbits) and used by [`compare()`](#lanfear.classify.OrbitClassification.compare) to match particles between two classifications. `None` when not available. |
| **fundamentals** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N, 3) signed fundamental frequency per axis, recorded by [`classify_orbits()`](#lanfear.classify.classify_orbits) when frequency data is available and used by [`plot_frequency_map()`](#lanfear.classify.OrbitClassification.plot_frequency_map). `None` when not available. |


<a id="lanfear.classify.OrbitClassification.names"></a>

#### *property* names *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Per-orbit class name strings.

* **Returns:**
  **names** – (N,) lower-case family names (e.g. `"short_axis_tube"`, or
  `"tube"`/`"box"` for a condensed result).
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

<a id="lanfear.classify.OrbitClassification.counts"></a>

#### counts()

Count the orbits in each family.

* **Returns:**
  **counts** – Mapping from class name to the number of orbits in that family.
* **Return type:**
  [dict](https://docs.python.org/3/library/stdtypes.html#dict)

<a id="lanfear.classify.OrbitClassification.mask"></a>

#### mask(cls)

Boolean mask selecting orbits of a given family.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **cls** | [*OrbitClass*](#lanfear.classify.OrbitClass) *or* [*OrbitFamily*](#lanfear.classify.OrbitFamily) *or* [*int*](https://docs.python.org/3/library/functions.html#int) | The family to select (e.g. `OrbitClass.SHORT_AXIS_TUBE` on a full result, or `OrbitFamily.TUBE` on a condensed one). |

* **Returns:**
  **mask** – (N,) True where the orbit belongs to `cls`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

<a id="lanfear.classify.OrbitClassification.get_class_ids"></a>

#### get_class_ids(cls)

Particle IDs of the orbits belonging to a given family.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **cls** | [*OrbitClass*](#lanfear.classify.OrbitClass) *or* [*OrbitFamily*](#lanfear.classify.OrbitFamily) *or* [*int*](https://docs.python.org/3/library/functions.html#int) | The family to select (e.g. `OrbitClass.SHORT_AXIS_TUBE` on a full result, or `OrbitFamily.TUBE` on a condensed one). |

* **Returns:**
  **ids** – Particle IDs of the orbits belonging to `cls`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) – If this classification carries no particle IDs.

<a id="lanfear.classify.OrbitClassification.condense_families"></a>

#### condense_families()

Group the orbit subclasses into the box/tube dichotomy.

All tube subclasses (short-axis, inner/outer long-axis and
intermediate-axis tubes, and rosettes) fold into
`OrbitFamily.TUBE`; boxes and boxlets fold into
`OrbitFamily.BOX`; unclassified orbits stay unclassified. The
per-orbit diagnostic arrays (circulation, tube axis, planarity,
resonance) are carried through unchanged.

* **Returns:**
  **condensed** – A new classification whose `labels` are [`OrbitFamily`](#lanfear.classify.OrbitFamily)
  values and whose [`names`](#lanfear.classify.OrbitClassification.names)/[`counts()`](#lanfear.classify.OrbitClassification.counts) report `"box"`,
  `"tube"` or `"unclassified"`.
* **Return type:**
  [OrbitClassification](#lanfear.classify.OrbitClassification)

<a id="lanfear.classify.OrbitClassification.plot_class_fractions"></a>

#### plot_class_fractions(edges, per_bin=True, radius=None, ax=None, \*\*kwargs)

Plot the relative frequency of each orbit class in radial bins.

Orbits are binned by their characteristic radius, and the fraction of
orbits belonging to each class is drawn as a curve against radius (one
line per class present).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **edges** | *array_like* | (n_bins + 1,) monotonically increasing radial bin edges, in *physical* length units (matching `radius`). |
| **per_bin** | [*bool*](https://docs.python.org/3/library/functions.html#bool) *,* *optional* | Normalisation of the frequencies. If `True` (default), each class count in a bin is divided by the number of orbits in that bin, so the curves give the class composition within each bin (summing to 1 across classes). If `False`, counts are divided by the total number of binned orbits, so the curves give each class’s share of the whole population. |
| **radius** | *array_like* *,* *optional* | (N,) per-orbit radius to bin on, in *physical* length units. Defaults to `radius` (the instantaneous snapshot radius). Pass `radius_orbit_averaged` to bin on the orbit-averaged radius instead, or any other per-orbit physical radius of your own. |
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into. A new figure and axes are created if omitted. |
| **\*\*kwargs** |  | Passed through to `ax.plot` for every class. Pass `color=...` to override `DEFAULT_PALETTE` for all classes at once. |

* **Returns:**
  **ax** – The axes the curves were drawn on.
* **Return type:**
  matplotlib.axes.Axes
* **Raises:**
  * [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) – If no radius is available, or `radius`/`edges` are malformed.
  * [**ImportError**](https://docs.python.org/3/library/exceptions.html#ImportError) – If matplotlib is not installed.

<a id="lanfear.classify.OrbitClassification.plot_class_histograms"></a>

#### plot_class_histograms(ax=None, \*\*kwargs)

Bar chart of the number of orbits in each class.

Draws one bar per populated class, with the class name as a categorical
x-axis label and the bar height the number of orbits (from
[`counts()`](#lanfear.classify.OrbitClassification.counts)).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into. A new figure and axes are created if omitted. |
| **\*\*kwargs** |  | Passed through to `ax.bar`. Pass `color=...` to override `DEFAULT_PALETTE`. |

* **Returns:**
  **ax** – The axes the bars were drawn on.
* **Return type:**
  matplotlib.axes.Axes

<a id="lanfear.classify.OrbitClassification.plot_frequency_map"></a>

#### plot_frequency_map(ax=None, colourmap=None, marker_size=6.0, alpha=0.8, legend=True)

Frequency map: scatter of the fundamental-frequency ratios by class.

Each orbit is plotted at `(|w_x| / |w_z|, |w_y| / |w_z|)` and coloured
by its orbit class. In such a map regular families cluster and low-order
resonances trace straight lines, so it is a compact visual summary of the
orbital structure. Requires frequency data (the classification must come
from `analyse_family()` / `analyse_states()`).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into. A new figure and axes are created if omitted. |
| **colourmap** | [*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional* | Name of a matplotlib colormap; each class takes the colour at its integer label, so colours are stable across plots. Defaults to `DEFAULT_PALETTE` when omitted. |
| **marker_size** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Scatter marker size (points\*\*2). |
| **alpha** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Marker opacity (helps with dense, overlapping points). |
| **legend** | [*bool*](https://docs.python.org/3/library/functions.html#bool) *,* *optional* | Whether to draw the class legend. |

* **Returns:**
  **ax** – The axes the points were drawn on.
* **Return type:**
  matplotlib.axes.Axes
* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) – If the classification carries no frequency data.

<a id="lanfear.classify.OrbitClassification.compare"></a>

#### compare(other)

Compare per-particle classifications across two or more snapshots.

Particles are matched by their ID (`ids`), so only those present
in *every* classification are compared; particles missing from any one
snapshot are dropped. This is useful for tracking how orbit families
change as a system evolves, either between two snapshots or across a
whole sequence of them (e.g. to draw a multi-column
[`ClassificationComparison.plot_sankey()`](#lanfear.classify.ClassificationComparison.plot_sankey)).

No temporal order is assumed: `self` is treated as the first stage
and `other` (or each element of `other`, in order) as the
subsequent stages, purely by convention – it is left to the caller to
pass them in the order they should be compared.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **other** | [*OrbitClassification*](#lanfear.classify.OrbitClassification) *or* *iterable* *of* [*OrbitClassification*](#lanfear.classify.OrbitClassification) | The classification(s) to compare against. A single [`OrbitClassification`](#lanfear.classify.OrbitClassification) compares two stages (as before); an iterable of them compares `self` followed by each item, in order, producing one stage per classification. |

* **Returns:**
  **comparison** – Per-particle labels/names at each stage for the matched
  particles, a mask of which particles changed family at any point
  in the sequence, and the family transitions between consecutive
  stages.
* **Return type:**
  [ClassificationComparison](#lanfear.classify.ClassificationComparison)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) – If `other` is an empty iterable, if any classification carries
      no particle IDs, or if the classifications use different class
      schemes (e.g. comparing a full classification against a
      condensed one).

<a id="lanfear.classify.ClassificationComparison"></a>

### *class* ClassificationComparison

Bases: [`object`](https://docs.python.org/3/library/functions.html#object)

Per-particle comparison of two or more [`OrbitClassification`](#lanfear.classify.OrbitClassification) stages.

Produced by [`OrbitClassification.compare()`](#lanfear.classify.OrbitClassification.compare). All per-particle arrays
are aligned and indexed identically, ordered by matched particle ID.
`labels`/`names`/`class_names` hold one entry per stage, in the
order passed to [`OrbitClassification.compare()`](#lanfear.classify.OrbitClassification.compare) (`self` first, then
each `other`). `before`/`after` refer to the first and last stage
respectively, by convention only, and remain available as a convenience
for the common two-stage comparison.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ids** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (M,) particle IDs present in every stage, sorted ascending. |
| **labels** | [*list*](https://docs.python.org/3/library/stdtypes.html#list) *of* [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | One (M,) array of integer class labels per stage. |
| **names** | [*list*](https://docs.python.org/3/library/stdtypes.html#list) *of* [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | One (M,) array of class-name strings per stage, corresponding to `labels`. |
| **changed** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (M,) boolean, `True` where a particle’s family name differs between any two consecutive stages. |
| **class_names** | [*list*](https://docs.python.org/3/library/stdtypes.html#list) *of* [*dict*](https://docs.python.org/3/library/stdtypes.html#dict) | One label-to-name mapping per stage (used to build the transition matrices). |


<a id="lanfear.classify.ClassificationComparison.n_matched"></a>

#### *property* n_matched *: [int](https://docs.python.org/3/library/functions.html#int)*

Number of particles present in every stage.

* **Returns:**
  **n_matched** – Count of matched particles.
* **Return type:**
  [int](https://docs.python.org/3/library/functions.html#int)

<a id="lanfear.classify.ClassificationComparison.n_stages"></a>

#### *property* n_stages *: [int](https://docs.python.org/3/library/functions.html#int)*

Number of classification stages being compared.

* **Returns:**
  **n_stages** – `2` for a plain before/after comparison, more for a comparison
  built from an iterable of classifications.
* **Return type:**
  [int](https://docs.python.org/3/library/functions.html#int)

<a id="lanfear.classify.ClassificationComparison.fraction_changed"></a>

#### *property* fraction_changed *: [float](https://docs.python.org/3/library/functions.html#float)*

Fraction of matched particles that changed family at any point.

* **Returns:**
  **fraction_changed** – `changed.sum() / n_matched` (0.0 if no particles matched).
* **Return type:**
  [float](https://docs.python.org/3/library/functions.html#float)

<a id="lanfear.classify.ClassificationComparison.labels_before"></a>

#### *property* labels_before *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Integer class labels at the first stage (see `labels`).

<a id="lanfear.classify.ClassificationComparison.labels_after"></a>

#### *property* labels_after *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Integer class labels at the last stage (see `labels`).

<a id="lanfear.classify.ClassificationComparison.names_before"></a>

#### *property* names_before *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Class names at the first stage (see `names`).

<a id="lanfear.classify.ClassificationComparison.names_after"></a>

#### *property* names_after *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Class names at the last stage (see `names`).

<a id="lanfear.classify.ClassificationComparison.class_names_before"></a>

#### *property* class_names_before *: [Dict](https://docs.python.org/3/library/typing.html#typing.Dict)[[int](https://docs.python.org/3/library/functions.html#int), [str](https://docs.python.org/3/library/stdtypes.html#str)]*

Label-to-name mapping at the first stage (see `class_names`).

<a id="lanfear.classify.ClassificationComparison.class_names_after"></a>

#### *property* class_names_after *: [Dict](https://docs.python.org/3/library/typing.html#typing.Dict)[[int](https://docs.python.org/3/library/functions.html#int), [str](https://docs.python.org/3/library/stdtypes.html#str)]*

Label-to-name mapping at the last stage (see `class_names`).

<a id="lanfear.classify.ClassificationComparison.transition_matrix"></a>

#### transition_matrix(stage=0)

Count matrix of family transitions between two consecutive stages.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **stage** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Index of the earlier stage in the pair to compare (`0` is `self` vs the first `other` passed to [`OrbitClassification.compare()`](#lanfear.classify.OrbitClassification.compare)). Defaults to `0`, the only valid value for a plain two-stage (before/after) comparison. |

* **Returns:**
  * **row_names** (*list of str*) – Class names of stage `stage`, one per matrix row.
  * **col_names** (*list of str*) – Class names of stage `stage + 1`, one per matrix column.
  * **matrix** (*numpy.ndarray*) – `(len(row_names), len(col_names))` integer counts, where
    `matrix[i, j]` is the number of particles classified as
    `row_names[i]` at stage `stage` and `col_names[j]` at stage
    `stage + 1`.
* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) – If `stage` does not index a valid consecutive stage pair.

<a id="lanfear.classify.ClassificationComparison.plot_sankey"></a>

#### plot_sankey(ax=None, colourmap=None, node_width=0.03, alpha=0.6, stage_labels=None)

Draw a Sankey diagram of the family flow across two or more stages.

Draws one node column per classification stage (`self` followed, in
order, by each `other` passed to
[`OrbitClassification.compare()`](#lanfear.classify.OrbitClassification.compare)), with ribbons between every pair
of consecutive columns whose width is proportional to the number of
particles that moved from the source family to the destination
family. Node heights are the family totals within that stage, so a
family that keeps most of its members shows one dominant self-flow.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into. A new figure and axes are created if omitted. |
| **colourmap** | [*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional* | Name of a matplotlib colormap used to colour the families; each ribbon takes the colour of its source family. Defaults to `DEFAULT_PALETTE` when omitted. |
| **node_width** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Width of the node bars as a fraction of the horizontal span. |
| **alpha** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Opacity of the flow ribbons. |
| **stage_labels** | *sequence* *of* [*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional* | One label per stage, drawn above its node column. Defaults to `["this", "other"]` for a two-stage comparison, or `["stage 0", "stage 1", ...]` for more stages. |

* **Returns:**
  **ax** – The axes the diagram was drawn on.
* **Return type:**
  matplotlib.axes.Axes
* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) – If `stage_labels` is given and does not have one entry per
      stage.

<a id="lanfear.classify.classify_orbits"></a>

### classify_orbits(results, circ_thresh=0.7, freq_tol=0.01, amp_frac=0.05, planar_thresh=0.02, resonance_max_order=5, resonance_tol=0.01, inner_outer_ratio=1.0, irregular_amp_frac=0.1, irregular_tol=0.02, irregular_max_order=6, n_workers=None)

Classify the orbits in an `OrbitResults`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **results** | *lanfear.OrbitResults* | Orbits to classify. Frequency fields (`fundamentals`/`lines`) enable the 1:1:1 rosette and boxlet-resonance tests; without them the rosette test falls back to the shape-tensor planarity. |
| **circ_thresh** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | `circ_a` above this counts as circulation about axis `a` (a tube). |
| **freq_tol** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | A loop whose (amplitude-active) axis fundamentals are mutually equal to within this fraction is a rosette (1:1:1); a tube is 1:1:pi (two axes share a frequency, the circulation axis differs). |
| **amp_frac** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | An axis whose leading spectral amplitude exceeds this fraction of the largest is “active” (used to ignore silent axes in the 1:1:1 test). |
| **planar_thresh** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Without frequency data, a loop with shape-tensor `lambda_min / lambda_max` below this is taken to be a (planar) rosette. |
| **resonance_max_order** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Maximum L1 order searched for the boxlet commensurability. |
| **resonance_tol** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Tolerance `\|n.w\| / max\|w\|` for accepting a boxlet resonance. |
| **inner_outer_ratio** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Long-axis (x) tubes are split by morphology (Frigo et al. 2021): using the peak-`\|y\|` ratio between an `\|x\|` centre strip and a border strip at the z=0 crossings (`x_tube_ratio`), a tube with a pinched waist (`x_tube_ratio` below this) is *inner*, else *outer*. |
| **irregular_amp_frac** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Amplitude threshold (as a fraction of an orbit’s strongest line) above which a spectral line is tested for the irregular criterion. Requires frequency data. |
| **irregular_tol** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Relative tolerance `\|w - n.w_fund\| / max\|w_fund\|` for deciding whether a line is an integer combination of the three fundamentals. |
| **irregular_max_order** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Maximum L1 order of the integer combinations tested for the irregular criterion. |
| **n_workers** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Threads used to classify chunks of orbits for the resonance and irregular tests. Defaults to serial (`1`); threading was measured to make this *slower* on real data (memory-bandwidth-bound), so only pass this if you’ve confirmed a benefit on your own workload/hardware. |

* **Returns:**
  **classification** – Per-orbit family labels and the diagnostic quantities used to derive
  them (circulation, tube axis, planarity, resonance vector and order).
* **Return type:**
  [OrbitClassification](#lanfear.classify.OrbitClassification)

### Notes

When frequency data is present, an orbit whose spectrum needs more than
three base frequencies is labelled `OrbitClass.IRREGULAR` (Frigo et
al. 2021), overriding the regular-family assignment: such an orbit is not
confined to a regular 3-torus and is a likely-chaotic candidate.
