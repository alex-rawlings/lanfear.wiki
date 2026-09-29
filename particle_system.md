# Particle system

Particle data container and Gadget-4 HDF5 reader.

A [`ParticleSystem`](#class-particlesystem) holds positions, velocities, masses, IDs and a
per-particle species label. It knows how to load a Gadget-4 HDF5 snapshot,
recentre and align the system, estimate the pattern speed of a tumbling figure,
and hand off the field (non-BH) particles to the SCF potential in
Hernquist-Ostriker (HO) units.

HO units: `G = M_field = scale_radius = 1`. The scale radius is estimated from
the field half-mass radius as `r_half / (1 + sqrt(2))` (exact for a Hernquist
profile), and the mass unit is the total field (non-BH) mass.


### *class* ParticleSystem

`ParticleSystem(pos, vel, mass, ids, species, scale_radius=None, source_file=None, centring=None, pattern_speed=None)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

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
| **scale_radius** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Cached HO scale radius; populated by [`estimate_scale_radius()`](#estimate_scale_radius). |
| **source_file** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Path the system was loaded from; populated by [`from_gadget_hdf5()`](#classmethod-from_gadget_hdf5). |
| **centring** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | The `on`/`centre` selector last used by [`recentre()`](#recentre); `None` if the system has not been recentred. |
| **pattern_speed** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (3,) angular velocity of the figure (its pattern speed), in physical units (velocity unit / length unit, e.g. km/s/kpc) and in the current coordinate frame. Set by [`prepare()`](#prepare) (estimated by default, see [`estimate_pattern_speed()`](#estimate_pattern_speed)) and inherited by the potentials built from this system, which then rotate rigidly at this rate. `None` (not set) and all-zero both mean a static figure. |



#### *classmethod* from_gadget_hdf5

`from_gadget_hdf5(filename)`

Load a Gadget-4 HDF5 snapshot.

Reads every `PartTypeX` group present, taking `Coordinates`,
`Velocities`, `ParticleIDs` and masses (per-particle `Masses` if
present, otherwise the constant from the header `MassTable`).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **filename** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Path to the Gadget-4 HDF5 snapshot file. |

* **Returns:**
  **system** – All particle groups concatenated into a single system.
* **Return type:**
  [ParticleSystem](#class-particlesystem)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the file contains no particle group with `Coordinates`.


#### *property* n_particles *: [int](https://docs.python.org/3/builtins/functions.html#int)*

Number of particles in the system.

* **Returns:**
  **n** – Total particle count.
* **Return type:**
  [int](https://docs.python.org/3/builtins/functions.html#int)


#### select

`select(mask)`

Return a new ParticleSystem containing the masked particles.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **mask** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *or* [*slice*](https://docs.python.org/3/builtins/functions.html#slice) | Boolean mask, integer index array, or slice selecting particles. |

* **Returns:**
  **system** – A new system holding only the selected particles (carrying over the
  current scale radius, source file, centring and pattern speed).
* **Return type:**
  [ParticleSystem](#class-particlesystem)


#### random_subset

`random_subset(n, rng=None)`

Return a new ParticleSystem with `n` randomly-chosen particles.

Particles are drawn without replacement and the original ordering is
preserved. If `n` is at least the particle count the whole system is
returned.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **n** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Number of particles to keep. |
| **rng** | [*numpy.random.Generator*](https://numpy.org/doc/stable/reference/random/generator.html#numpy.random.Generator) *,* *optional* | Random generator to draw with. Defaults to a fresh `numpy.random.default_rng()` (unseeded) if not provided. |

* **Returns:**
  **system** – A new system holding the sampled particles (carrying over the
  current scale radius).
* **Return type:**
  [ParticleSystem](#class-particlesystem)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `n` is negative.


#### species_mask

`species_mask(*labels)`

Boolean mask selecting the given species labels.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **\*labels** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | One or more species labels (e.g. `"STAR"`, `"DM"`, `"BH"`). |

* **Returns:**
  **mask** – (N,) boolean array, True where the particle species is in `labels`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### radius_mask

`radius_mask(r_max, r_min=0.0, centre=None)`

Boolean mask selecting particles in a radial range.

Designed to compose with [`select()`](#select) (like [`species_mask()`](#species_mask)), so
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
| **r_max** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Upper radius; particles with `\|r - centre\| < r_max` are selected. |
| **r_min** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Lower radius for a shell selection (default 0). Particles with `\|r - centre\| >= r_min` are selected. |
| **centre** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | The (3,) reference point. Defaults to the origin (the centre after [`prepare()`](#prepare)/[`recentre()`](#recentre)). |

* **Returns:**
  **mask** – (N,) boolean array, True where `r_min <= |r - centre| < r_max`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* field *: [ParticleSystem](#class-particlesystem)*

everything except black holes.

* **Returns:**
  **system** – A new system containing all non-BH particles.
* **Return type:**
  [ParticleSystem](#class-particlesystem)
* **Type:**
  The field particles


#### *property* black_holes *: [ParticleSystem](#class-particlesystem)*

The black-hole particles.

* **Returns:**
  **system** – A new system containing only the BH particles.
* **Return type:**
  [ParticleSystem](#class-particlesystem)


#### radii

`radii(centre=None)`

Distance of each particle from a reference point.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **centre** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | The (3,) reference point. Defaults to the origin. |

* **Returns:**
  **r** – (N,) radial distances.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### centre_of_mass

`centre_of_mass(species=None)`

Mass-weighted centre of mass and mean velocity.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **species** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | If given, restrict the average to this species label; otherwise use all particles. |

* **Returns:**
  * **pos_com** (*numpy.ndarray*) – (3,) mass-weighted mean position.
  * **vel_com** (*numpy.ndarray*) – (3,) mass-weighted mean velocity.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]


#### half_mass_radius

Spherical half-(field-)mass radius about the current origin.

* **Returns:**
  **r_half** – Radius enclosing half of the total field (non-BH) mass.
* **Return type:**
  [float](https://docs.python.org/3/builtins/functions.html#float)


#### estimate_scale_radius

Estimate and cache the Hernquist scale radius.

Uses `r_half / (1 + sqrt(2))` (exact for a Hernquist profile) and
stores the result in `scale_radius`.

* **Returns:**
  **scale_radius** – The estimated scale radius.
* **Return type:**
  [float](https://docs.python.org/3/builtins/functions.html#float)


#### shrinking_sphere_centre

`shrinking_sphere_centre(enclose_frac=0.8, shrink_factor=0.93, stop_frac=0.01, use='field')`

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
| **enclose_frac** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Fraction of particles enclosed by the initial sphere (default 0.80). |
| **shrink_factor** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Factor the sphere radius is multiplied by each step (default 0.93). |
| **stop_frac** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Iteration stops once the sphere holds no more than this fraction of the particles (default 0.01); at least one particle is required. |
| **use** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Which subset defines the centre: `"field"` (non-BH particles, the default), `"all"`, or a species label such as `"STAR"`. |

* **Returns:**
  * **pos_centre** (*numpy.ndarray*) – (3,) refined spatial centre.
  * **vel_centre** (*numpy.ndarray*) – (3,) bulk velocity (COM velocity of the final sphere).
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If no particles match the `use` selection.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]


#### recentre

`recentre(on='bh')`

Shift positions/velocities so the chosen centre is the origin.

Modifies the system in place.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **on** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | How to define the centre: `"shrinking_sphere"` (the shrinking- sphere centre of the field particles; see [`shrinking_sphere_centre()`](#shrinking_sphere_centre)), `"field"` (field COM), `"bh"` (black-hole COM, the default), or a species label such as `"STAR"`. Systems with no BH particles must pass an explicit alternative (e.g. `"shrinking_sphere"`) rather than relying on the default. |

* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If no particles match the requested centre selection.
* **Return type:**
  None


#### align

`align(bound_fraction=0.5, G=43009.1)`

Rotate so the field principal axes align with x, y, z (in place).

Uses the distance-normalised reduced inertia tensor of the most bound
`bound_fraction` of field particles, ranked by an approximate
specific energy from a spherically-averaged potential (see
`_monopole_specific_energy()`); the longest axis maps to x and the
shortest to z. Restricting to the most bound particles keeps loosely-
bound, often asymmetric outskirts and tidal debris from biasing the
shape. Assumes the system has already been recentred.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **bound_fraction** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Fraction (by particle count) of the most bound field particles used to determine the alignment (default 0.5, the most bound half). |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system, used only for the boundedness ranking (default: the Gadget unit system used throughout, kpc / 1e10 Msun / km/s). |

* **Returns:**
  **rotation** – The (3, 3) rotation matrix applied to positions and velocities
  (and to `pattern_speed`, if already set).
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### detect_figure_rotation

`detect_figure_rotation(axis_ratio_threshold=0.9, rotation_threshold=0.3)`

Heuristically flag likely figure rotation (a tumbling figure).

Figure rotation is the pattern speed at which a non-axisymmetric
figure tumbles. [`estimate_pattern_speed()`](#estimate_pattern_speed) measures it, and
[`prepare()`](#prepare) uses that measurement by default. This method is the
cheaper kinematic heuristic that [`prepare()`](#prepare) falls back on when
orbits are to be integrated in a *static* potential (no pattern speed
set). It flags the regime in which figure rotation is likely and a
static potential would therefore mis-assign families: a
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
| **axis_ratio_threshold** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | The field counts as non-axisymmetric when the intermediate-to-long axis ratio `b/a` is below this value. |
| **rotation_threshold** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Ordered rotation counts as significant when `\|v_rot\| / sigma` (mean rotation speed about the short axis over the 1-D velocity dispersion) exceeds this value. |

* **Returns:**
  **result** – Diagnostics with keys `"detected"` (bool), `"b_over_a"` and
  `"c_over_a"` (float axis ratios), `"rotation_measure"` (float,
  `|v_rot| / sigma`), `"short_axis"` (numpy.ndarray, the short
  principal axis), and `"L_short_fraction"` (float, fraction of the
  angular momentum aligned with the short axis).
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


#### estimate_pattern_speed

`estimate_pattern_speed(bound_fraction=0.5, significance=3.0, G=43009.1)`

Estimate the figure’s pattern speed from a single snapshot.

Uses the shape tensor `T = sum m x x^T / |x| = sum m r u u^T`
(`u = x / r`, `r = |x|`) of the most bound `bound_fraction` of
the field particles, the same particles [`align()`](#align) uses. The
snapshot gives both the tensor and its exact instantaneous rate of
change,

> dT/dt = sum m [(u . v) u u^T + w u^T + u w^T],   w = v - u (u . v),

in which every particle contributes `m` times a velocity. The
weighting by `1 / r` is chosen for that reason. The reduced tensor
`sum m u u^T` that [`align()`](#align) diagonalises would give contributions
`~ m v / r`, which diverge at the centre, so a few central particles
would dominate the rate and its noise. The plain tensor `sum m x x^T`
(contributions `~ m v r`) would be dominated by the outskirts instead.
A figure rotating rigidly at angular velocity `Omega` has
`dT/dt = [Omega x, T]`. In the principal frame (eigenvalues
`lambda_i`) the off-diagonal rates therefore give every component:

> Omega_k = (dT/dt)_ij / (lambda_i - lambda_j),   (i, j, k) cyclic.

This is the three-dimensional form of the single-snapshot m = 2
moment method of Dehnen, Semczuk & Schoenrich (2023). The derivative is
that of the density itself, which is stationary for a non-tumbling
figure, so ordered streaming (a rotating but non-tumbling system)
gives no signal. The particle set is fixed by boundedness, not
position, so no particles cross a selection boundary.

Each component’s Poisson uncertainty is estimated from the scatter of
the per-particle contributions to `(dT/dt)_ij`. A component is kept
only if it exceeds `significance` times its uncertainty; otherwise it
is set to zero. Rotation about an axis of symmetry (`lambda_i` close
to `lambda_j`) is undefined: the uncertainty then diverges and the
component is dropped. A spherical, axisymmetric or non-tumbling figure
therefore gets a zero pattern speed, and its orbits are integrated in
a static potential.

The estimate assumes the figure rotates rigidly and steadily. Changes
of shape (e.g. a merger remnant that is still settling) also contribute
to `dT/dt` and bias the result. The system should already be recentred
in position and velocity (see [`recentre()`](#recentre)).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **bound_fraction** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Fraction (by particle count) of the most bound field particles used (default 0.5, matching [`align()`](#align)). |
| **significance** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | A component is used only if `\|Omega_k\|` exceeds this many times its uncertainty (default 3). |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system, used only for the boundedness ranking (see [`align()`](#align)). |

* **Returns:**
  **result** – `"pattern_speed"` (numpy.ndarray, (3,) angular velocity in the
  current frame, physical units, insignificant components zeroed);
  `"principal_axes"` (numpy.ndarray, (3, 3), columns are the long,
  intermediate and short axes in the current frame – the x, y, z
  axes once [`align()`](#align) has run); `"principal_pattern_speed"` and
  `"uncertainty"` (numpy.ndarray, (3,) raw estimate and its
  1-sigma uncertainty about each principal axis); `"significant"`
  (numpy.ndarray of bool, (3,)); `"eigenvalues"` (numpy.ndarray,
  (3,) of the normalised tensor, descending); and `"n_particles"`
  (int, particles used).
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


#### prepare

`prepare(centre='bh', check_figure_rotation=True, pattern_speed='estimate')`

Recentre, align, estimate the scale radius and the pattern speed.

Convenience wrapper that runs [`recentre()`](#recentre), [`align()`](#align) and
[`estimate_scale_radius()`](#estimate_scale_radius) in sequence, then sets
`pattern_speed`, which the potentials built from this system
inherit. By default the pattern speed is estimated with
[`estimate_pattern_speed()`](#estimate_pattern_speed).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **centre** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | How to define the centre, passed to [`recentre()`](#recentre) (default `"bh"`). |
| **check_figure_rotation** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If True (default) and the resulting pattern speed is zero (so orbits will be integrated in a static potential), run [`detect_figure_rotation()`](#detect_figure_rotation) and log a warning if the figure nevertheless looks like it is tumbling. |
| **pattern_speed** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | `"estimate"` (default) to measure it with [`estimate_pattern_speed()`](#estimate_pattern_speed); `"none"` for a static figure; a number for rotation about the (aligned) short axis z; or a (3,) angular-velocity vector in the aligned frame. Physical units (velocity unit / length unit, e.g. km/s/kpc). |

* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `pattern_speed` is not one of the accepted forms.
* **Return type:**
  None
