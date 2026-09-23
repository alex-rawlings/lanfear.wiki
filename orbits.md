# Orbit integration

Orbit integration driver with MPI (mpi4py) particle decomposition.

Orbit integration is embarrassingly parallel across particles, so the work is
split over MPI ranks: rank `root` holds the potential and the initial
conditions, broadcasts the (compact) potential to every rank, scatters the
initial states, each rank integrates its share with the C++/OpenMP batch
routine, and the per-orbit summaries are gathered back to `root`.

The module runs unchanged without MPI: if mpi4py is unavailable or the job has a
single rank, it integrates everything locally. Launch a parallel run with e.g.:

```default
srun -n 64 python my_analysis.py      # SLURM
mpirun -n 64 python my_analysis.py
```

and set `OMP_NUM_THREADS` for per-rank threading (hybrid MPI+OpenMP).


### *class* OrbitResults

`OrbitResults(ids, summary, columns, time_unit, length_unit, n_periods, n_samples, initial_radius, fundamentals, lines, diffusion, n_periods_used=None, diffusion_previous=None, source_file=None, n_max=None, l_max=None, particle_type=None, centring=None)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Per-orbit integration/analysis results (populated on the root rank only).

`fundamentals`, `lines` and `diffusion` carry the frequency data
classification needs; [`analyse_family()`](#analyse_family) / [`analyse_states()`](#analyse_states) always
populate them, and they are required. All frequencies are signed angular frequencies in HO
units (rad / HO time); a
negative sign encodes the sense of circulation. Multiply by `1 / time_unit`
for physical angular frequency.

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
| **n_periods_used** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) periods each orbit was actually integrated for. Equals `n_periods` except for orbits extended because their frequency drift was high (see [`analyse_family()`](#analyse_family)). Only set when extension was enabled. |
| **diffusion_previous** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) [`diffusion_rate()`](#diffusion_rate) of each extended orbit at the integration length *before* its last extension (NaN for orbits never extended). Comparing it with the current rate tells drift that is falling with the window (a regular orbit) from drift that is not (chaos); see `lanfear.classify.classify_orbits()`. |
| **length_unit** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | HO-length -> physical-length conversion factor (the scale radius). A radius in HO units becomes physical when multiplied by this. |
| **initial_radius** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) instantaneous radius of each orbit at integration start, i.e. the snapshot radius from the galaxy centre, in HO units. |
| **source_file** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Path of the particle-data file the orbits were drawn from. |
| **n_max** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Radial truncation order used to build the potential’s SCF expansion. |
| **l_max** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Angular truncation order used to build the potential’s SCF expansion. |
| **particle_type** | *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Species label(s) that were integrated (e.g. `("STAR",)`). |
| **centring** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | The centring selector (see `ParticleSystem.recentre()`) used to recentre the particle system before integration. |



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
  present) `"n_periods_used"` and `"diffusion_previous"`.
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


#### save

`save(path)`

Write these results to a compact `.npz` file.

Orbit integration is expensive, so this saves everything needed to
rebuild the [`OrbitResults`](#class-orbitresults) (per-orbit summary, IDs, column names,
the integration metadata, and the frequency data) into a
single NumPy archive. Reload it with [`load()`](#classmethod-load) to resume analysis
(classification, plotting) without re-integrating.

Provenance metadata is included when available: the source particle
file (`source_file`), the SCF truncation orders
(`n_max`/`l_max`), the integrated particle type
(`particle_type`), and the centring method (`centring`).

The archive is *uncompressed*, and the large per-orbit float arrays
(`summary`, `fundamentals`, `lines`, `diffusion`, `initial_radius`) are
narrowed to float32: this data barely compresses (it is float64
mantissas), so DEFLATE was paying full CPU cost on both save and load
for close to no size benefit, while narrowing the dtype shrinks the
file *and* removes that cost – both faster to write and, more
importantly, much faster for [`load()`](#classmethod-load) to read back.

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
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the file is not a lanfear `OrbitResults` archive, or lacks the
      frequency data (`fundamentals`, `lines`, `diffusion`).


#### classify

`classify(**kwargs)`

Classify these orbits into families.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **\*\*kwargs** |  | Passed through to `lanfear.classify.classify_orbits()`. |

* **Returns:**
  **classification** – The per-orbit family labels and diagnostics.
* **Return type:**
  lanfear.classify.OrbitClassification


#### classify_probabilistic

`classify_probabilistic(**kwargs)`

Posterior-probability classification of these orbits.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **\*\*kwargs** |  | Passed through to `lanfear.probabilistic_classify.classify_orbits_probabilistic()` (e.g. `model=` to reuse a previously fitted/saved `BayesianOrbitClassifier` instead of fitting one fresh). |

* **Returns:**
  **classification** – Per-orbit MAP label, posterior probability and entropy.
* **Return type:**
  lanfear.ProbabilisticOrbitClassification


### analyse_states

`analyse_states(scf, states, n_periods=50, n_samples=8192, abs_tol=1e-10, rel_tol=1e-09, n_lines=4, comm='auto', root=0, progress=True)`

Integrate and frequency-analyse HO-unit states, MPI-distributed.

Integrates each orbit and extracts the leading `n_lines` spectral lines
per axis (the frequency data that drives classification).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scf** | *lanfear._core.SCFPotential* *or* *lanfear._core.DiscPotential* | The C++ potential; need only be valid on `root` (it is broadcast). |
| **states** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *or* *None* | (N, 6) initial states in HO units; need only be valid on `root`. |
| **n_periods** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of orbital periods to integrate. |
| **n_samples** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of uniform samples per orbit. |
| **abs_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Absolute tolerance of the adaptive integrator. |
| **rel_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Relative tolerance of the adaptive integrator. |
| **n_lines** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of leading spectral lines extracted per axis. |
| **comm** | *None* *,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *, or* *mpi4py.MPI.Comm* *,* *optional* | Communicator selector (see `_resolve_comm()`). |
| **root** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Rank holding the inputs and receiving the result. |
| **progress** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If True (default), the C++ core prints `"<X>% of particles integrated"` every 10% of orbits. Under MPI only the `root` rank reports (on its own share of the orbits) to avoid interleaved output from every rank. |

* **Returns:**
  * **summary** (*numpy.ndarray or None*) – (N, len(SUMMARY_COLUMNS)) dynamics summary on `root`.
  * **fundamentals** (*numpy.ndarray or None*) – (N, 3) fundamental frequencies on `root`.
  * **lines** (*numpy.ndarray or None*) – (N, 3, n_lines, 2) leading spectral lines on `root`.
  * **diffusion** (*numpy.ndarray or None*) – (N, 3) Laskar frequency-diffusion rate per axis on `root` (see
    `OrbitResults.diffusion`). All four are None on non-root ranks.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None, [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None, [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None, [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None]


### analyse_family

`analyse_family(potential, particles, family='STAR', n_periods=50, n_samples=8192, abs_tol=1e-10, rel_tol=1e-09, n_lines=4, comm='auto', root=0, progress=True, max_extensions=0, extension_factor=2.0, diffusion_threshold=0.1, diffusion_drop=0.5)`

Integrate and frequency-analyse every particle of the given family.

Selects the family from `particles`, integrates each orbit in
`potential`, and returns an [`OrbitResults`](#class-orbitresults) carrying the per-orbit
summary plus `fundamentals` (N, 3) and `lines` (N, 3, n_lines, 2) for
resonance-based classification, and the Laskar frequency `diffusion`
(N, 3) (first- vs second-half frequency drift) as a chaos indicator.

Optionally the integration is extended for orbits that drift in frequency, to
tell chaos from a short window. Orbits whose diffusion rate exceeds
`diffusion_threshold` are re-integrated `extension_factor` times longer.
A quasi-periodic (regular) orbit’s measured drift is a resolution effect and
falls steeply (roughly as the square of the length) as the window grows,
whereas a chaotic orbit’s does not. An orbit whose rate has not fallen below
`diffusion_drop` times its previous value is therefore chaotic and is not
extended again; one that is still above the threshold but falling is
extended further, up to `max_extensions` times. Orbits below the threshold
are never re-integrated. The classification step
(`lanfear.classify.classify_orbits()`) applies the same rule to label the
chaotic orbits irregular.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **potential** | [*Potential*](potentials.md#class-potential) *,* [*DiscPotential*](potentials.md#class-discpotential) *or* [*MultiComponentPotential*](potentials.md#class-multicomponentpotential) | The analytical potential; need only be valid on `root`. |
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
| **diffusion_threshold** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Orbits with a diffusion rate ([`OrbitResults.diffusion_rate()`](#diffusion_rate)) above this are extended. Use the value you will classify with; see `scripts/choose_diffusion_threshold.py`. |
| **diffusion_drop** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | An extended orbit whose rate is at least this fraction of its previous rate is judged chaotic and not extended further. For a regular orbit the rate falls by roughly `extension_factor**-2` on extension, so this should sit well above that (0.5 for the default factor of 2). |

* **Returns:**
  **results** – Per-orbit results (with frequency data) on `root`; None on other ranks.
  When `max_extensions > 0` it also carries `n_periods_used` and
  `diffusion_previous`.
* **Return type:**
  [OrbitResults](#class-orbitresults) or None
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – On `root` if `particles` is None or no particles match `family`, or
      on any rank if `max_extensions` > 0 and `extension_factor` <= 1 or
      `diffusion_drop` <= 0.


### *class* ParticleTrajectory

`ParticleTrajectory(particle_id, pos, time, status)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

The phase-space trajectory of a single particle.

Keeping the full trajectory of every particle in an [`OrbitResults`](#class-orbitresults)
batch “just in case” would be wasteful; in practice only a handful of
orbits are ever inspected in this much detail. This class instead
re-integrates one particle on demand (via
`potential.core.integrate_orbit`, the single-orbit counterpart of the
batch integrator) and keeps only that trajectory, in physical units.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particle_id** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* *None* | Identifier of the particle this trajectory belongs to. |
| **pos** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n_samples, 3) positions in physical length units, uniformly sampled in time. |
| **time** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (n_samples,) physical times at which `pos` was sampled. |
| **status** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Integrator status (0 ok, 1 period estimate failed, 2 NaN encountered); `pos`/`time` may be short or empty when non-zero. |



#### *classmethod* integrate

`integrate(potential, pos_phys, vel_phys, particle_id=None, n_periods=50, n_samples=2000, abs_tol=1e-10, rel_tol=1e-09)`

Integrate one particle and keep its trajectory.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **potential** | [*Potential*](potentials.md#class-potential) *,* [*DiscPotential*](potentials.md#class-discpotential) *or* [*MultiComponentPotential*](potentials.md#class-multicomponentpotential) | The analytical potential to integrate in. |
| **pos_phys** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) particle position in physical length units. |
| **vel_phys** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) particle velocity in physical velocity units. |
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
| **potential** | [*Potential*](potentials.md#class-potential) *,* [*DiscPotential*](potentials.md#class-discpotential) *or* [*MultiComponentPotential*](potentials.md#class-multicomponentpotential) | The analytical potential to integrate in. |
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
