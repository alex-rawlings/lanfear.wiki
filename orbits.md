# Orbit integration

Orbit integration driver with MPI (mpi4py) particle decomposition.

Orbits are independent, so the work is split over MPI ranks: rank `root`
broadcasts the potential, scatters the initial states, each rank integrates
its share with the C++/OpenMP batch routine, and the results are gathered back
to `root`.

Without mpi4py, or with a single rank, everything runs locally. Launch a
parallel run with e.g.:

```default
srun -n 64 python my_analysis.py      # SLURM
mpirun -n 64 python my_analysis.py
```

and set `OMP_NUM_THREADS` for per-rank threading (hybrid MPI+OpenMP).

A potential with a non-zero `pattern_speed` (see
`lanfear.ParticleSystem.prepare()`) rotates rigidly at that angular
velocity. Orbits are integrated in the inertial frame, but every per-orbit
quantity (summary columns, frequencies, trajectories) is measured in the frame
co-rotating with the figure, where the potential is static. The `energy*`
columns hold the Jacobi integral `E_J = E - Omega . L`, which equals the
energy when the figure is static.

The exception is the `Lin_*` columns: the mean (`Lin_x_mean`, …) and
second moments (`Lin_xx`, `Lin_xy`, …) of the inertial angular momentum
`x x v`, in inertial components. These match the analysis frame at t = 0, so
the columns can be projected onto any fixed direction in that frame, such as a
net spin measured from the particles. For a static figure they equal the
`L*_mean` columns.


### *class* OrbitResults

`OrbitResults(ids, summary, columns, time_unit, length_unit, n_periods, n_samples, initial_radius, fundamentals, lines, diffusion, planar_lines, n_periods_used=None, diffusion_previous=None, source_file=None, n_max=None, l_max=None, particle_type=None, centring=None, binary_semimajor_axis=None, binary_interaction_factor=1.0, pattern_speed=None, pattern_speed_sigma=None, orientation=None, system_radius=None, runaway_factor=10.0, frame=None, references=<factory>)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Per-orbit integration/analysis results (populated on the root rank only).

`fundamentals`, `lines` and `diffusion` hold the frequency data used
by the classification. Frequencies are signed angular frequencies in HO
units (the sign gives the sense of circulation); divide by `time_unit`
for physical units.

For a rotating potential (non-zero `pattern_speed`), everything is
measured in the co-rotating frame and the `energy*` columns hold the
Jacobi integral (see [`lanfear.orbits`](#module-lanfear.orbits)).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ids** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) particle IDs. |
| **summary** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, len(SUMMARY_COLUMNS)) per-orbit summary rows. |
| **columns** | *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Column names for `summary` (see `SUMMARY_COLUMNS`). |
| **time_unit** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | HO-time -> physical-time conversion factor. |
| **n_periods** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Number of orbital periods integrated. |
| **n_samples** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Number of samples per orbit. |
| **fundamentals** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) signed fundamental frequency per axis (HO units). |
| **lines** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3, n_lines, 2) leading (freq, amp) spectral lines. |
| **diffusion** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) Laskar frequency-diffusion rate per axis, `\|w2 - w1\| / \|w1\|` with `w1`/`w2` the leading frequencies of the first/second half of the integration (NaN where it could not be measured). See [`diffusion_rate`](#diffusion_rate). |
| **planar_lines** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3, n_lines, 2) leading signed (freq, amp) lines of the planar position signals about each axis, `y + i z` (about x), `z + i x` (about y) and `x + i y` (about z), DC removed. A loop circulating about an axis in the sense of positive `L` there has a positive leading line; a box has comparable lines at `+w` and `-w`. For the plane perpendicular to the pattern speed, the inertial-frame spectrum is this one shifted by exactly `+\|Omega_p\|`. |
| **n_periods_used** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) periods each orbit was actually integrated for. Equals `n_periods` except for orbits extended because their frequency drift was high (see [`analyse_family()`](#analyse_family)). Only set when extension was enabled. |
| **diffusion_previous** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) [`diffusion_rate()`](#diffusion_rate) of each extended orbit at the integration length *before* its last extension (NaN for orbits never extended). Comparing it with the current rate tells drift that is falling with the window (a regular orbit) from drift that is not (chaos); see [`lanfear.classify.classify_orbits()`](classification.md#classify_orbits). |
| **length_unit** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | HO-length -> physical-length conversion factor (the scale radius). A radius in HO units becomes physical when multiplied by this. |
| **initial_radius** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) instantaneous radius of each orbit at integration start, i.e. the snapshot radius from the galaxy centre, in HO units. |
| **source_file** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Path of the particle-data file the orbits were drawn from. |
| **n_max** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Radial truncation order used to build the potential’s SCF expansion. |
| **l_max** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Angular truncation order used to build the potential’s SCF expansion. |
| **particle_type** | *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Species label(s) that were integrated (e.g. `("STAR",)`). |
| **centring** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | The centring selector (see `ParticleSystem.recentre()`) used to recentre the particle system before integration. |
| **binary_semimajor_axis** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Semimajor axis of the central SMBH binary (physical length units), set by [`analyse_family()`](#analyse_family) when the potential holds a bound two-BH binary; None otherwise. Drives [`binary_interacting`](#property-binary_interacting--ndarray). |
| **binary_interaction_factor** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | An orbit is binary-interacting if its pericentre is below this many binary semimajor axes (default 1). May be changed after integration; [`binary_interacting`](#property-binary_interacting--ndarray) is recomputed on access. |
| **pattern_speed** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (3,) angular velocity of the figure the orbits were integrated in (physical units, velocity unit / length unit); all zero for a static potential (None also means static). |
| **orientation** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | How the axis signs were fixed before integration (`lanfear.ParticleSystem.orientation`): `"pattern"` or `"spin"` (+z along the pattern speed or the net spin, +x along the net `L_x`), or None (arbitrary signs). It sets what a positive circulation sense means. |
| **pattern_speed_sigma** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (3,) 1-sigma uncertainty of each component of `pattern_speed` (same units), inherited from the potential (`lanfear.ParticleSystem.pattern_speed_sigma`). `None` when the pattern speed was not estimated (given explicitly, or static by choice). |
| **system_radius** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Reference size of the integrated system (HO units): the 99.9th percentile of the orbits’ initial radii, recorded by [`analyse_family()`](#analyse_family). Drives [`runaway`](#property-runaway--ndarray); if None (results not built by [`analyse_family()`](#analyse_family)) it is computed from `initial_radius` on access. |
| **runaway_factor** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | An orbit is a runaway if its maximum radius exceeds this many times the larger of its initial radius and `system_radius` (default 10). May be changed after integration; [`runaway`](#property-runaway--ndarray) is recomputed on access. |
| **frame** | *lanfear.Frame* *,* *optional* | The analysis frame of the particles the orbits were started from, relative to the snapshot (`lanfear.ParticleSystem.frame`), recorded by [`analyse_family()`](#analyse_family). `None` if unknown. |
| **references** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *,* *optional* | Rotation-sense references (`SpinReference` or local `ProfileReference`), by name (see [`add_reference()`](#add_reference) and [`rotation_sense()`](#rotation_sense)). Empty by default. |



#### column

`column(name)`

Return the named summary column.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **name** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | A column name from `SUMMARY_COLUMNS`. |

* **Returns:**
  **values** – (N,) values of that column.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)
* **Raises:**
  [**KeyError**](https://docs.python.org/3/builtins/exceptions.html#KeyError) – If these results have no such column (e.g. they were written by a
      version of lanfear with another summary layout).


#### *property* period_physical *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Estimated orbital period of each particle in physical time units.

* **Returns:**
  **period** – (N,) orbital periods in physical units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* ok *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Boolean mask of orbits that integrated successfully.

* **Returns:**
  **mask** – (N,) True where the integration status is 0.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* frequency_ratios *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Ratios of the fundamental frequencies (a classification building block).

* **Returns:**
  **ratios** – (N, 2) `|w_x|/|w_z|` and `|w_y|/|w_z|`; NaN where a denominator
  vanishes (e.g. an axis with no oscillation).
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* binary_interacting *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Boolean mask of orbits whose pericentre reaches the SMBH binary.

An orbit is flagged when its pericentre `r_peri` is below
`binary_interaction_factor * binary_semimajor_axis`. Such an orbit
would be scattered by the binary, so its label is not trustworthy;
remove these orbits with [`drop_binary_interacting()`](#drop_binary_interacting).

* **Returns:**
  **mask** – (N,) True where the orbit is binary-interacting. All False when no
  bound binary was recorded (`binary_semimajor_axis` is None
  or infinite).
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* runaway *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Boolean mask of orbits that run away from the system.

An orbit is flagged when its maximum radius (`r_max`) exceeds
`runaway_factor` times the larger of its initial radius and
`system_radius`. Such orbits leave the region the potential was
fitted to, so their labels are meaningless. The classifiers drop them
by default; [`drop_runaways()`](#drop_runaways) removes them from the results.

* **Returns:**
  **mask** – (N,) True where the orbit runs away.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* body_periods_integrated *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Number of body-frame periods each orbit was integrated for.

`t_total / body_period`. For a rotating figure, the window is
lengthened (`max_body_period_factor` of [`analyse_family()`](#analyse_family)) so
this is at least `n_periods / sqrt(2)`, unless the orbit is so close
to corotation that the lengthening hit its cap; those orbits have the
least reliable labels.

* **Returns:**
  **cycles** – (N,) body-frame periods covered; 0 at exact corotation (infinite
  body-frame period), NaN for failed orbits.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* pattern_speed_ho *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

The pattern speed in HO units (rad / HO time).

* **Returns:**
  **omega** – (3,) angular velocity in the units of `fundamentals`; all
  zero for a static potential (or when `pattern_speed` is None).
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### pattern_axis

`pattern_axis(max_tilt_deg=5.0)`

The principal axis the figure rotates about, and its signed rate.

The exact frame conversions ([`azimuthal_frequency()`](#azimuthal_frequency),
[`azimuth_net()`](#azimuth_net)) hold for rotation about one body axis. The pattern
speed of an aligned system lies along a principal axis up to the
alignment noise (a fraction of a degree), which is ignored.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **max_tilt_deg** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Largest accepted angle between the pattern speed and its nearest principal axis (default 5 degrees). |

* **Returns:**
  **axis** – `(a, omega_a)`: the axis index (0=x, 1=y, 2=z) and the signed
  pattern speed about it (HO units); None for a static potential.
* **Return type:**
  [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple) of ([int](https://docs.python.org/3/builtins/functions.html#int), [float](https://docs.python.org/3/builtins/functions.html#float)) or None
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the pattern speed is tilted from every principal axis by more
      than `max_tilt_deg`.


#### *property* frequency_resolution *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Frequency resolution `2 pi / t_total` of each orbit’s window (HO).

A frequency below about this cannot be told from zero: it completes
less than one cycle in the window. Windows lengthened for a rotating
figure (or extended for diffusion) have a finer resolution.

* **Returns:**
  **resolution** – (N,) angular frequency, HO units; NaN for failed orbits.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### resolved

`resolved(frequency, k=1.0)`

Whether frequencies complete at least `k` cycles in each window.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **frequency** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (N,) or (N, m) angular frequencies (HO units, any sign), one row per orbit; e.g. [`azimuthal_frequency()`](#azimuthal_frequency) or the `radial_frequency` column. |
| **k** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Minimum number of cycles in the window (default 1; e.g. 3 for a frequency used to identify resonances). |

* **Returns:**
  **mask** – Same shape as `frequency`; True where
  `|frequency| >= k * frequency_resolution`. False for NaN
  frequencies and failed orbits.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### azimuth_net

`azimuth_net(frame='body')`

Signed angle swept about each principal axis over the window.

The `phi_x_net`/`phi_y_net`/`phi_z_net` summary columns (body
frame). In the inertial frame the angle about the pattern-speed axis
grows by exactly `Omega_p t_total`; about the other two axes it is not
defined (the axes themselves turn), so those are NaN.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **frame** | *{"body"* *,*  *"inertial"}* *,* *optional* | Frame of the angle (identical for a static potential). |

* **Returns:**
  **phi** – (N, 3) swept angle (rad); NaN for failed orbits.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### winding_circulation

How steadily each orbit winds about each principal axis.

`|phi_net| / phi_range` per axis (body frame): the net swept angle
over the spread of the unwrapped angle. It is 1 for an orbit that
circulates about the axis and small for a box or a librating orbit,
however slowly the orbit circulates.

In a tumbling figure a precessing box can also read close to 1. It
winds slowly compared with its radial motion and has no hole
([`hole_fraction()`](#hole_fraction)), which tells it apart from a tube.

* **Returns:**
  **circulation** – (N, 3) ratio in [0, 1]; NaN for failed orbits or no angular motion.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### hole_fraction

Minimum distance from each principal axis, relative to the orbit size.

`rho_a_min / r_mean` per axis (`rho_*_min` columns, body frame). A
tube keeps clear of the axis it circulates about (a large hole); a box
passes close to the centre, so all three are small. Holes alone do not
identify tubes (resonant boxlets such as bananas avoid the centre too),
but together with [`winding_circulation()`](#winding_circulation) they separate a tube from
a box that precesses steadily in a tumbling figure.

* **Returns:**
  **fraction** – (N, 3) hole size in units of the mean radius; NaN for failed
  orbits.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### spectral_asymmetry

Amplitude asymmetry of each planar spectrum (diagnostic only).

`(A+ - A-) / (A+ + A-)` with `A+`/`A-` the strongest positive-
and negative-frequency lines of `planar_lines`. It is ~0 for a box
(mirror-symmetric lines), but for a loop it measures the axis ratio of
the loop rather than circulation, and the sidebands of a long-axis tube
can dominate its circulation line, so it is *not* a circulation
criterion; see [`winding_circulation()`](#winding_circulation).

* **Returns:**
  **asymmetry** – (N, 3) values in [-1, 1]; NaN without planar lines of either sign.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### azimuthal_frequency

`azimuthal_frequency(frame='body', k=1.0)`

Signed circulation (azimuthal) frequency about each principal axis.

The planar line (`planar_lines`) closest to the winding rate
`phi_net / t_total` ([`azimuth_net()`](#azimuth_net)). The winding rate locates
the circulation line to within about half the frequency resolution;
the line then gives its refined value (the strongest line can be a
sideband, e.g. for long-axis tubes). Where no line lies within `k`
frequency resolutions of the winding rate, the winding rate itself is
returned.

For a rotating figure the inertial-frame frequency about the
pattern-speed axis is the body-frame one plus the pattern speed; about
the other two axes it is not defined.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **frame** | *{"body"* *,*  *"inertial"}* *,* *optional* | Frame of the frequency (identical for a static potential). |
| **k** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Search radius around the winding rate, in frequency resolutions. |

* **Returns:**
  **frequency** – (N, 3) signed angular frequency (HO units; positive for winding in
  the sense of positive `L` about the axis); NaN for failed orbits
  and, in the inertial frame of a rotating figure, about the two axes
  other than the pattern-speed axis.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### pattern_speed_ratio

`pattern_speed_ratio(min_circulation=0.5)`

Per-orbit ratio of the pattern speed to the orbit’s own rotation.

`epsilon = |Omega_p| / |Omega_phi|` with `Omega_phi` the
inertial-frame azimuthal frequency about the pattern-speed axis
([`azimuthal_frequency()`](#azimuthal_frequency)): ~0 for an orbit much faster than the
pattern, ~1 at corotation and infinite for a pattern-locked orbit. It
is undefined for orbits that do not circulate about that axis.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **min_circulation** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Orbits whose [`winding_circulation()`](#winding_circulation) about the pattern-speed axis is below this get NaN (default 0.5). |

* **Returns:**
  **ratio** – (N,) `epsilon`; all zero for a static potential, NaN for failed
  and non-circulating orbits.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### pattern_locked

`pattern_locked(tol=0.001)`

Boolean mask of orbits that barely move in the inertial frame.

In the co-rotating frame such an orbit just rotates backwards at
`-Omega_p`. It is flagged when its inertial azimuthal frequency about
the pattern-speed axis is below `tol` times `|Omega_p|`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Locking tolerance, as a fraction of `\|Omega_p\|` (default 1e-3). |

* **Returns:**
  **mask** – (N,) True where the orbit is pattern-locked; all False for a static
  potential.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### select

`select(mask)`

Return a new OrbitResults holding only the selected orbits.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **mask** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) boolean mask or integer index array selecting orbits. |

* **Returns:**
  **results** – The selected orbits, with all per-orbit arrays subset consistently
  and the metadata carried over.
* **Return type:**
  [OrbitResults](#class-orbitresults)


#### add_reference

`add_reference(reference, overwrite=False)`

Store a rotation-sense reference under its name.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **reference** | *lanfear.SpinReference* *or* *lanfear.ProfileReference* | Built from the particles these orbits were started from (see `lanfear.ParticleSystem.reference_spin()` and `lanfear.reference_spin_profile()`). |
| **overwrite** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Replace a stored reference of the same name (default False). |

* **Returns:**
  **reference** – The stored reference.
* **Return type:**
  lanfear.SpinReference or lanfear.ProfileReference
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the reference is not in the frame of these orbits (see
      `frame`), or the name is taken and `overwrite` is False.


#### inertial_angular_momentum

Moments of each orbit’s inertial angular momentum.

* **Returns:**
  * **mean** (*numpy.ndarray*) – (N, 3) `<L>` (HO units, analysis-frame components).
  * **second** (*numpy.ndarray*) – (N, 3, 3) `<L L^T>`.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]


#### circulation_coherence

Per-orbit coherence `|<L>| / sqrt(tr <L L^T>)` in [0, 1].

About 1 for an orbit that circulates steadily about a fixed axis and
about 0 for one with no net circulation (a box). The same in every
frame. NaN where `<L L^T>` vanishes.

* **Returns:**
  **coherence** – (N,) coherence.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### reference_cosine

`reference_cosine(reference)`

Cosine of the angle between each orbit’s `<L>` and a reference.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **reference** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *lanfear.SpinReference* *or* *lanfear.ProfileReference* | A stored reference’s name, or a reference in these orbits’ frame. A local reference is evaluated at each orbit’s `r_mean`. |

* **Returns:**
  **cosine** – (N,) `<L> . n / |<L>|`; NaN where `<L>` vanishes.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### reference_sign_consistency

`reference_sign_consistency(reference)`

Whether `L . n` keeps its sign: `<L> . n / sqrt(n^T <L L^T> n)`.

+1 or -1 if `L . n` never changes sign. A diagnostic only: an orbit
circulating almost perpendicular to `n` can still score 1 (see
[`reference_cosine()`](#reference_cosine) for the alignment).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **reference** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *lanfear.SpinReference* *or* *lanfear.ProfileReference* | A stored reference’s name, or a reference in these orbits’ frame. A local reference is evaluated at each orbit’s `r_mean`. |

* **Returns:**
  **consistency** – (N,) value in [-1, 1]; NaN where `L . n` is always zero.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### rotation_sense

`rotation_sense(reference, coherence_min=0.2, perpendicular=0.5)`

Per-orbit `RotationSense` relative to a reference.

In order: `UNDEFINED` where the reference’s spin is not significant
(for a local reference, at the orbit’s radius); `NONE` for failed
orbits and those with
[`circulation_coherence()`](#circulation_coherence) below `coherence_min`;
`PERPENDICULAR` if `|cos theta| < perpendicular`
([`reference_cosine()`](#reference_cosine)); otherwise `CO` (`cos theta > 0`) or
`COUNTER`. Applies to every orbit, boxes included, and is independent
of the loop `sense` of [`lanfear.classify.classify_orbits()`](classification.md#classify_orbits).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **reference** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *lanfear.SpinReference* *or* *lanfear.ProfileReference* | A stored reference’s name, or a reference in these orbits’ frame. A local reference is evaluated at each orbit’s `r_mean`. |
| **coherence_min** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Coherence below which an orbit has no net circulation (default `DEFAULT_COHERENCE_MIN`, 0.2). |
| **perpendicular** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *None* *,* *optional* | `\|cos theta\|` below which an orbit is `PERPENDICULAR` (default 0.5: 60 to 120 degrees). None disables the class. |

* **Returns:**
  **sense** – (N,) `RotationSense` values (int8).
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### drop_binary_interacting

Return these results without the binary-interacting orbits.

* **Returns:**
  **results** – A new OrbitResults excluding every orbit flagged by
  [`binary_interacting`](#property-binary_interacting--ndarray) (all orbits if no binary was recorded).
* **Return type:**
  [OrbitResults](#class-orbitresults)


#### drop_runaways

Return these results without the runaway orbits.

* **Returns:**
  **results** – A new OrbitResults excluding every orbit flagged by
  [`runaway`](#property-runaway--ndarray). The system radius is fixed to the value used for
  the flag, so the remaining orbits stay unflagged.
* **Return type:**
  [OrbitResults](#class-orbitresults)


#### diffusion_rate

`diffusion_rate(amp_frac=0.05)`

Per-orbit Laskar frequency-diffusion rate (a chaos indicator).

The rate of an axis is `|w2 - w1| / |w1|`, comparing the leading
frequency in the first and second halves of the integration. It is
~0 (numerical noise) for regular orbits and grows for chaotic ones. The
per-orbit value is the maximum over the axes that actually oscillate:
an axis whose leading-line amplitude is below `amp_frac` of the
strongest axis is ignored, as its frequency is noise-dominated.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **amp_frac** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Relative amplitude below which an axis is treated as inactive. |

* **Returns:**
  **rate** – (N,) diffusion rate; NaN where no active axis has a valid value.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### to_dict

Flatten the results into a `name -> array` dictionary.

* **Returns:**
  **data** – One entry per summary column plus `"id"`,
  `"freq_x"`/`"freq_y"`/`"freq_z"` and
  `"diffusion_x"`/`"diffusion_y"`/`"diffusion_z"`, and (when
  present) `"n_periods_used"` and `"diffusion_previous"`, and
  `"binary_interacting"` (see [`binary_interacting`](#property-binary_interacting--ndarray)),
  `"runaway"` (see [`runaway`](#property-runaway--ndarray)) and
  `"body_periods_integrated"` (see
  [`body_periods_integrated`](#property-body_periods_integrated--ndarray)),
  `"planar_freq_x"`/`"planar_freq_y"`/`"planar_freq_z"`
  (leading planar lines), `"winding_circulation_*"` and
  `"azimuthal_frequency_*"` (body frame; see
  [`winding_circulation()`](#winding_circulation) and [`azimuthal_frequency()`](#azimuthal_frequency)), and
  `"pattern_speed_ratio"` and `"pattern_locked"` (default
  arguments).
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


#### save

`save(path)`

Write these results to a compact `.npz` file.

Saves everything needed to rebuild the [`OrbitResults`](#class-orbitresults), including
its metadata, so [`load()`](#classmethod-load) can resume the analysis without
re-integrating. The archive is uncompressed, with the large per-orbit
arrays stored as float32, which keeps it small and fast to load.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **path** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* [*os.PathLike*](https://docs.python.org/3/library/os.html#os.PathLike) | Destination file. A `.npz` suffix is appended by NumPy if absent. |

* **Returns:**
  **path** – The path written (with the `.npz` suffix NumPy uses).
* **Return type:**
  [str](https://docs.python.org/3/builtins/stdtypes.html#str)


#### *classmethod* load

`load(path)`

Reconstruct an [`OrbitResults`](#class-orbitresults) saved by [`save()`](#save).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **path** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* [*os.PathLike*](https://docs.python.org/3/library/os.html#os.PathLike) | A `.npz` file written by [`save()`](#save). |

* **Returns:**
  **results** – The reconstructed results.
* **Return type:**
  [OrbitResults](#class-orbitresults)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the file is not a lanfear `OrbitResults` archive.


#### classify

`classify(**kwargs)`

Classify these orbits into families.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **\*\*kwargs** |  | Passed through to [`lanfear.classify.classify_orbits()`](classification.md#classify_orbits). |

* **Returns:**
  **classification** – The per-orbit family labels and diagnostics.
* **Return type:**
  [lanfear.classify.OrbitClassification](classification.md#class-orbitclassification)


#### classify_probabilistic

`classify_probabilistic(**kwargs)`

Label probabilities of these orbits under their measurement errors.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **\*\*kwargs** |  | Passed through to [`lanfear.probabilistic_classify.classify_orbits_probabilistic()`](probabilistic.md#classify_orbits_probabilistic) (e.g. `n_draws=`, or any [`classify_orbits()`](classification.md#classify_orbits) setting). |

* **Returns:**
  **classification** – Per-orbit probabilities of every label scheme.
* **Return type:**
  lanfear.ProbabilisticOrbitClassification


### analyse_states

`analyse_states(scf, states, n_periods=50, n_samples=8192, abs_tol=1e-10, rel_tol=1e-09, n_lines=4, comm='auto', root=0, progress=True, pattern_speed=None, max_body_period_factor=8)`

Integrate and frequency-analyse HO-unit states, MPI-distributed.

Integrates each orbit and extracts the leading `n_lines` spectral lines
per axis (the frequency data that drives classification), and as many
signed lines of the planar signal about each axis. With a non-zero
`pattern_speed` the potential rotates rigidly: orbits are integrated in
the inertial frame and analysed in the co-rotating frame (see
[`lanfear.orbits`](#module-lanfear.orbits)). Under MPI the orbits are shuffled (with a fixed
permutation) before being split across ranks, so spatially ordered input
does not leave one rank with all the expensive orbits; the outputs are
returned in the input order.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scf** | *lanfear._core.SCFPotential* *or* *lanfear._core.MiyamotoNagaiBasisPotential* | The C++ potential; need only be valid on `root` (it is broadcast). |
| **states** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *or* *None* | (N, 6) inertial initial states in HO units; need only be valid on `root`. |
| **n_periods** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of orbital periods to integrate. |
| **n_samples** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of uniform samples per orbit. |
| **abs_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Absolute tolerance of the adaptive integrator. |
| **rel_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Relative tolerance of the adaptive integrator. |
| **n_lines** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of leading spectral lines extracted per axis. |
| **comm** | *None* *,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *, or* *mpi4py.MPI.Comm* *,* *optional* | Communicator selector (see `_resolve_comm()`). |
| **root** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Rank holding the inputs and receiving the result. |
| **progress** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If True (default), the C++ core prints `"<X>% of particles integrated"` every 10% of orbits. Under MPI only the `root` rank reports (on its own share of the orbits) to avoid interleaved output from every rank. |
| **pattern_speed** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | (3,) angular velocity of the figure in HO units (rad / HO time); need only be valid on `root`. None (default) or zero for a static potential. |
| **max_body_period_factor** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | For a rotating figure, each orbit’s window is lengthened by a power of two (at most this) so that it spans at least `n_periods / sqrt(2)` body-frame periods as well as `n_periods` inertial ones, with `n_samples` raised alike (see [`OrbitResults.body_periods_integrated`](#property-body_periods_integrated--ndarray)). 1 disables the lengthening. |

* **Returns:**
  * **summary** (*numpy.ndarray or None*) – (N, len(SUMMARY_COLUMNS)) dynamics summary on `root`.
  * **fundamentals** (*numpy.ndarray or None*) – (N, 3) fundamental frequencies on `root`.
  * **lines** (*numpy.ndarray or None*) – (N, 3, n_lines, 2) leading spectral lines on `root`.
  * **diffusion** (*numpy.ndarray or None*) – (N, 3) Laskar frequency-diffusion rate per axis on `root` (see
    `OrbitResults.diffusion`).
  * **planar_lines** (*numpy.ndarray or None*) – (N, 3, n_lines, 2) signed planar-signal lines on `root` (see
    `OrbitResults.planar_lines`). All five are None on non-root
    ranks.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None, [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None, [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None, [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None, [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None]


### analyse_family

`analyse_family(potential, particles, family='STAR', n_periods=50, n_samples=8192, abs_tol=1e-10, rel_tol=1e-09, n_lines=4, comm='auto', root=0, progress=True, max_extensions=0, extension_factor=2.0, diffusion_threshold=0.1, diffusion_drop=0.5, binary_interaction_factor=1.0, runaway_factor=10.0, max_body_period_factor=8, references=None, reference_particles=None)`

Integrate and frequency-analyse every particle of the given family.

Returns an [`OrbitResults`](#class-orbitresults) with the per-orbit summary, the
fundamentals and spectral lines, and the Laskar frequency `diffusion`
(the drift between the two halves of the integration).

Orbits whose diffusion rate exceeds `diffusion_threshold` can be
re-integrated `extension_factor` times longer, up to `max_extensions`
times. A regular orbit’s drift falls quickly as the window grows, a
chaotic orbit’s does not: an orbit whose rate has not fallen below
`diffusion_drop` times its previous value is chaotic and is not extended
again.

If `potential` rotates (non-zero `potential.pattern_speed`), each orbit
is analysed in the co-rotating frame (see [`lanfear.orbits`](#module-lanfear.orbits)).

Orbits that reach a bound SMBH binary ([`OrbitResults.binary_interacting`](#property-binary_interacting--ndarray))
and orbits that leave the system ([`OrbitResults.runaway`](#property-runaway--ndarray)) are kept
but flagged.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **potential** | [*SCFPotential*](potentials.md#class-scfpotential) *,* [*MiyamotoNagaiBasisPotential*](potentials.md#class-miyamotonagaibasispotential) *or* [*MultiComponentPotential*](potentials.md#class-multicomponentpotential) | The analytical potential; need only be valid on `root`. |
| **particles** | [*ParticleSystem*](particle_system.md#class-particlesystem) *or* *None* | The particle system; need only be valid on `root`. |
| **family** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Species label(s) to integrate (default `"STAR"`). |
| **n_periods** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of orbital periods to integrate. |
| **n_samples** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of uniform samples per orbit. |
| **abs_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Absolute tolerance of the adaptive integrator. |
| **rel_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Relative tolerance of the adaptive integrator. |
| **n_lines** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of leading spectral lines extracted per axis. |
| **comm** | *None* *,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *, or* *mpi4py.MPI.Comm* *,* *optional* | Communicator selector (see `_resolve_comm()`). |
| **root** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Rank holding the inputs and receiving the result. |
| **progress** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If True (default), the C++ core prints `"<X>% of particles integrated"` every 10% of orbits (root rank only under MPI). |
| **max_extensions** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Maximum number of times to extend high-drift orbits. The default `0` disables extension. Round `k` integrates the still-undecided orbits for `n_periods * extension_factor**k` periods. |
| **extension_factor** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Factor (> 1) by which the integration length grows each round. The number of samples grows in proportion, keeping the sampling interval. |
| **diffusion_threshold** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Orbits with a diffusion rate ([`OrbitResults.diffusion_rate()`](#diffusion_rate)) above this are extended. Use the value you will classify with. |
| **diffusion_drop** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | An extended orbit whose rate is at least this fraction of its previous rate is judged chaotic and not extended further. For a regular orbit the rate falls by roughly `extension_factor**-2` on extension, so this should sit well above that (0.5 for the default factor of 2). |
| **binary_interaction_factor** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Orbits with pericentre below this many binary semimajor axes are flagged as binary-interacting (default 1). Ignored without a bound binary. |
| **runaway_factor** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Orbits whose maximum radius exceeds this many times the larger of their initial radius and the system radius (99.9th percentile of the initial radii) are flagged as runaways (default 10). |
| **max_body_period_factor** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | For a rotating figure, near corotation an orbit’s body-frame period (summary column `body_period`) is much longer than its inertial period. Each window is lengthened by the power of two (at most this factor) nearest to `body_period / period`, with `n_samples` scaled alike. 1 disables the lengthening; ignored for a static potential. |
| **references** | *sequence* *,* *optional* | Rotation-sense references to store on the results (see [`OrbitResults.add_reference()`](#add_reference)): `ReferenceSpec` (or its text form, see `parse()`), built from `reference_particles` and `potential` before integrating, or references already built. None (default) stores none. |
| **reference_particles** | [*ParticleSystem*](particle_system.md#class-particlesystem) *,* *optional* | The particles `references` specs are measured from (default `particles`). Pass the whole prepared system when `particles` is a subset, e.g. one radial range or family; it must be in the same frame. Need only be valid on `root`. |

* **Returns:**
  **results** – Per-orbit results (with frequency data) on `root`; None on other ranks.
  When `max_extensions > 0` it also carries `n_periods_used` and
  `diffusion_previous`.
* **Return type:**
  [OrbitResults](#class-orbitresults) or None
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – On `root` if `particles` is None, no particles match `family`
      or a reference cannot be built or is in another frame, or on any rank
      if `max_extensions` > 0 and `extension_factor` <= 1 or
      `diffusion_drop` <= 0.


### *class* ParticleTrajectory

`ParticleTrajectory(particle_id, pos, vel, energy, time, status, pattern_speed=None)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

The phase-space trajectory of a single particle.

Re-integrates one particle on demand and keeps its trajectory, in physical
units. For a rotating potential the trajectory is recorded in the
co-rotating frame. As in [`analyse_family()`](#analyse_family), the window of a rotating
figure may be lengthened near corotation, so the arrays may hold a multiple
of `n_samples` samples.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particle_id** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* *None* | Identifier of the particle this trajectory belongs to. |
| **pos** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n_samples, 3) co-rotating-frame positions in physical length units, uniformly sampled in time. |
| **vel** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n_samples, 3) co-rotating-frame velocities `d pos / dt` in physical velocity units, sampled at the same times as `pos`. |
| **energy** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n_samples,) Jacobi integral `0.5 \|vel\|^2 + Phi - 0.5 \|Omega x pos\|^2` (the specific orbital energy `0.5 \|v\|^2 + Phi` for a static potential) in physical units (velocity unit squared, e.g. (km/s)^2), sampled at the same times as `pos`. It is conserved along the orbit. |
| **time** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n_samples,) physical times at which `pos` was sampled. |
| **status** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Integrator status (0 ok, 1 period estimate failed, 2 NaN encountered); `pos`/`vel`/`energy`/`time` may be short or empty when non-zero. |
| **pattern_speed** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (3,) angular velocity of the figure (physical units); all zero (default) for a static potential. |



#### *classmethod* integrate

`integrate(potential, pos_phys, vel_phys, particle_id=None, n_periods=50, n_samples=2000, abs_tol=1e-10, rel_tol=1e-09)`

Integrate one particle and keep its trajectory.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **potential** | [*SCFPotential*](potentials.md#class-scfpotential) *,* [*MiyamotoNagaiBasisPotential*](potentials.md#class-miyamotonagaibasispotential) *or* [*MultiComponentPotential*](potentials.md#class-multicomponentpotential) | The analytical potential to integrate in (rotating at its `pattern_speed`). |
| **pos_phys** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) particle position in physical length units. |
| **vel_phys** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) particle (inertial) velocity in physical velocity units. |
| **particle_id** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Identifier to attach to the trajectory (for labelling plots). |
| **n_periods** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of orbital periods to integrate. |
| **n_samples** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of uniformly time-spaced trajectory samples to keep. |
| **abs_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Absolute tolerance of the adaptive integrator. |
| **rel_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Relative tolerance of the adaptive integrator. |

* **Returns:**
  **trajectory** – The integrated trajectory, in physical units.
* **Return type:**
  [ParticleTrajectory](#class-particletrajectory)


#### *classmethod* from_particles

`from_particles(potential, particles, particle_id, **kwargs)`

Integrate the trajectory of one particle picked out of a system.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **potential** | [*SCFPotential*](potentials.md#class-scfpotential) *,* [*MiyamotoNagaiBasisPotential*](potentials.md#class-miyamotonagaibasispotential) *or* [*MultiComponentPotential*](potentials.md#class-multicomponentpotential) | The analytical potential to integrate in. |
| **particles** | [*ParticleSystem*](particle_system.md#class-particlesystem) | The system to look `particle_id` up in. |
| **particle_id** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Particle identifier (matched against `particles.ids`). |
| **\*\*kwargs** |  | Passed through to [`integrate()`](#classmethod-integrate). |

* **Returns:**
  **trajectory** – The integrated trajectory.
* **Return type:**
  [ParticleTrajectory](#class-particletrajectory)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If no particle in `particles` has the given `particle_id`.


#### plot

`plot(axes=None, colourmap='BuPu', white_fraction=0.15, linewidth=1.0)`

Plot the trajectory as x-y, x-z and y-z projections.

Each projection is drawn as a single line coloured along its length by
the trajectory time, using a `LineCollection`
so a many-thousand-sample trajectory is one draw call per axis rather
than one per segment.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **axes** | *sequence* *of* *matplotlib.axes.Axes* *,* *optional* | Three axes (x-y, x-z, y-z) to draw into. A new 1x3 figure is created if omitted. Each panel is drawn square, sharing one symmetric, origin-centred scale (sized to the trajectory’s largest coordinate) so the three projections are directly comparable. |
| **colourmap** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Name of a sequential matplotlib colourmap to trace time along the trajectory (default `"BuPu"`). |
| **white_fraction** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Fraction of the colourmap’s low (near-white) end to discard, so the earliest-time segments stay visible against a white background. |
| **linewidth** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Width of the trajectory line. |

* **Returns:**
  **axes** – The (x-y, x-z, y-z) axes drawn on.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) of matplotlib.axes.Axes


#### plot_energy

`plot_energy(ax=None, relative=True, **plot_kwargs)`

Plot the orbit’s specific energy (Jacobi integral) against time.

The plotted quantity is `energy`: the specific energy for a
static potential, or the Jacobi integral for a rotating one. Either is
conserved, so any trend in this plot is integration error; it is the
per-sample view of the `energy_drift` summary column.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into. A new figure is created if omitted. |
| **relative** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If True (default), plot the relative drift `(E - E0) / \|E0\|` (the quantity whose maximum magnitude is `energy_drift`); otherwise plot the energy `E` itself, in physical units. |
| **\*\*plot_kwargs** |  | Passed through to `matplotlib.axes.Axes.plot()`. |

* **Returns:**
  **ax** – The axes drawn on.
* **Return type:**
  matplotlib.axes.Axes
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the trajectory has fewer than 2 samples.
