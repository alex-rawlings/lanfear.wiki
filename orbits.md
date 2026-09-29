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

Figure rotation: a potential with a non-zero `pattern_speed` (see
`lanfear.ParticleSystem.prepare()`) is a figure rotating rigidly at that
angular velocity. Orbits are always integrated in the inertial frame, in the
rotating potential `Phi(R(t)^T x)`, so the static case (zero pattern speed)
uses exactly the same machinery. Every per-orbit quantity (summary columns,
frequencies, trajectories) is measured in the co-rotating frame of the figure,
where the potential is static and a regular orbit is a steady 3-torus: its
positions are the body-frame ones and its velocities `dx_b/dt`. The
`energy*` columns hold the Jacobi integral `E_J = E - Omega . L`, which is
conserved in a rotating potential and reduces to the energy `E` when static.


### *class* OrbitResults

`OrbitResults(ids, summary, columns, time_unit, length_unit, n_periods, n_samples, initial_radius, fundamentals, lines, diffusion, n_periods_used=None, diffusion_previous=None, source_file=None, n_max=None, l_max=None, particle_type=None, centring=None, binary_semimajor_axis=None, binary_interaction_factor=1.0, pattern_speed=None)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Per-orbit integration/analysis results (populated on the root rank only).

`fundamentals`, `lines` and `diffusion` carry the frequency data
classification needs; [`analyse_family()`](#analyse_family) / [`analyse_states()`](#analyse_states) always
populate them, and they are required. All frequencies are signed angular frequencies in HO
units (rad / HO time); a
negative sign encodes the sense of circulation. Multiply by `1 / time_unit`
for physical angular frequency.

When the potential rotates (a non-zero `pattern_speed`), the summary
columns and frequencies are measured in the co-rotating frame of the
figure, and the `energy0`/`energy_mean`/`energy_drift` columns refer
to the Jacobi integral `E - Omega . L` (see [`lanfear.orbits`](#module-lanfear.orbits)).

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
| **binary_semimajor_axis** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Semimajor axis of the central SMBH binary (physical length units), set by [`analyse_family()`](#analyse_family) when the potential holds a bound two-BH binary; None otherwise. Drives [`binary_interacting`](#property-binary_interacting--ndarray). |
| **binary_interaction_factor** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | An orbit is binary-interacting if its pericentre is below this many binary semimajor axes (default 1). May be changed after integration; [`binary_interacting`](#property-binary_interacting--ndarray) is recomputed on access. |
| **pattern_speed** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (3,) angular velocity of the figure the orbits were integrated in (physical units, velocity unit / length unit); all zero for a static potential. None for archives written before figure rotation was supported (which were all static). |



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


#### *property* binary_interacting *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Boolean mask of orbits whose pericentre reaches the SMBH binary.

An orbit is flagged when its pericentre (the `r_peri` summary column,
measured from the origin – the binary’s centre of mass after
`prepare(centre="bh")`) is below `binary_interaction_factor *
binary_semimajor_axis`. Such an orbit would be scattered by the binary
in reality, which no static potential represents, so its
classification is not trustworthy; drop the flagged orbits from
downstream analysis with [`drop_binary_interacting()`](#drop_binary_interacting) (or the
`drop_binary_interacting` option of the classifiers).

* **Returns:**
  **mask** – (N,) True where the orbit is binary-interacting. All False when no
  bound binary was recorded (`binary_semimajor_axis` is None
  or infinite).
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


#### drop_binary_interacting

Return these results without the binary-interacting orbits.

* **Returns:**
  **results** – A new OrbitResults excluding every orbit flagged by
  [`binary_interacting`](#property-binary_interacting--ndarray) (all orbits if no binary was recorded).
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
  `"binary_interacting"` (see [`binary_interacting`](#property-binary_interacting--ndarray)).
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
(`particle_type`), the centring method (`centring`),
the SMBH binary’s semimajor axis and interaction factor
(`binary_semimajor_axis`/`binary_interaction_factor`), and
the figure’s pattern speed (`pattern_speed`).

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

`analyse_states(scf, states, n_periods=50, n_samples=8192, abs_tol=1e-10, rel_tol=1e-09, n_lines=4, comm='auto', root=0, progress=True, pattern_speed=None)`

Integrate and frequency-analyse HO-unit states, MPI-distributed.

Integrates each orbit and extracts the leading `n_lines` spectral lines
per axis (the frequency data that drives classification). With a non-zero
`pattern_speed` the potential rotates rigidly: orbits are integrated in
the inertial frame and analysed in the co-rotating frame (see
[`lanfear.orbits`](#module-lanfear.orbits)).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scf** | *lanfear._core.SCFPotential* *or* *lanfear._core.DiscPotential* | The C++ potential; need only be valid on `root` (it is broadcast). |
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

* **Returns:**
  * **summary** (*numpy.ndarray or None*) – (N, len(SUMMARY_COLUMNS)) dynamics summary on `root`.
  * **fundamentals** (*numpy.ndarray or None*) – (N, 3) fundamental frequencies on `root`.
  * **lines** (*numpy.ndarray or None*) – (N, 3, n_lines, 2) leading spectral lines on `root`.
  * **diffusion** (*numpy.ndarray or None*) – (N, 3) Laskar frequency-diffusion rate per axis on `root` (see
    `OrbitResults.diffusion`). All four are None on non-root ranks.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None, [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None, [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None, [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None]


### analyse_family

`analyse_family(potential, particles, family='STAR', n_periods=50, n_samples=8192, abs_tol=1e-10, rel_tol=1e-09, n_lines=4, comm='auto', root=0, progress=True, max_extensions=0, extension_factor=2.0, diffusion_threshold=0.1, diffusion_drop=0.5, binary_interaction_factor=1.0)`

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

If `potential` rotates (a non-zero `potential.pattern_speed`, inherited
from the particle system, see `ParticleSystem.prepare()`), each orbit is
integrated in the inertial frame in the rigidly rotating potential and
analysed in its co-rotating frame; the pattern speed is recorded on the
results (see [`lanfear.orbits`](#module-lanfear.orbits)).

If `potential` holds a bound SMBH binary (`potential.binary`, set by
`from_particles` for a snapshot with two BHs), its semimajor axis is
recorded on the results, and every orbit whose pericentre comes within
`binary_interaction_factor` semimajor axes of the centre is flagged in
[`OrbitResults.binary_interacting`](#property-binary_interacting--ndarray). The flagged orbits are kept; drop
them from downstream analysis with
[`OrbitResults.drop_binary_interacting()`](#drop_binary_interacting) or the classifiers’
`drop_binary_interacting` option.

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
| **binary_interaction_factor** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Orbits with pericentre below this many binary semimajor axes are flagged as binary-interacting (default 1). Ignored without a bound binary. |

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

`ParticleTrajectory(particle_id, pos, vel, energy, time, status, pattern_speed=None)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

The phase-space trajectory of a single particle.

Keeping the full trajectory of every particle in an [`OrbitResults`](#class-orbitresults)
batch “just in case” would be wasteful; in practice only a handful of
orbits are ever inspected in this much detail. This class instead
re-integrates one particle on demand (via
`potential.core.integrate_orbit`, the single-orbit counterpart of the
batch integrator) and keeps only that trajectory, in physical units.

For a rotating potential (non-zero `potential.pattern_speed`) the orbit is
integrated in the inertial frame but recorded in the co-rotating frame of
the figure, where the potential is static; for a static potential the two
frames coincide.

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
| **potential** | [*Potential*](potentials.md#class-potential) *,* [*DiscPotential*](potentials.md#class-discpotential) *or* [*MultiComponentPotential*](potentials.md#class-multicomponentpotential) | The analytical potential to integrate in (rotating at its `pattern_speed`). |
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
