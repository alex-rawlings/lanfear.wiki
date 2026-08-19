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

<a id="lanfear.orbits.OrbitResults"></a>

### *class* OrbitResults

Bases: [`object`](https://docs.python.org/3/library/functions.html#object)

Per-orbit integration/analysis results (populated on the root rank only).

`fundamentals` and `lines` carry the frequency data classification
needs; [`analyse_family()`](#lanfear.orbits.analyse_family) / [`analyse_states()`](#lanfear.orbits.analyse_states) always populate them,
and they are `None` only for results constructed directly without a
frequency analysis. All frequencies are signed angular frequencies in HO
units (rad / HO time); a
negative sign encodes the sense of circulation. Multiply by `1 / time_unit`
for physical angular frequency.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ids** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) particle IDs. |
| **summary** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, len(SUMMARY_COLUMNS)) per-orbit summary rows. |
| **columns** | *sequence* *of* [*str*](https://docs.python.org/3/library/stdtypes.html#str) | Column names for `summary` (see `SUMMARY_COLUMNS`). |
| **time_unit** | [*float*](https://docs.python.org/3/library/functions.html#float) | HO-time -> physical-time conversion factor. |
| **n_periods** | [*int*](https://docs.python.org/3/library/functions.html#int) | Number of orbital periods integrated. |
| **n_samples** | [*int*](https://docs.python.org/3/library/functions.html#int) | Number of samples per orbit. |
| **fundamentals** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N, 3) signed fundamental frequency per axis (HO units); analysis only. |
| **lines** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N, 3, n_lines, 2) leading (freq, amp) spectral lines; analysis only. |
| **length_unit** | [*float*](https://docs.python.org/3/library/functions.html#float) | HO-length -> physical-length conversion factor (the scale radius). A radius in HO units becomes physical when multiplied by this. |
| **initial_radius** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) instantaneous radius of each orbit at integration start, i.e. the snapshot radius from the galaxy centre, in HO units. |


<a id="lanfear.orbits.OrbitResults.column"></a>

#### column(name)

Return the named summary column.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **name** | [*str*](https://docs.python.org/3/library/stdtypes.html#str) | A column name from `SUMMARY_COLUMNS`. |

* **Returns:**
  **values** – (N,) values of that column.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

<a id="lanfear.orbits.OrbitResults.period_physical"></a>

#### *property* period_physical *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Estimated orbital period of each particle in physical time units.

* **Returns:**
  **period** – (N,) orbital periods in physical units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

<a id="lanfear.orbits.OrbitResults.ok"></a>

#### *property* ok *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Boolean mask of orbits that integrated successfully.

* **Returns:**
  **mask** – (N,) True where the integration status is 0.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

<a id="lanfear.orbits.OrbitResults.frequency_ratios"></a>

#### *property* frequency_ratios *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Ratios of the fundamental frequencies (a classification building block).

* **Returns:**
  **ratios** – (N, 2) `|w_x|/|w_z|` and `|w_y|/|w_z|`; NaN where a denominator
  vanishes (e.g. an axis with no oscillation).
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) – If no frequency data is present (use `analyse_family`/
      `analyse_states`).

<a id="lanfear.orbits.OrbitResults.to_dict"></a>

#### to_dict()

Flatten the results into a `name -> array` dictionary.

* **Returns:**
  **data** – One entry per summary column plus `"id"` and, when frequency data
  is present, `"freq_x"`/`"freq_y"`/`"freq_z"`.
* **Return type:**
  [dict](https://docs.python.org/3/library/stdtypes.html#dict)

<a id="lanfear.orbits.OrbitResults.save"></a>

#### save(path)

Write these results to a compact `.npz` file.

Orbit integration is expensive, so this saves everything needed to
rebuild the [`OrbitResults`](#lanfear.orbits.OrbitResults) (per-orbit summary, IDs, column names,
the integration metadata, and the frequency data when present) into a
single NumPy archive. Reload it with [`load()`](#lanfear.orbits.OrbitResults.load) to resume analysis
(classification, plotting) without re-integrating.

The archive is *uncompressed*, and the large per-orbit float arrays
(`summary`, `fundamentals`, `lines`, `initial_radius`) are
narrowed to float32: this data barely compresses (it is float64
mantissas), so DEFLATE was paying full CPU cost on both save and load
for close to no size benefit, while narrowing the dtype shrinks the
file *and* removes that cost – both faster to write and, more
importantly, much faster for [`load()`](#lanfear.orbits.OrbitResults.load) to read back.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **path** | [*str*](https://docs.python.org/3/library/stdtypes.html#str) *or* [*os.PathLike*](https://docs.python.org/3/library/os.html#os.PathLike) | Destination file. A `.npz` suffix is appended by NumPy if absent. |

* **Returns:**
  **path** – The path written (with the `.npz` suffix NumPy uses).
* **Return type:**
  [str](https://docs.python.org/3/library/stdtypes.html#str)

<a id="lanfear.orbits.OrbitResults.load"></a>

#### *classmethod* load(path)

Reconstruct an [`OrbitResults`](#lanfear.orbits.OrbitResults) saved by [`save()`](#lanfear.orbits.OrbitResults.save).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **path** | [*str*](https://docs.python.org/3/library/stdtypes.html#str) *or* [*os.PathLike*](https://docs.python.org/3/library/os.html#os.PathLike) | A `.npz` file written by [`save()`](#lanfear.orbits.OrbitResults.save). |

* **Returns:**
  **results** – The reconstructed results, including frequency data if it was saved.
* **Return type:**
  [OrbitResults](#lanfear.orbits.OrbitResults)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) – If the file is not a lanfear `OrbitResults` archive.

<a id="lanfear.orbits.OrbitResults.classify"></a>

#### classify(\*\*kwargs)

Classify these orbits into families.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **\*\*kwargs** |  | Passed through to [`lanfear.classify.classify_orbits()`](classification.md#lanfear.classify.classify_orbits). |

* **Returns:**
  **classification** – The per-orbit family labels and diagnostics.
* **Return type:**
  [lanfear.classify.OrbitClassification](classification.md#lanfear.classify.OrbitClassification)

<a id="lanfear.orbits.analyse_states"></a>

### analyse_states(scf, states, n_periods=50, n_samples=8192, abs_tol=1e-10, rel_tol=1e-09, n_lines=4, comm='auto', root=0, progress=True)

Integrate and frequency-analyse HO-unit states, MPI-distributed.

Integrates each orbit and extracts the leading `n_lines` spectral lines
per axis (the frequency data that drives classification).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scf** | *lanfear._core.SCFPotential* *or* *lanfear._core.DiscPotential* | The C++ potential; need only be valid on `root` (it is broadcast). |
| **states** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *or* *None* | (N, 6) initial states in HO units; need only be valid on `root`. |
| **n_periods** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Number of orbital periods to integrate. |
| **n_samples** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Number of uniform samples per orbit. |
| **abs_tol** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Absolute tolerance of the adaptive integrator. |
| **rel_tol** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Relative tolerance of the adaptive integrator. |
| **n_lines** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Number of leading spectral lines extracted per axis. |
| **comm** | *None* *,* [*str*](https://docs.python.org/3/library/stdtypes.html#str) *, or* *mpi4py.MPI.Comm* *,* *optional* | Communicator selector (see `_resolve_comm()`). |
| **root** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Rank holding the inputs and receiving the result. |
| **progress** | [*bool*](https://docs.python.org/3/library/functions.html#bool) *,* *optional* | If True (default), the C++ core prints `"<X>% of particles integrated"` every 10% of orbits. Under MPI only the `root` rank reports (on its own share of the orbits) to avoid interleaved output from every rank. |

* **Returns:**
  * **summary** (*numpy.ndarray or None*) – (N, len(SUMMARY_COLUMNS)) dynamics summary on `root`.
  * **fundamentals** (*numpy.ndarray or None*) – (N, 3) fundamental frequencies on `root`.
  * **lines** (*numpy.ndarray or None*) – (N, 3, n_lines, 2) leading spectral lines on `root`. All three are
    None on non-root ranks.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None, [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None, [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | None]

<a id="lanfear.orbits.analyse_family"></a>

### analyse_family(potential, particles, family='STAR', n_periods=50, n_samples=8192, abs_tol=1e-10, rel_tol=1e-09, n_lines=4, comm='auto', root=0, progress=True)

Integrate and frequency-analyse every particle of the given family.

Selects the family from `particles`, integrates each orbit in
`potential`, and returns an [`OrbitResults`](#lanfear.orbits.OrbitResults) carrying the per-orbit
summary plus `fundamentals` (N, 3) and `lines` (N, 3, n_lines, 2) for
resonance-based classification.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **potential** | [*Potential*](potentials.md#lanfear.potential.Potential) *or* [*DiscPotential*](potentials.md#lanfear.disc_potential.DiscPotential) | The analytical potential; need only be valid on `root`. |
| **particles** | [*ParticleSystem*](particle_system.md#lanfear.particle_system.ParticleSystem) *or* *None* | The particle system; need only be valid on `root`. |
| **family** | [*str*](https://docs.python.org/3/library/stdtypes.html#str) *or* *sequence* *of* [*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional* | Species label(s) to integrate (default `"STAR"`). |
| **n_periods** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Number of orbital periods to integrate. |
| **n_samples** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Number of uniform samples per orbit. |
| **abs_tol** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Absolute tolerance of the adaptive integrator. |
| **rel_tol** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Relative tolerance of the adaptive integrator. |
| **n_lines** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Number of leading spectral lines extracted per axis. |
| **comm** | *None* *,* [*str*](https://docs.python.org/3/library/stdtypes.html#str) *, or* *mpi4py.MPI.Comm* *,* *optional* | Communicator selector (see `_resolve_comm()`). |
| **root** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Rank holding the inputs and receiving the result. |
| **progress** | [*bool*](https://docs.python.org/3/library/functions.html#bool) *,* *optional* | If True (default), the C++ core prints `"<X>% of particles integrated"` every 10% of orbits (root rank only under MPI). |

* **Returns:**
  **results** – Per-orbit results (with frequency data) on `root`; None on other ranks.
* **Return type:**
  [OrbitResults](#lanfear.orbits.OrbitResults) or None
* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) – On `root` if `particles` is None or no particles match `family`.
