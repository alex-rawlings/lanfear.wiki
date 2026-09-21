# Classification

Orbit classification from integrated + frequency-analysed orbits.

Following the standard picture (e.g. Carpintero & Aguilar 1998; Frigo et al.
2021), orbits are assigned to families from three cheap, already-reduced
per-orbit quantities:

* **Angular-momentum circulation.** A tube (loop) orbit circulates about one
  principal axis, so the corresponding component of angular momentum keeps its
  sign: `circ_a = |<L_a>| / <|L_a|>` is near 1. A box circulates about none
  (all `circ_a` small). The circulating axis names the tube: z -> short-axis
  tube, x -> long-axis tube, y -> (unstable) intermediate-axis tube. Because
  y-circulation is generically unstable, a candidate y-tube is corroborated
  against an x:z frequency lock (Frigo/Carpintero & Aguilar’s own definition
  of a y-tube) and, failing that, the boxlet resonance test below: either a
  resonant box or an outright unconfirmed orbit can mimic persistent circ_y
  over a finite window without being a real tube.
* **Shape tensor.** Its smallest-to-largest eigenvalue ratio (`planarity`)
  vanishes for a planar orbit in any orientation; it is reported as a
  diagnostic, while rosettes are identified from the 1:1:1 frequency test.
* **Fundamental frequencies.** A low-order commensurability
  `n_x w_x + n_y w_y + n_z w_z ~ 0` among the axis fundamentals marks a
  resonant box (boxlet). Requires frequency data (`analyse_family()`).
* **Frequency diffusion.** An orbit whose leading frequencies drift by more
  than `diffusion_threshold` (Laskar) between the two halves of the
  integration is labelled irregular (chaotic). If it was re-integrated for
  longer, its drift must also fail to fall with the longer window.
* **Number of base frequencies.** An orbit whose spectrum needs more than three
  independent base frequencies is *irregular* (Frigo et al. 2021) – it is not
  confined to a regular 3-torus and is a likely-chaotic candidate. This label
  overrides the regular-family assignment and requires frequency data.

The classification runs on the compact arrays in an `OrbitResults`, so it
is trivially fast even for millions of orbits.


### *class* OrbitClass

`OrbitClass(*values)`

Bases: [`IntEnum`](https://docs.python.org/3/library/enum.html#enum.IntEnum)

Enumeration of orbit families assigned by [`classify_orbits()`](#classify_orbits).


### *class* OrbitFamily

`OrbitFamily(*values)`

Bases: [`IntEnum`](https://docs.python.org/3/library/enum.html#enum.IntEnum)

Condensed orbit families (box vs tube).

Produced by [`OrbitClassification.condense_families()`](#condense_families), which groups the
detailed [`OrbitClass`](#class-orbitclass) subclasses into the fundamental box/tube
dichotomy.


### *class* ClassFractions

`ClassFractions(edges, centres, labels, class_names, counts, fractions, lower, upper, per_bin, quantity_label)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Class fractions in bins of a per-orbit quantity (from [`OrbitClassification.fractions_by()`](#fractions_by)).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **edges** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) |  |
| **centres** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) |  |
| **labels** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) |  |
| **class_names** | [*Dict*](https://docs.python.org/3/library/typing.html#typing.Dict) *[*[*int*](https://docs.python.org/3/builtins/functions.html#int) *,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]* |  |
| **counts** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) |  |
| **fractions** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) |  |
| **lower** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *\|* *None* |  |
| **upper** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *\|* *None* |  |
| **per_bin** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) |  |
| **quantity_label** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) |  |



#### edges

(n_bins + 1,) bin edges.

* **Type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### centres

(n_bins,) bin centres.

* **Type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### labels

(n_classes,) integer labels of the classes present.

* **Type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### class_names

Mapping from integer label to name.

* **Type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


#### counts

(n_classes, n_bins) number of orbits per class and bin.

* **Type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### fractions

(n_classes, n_bins) class fractions (NaN in empty bins if per-bin).

* **Type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

### lower, upper

(n_classes, n_bins) bootstrap confidence bounds, `None` if no
bootstrap was requested.

* **Type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) or None


#### per_bin

Whether fractions are normalised within each bin or to the total.

* **Type:**
  [bool](https://docs.python.org/3/builtins/functions.html#bool)


#### quantity_label

Axis label describing the binned quantity.

* **Type:**
  [str](https://docs.python.org/3/builtins/stdtypes.html#str)


#### plot

`plot(ax=None, **kwargs)`

Draw one curve per class, with the bootstrap band if available.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into. A new figure and axes are created if omitted. |
| **\*\*kwargs** |  | Passed through to `ax.plot` for every class. |

* **Returns:**
  **ax** – The axes the curves were drawn on.
* **Return type:**
  matplotlib.axes.Axes


### *class* OrbitClassification

`OrbitClassification(labels, circulation, tube_axis, planarity, resonance, resonance_order, class_names=<factory>, radius=None, radius_orbit_averaged=None, ids=None, fundamentals=None, quantities=None)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Result of [`classify_orbits()`](#classify_orbits) (all arrays indexed like the orbits).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **labels** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) [`OrbitClass`](#class-orbitclass) integer values. |
| **circulation** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) `\|<L_a>\| / <\|L_a\|>` per axis. |
| **tube_axis** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) index (0=x, 1=y, 2=z) of the dominant circulation axis. |
| **planarity** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) `lambda_min / lambda_max` of the shape tensor. |
| **resonance** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) primitive resonance vector (all zero if none found). |
| **resonance_order** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) L1 order `\|n\|_1` of the resonance (0 if none found). |
| **class_names** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *,* *optional* | Mapping from integer label to name, used by [`names`](#property-names--ndarray) and [`counts()`](#counts-1). Defaults to the detailed `CLASS_NAMES`; a condensed result (from [`condense_families()`](#condense_families)) carries `CONDENSED_NAMES`. |
| **radius** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) characteristic radius of each orbit, in *physical* length units. This is the instantaneous snapshot radius (the orbit’s radius at integration start, measured from the galaxy centre) and is the default binning radius for [`plot_class_fractions()`](#plot_class_fractions). Recorded by [`classify_orbits()`](#classify_orbits); `None` when no radius is available. |
| **radius_orbit_averaged** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) time-averaged radius `r_mean` of each orbit, in *physical* length units. Pass `quantity="radius_orbit_averaged"` to [`plot_class_fractions()`](#plot_class_fractions) to bin on the orbit-averaged radius instead of the snapshot radius. Recorded by [`classify_orbits()`](#classify_orbits); `None` when not available. |
| **ids** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) particle ID of each orbit, recorded by [`classify_orbits()`](#classify_orbits) and used by [`compare()`](#compare) to match particles between two classifications. `None` when not available. |
| **fundamentals** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N, 3) signed fundamental frequency per axis, recorded by [`classify_orbits()`](#classify_orbits) when frequency data is available and used by [`plot_frequency_map()`](#plot_frequency_map). `None` when not available. |
| **quantities** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *,* *optional* | Extra per-orbit quantities to bin on in [`fractions_by()`](#fractions_by), mapping a name to an (N,) array in *physical* units. [`classify_orbits()`](#classify_orbits) records `"energy"` (initial specific energy) and `"angular_momentum"` (`sqrt(sum_a <\|L_a\|>**2)`, the norm of the time-averaged absolute components – a lower bound on the mean `\|L\|` that, unlike `\|<L>\|`, does not vanish for boxes). `radius` and `radius_orbit_averaged` are always available by those names. |



#### *property* names *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Per-orbit class name strings.

* **Returns:**
  **names** – (N,) lower-case family names (e.g. `"short_axis_tube"`, or
  `"tube"`/`"box"` for a condensed result).
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### counts

Count the orbits in each family.

* **Returns:**
  **counts** – Mapping from class name to the number of orbits in that family.
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


#### mask

`mask(cls)`

Boolean mask selecting orbits of a given family.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **cls** | [*OrbitClass*](#class-orbitclass) *or* [*OrbitFamily*](#class-orbitfamily) *or* [*int*](https://docs.python.org/3/builtins/functions.html#int) | The family to select (e.g. `OrbitClass.SHORT_AXIS_TUBE` on a full result, or `OrbitFamily.TUBE` on a condensed one). |

* **Returns:**
  **mask** – (N,) True where the orbit belongs to `cls`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### get_class_ids

`get_class_ids(cls)`

Particle IDs of the orbits belonging to a given family.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **cls** | [*OrbitClass*](#class-orbitclass) *or* [*OrbitFamily*](#class-orbitfamily) *or* [*int*](https://docs.python.org/3/builtins/functions.html#int) | The family to select (e.g. `OrbitClass.SHORT_AXIS_TUBE` on a full result, or `OrbitFamily.TUBE` on a condensed one). |

* **Returns:**
  **ids** – Particle IDs of the orbits belonging to `cls`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If this classification carries no particle IDs.


#### condense_families

Group the orbit subclasses into the box/tube dichotomy.

All tube subclasses (short-axis, inner/outer long-axis and
intermediate-axis tubes, and rosettes) fold into
`OrbitFamily.TUBE`; boxes and boxlets fold into
`OrbitFamily.BOX`; unclassified orbits stay unclassified. The
per-orbit diagnostic arrays (circulation, tube axis, planarity,
resonance) are carried through unchanged.

* **Returns:**
  **condensed** – A new classification whose `labels` are [`OrbitFamily`](#class-orbitfamily)
  values and whose [`names`](#property-names--ndarray)/[`counts()`](#counts-1) report `"box"`,
  `"tube"` or `"unclassified"`.
* **Return type:**
  [OrbitClassification](#class-orbitclassification)


#### fractions_by

`fractions_by(edges, quantity='radius', per_bin=True, n_bootstrap=0, confidence=0.68, seed=None)`

Fraction of orbits in each class within bins of a per-orbit quantity.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **edges** | *array_like* | (n_bins + 1,) monotonically increasing bin edges, in the units of `quantity`. Orbits outside the edges are ignored. |
| **quantity** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* *array_like* *,* *optional* | What to bin on: `"radius"` (snapshot radius, default), `"radius_orbit_averaged"`, `"energy"`, `"angular_momentum"` (see `quantities`), or an (N,) array of your own. |
| **per_bin** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If `True` (default), fractions are the class composition within each bin; if `False`, each class count is divided by the total number of binned orbits. |
| **n_bootstrap** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of bootstrap replicates used to estimate the uncertainty. `0` (default) skips it. Each replicate resamples the orbits with replacement; this is done exactly and cheaply by drawing the cell counts from a multinomial, so it is fast even for millions of orbits. It captures sampling noise from the finite number of orbits only, not systematic effects (e.g. integration length), and the interval collapses to zero width where a class is absent. |
| **confidence** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Central confidence level of the interval (default 0.68, ~1 sigma). |
| **seed** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*numpy.random.Generator*](https://numpy.org/doc/stable/reference/random/generator.html#numpy.random.Generator) *,* *optional* | Seed for the bootstrap. |

* **Returns:**
  **fractions** – Fractions, counts and (if requested) bootstrap bounds.
* **Return type:**
  [ClassFractions](#class-classfractions)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `edges` or `quantity` are malformed, or `confidence` is not
      in (0, 1).


#### plot_class_fractions

`plot_class_fractions(edges, per_bin=True, ax=None, quantity='radius', n_bootstrap=0, confidence=0.68, seed=None, **kwargs)`

Plot the relative frequency of each orbit class in bins.

Orbits are binned by a per-orbit quantity (the characteristic radius by
default), and the fraction of orbits belonging to each class is drawn as
a curve against it (one line per class present). See
[`fractions_by()`](#fractions_by) for the numbers behind the plot.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **edges** | *array_like* | (n_bins + 1,) monotonically increasing bin edges, in the units of the binned quantity (*physical* units for the built-in ones). |
| **per_bin** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Normalisation of the frequencies. If `True` (default), each class count in a bin is divided by the number of orbits in that bin, so the curves give the class composition within each bin (summing to 1 across classes). If `False`, counts are divided by the total number of binned orbits, so the curves give each class’s share of the whole population. |
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into. A new figure and axes are created if omitted. |
| **quantity** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* *array_like* *,* *optional* | What to bin on; see [`fractions_by()`](#fractions_by). Default `"radius"`. |
| **n_bootstrap** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | If > 0, shade the bootstrap confidence band of each curve. |
| **confidence** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Confidence level of the band (default 0.68). |
| **seed** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*numpy.random.Generator*](https://numpy.org/doc/stable/reference/random/generator.html#numpy.random.Generator) *,* *optional* | Seed for the bootstrap. |
| **\*\*kwargs** |  | Passed through to `ax.plot` for every class. Pass `color=...` to override `DEFAULT_PALETTE` for all classes at once. |

* **Returns:**
  **ax** – The axes the curves were drawn on.
* **Return type:**
  matplotlib.axes.Axes
* **Raises:**
  * [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the quantity is unavailable, or `quantity`/`edges` are
        malformed.
  * [**ImportError**](https://docs.python.org/3/builtins/exceptions.html#ImportError) – If matplotlib is not installed.


#### plot_class_histograms

`plot_class_histograms(ax=None, **kwargs)`

Bar chart of the number of orbits in each class.

Draws one bar per populated class, with the class name as a categorical
x-axis label and the bar height the number of orbits (from
[`counts()`](#counts-1)).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into. A new figure and axes are created if omitted. |
| **\*\*kwargs** |  | Passed through to `ax.bar`. Pass `color=...` to override `DEFAULT_PALETTE`. |

* **Returns:**
  **ax** – The axes the bars were drawn on.
* **Return type:**
  matplotlib.axes.Axes


#### plot_frequency_map

`plot_frequency_map(ax=None, colourmap=None, marker_size=6.0, alpha=0.8, legend=True)`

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
| **colourmap** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Name of a matplotlib colormap; each class takes the colour at its integer label, so colours are stable across plots. Defaults to `DEFAULT_PALETTE` when omitted. |
| **marker_size** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Scatter marker size (points\*\*2). |
| **alpha** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Marker opacity (helps with dense, overlapping points). |
| **legend** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Whether to draw the class legend. |

* **Returns:**
  **ax** – The axes the points were drawn on.
* **Return type:**
  matplotlib.axes.Axes
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the classification carries no frequency data.


#### compare

`compare(other)`

Compare per-particle classifications across two or more snapshots.

Particles are matched by their ID (`ids`), so only those present
in *every* classification are compared; particles missing from any one
snapshot are dropped. This is useful for tracking how orbit families
change as a system evolves, either between two snapshots or across a
whole sequence of them (e.g. to draw a multi-column
[`ClassificationComparison.plot_sankey()`](#plot_sankey)).

No temporal order is assumed: `self` is treated as the first stage
and `other` (or each element of `other`, in order) as the
subsequent stages, purely by convention – it is left to the caller to
pass them in the order they should be compared.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **other** | [*OrbitClassification*](#class-orbitclassification) *or* *iterable* *of* [*OrbitClassification*](#class-orbitclassification) | The classification(s) to compare against. A single [`OrbitClassification`](#class-orbitclassification) compares two stages (as before); an iterable of them compares `self` followed by each item, in order, producing one stage per classification. |

* **Returns:**
  **comparison** – Per-particle labels/names at each stage for the matched
  particles, a mask of which particles changed family at any point
  in the sequence, and the family transitions between consecutive
  stages.
* **Return type:**
  [ClassificationComparison](#class-classificationcomparison)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `other` is an empty iterable, if any classification carries
      no particle IDs, or if the classifications use different class
      schemes (e.g. comparing a full classification against a
      condensed one).


### *class* ClassificationComparison

`ClassificationComparison(ids, labels, names, changed, class_names)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Per-particle comparison of two or more [`OrbitClassification`](#class-orbitclassification) stages.

Produced by [`OrbitClassification.compare()`](#compare). All per-particle arrays
are aligned and indexed identically, ordered by matched particle ID.
`labels`/`names`/`class_names` hold one entry per stage, in the
order passed to [`OrbitClassification.compare()`](#compare) (`self` first, then
each `other`). `before`/`after` refer to the first and last stage
respectively, by convention only, and remain available as a convenience
for the common two-stage comparison.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ids** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (M,) particle IDs present in every stage, sorted ascending. |
| **labels** | [*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *of* [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | One (M,) array of integer class labels per stage. |
| **names** | [*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *of* [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | One (M,) array of class-name strings per stage, corresponding to `labels`. |
| **changed** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (M,) boolean, `True` where a particle’s family name differs between any two consecutive stages. |
| **class_names** | [*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *of* [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) | One label-to-name mapping per stage (used to build the transition matrices). |



#### *property* n_matched *: [int](https://docs.python.org/3/builtins/functions.html#int)*

Number of particles present in every stage.

* **Returns:**
  **n_matched** – Count of matched particles.
* **Return type:**
  [int](https://docs.python.org/3/builtins/functions.html#int)


#### *property* n_stages *: [int](https://docs.python.org/3/builtins/functions.html#int)*

Number of classification stages being compared.

* **Returns:**
  **n_stages** – `2` for a plain before/after comparison, more for a comparison
  built from an iterable of classifications.
* **Return type:**
  [int](https://docs.python.org/3/builtins/functions.html#int)


#### *property* fraction_changed *: [float](https://docs.python.org/3/builtins/functions.html#float)*

Fraction of matched particles that changed family at any point.

* **Returns:**
  **fraction_changed** – `changed.sum() / n_matched` (0.0 if no particles matched).
* **Return type:**
  [float](https://docs.python.org/3/builtins/functions.html#float)


#### *property* labels_before *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Integer class labels at the first stage (see `labels`).


#### *property* labels_after *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Integer class labels at the last stage (see `labels`).


#### *property* names_before *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Class names at the first stage (see `names`).


#### *property* names_after *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Class names at the last stage (see `names`).


#### *property* class_names_before *: [Dict](https://docs.python.org/3/library/typing.html#typing.Dict)[[int](https://docs.python.org/3/builtins/functions.html#int), [str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

Label-to-name mapping at the first stage (see `class_names`).


#### *property* class_names_after *: [Dict](https://docs.python.org/3/library/typing.html#typing.Dict)[[int](https://docs.python.org/3/builtins/functions.html#int), [str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

Label-to-name mapping at the last stage (see `class_names`).


#### transition_matrix

`transition_matrix(stage=0)`

Count matrix of family transitions between two consecutive stages.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **stage** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Index of the earlier stage in the pair to compare (`0` is `self` vs the first `other` passed to [`OrbitClassification.compare()`](#compare)). Defaults to `0`, the only valid value for a plain two-stage (before/after) comparison. |

* **Returns:**
  * **row_names** (*list of str*) – Class names of stage `stage`, one per matrix row.
  * **col_names** (*list of str*) – Class names of stage `stage + 1`, one per matrix column.
  * **matrix** (*numpy.ndarray*) – `(len(row_names), len(col_names))` integer counts, where
    `matrix[i, j]` is the number of particles classified as
    `row_names[i]` at stage `stage` and `col_names[j]` at stage
    `stage + 1`.
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `stage` does not index a valid consecutive stage pair.


#### plot_sankey

`plot_sankey(ax=None, colourmap=None, node_width=0.03, alpha=0.6, stage_labels=None)`

Draw a Sankey diagram of the family flow across two or more stages.

Draws one node column per classification stage (`self` followed, in
order, by each `other` passed to
[`OrbitClassification.compare()`](#compare)), with ribbons between every pair
of consecutive columns whose width is proportional to the number of
particles that moved from the source family to the destination
family. Node heights are the family totals within that stage, so a
family that keeps most of its members shows one dominant self-flow.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into. A new figure and axes are created if omitted. |
| **colourmap** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Name of a matplotlib colormap used to colour the families; each ribbon takes the colour of its source family. Defaults to `DEFAULT_PALETTE` when omitted. |
| **node_width** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Width of the node bars as a fraction of the horizontal span. |
| **alpha** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Opacity of the flow ribbons. |
| **stage_labels** | *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | One label per stage, drawn above its node column. Defaults to `["this", "other"]` for a two-stage comparison, or `["stage 0", "stage 1", ...]` for more stages. |

* **Returns:**
  **ax** – The axes the diagram was drawn on.
* **Return type:**
  matplotlib.axes.Axes
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `stage_labels` is given and does not have one entry per
      stage.


### classify_orbits

`classify_orbits(results, circ_thresh=0.9, freq_tol=0.01, amp_frac=0.05, resonance_max_order=5, resonance_tol=0.01, inner_outer_ratio=1.0, irregular_amp_frac=0.1, irregular_tol=0.02, irregular_max_order=6, diffusion_threshold=0.1, diffusion_drop=0.5)`

Classify the orbits in an `OrbitResults`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **results** | *lanfear.OrbitResults* | Orbits to classify. Must carry frequency data (`fundamentals`, and ideally `lines`), as produced by `analyse_family()`; it drives the 1:1:1 rosette and boxlet-resonance tests. |
| **circ_thresh** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | `circ_a` above this counts as circulation about axis `a` (a tube). |
| **freq_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | A loop whose (amplitude-active) axis fundamentals are mutually equal to within this fraction is a rosette (1:1:1); a tube is 1:1:pi (two axes share a frequency, the circulation axis differs). |
| **amp_frac** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | An axis whose leading spectral amplitude exceeds this fraction of the largest is “active” (used to ignore silent axes in the 1:1:1 test). |
| **resonance_max_order** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Maximum L1 order searched for the boxlet commensurability. Also used to corroborate the intermediate-axis (y) tube branch (see Notes). |
| **resonance_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Tolerance `\|n.w\| / max\|w\|` for accepting a boxlet resonance (and, equally, the y-tube corroboration above). |
| **inner_outer_ratio** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Long-axis (x) tubes are split by morphology (Frigo et al. 2021): using the peak-`\|y\|` ratio between an `\|x\|` centre strip and a border strip at the z=0 crossings (`x_tube_ratio`), a tube with a pinched waist (`x_tube_ratio` below this) is *inner*, else *outer*. |
| **irregular_amp_frac** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Amplitude threshold (as a fraction of an orbit’s strongest line) above which a spectral line is tested for the irregular criterion. Requires frequency data. |
| **irregular_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Relative tolerance `\|w - n.w_fund\| / max\|w_fund\|` for deciding whether a line is an integer combination of the three fundamentals. |
| **irregular_max_order** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Maximum L1 order of the integer combinations tested for the irregular criterion. |
| **diffusion_threshold** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *None* *,* *optional* | An orbit whose Laskar frequency-diffusion rate (`OrbitResults.diffusion_rate()`) exceeds this value is labelled irregular (chaotic), in addition to the spectral criterion above. The default `0.1` is conservative: regular orbits sit orders of magnitude below it, but the separation depends on the integration length, so inspect `np.log10(results.diffusion_rate())` (or run `scripts/choose_diffusion_threshold.py`) and lower it (~1e-2) to catch weakly chaotic orbits. `None` disables the cut. |
| **diffusion_drop** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | For orbits that were re-integrated for longer (see `max_extensions` in [`lanfear.orbits.analyse_family()`](orbits.md#analyse_family)), the cut is applied to the *trend*: a regular orbit’s drift falls as the window grows, so an extended orbit is irregular only if its rate is above the threshold *and* at least `diffusion_drop` times its rate before the last extension. An extended orbit whose drift is still above the threshold but falling keeps its regular label. Orbits never extended (including all orbits of a run without extension) use the plain threshold cut. |

* **Returns:**
  **classification** – Per-orbit family labels and the diagnostic quantities used to derive
  them (circulation, tube axis, planarity, resonance vector and order).
* **Return type:**
  [OrbitClassification](#class-orbitclassification)

### Notes

An orbit whose spectrum needs more than
three base frequencies is labelled `OrbitClass.IRREGULAR` (Frigo et
al. 2021), overriding the regular-family assignment: such an orbit is not
confined to a regular 3-torus and is a likely-chaotic candidate.

An orbit whose dominant circulation is about y is only accepted as
`OrbitClass.INTERMEDIATE_AXIS_TUBE` if its x and z fundamentals also
share a 1:1 lock – Carpintero & Aguilar’s own frequency-domain definition
of a y-tube. Without that lock it is instead labelled
`OrbitClass.BOXLET` if it satisfies the boxlet commensurability test
(the generic signature of a resonant box orbit elongated along the
intermediate axis, e.g. Merritt & Valluri 1999; Poon & Merritt 2001), or
`OrbitClass.PIBOX` otherwise. Either can mimic persistent L_y
circulation over a finite integration window without being a genuine (and
generically unstable) y-tube.
