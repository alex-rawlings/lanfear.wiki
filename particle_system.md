# Particle system

Particle data container and Gadget-3/4 HDF5 reader.

A [`ParticleSystem`](#class-particlesystem) holds positions, velocities, masses, IDs and a
per-particle species label. It knows how to load a Gadget-3/4 HDF5 snapshot
(whole, or only a list of particle IDs, streamed in chunks so a selection from
a snapshot too large for memory still loads; a selection from a periodic box is
unwrapped across the box edges; everything is converted to physical units),
recentre and align the system, estimate the pattern speed of a tumbling figure,
and hand off the field (non-BH) particles to the SCF potential in
Hernquist-Ostriker (HO) units.

HO units: `G = M_field = scale_radius = 1`. The scale radius is estimated from
the field half-mass radius as `r_half / (1 + sqrt(2))` (exact for a Hernquist
profile), and the mass unit is the total field (non-BH) mass.


### *class* Frame

`Frame(centre, velocity, rotation)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

The analysis frame of a [`ParticleSystem`](#class-particlesystem), relative to its input.

The input frame is the coordinates the system was created with (for a
loaded snapshot, as read and converted to physical units). A point in the
input frame maps to the analysis frame as:

```default
x = rotation @ (x_input - centre)
v = rotation @ (v_input - velocity)
```

[`ParticleSystem.recentre()`](#recentre), [`align()`](#align) and
[`orient_axes()`](#orient_axes) update it as they move the particles,
so quantities computed in different sessions can be checked to refer to
the same frame ([`matches()`](#matches)).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **centre** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (3,) input-frame position of the analysis-frame origin. |
| **velocity** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (3,) input-frame velocity of the analysis-frame origin. |
| **rotation** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (3, 3) proper rotation from input-frame to analysis-frame components. |



#### *classmethod* identity

The input frame itself.

* **Returns:**
  **frame** – Zero centre and velocity, identity rotation.
* **Return type:**
  [Frame](#class-frame)


#### shifted

`shifted(position, velocity)`

The frame after subtracting a shift given in this frame.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **position** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (3,) shift subtracted from positions and velocities, in this frame’s components. |
| **velocity** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (3,) shift subtracted from positions and velocities, in this frame’s components. |

* **Returns:**
  **frame** – The shifted frame.
* **Return type:**
  [Frame](#class-frame)


#### rotated

`rotated(rotation)`

The frame after rotating its components by `rotation`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **rotation** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (3, 3) rotation applied to this frame’s components. |

* **Returns:**
  **frame** – The rotated frame.
* **Return type:**
  [Frame](#class-frame)


#### to_frame

`to_frame(pos, vel=None)`

Map input-frame positions (and velocities) into this frame.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **pos** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (…, 3) input-frame positions. |
| **vel** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (…, 3) input-frame velocities. |

* **Returns:**
  * **pos** (*numpy.ndarray*) – (…, 3) positions in this frame.
  * **vel** (*numpy.ndarray*) – (…, 3) velocities in this frame; only returned if `vel` is
    given.


#### from_frame

`from_frame(pos, vel=None)`

Map positions (and velocities) in this frame back to the input frame.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **pos** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (…, 3) positions in this frame. |
| **vel** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (…, 3) velocities in this frame. |

* **Returns:**
  * **pos** (*numpy.ndarray*) – (…, 3) input-frame positions.
  * **vel** (*numpy.ndarray*) – (…, 3) input-frame velocities; only returned if `vel` is given.


#### matches

`matches(other, rtol=1e-06, atol=1e-09)`

Whether `other` is the same frame, to within a tolerance.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **other** | [*Frame*](#class-frame) | The frame to compare with. |
| **rtol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Relative and absolute tolerances (see [`numpy.allclose()`](https://numpy.org/doc/stable/reference/generated/numpy.allclose.html#numpy.allclose)), applied to the centre, velocity and rotation separately. |
| **atol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Relative and absolute tolerances (see [`numpy.allclose()`](https://numpy.org/doc/stable/reference/generated/numpy.allclose.html#numpy.allclose)), applied to the centre, velocity and rotation separately. |

* **Returns:**
  **same** – True if every part agrees.
* **Return type:**
  [bool](https://docs.python.org/3/builtins/functions.html#bool)


### *class* ParticleSystem

`ParticleSystem(pos, vel, mass, ids, species, scale_radius=None, source_file=None, centring=None, pattern_speed=None, pattern_speed_sigma=None, orientation=None, box_size=None, scale_factor=None, frame=<factory>)`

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
| **pattern_speed_sigma** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (3,) 1-sigma uncertainty of each component of `pattern_speed` (same units and frame), propagated from the estimator’s per-principal- axis uncertainties assuming independent errors. Set by [`prepare()`](#prepare) when the pattern speed is estimated, including when every component was below the significance cut and the pattern speed was set to zero (the uncertainty then bounds the undetected rotation). `None` when the pattern speed was given explicitly or not set. NaN components are undefined (rotation about an axis of symmetry). |
| **orientation** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | The reference [`orient_axes()`](#orient_axes) fixed the axis signs by: `"pattern"` (+z along the pattern speed) or `"spin"` (+z along the net angular momentum), and +x along the net `L_x` in both cases. `None` if the axis signs were not fixed (they are then arbitrary). |
| **box_size** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (3,) side lengths of the periodic box the particles were loaded from, along the snapshot’s axes; populated by [`from_gadget_hdf5()`](#classmethod-from_gadget_hdf5), which has already unwrapped the positions across the box edges. `None` for a non-periodic snapshot. |
| **scale_factor** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Cosmological scale factor of the snapshot the particles were loaded from; populated by [`from_gadget_hdf5()`](#classmethod-from_gadget_hdf5). `None` for a non-cosmological snapshot. |
| **frame** | [*Frame*](#class-frame) *,* *optional* | The current coordinate frame relative to the input frame, kept up to date by [`recentre()`](#recentre), [`align()`](#align) and [`orient_axes()`](#orient_axes). Defaults to the input frame itself ([`Frame.identity()`](#classmethod-identity)). |



#### *classmethod* from_gadget_hdf5

`from_gadget_hdf5(filename, ids=None, chunk_size=4194304, periodic=None, cosmological=None, n_workers=1)`

Load a Gadget-3/4 HDF5 snapshot, optionally only the given particle IDs.

Reads every `PartTypeX` group present, taking `Coordinates`,
`Velocities`, `ParticleIDs` and masses (per-particle `Masses` if
present, otherwise the constant from the header `MassTable`).

Everything is converted to physical units on loading. For a
cosmological snapshot (scale factor `a` = header `Time`, Hubble
parameter `h` = `HubbleParam`) each field is multiplied by
`a**a_scaling * h**h_scaling`, with the exponents Gadget-4 records on
each dataset. Gadget-3 records none, so the defaults apply: positions
comoving in length/h, `(1, -1)`; velocities stored as
`v_pec / sqrt(a)`, `(0.5, 0)`; masses in mass/h, `(0, -1)`.
Velocities are peculiar velocities, without the Hubble flow. A
non-cosmological snapshot is left as stored. Units stay those of the
simulation, e.g. kpc, 1e10 Msun and km/s for the Gadget defaults.

The snapshot is streamed in blocks of `chunk_size` rows. With `ids`,
only the matching particles are kept from each block, so the memory
needed is the selection plus one block.

With `n_workers > 1` the blocks are read by that many worker
processes and reassembled in order, giving the same result as a serial
read. Peak memory grows by about `3 * n_workers` blocks, and starting
the workers takes about a second, so this pays off for large snapshots,
especially with `ids`.

For a periodic snapshot the positions are unwrapped across the box
edges, so a system straddling an edge (e.g. a halo near the boundary of
a cosmological box) comes out contiguous. Each axis is wrapped to
within half a box of the mass-weighted circular mean of the loaded
particles, so the selection must be smaller than half the box (a
warning is logged otherwise). Velocities are unchanged. The box size
is converted to physical units like the positions.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **filename** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Path to the Gadget-3/4 HDF5 snapshot file. |
| **ids** | *array_like* *,* *optional* | Particle IDs to load: values of the `ParticleIDs` datasets, not positions in the per-type arrays (which halo finders such as Caesar often store). Any species; include the black holes’ IDs to centre on them. Duplicates are ignored and the particles keep their snapshot order. `None` (default) loads every particle. |
| **chunk_size** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Rows read per block (default `2**22`). |
| **periodic** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Whether the snapshot is a periodic box, with side lengths from the header `BoxSize`. `None` (default) detects it from the `PERIODIC` option Gadget-4 records in the `Config` group. A snapshot without that group (e.g. Gadget-3) is taken to be periodic if it is cosmological and has a positive `BoxSize`. |
| **cosmological** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Whether the snapshot comes from a comoving integration and needs converting to physical units. `None` (default) detects it from the `ComovingIntegrationOn` parameter Gadget-4 records in the `Parameters` group. A snapshot without that group (e.g. Gadget-3) is taken to be comoving if its header has `Redshift = 1 / Time - 1` and `Omega0 > 0`, as Gadget-2/3 write for comoving runs (`Redshift = 0` otherwise). The detected setting is logged at debug level; pass `True`/`False` to override it. |
| **n_workers** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of processes reading blocks concurrently (default 1: read serially in this process). Capped at the number of blocks. |

* **Returns:**
  **system** – All (selected) particle groups concatenated into a single system.
* **Return type:**
  [ParticleSystem](#class-particlesystem)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the file contains no particle group with `Coordinates`, if
      `ids` is given but empty, or if none of `ids` is in the
      snapshot, if the snapshot is periodic but has no positive
      `BoxSize`, or if it is cosmological but has no `Time` or
      `HubbleParam`.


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
  current scale radius, source file, centring, pattern speed and its
  uncertainty, orientation, box size, scale factor and frame).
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

Combine with [`select()`](#select) to integrate only part of the system while
the potential is built from all of it. For example, to integrate only
the stars inside `r`:

```default
pot = lf.SCFPotential.from_particles(ps)          # all particles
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


#### reference_spin

`reference_spin(family=None, radius=None, **kwargs)`

Net spin of a set of particles, as a rotation-sense reference.

Shorthand for [`lanfear.rotation_sense.reference_spin()`](rotation_sense.md#reference_spin) on this
system; see there for every option. For example, the stars within
5 length units:

```default
ref = ps.reference_spin(family="STAR", radius=5.0, potential=pot)
```

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **family** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Species to select; `None` for the whole field. |
| **radius** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or*  *(*[*float*](https://docs.python.org/3/builtins/functions.html#float) *,* [*float*](https://docs.python.org/3/builtins/functions.html#float) *)* *,* *optional* | Aperture radius, or `(inner, outer)`. |
| **\*\*kwargs** |  | Passed to [`lanfear.rotation_sense.reference_spin()`](rotation_sense.md#reference_spin) (`geometry`, `z_max`, `window`, `mask`, `name`, `potential`, `significance`, `max_iterations`). |

* **Returns:**
  **reference** – The measured reference.
* **Return type:**
  lanfear.SpinReference


#### reference_spin_profile

`reference_spin_profile(family=None, radii=None, **kwargs)`

Net spin of a set of particles in radial shells (a local reference).

Shorthand for [`lanfear.rotation_sense.reference_spin_profile()`](rotation_sense.md#reference_spin_profile) on
this system; see there for every option.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **family** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Species to select; `None` for the whole field. |
| **radii** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Shell radii. |
| **\*\*kwargs** |  | Passed to [`lanfear.rotation_sense.reference_spin_profile()`](rotation_sense.md#reference_spin_profile). |

* **Returns:**
  **reference** – The measured profile.
* **Return type:**
  lanfear.ProfileReference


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

`recentre(on='bh_all')`

Shift positions/velocities so the chosen centre is the origin.

Modifies the system in place, including `frame`.

The black-hole selections only consider the central black holes: the
shrinking-sphere method is run on all particles until the sphere holds
10% of them, and black holes outside that sphere (e.g. wandering, or
in a satellite) are ignored.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **on** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* |  |


  How to define the centre:
  - `"bh_all"` (default): COM of the central black holes. A
    warning is logged if there are more than two.
  - `"bh_massive"`: the most massive central black hole; ties go
    to the first in particle order.
  - `"shrinking_sphere"`: the shrinking-sphere centre of the field
    particles (see [`shrinking_sphere_centre()`](#shrinking_sphere_centre)).
  - `"field"`: COM of the field particles.
  - a species label such as `"STAR"`: COM of that species.
    `"BH"` is the COM of every black hole, wherever it is.

  Systems with no central black hole must pass an explicit
  alternative (e.g. `"shrinking_sphere"`) rather than relying on
  the default.
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If no particles match the requested centre selection, including
      when a black-hole selection finds none in the central sphere.
* **Return type:**
  None


#### align

`align(window_radius=None)`

Rotate so the field principal axes align with x, y, z (in place).

Diagonalises the shape tensor `T = sum m r g(r) u u^T` of every field
particle (`u = x / r`), weighted by the smooth radial window
`g(r) = exp(-r^2 / (2 R^2))` with `R = window_radius`: the longest
axis maps to x and the shortest to z. This is the tensor that
[`estimate_pattern_speed()`](#estimate_pattern_speed) uses (with the same default window), so
after alignment its principal axes are the x, y, z axes.

The window keeps the diffuse, often asymmetric outskirts and tidal
debris from biasing the shape. It depends on position only: no particle
is selected by its velocity (e.g. by energy), which would make the axes
depend on the kinematics and, in a tumbling figure, on the sense of
rotation. Assumes the system has already been recentred.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **window_radius** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Scale `R` of the radial window (physical length units). Defaults to the field half-mass radius about the origin. |

* **Returns:**
  **rotation** – The (3, 3) rotation matrix applied to positions and velocities
  (and to `pattern_speed` and `pattern_speed_sigma`, if
  already set). `frame` is updated to match.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### orient_axes

`orient_axes(reference='auto', window_radius=None, significance=3.0)`

Fix the signs of the aligned axes by half-turn rotations.

[`align()`](#align) makes x, y, z the long, intermediate and short axes but
leaves the sign of each arbitrary, so “prograde” would mean different
things from run to run. This fixes them, keeping the frame
right-handed:

1. a half turn about x (`y, z -> -y, -z`) if the z reference is
   negative: the pattern speed’s z component (`"pattern"`) or the
   field’s net `L_z` (`"spin"`). It leaves `L_x` unchanged.
2. a half turn about z (`x, y -> -x, -y`) if the net `L_x` is
   negative. It leaves `L_z` unchanged.

Afterwards a positive `L_z` (and a positive azimuthal frequency about
z) means rotating with the pattern, or with the net spin, and a
positive `L_x` means rotating with any minor-axis rotation. Positions,
velocities, `pattern_speed`, `pattern_speed_sigma` and
`frame` are rotated together. The net angular momenta use all field particles
in the smooth radial window of [`align()`](#align).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **reference** | *{"auto"* *,*  *"pattern"* *,*  *"spin"}* *or* *None* *,* *optional* | What +z points along. `"auto"` (default) uses the pattern speed if it has a non-zero z component and the net spin otherwise. None leaves the axes as they are. |
| **window_radius** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Scale of the Gaussian window (physical length units). Defaults to the field half-mass radius. |
| **significance** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | A net `L_z` (spin reference) or `L_x` below this many times its Poisson uncertainty is reported as insignificant, with a warning: its sign, and so the orientation of that axis, is then arbitrary. |

* **Returns:**
  **result** – `"rotation"` (numpy.ndarray, (3, 3) proper rotation applied),
  `"reference"` (str or None, the z reference used),
  `"net_angular_momentum"` and `"uncertainty"` (numpy.ndarray,
  (3,) windowed net `L` after orienting and its uncertainty), and
  `"significant"` (dict with bool entries `"z"` and `"x"`).
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `reference` is not recognised, or is `"pattern"` without a
      pattern speed about z.


#### detect_figure_rotation

`detect_figure_rotation(axis_ratio_threshold=0.9, rotation_threshold=0.3)`

Heuristically flag likely figure rotation (a tumbling figure).

A cheap kinematic check, used by [`prepare()`](#prepare) when the potential is
to be static, that warns when a static potential would likely
mis-assign families: a non-axisymmetric field (in-plane axis ratio
`b/a` below `axis_ratio_threshold`) with significant ordered
rotation about its short axis (`|v_rot| / sigma` above
`rotation_threshold`). [`estimate_pattern_speed()`](#estimate_pattern_speed) measures the
rotation properly. The system does not need to be aligned first.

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

`estimate_pattern_speed(window_radius=None, significance=3.0, check_rigidity=True)`

Estimate the figure’s pattern speed from a single snapshot.

Uses every field particle, weighted by the smooth radial window
`g(r) = exp(-r^2 / (2 R^2))` with `R = window_radius`, through the
shape tensor:

```default
T = sum m r g(r) u u^T,   u = x / r,  r = |x|.
```

The snapshot gives both the tensor and its exact instantaneous rate of
change:

```default
dT/dt = sum m [(g + r g') v_r u u^T + g (w u^T + u w^T)],
```

with `v_r = u . v` and `w = v - u v_r`. Each particle contributes
`m` times a velocity, bounded at both small and large radius. A
figure rotating rigidly at angular velocity `Omega` has
`dT/dt = [Omega x, T]`. In the principal frame (eigenvalues
`lambda_i`) the off-diagonal rates therefore give every component:

> Omega_k = (dT/dt)_ij / (lambda_i - lambda_j),   (i, j, k) cyclic.

This is the three-dimensional form of the single-snapshot moment method
of Dehnen, Semczuk & Schoenrich (2023). It is a continuity-equation
estimator, and it is unbiased for a figure rotating rigidly and
steadily because no particle is selected by its velocity (see
`_windowed_pattern_speed()`). The estimate is then `Omega` plus
the rotating-frame streaming term, whose expectation vanishes.
Streaming in a figure that does not tumble (ordered rotation of the
stars) therefore gives no signal.

Each component’s Poisson uncertainty is estimated from the scatter of
the per-particle contributions to `(dT/dt)_ij`. A component is kept
only if it exceeds `significance` times its uncertainty; otherwise it
is set to zero. Rotation about an axis of symmetry (`lambda_i` close
to `lambda_j`) is undefined: the uncertainty then diverges and the
component is dropped. A spherical, axisymmetric or non-tumbling figure
therefore gets a zero pattern speed, and its orbits are integrated in
a static potential.

The estimate assumes the figure rotates rigidly and steadily. With
`check_rigidity` it is compared with [`pattern_speed_profile()`](#pattern_speed_profile),
and a warning is logged if the shells disagree (differential rotation,
or a figure that is still changing shape). The system should already be
recentred in position and velocity (see [`recentre()`](#recentre)).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **window_radius** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Scale `R` of the radial window (physical length units). Defaults to the field half-mass radius about the origin. |
| **significance** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | A component is used only if `\|Omega_k\|` exceeds this many times its uncertainty (default 3). |
| **check_rigidity** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If True (default) and a pattern speed is detected, compute [`pattern_speed_profile()`](#pattern_speed_profile) and warn if any shell disagrees with the estimate by more than `significance` times its uncertainty. |

* **Returns:**
  **result** – `"pattern_speed"` (numpy.ndarray, (3,) angular velocity in the
  current frame, physical units, insignificant components zeroed);
  `"principal_axes"` (numpy.ndarray, (3, 3), columns are the long,
  intermediate and short axes of the windowed tensor in the current
  frame); `"principal_pattern_speed"` and `"uncertainty"`
  (numpy.ndarray, (3,) raw estimate and its 1-sigma uncertainty about
  each principal axis); `"pattern_speed_uncertainty"`
  (numpy.ndarray, (3,) 1-sigma uncertainty of each component of
  `"pattern_speed"` in the current frame, propagated from
  `"uncertainty"` assuming independent errors and kept for dropped
  components too, so it bounds an undetected rotation; NaN where
  undefined); `"significant"` (numpy.ndarray of bool,
  (3,)); `"eigenvalues"` (numpy.ndarray, (3,) of the normalised
  tensor, descending); `"window_radius"` (float); `"n_particles"`
  (int, particles with non-negligible weight); and `"profile"`
  (the [`pattern_speed_profile()`](#pattern_speed_profile) result, or None if not computed).
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


#### pattern_speed_profile

`pattern_speed_profile(radii=None, width=0.35)`

Pattern speed measured in a set of overlapping radial shells.

Applies the estimator of [`estimate_pattern_speed()`](#estimate_pattern_speed) with a smooth
log-normal shell window `g(r) = exp(-ln(r / r_s)^2 / (2 width^2))`
about each radius `r_s`, in place of the central Gaussian. A rigidly
rotating figure gives the same pattern speed in every shell (within the
uncertainties); a trend with radius means differential rotation or a
figure that is changing shape. Shells where the figure is nearly
spherical or axisymmetric have large uncertainties, as the rotation is
undefined there. No significance cut is applied.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **radii** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Shell radii (physical length units). Defaults to 0.25, 0.5, 1 and 2 times the field half-mass radius. |
| **width** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Width of each shell in `ln r` (default 0.35, so shells a factor of two apart overlap). |

* **Returns:**
  **profile** – `"radius"` (numpy.ndarray, (n,)); `"pattern_speed"`
  (numpy.ndarray, (n, 3) raw angular velocity in the current frame);
  `"principal_pattern_speed"` and `"uncertainty"` (numpy.ndarray,
  (n, 3) about each shell’s principal axes); `"principal_axes"`
  (numpy.ndarray, (n, 3, 3)); and `"n_particles"` (numpy.ndarray,
  (n,) particles with non-negligible weight).
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


#### prepare

`prepare(centre='bh_all', check_figure_rotation=True, pattern_speed='estimate', orient='auto')`

Recentre, align, estimate the scale radius and the pattern speed.

Convenience wrapper that runs [`recentre()`](#recentre), [`align()`](#align) and
[`estimate_scale_radius()`](#estimate_scale_radius) in sequence, then sets
`pattern_speed`, which the potentials built from this system
inherit, and finally fixes the axis signs with [`orient_axes()`](#orient_axes). By
default the pattern speed is estimated with
[`estimate_pattern_speed()`](#estimate_pattern_speed), and its uncertainty is stored as
`pattern_speed_sigma` (`None` for a given pattern speed).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **centre** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | How to define the centre, passed to [`recentre()`](#recentre) (default `"bh_all"`, the COM of the black holes in the central sphere holding 10% of the particles; `"bh_massive"` centres on the most massive of them). |
| **check_figure_rotation** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If True (default) and the resulting pattern speed is zero (so orbits will be integrated in a static potential), run [`detect_figure_rotation()`](#detect_figure_rotation) and log a warning if the figure nevertheless looks like it is tumbling. |
| **pattern_speed** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | `"estimate"` (default) to measure it with [`estimate_pattern_speed()`](#estimate_pattern_speed); `"none"` for a static figure; a number for rotation about the short axis, positive for rotation in the positive sense about the input frame’s +z; or a (3,) angular-velocity vector in the input frame. Physical units (velocity unit / length unit, e.g. km/s/kpc). A given value is rotated with the particles by [`align()`](#align) and [`orient_axes()`](#orient_axes) (so components may change sign), which keeps its sense relative to the matter: [`align()`](#align) picks the sign of each axis arbitrarily, so a value in the aligned frame would have an arbitrary sense. A number is kept exactly along the aligned short axis; a warning is logged if the input z axis is more than 60 degrees from it (the sense is then ill-defined). |
| **orient** | *{"auto"* *,*  *"pattern"* *,*  *"spin"}* *or* *None* *,* *optional* | Reference passed to [`orient_axes()`](#orient_axes) (default `"auto"`: +z along the pattern speed if the figure rotates, else along the net spin). None leaves the axis signs arbitrary. |

* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `pattern_speed` is not one of the accepted forms, or
      [`recentre()`](#recentre) finds no particles for `centre` (e.g. no black
      hole in the central sphere).
* **Return type:**
  None
