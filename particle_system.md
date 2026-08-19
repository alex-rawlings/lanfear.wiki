# Particle system

Particle data container and Gadget-4 HDF5 reader.

A [`ParticleSystem`](#lanfear.particle_system.ParticleSystem) holds positions, velocities, masses, IDs and a
per-particle species label. It knows how to load a Gadget-4 HDF5 snapshot,
recentre and align the system, and hand off the field (non-BH) particles to the
SCF potential in Hernquist-Ostriker (HO) units.

HO units: `G = M_field = scale_radius = 1`. The scale radius is estimated from
the field half-mass radius as `r_half / (1 + sqrt(2))` (exact for a Hernquist
profile), and the mass unit is the total field (non-BH) mass.

<a id="lanfear.particle_system.ParticleSystem"></a>

### *class* ParticleSystem

Bases: [`object`](https://docs.python.org/3/library/functions.html#object)

A collection of simulation particles.

All arrays are indexed consistently: `pos`/`vel` have shape `(N, 3)`
and `mass`/`ids`/`species` have shape `(N,)`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **pos** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) particle positions. |
| **vel** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) particle velocities. |
| **mass** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) particle masses. |
| **ids** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) particle IDs. |
| **species** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) species labels (e.g. `"STAR"`, `"DM"`, `"BH"`). |
| **scale_radius** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Cached HO scale radius; populated by [`estimate_scale_radius()`](#lanfear.particle_system.ParticleSystem.estimate_scale_radius). |


<a id="lanfear.particle_system.ParticleSystem.from_gadget_hdf5"></a>

#### *classmethod* from_gadget_hdf5(filename)

Load a Gadget-4 HDF5 snapshot.

Reads every `PartTypeX` group present, taking `Coordinates`,
`Velocities`, `ParticleIDs` and masses (per-particle `Masses` if
present, otherwise the constant from the header `MassTable`).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **filename** | [*str*](https://docs.python.org/3/library/stdtypes.html#str) | Path to the Gadget-4 HDF5 snapshot file. |

* **Returns:**
  **system** – All particle groups concatenated into a single system.
* **Return type:**
  [ParticleSystem](#lanfear.particle_system.ParticleSystem)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) – If the file contains no particle group with `Coordinates`.

<a id="lanfear.particle_system.ParticleSystem.n_particles"></a>

#### *property* n_particles *: [int](https://docs.python.org/3/library/functions.html#int)*

Number of particles in the system.

* **Returns:**
  **n** – Total particle count.
* **Return type:**
  [int](https://docs.python.org/3/library/functions.html#int)

<a id="lanfear.particle_system.ParticleSystem.select"></a>

#### select(mask)

Return a new ParticleSystem containing the masked particles.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **mask** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *or* [*slice*](https://docs.python.org/3/library/functions.html#slice) | Boolean mask, integer index array, or slice selecting particles. |

* **Returns:**
  **system** – A new system holding only the selected particles (carrying over the
  current scale radius).
* **Return type:**
  [ParticleSystem](#lanfear.particle_system.ParticleSystem)

<a id="lanfear.particle_system.ParticleSystem.random_subset"></a>

#### random_subset(n, rng=None)

Return a new ParticleSystem with `n` randomly-chosen particles.

Particles are drawn without replacement and the original ordering is
preserved. If `n` is at least the particle count the whole system is
returned.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **n** | [*int*](https://docs.python.org/3/library/functions.html#int) | Number of particles to keep. |
| **rng** | [*numpy.random.Generator*](https://numpy.org/doc/stable/reference/random/generator.html#numpy.random.Generator) *,* *optional* | Random generator to draw with. Defaults to a fresh `numpy.random.default_rng()` (unseeded) if not provided. |

* **Returns:**
  **system** – A new system holding the sampled particles (carrying over the
  current scale radius).
* **Return type:**
  [ParticleSystem](#lanfear.particle_system.ParticleSystem)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) – If `n` is negative.

<a id="lanfear.particle_system.ParticleSystem.species_mask"></a>

#### species_mask(\*labels)

Boolean mask selecting the given species labels.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **\*labels** | [*str*](https://docs.python.org/3/library/stdtypes.html#str) | One or more species labels (e.g. `"STAR"`, `"DM"`, `"BH"`). |

* **Returns:**
  **mask** – (N,) boolean array, True where the particle species is in `labels`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

<a id="lanfear.particle_system.ParticleSystem.radius_mask"></a>

#### radius_mask(r_max, r_min=0.0, centre=None)

Boolean mask selecting particles in a radial range.

Designed to compose with [`select()`](#lanfear.particle_system.ParticleSystem.select) (like [`species_mask()`](#lanfear.particle_system.ParticleSystem.species_mask)), so
integration and classification can be restricted to a spatial region
while the potential is still built from the *whole* system. For example,
to integrate only the stars inside `r`:

```default
pot = lf.Potential.from_particles(ps)          # all particles
inner = ps.select(ps.radius_mask(r))           # subset within r
res = lf.analyse_family(pot, inner, family="STAR")
```

Masks combine with the usual boolean operators, e.g.
`ps.select(ps.species_mask("STAR") & ps.radius_mask(r))`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **r_max** | [*float*](https://docs.python.org/3/library/functions.html#float) | Upper radius; particles with `\|r - centre\| < r_max` are selected. |
| **r_min** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Lower radius for a shell selection (default 0). Particles with `\|r - centre\| >= r_min` are selected. |
| **centre** | *array-like* *of* [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | The (3,) reference point. Defaults to the origin (the centre after [`prepare()`](#lanfear.particle_system.ParticleSystem.prepare)/[`recentre()`](#lanfear.particle_system.ParticleSystem.recentre)). |

* **Returns:**
  **mask** – (N,) boolean array, True where `r_min <= |r - centre| < r_max`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

<a id="lanfear.particle_system.ParticleSystem.field"></a>

#### *property* field *: [ParticleSystem](#lanfear.particle_system.ParticleSystem)*

everything except black holes.

* **Returns:**
  **system** – A new system containing all non-BH particles.
* **Return type:**
  [ParticleSystem](#lanfear.particle_system.ParticleSystem)
* **Type:**
  The field particles

<a id="lanfear.particle_system.ParticleSystem.black_holes"></a>

#### *property* black_holes *: [ParticleSystem](#lanfear.particle_system.ParticleSystem)*

The black-hole particles.

* **Returns:**
  **system** – A new system containing only the BH particles.
* **Return type:**
  [ParticleSystem](#lanfear.particle_system.ParticleSystem)

<a id="lanfear.particle_system.ParticleSystem.radii"></a>

#### radii(centre=None)

Distance of each particle from a reference point.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **centre** | *array-like* *of* [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | The (3,) reference point. Defaults to the origin. |

* **Returns:**
  **r** – (N,) radial distances.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

<a id="lanfear.particle_system.ParticleSystem.centre_of_mass"></a>

#### centre_of_mass(species=None)

Mass-weighted centre of mass and mean velocity.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **species** | [*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional* | If given, restrict the average to this species label; otherwise use all particles. |

* **Returns:**
  * **pos_com** (*numpy.ndarray*) – (3,) mass-weighted mean position.
  * **vel_com** (*numpy.ndarray*) – (3,) mass-weighted mean velocity.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]

<a id="lanfear.particle_system.ParticleSystem.half_mass_radius"></a>

#### half_mass_radius()

Spherical half-(field-)mass radius about the current origin.

* **Returns:**
  **r_half** – Radius enclosing half of the total field (non-BH) mass.
* **Return type:**
  [float](https://docs.python.org/3/library/functions.html#float)

<a id="lanfear.particle_system.ParticleSystem.estimate_scale_radius"></a>

#### estimate_scale_radius()

Estimate and cache the Hernquist scale radius.

Uses `r_half / (1 + sqrt(2))` (exact for a Hernquist profile) and
stores the result in `scale_radius`.

* **Returns:**
  **scale_radius** – The estimated scale radius.
* **Return type:**
  [float](https://docs.python.org/3/library/functions.html#float)

<a id="lanfear.particle_system.ParticleSystem.shrinking_sphere_centre"></a>

#### shrinking_sphere_centre(enclose_frac=0.8, shrink_factor=0.93, stop_frac=0.01, use='field')

Locate the centre by the shrinking-sphere method (C++ core).

Starting from the naive mass-weighted centre of mass and a sphere
enclosing `enclose_frac` of the particles, the centre is iteratively
recomputed as the mass-weighted COM of the particles inside the sphere
while the sphere radius shrinks by `shrink_factor` each step, until the
sphere holds no more than `stop_frac` of the particles. This is robust
to substructure and asymmetric outskirts that bias a single global COM
(Power et al. 2003). The velocity centre is the mass-weighted mean
velocity of the particles in the final sphere.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **enclose_frac** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Fraction of particles enclosed by the initial sphere (default 0.80). |
| **shrink_factor** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Factor the sphere radius is multiplied by each step (default 0.93). |
| **stop_frac** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Iteration stops once the sphere holds no more than this fraction of the particles (default 0.01); at least one particle is required. |
| **use** | [*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional* | Which subset defines the centre: `"field"` (non-BH particles, the default), `"all"`, or a species label such as `"STAR"`. |

* **Returns:**
  * **pos_centre** (*numpy.ndarray*) – (3,) refined spatial centre.
  * **vel_centre** (*numpy.ndarray*) – (3,) bulk velocity (COM velocity of the final sphere).
* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) – If no particles match the `use` selection.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]

<a id="lanfear.particle_system.ParticleSystem.recentre"></a>

#### recentre(on='shrinking_sphere')

Shift positions/velocities so the chosen centre is the origin.

Modifies the system in place.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **on** | [*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional* | How to define the centre: `"shrinking_sphere"` (the shrinking- sphere centre of the field particles, the default; see [`shrinking_sphere_centre()`](#lanfear.particle_system.ParticleSystem.shrinking_sphere_centre)), `"field"` (field COM), `"bh"` (black-hole COM), or a species label such as `"STAR"`. |

* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) – If no particles match the requested centre selection.
* **Return type:**
  None

<a id="lanfear.particle_system.ParticleSystem.align"></a>

#### align()

Rotate so the field principal axes align with x, y, z (in place).

Uses the distance-normalised reduced inertia tensor of the field
particles; the longest axis maps to x and the shortest to z. Assumes the
system has already been recentred.

* **Returns:**
  **rotation** – The (3, 3) rotation matrix applied to positions and velocities.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

<a id="lanfear.particle_system.ParticleSystem.detect_figure_rotation"></a>

#### detect_figure_rotation(axis_ratio_threshold=0.9, rotation_threshold=0.3)

Heuristically flag likely figure rotation (a tumbling figure).

Figure rotation – the pattern speed at which a non-axisymmetric figure
tumbles – is a *time-dependent* quantity that a single snapshot cannot
measure rigorously (that needs consecutive snapshots or a
Tremaine-Weinberg-type analysis). This method instead flags the regime
in which figure rotation is likely and in which the classifier (which
integrates orbits in a *static* potential) would mis-assign families: a
non-axisymmetric field (in-plane axis ratio `b/a` below
`axis_ratio_threshold`) that also shows significant ordered rotation
about its short axis (`|v_rot| / sigma` above `rotation_threshold`).
Non-rotating triaxial systems are box/tube dominated and carry little net
rotation, so strong rotation in a triaxial figure is the tell-tale sign.

The field principal axes and rotation are computed here from the
mass-weighted shape tensor, so the result does not depend on the system
having been aligned first. A warning is logged when rotation is detected.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **axis_ratio_threshold** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | The field counts as non-axisymmetric when the intermediate-to-long axis ratio `b/a` is below this value. |
| **rotation_threshold** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Ordered rotation counts as significant when `\|v_rot\| / sigma` (mean rotation speed about the short axis over the 1-D velocity dispersion) exceeds this value. |

* **Returns:**
  **result** – Diagnostics with keys `"detected"` (bool), `"b_over_a"` and
  `"c_over_a"` (float axis ratios), `"rotation_measure"` (float,
  `|v_rot| / sigma`), `"short_axis"` (numpy.ndarray, the short
  principal axis), and `"L_short_fraction"` (float, fraction of the
  angular momentum aligned with the short axis).
* **Return type:**
  [dict](https://docs.python.org/3/library/stdtypes.html#dict)

<a id="lanfear.particle_system.ParticleSystem.prepare"></a>

#### prepare(centre='shrinking_sphere', check_figure_rotation=True)

Recentre, align, and estimate the scale radius (in place).

Convenience wrapper that runs [`recentre()`](#lanfear.particle_system.ParticleSystem.recentre), [`align()`](#lanfear.particle_system.ParticleSystem.align) and
[`estimate_scale_radius()`](#lanfear.particle_system.ParticleSystem.estimate_scale_radius) in sequence, then (optionally) checks for
figure rotation and warns if it is detected.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **centre** | [*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional* | How to define the centre, passed to [`recentre()`](#lanfear.particle_system.ParticleSystem.recentre) (default `"shrinking_sphere"`). |
| **check_figure_rotation** | [*bool*](https://docs.python.org/3/library/functions.html#bool) *,* *optional* | If True (default), run [`detect_figure_rotation()`](#lanfear.particle_system.ParticleSystem.detect_figure_rotation) and log a warning if figure rotation is detected. |

* **Return type:**
  None
