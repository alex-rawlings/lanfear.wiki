# Probabilistic classification (API reference)

Measurement-error probabilities on top of [`lanfear.classify`](classification.md#module-lanfear.classify).

[`lanfear.classify.classify_orbits()`](classification.md#classify_orbits) labels each orbit by thresholding a
handful of diagnostics (circulation, hole size, frequency ratios, resonance
residuals, …) measured over a finite integration window. Each diagnostic
carries a measurement error, and an orbit whose diagnostic lies within that
error of a threshold has a label that a slightly different measurement (a
longer window, other sampling) could change. This module turns those errors
into probabilities.

The error of each diagnostic is estimated from the orbit itself, by comparing
the two halves of its integration window ([`measurement_uncertainties()`](#measurement_uncertainties)):
the angular-momentum circulation `circ_a`, the closest approach to each axis
and the axis fundamental frequencies are all measured in both halves
(`L*_mean_h1`, `rho_*_min_h1`/`_h2`, `freq_*_h1`/`_h2`), and half
their difference is the error of the full-window value. The planar (azimuthal)
and radial frequencies, which have no half-window values, take the orbit’s
largest axis-frequency error.

The errors of one orbit are correlated: a resonant orbit stays resonant in both
halves, so its frequencies differ between them along the resonance, not across
it. Each draw therefore moves all of an orbit’s half-window diagnostics
together, by one Gaussian multiple of their half-differences; only the planar
and radial frequencies get independent deviates.

[`classify_orbits_probabilistic()`](#classify_orbits_probabilistic) draws `n_draws` such copies of every
orbit and classifies each copy with
the unchanged deterministic rules (and the same thresholds, including the
inner/outer cut placed on the original population), and records how often each
label comes out. The probability of a label is that fraction: **the chance
that the deterministic rule would give the label if the diagnostics were known
exactly**, given the measurement noise of this integration. Every label scheme
of `OrbitClassification` gets one (classes, families, shapes,
boxlet types, sense, pattern resonances, regularity), with the correlations
between them kept, and the most probable label of each scheme is the
deterministic label except where more than half of the draws cross a
threshold.

What the probabilities do not include: regularity has no error model (the
spectral lines and the diffusion rate are not perturbed, so an orbit’s
regularity is that of the deterministic classification, except for the rare
orbit whose spectral test responds to the perturbed frequency scale it uses as
a tolerance); errors that the two
halves of one window cannot reveal, such as how well the potential is fitted,
chaos that sets in after the window, or a mismatch between a rule’s definition
and an orbit’s true family, are not covered either. No model is fitted, so the
probabilities of an orbit do not depend on the rest of the population.


### measurement_uncertainties

`measurement_uncertainties(results)`

Per-orbit measurement errors of the diagnostics the classifier thresholds.

Each diagnostic measured in both halves of the integration window gets half
the (signed) difference second half minus first half: its magnitude is the
error expected of the full-window value if the halves’ errors are
independent, and its direction (across the three axes) the way the
diagnostics move together.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **results** | *lanfear.OrbitResults* | Orbit results with the half-window summary columns and frequency data. |

* **Returns:**
  **errors** – `"circulation"` (N, 3): half-difference of `circ_a = |<L_a>| /
  <|L_a|>`; `"axis_distance"` (N, 3): of the closest approach to each
  axis (`rho_*_min`, length units of the results); `"frequency"`
  (N, 3): of each axis’s leading frequency magnitude (HO angular
  frequency); `"other_frequency"` (N,): the largest frequency error
  among the oscillating axes, used for the planar and radial
  frequencies. Values that could not be measured are 0.
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the results have no half-window columns or no frequency data.


### *class* ProbabilisticOrbitClassification

`ProbabilisticOrbitClassification(ids, base, n_draws, seed, label_values, label_counts, names, _id_sort_order=None)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Label probabilities of each orbit under its measurement errors.

Produced by [`classify_orbits_probabilistic()`](#classify_orbits_probabilistic). For every label scheme
(`"class"`, `"family"`, `"shape"`, `"boxlet"`, `"sense"`,
`"pattern_resonance"`, `"regularity"`) it records how many of the
`n_draws` perturbed copies of each orbit got each label; a label’s
probability is that count over `n_draws`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ids** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) particle IDs. |
| **base** | *lanfear.OrbitClassification* | The deterministic classification of the measured orbits. |
| **n_draws** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Number of perturbed copies classified. |
| **seed** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Seed of the random draws. |
| **label_values** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) | Scheme -> (K,) label values, the columns of `label_counts`. |
| **label_counts** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) | Scheme -> (N, K) number of draws giving each label. |
| **names** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) | Scheme -> {label value: name}. |
| **\_id_sort_order** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *\|* *None* |  |



#### *property* schemes *: [Tuple](https://docs.python.org/3/library/typing.html#typing.Tuple)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), ...]*

The label schemes with probabilities.


#### probabilities

`probabilities(scheme='class')`

Probability of every label of a scheme, for every orbit.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme (see [`schemes`](#property-schemes--tuplestr-); default `"class"`). |

* **Returns:**
  * **names** (*list of str*) – Label names, in column order.
  * **probabilities** (*numpy.ndarray*) – (N, K) probabilities, each row summing to 1.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[list](https://docs.python.org/3/builtins/stdtypes.html#list), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]


#### map_labels

`map_labels(scheme='class')`

Most probable label of each orbit.

Ties go to the deterministic label.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme (default `"class"`). |

* **Returns:**
  **labels** – (N,) label values.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### map_probability

`map_probability(scheme='class')`

Probability of each orbit’s most probable label.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme (default `"class"`). |

* **Returns:**
  **probability** – (N,) values in `[1 / K, 1]`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### entropy

`entropy(scheme='class')`

Shannon entropy of each orbit’s label probabilities, in bits.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme (default `"class"`). |

* **Returns:**
  **entropy** – (N,) 0 for a label every draw agrees on.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### map_names

`map_names(scheme='class')`

Names of the most probable labels.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme (default `"class"`). |

* **Returns:**
  **names** – (N,) strings.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### counts

`counts(scheme='class', particles=None)`

Expected number of orbits (or mass) with each label.

The sum of the label probabilities over the orbits, so an orbit split
between two labels contributes to both.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme (default `"class"`). |
| **particles** | *lanfear.ParticleSystem* *,* *optional* | If given, weight each orbit by its particle’s mass (matched by ID, [`lanfear.classify.particle_weights()`](classification.md#particle_weights)). |

* **Returns:**
  **counts** – Label name -> expected count (or mass), for labels with a
  non-zero expectation.
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


#### counts_uncertainty

`counts_uncertainty(scheme='class', particles=None)`

Measurement-error spread of [`counts()`](#counts).

Treating the orbits as independent, the standard deviation of the
count of a label is `sqrt(sum_i w_i^2 p_i (1 - p_i))`. It adds to,
and is independent of, the sampling error of a finite population
(see `lanfear.OrbitClassification.fractions_by()`).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme (default `"class"`). |
| **particles** | *lanfear.ParticleSystem* *,* *optional* | If given, weight each orbit by its particle’s mass. |

* **Returns:**
  **sigma** – Label name -> standard deviation of the expected count (or mass),
  for the labels of [`counts()`](#counts).
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


#### mask

`mask(label, scheme='class')`

Orbits whose most probable label is `label`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **label** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Label value or name. |
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme (default `"class"`). |

* **Returns:**
  **mask** – (N,) boolean.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### mask_confident

`mask_confident(threshold=0.8, scheme='class')`

Orbits whose most probable label has at least `threshold` probability.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **threshold** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Minimum probability (default 0.8). |
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme (default `"class"`). |

* **Returns:**
  **mask** – (N,) boolean.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### mask_ambiguous

`mask_ambiguous(threshold=0.8, scheme='class')`

Orbits whose most probable label has less than `threshold` probability.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **threshold** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Same threshold as [`mask_confident()`](#mask_confident) (default 0.8). |
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme (default `"class"`). |

* **Returns:**
  **mask** – (N,) boolean, the complement of [`mask_confident()`](#mask_confident).
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### probability_bar

`probability_bar(id=None, index=None, scheme='class')`

Label probabilities of a single orbit.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **id** | *optional* | Particle ID to look up (see `ids`). |
| **index** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Row index to look up directly, instead of `id`. |
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme (default `"class"`). |

* **Returns:**
  * **names** (*list of str*) – Label names.
  * **probabilities** (*numpy.ndarray*) – (K,) probability of each label.
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If neither or both of `id`/`index` are given, or `id` is
      not found.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[list](https://docs.python.org/3/builtins/stdtypes.html#list), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]


#### probabilities_for

`probabilities_for(label=None, mask=None, scheme='class')`

Mean label probabilities of a subset of orbits.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **label** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Select the orbits whose most probable label is this (shorthand for `mask=self.mask(label, scheme)`). |
| **mask** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | Boolean (N,) mask selecting an arbitrary subset instead. |
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme (default `"class"`). |

* **Returns:**
  * **names** (*list of str*) – Label names.
  * **probabilities** (*numpy.ndarray*) – (K,) mean probability of each label over the subset.
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If neither or both of `label`/`mask` are given, or the
      selection is empty.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[list](https://docs.python.org/3/builtins/stdtypes.html#list), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]


#### plot_probability_bar

`plot_probability_bar(id=None, index=None, label=None, mask=None, scheme='class', ax=None, **kwargs)`

Bar chart of the label probabilities of one orbit or of a subset.

Pass `id` or `index` for a single orbit ([`probability_bar()`](#probability_bar)),
or `label` or `mask` for a subset’s mean
([`probabilities_for()`](#probabilities_for)). Labels no draw gave are omitted.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **id** |  | Select a single orbit. |
| **index** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *\|* *None* | Select a single orbit. |
| **label** |  | Select a subset. |
| **mask** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *\|* *None* | Select a subset. |
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme (default `"class"`). |
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into; a new figure is created if omitted. |
| **\*\*kwargs** |  | Passed to `ax.bar`. |

* **Returns:**
  **ax** – The axes drawn on.
* **Return type:**
  matplotlib.axes.Axes


#### to_hard

The deterministic classification with the most probable labels swapped in.

Every scheme’s label array is replaced by its most probable label, so
the plotting and comparison machinery of
`OrbitClassification` can be used on them.

* **Returns:**
  **classification** – A copy of `base`.
* **Return type:**
  lanfear.OrbitClassification


### classify_orbits_probabilistic

`classify_orbits_probabilistic(results, classification=None, n_draws=32, seed=0, drop_binary_interacting=False, drop_runaways=True, **classify_kwargs)`

Label probabilities of the orbits under their measurement errors.

Draws `n_draws` copies of every orbit’s diagnostics within their
measurement errors ([`measurement_uncertainties()`](#measurement_uncertainties)), classifies each
copy with [`classify_orbits()`](classification.md#classify_orbits) and the same settings
as the deterministic classification, and counts the labels (see the module
notes for what the probabilities mean and leave out).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **results** | *lanfear.OrbitResults* | Orbits to classify, with the half-window summary columns and frequency data. |
| **classification** | *lanfear.OrbitClassification* *,* *optional* | The deterministic classification of `results` (after the drops below); computed with `classify_kwargs` if omitted. Its inner/outer cut is reused for every draw. |
| **n_draws** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of perturbed copies (default 32; probabilities are multiples of `1 / n_draws`). Each costs one classification of the population. |
| **seed** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Seed of the random draws (default 0). |
| **drop_binary_interacting** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Remove the orbits flagged by `OrbitResults.binary_interacting` first (default False). |
| **drop_runaways** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Remove the orbits flagged by `OrbitResults.runaway` first (default True, as [`classify_orbits()`](classification.md#classify_orbits)). |
| **\*\*classify_kwargs** |  | Passed to [`classify_orbits()`](classification.md#classify_orbits) for the deterministic classification and every draw. Use the same values as for a `classification` passed in. |

* **Returns:**
  **classification** – The label counts of every scheme.
* **Return type:**
  [ProbabilisticOrbitClassification](#class-probabilisticorbitclassification)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `n_draws` is not in `[1, 65535]`, the results lack the
      half-window columns or frequency data, or `classification` does
      not match `results`.
