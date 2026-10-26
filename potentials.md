# Potentials

`Potential`, `DiscPotential` and `MultiComponentPotential` share a common
interface – unit handling (`to_ho_state`, `period_to_physical`), black-hole
bookkeeping (`add_black_hole`, `n_black_holes`, and the `binary`
properties of a two-BH snapshot, see [`lanfear.binary`](#module-lanfear.binary)), evaluation (`potential`,
`acceleration`, `core` for the orbit drivers), `validate` and
`plot_potential_plane` – implemented once and listed below on each class.


High-level potential construction, unit handling, and validation.

[`Potential`](#class-potential) wraps the C++ `lanfear._core.SCFPotential`. It takes a
`ParticleSystem`, splits off the black hole(s), normalises the field
particles into Hernquist-Ostriker (HO) units, builds the SCF expansion, and
re-attaches each black hole as a softened point mass at its actual (possibly
off-centre) position. A bound SMBH binary inside its sphere of influence is
re-attached as one combined point mass at its centre of mass instead (see
[`lanfear.binary`](#module-lanfear.binary) and the `binary_treatment` argument of
[`Potential.from_particles()`](#classmethod-from_particles)).

It also provides `validate()`, which compares the analytical SCF potential
to the direct-summation potential of the simulation particles and reports the
fractional agreement – the `< X%` check in the workflow.


### *class* ValidationResult

`ValidationResult(radii, rel_error, median, p90, worst)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Summary of the SCF-vs-direct comparison (dimensionless relative errors).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **radii** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | HO-unit sample radii at which the comparison was made. |
| **rel_error** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | `\|Phi_scf - Phi_direct\| / \|Phi_direct\|` per sample point (or per shell). |
| **median** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Median relative error. |
| **p90** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | 90th-percentile relative error. |
| **worst** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Maximum relative error. |



#### passed

`passed(tolerance)`

Test whether the fit meets a tolerance.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **tolerance** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Maximum acceptable median relative error (a fraction, e.g. `0.02`). |

* **Returns:**
  **passed** – True if the median relative error is below `tolerance`.
* **Return type:**
  [bool](https://docs.python.org/3/builtins/functions.html#bool)


### *class* TruncationSweep

`TruncationSweep(n_max_values, l_max_at_n, median_error_vs_n, l_max_values, n_max_at_l, median_error_vs_l)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Validation error vs SCF truncation order (a convergence sweep).

Two one-dimensional sweeps: the radial order `n_max` is varied at fixed
(largest) `l_max`, and `l_max` is varied at fixed (largest) `n_max`.
The median SCF-vs-direct error should flatten once the expansion resolves
the field; continued improvement means the order is still too low.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **n_max_values** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | Radial orders tested (at `l_max = l_max_at_n`). |
| **l_max_at_n** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | The `l_max` used for the `n_max` sweep. |
| **median_error_vs_n** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | Median relative error at each `n_max`. |
| **l_max_values** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | Angular orders tested (at `n_max = n_max_at_l`). |
| **n_max_at_l** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | The `n_max` used for the `l_max` sweep. |
| **median_error_vs_l** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | Median relative error at each `l_max`. |



#### plot

`plot(axes=None)`

Plot the median validation error against `n_max` and `l_max`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **axes** | *pair* *of* *matplotlib.axes.Axes* *,* *optional* | The `(ax_n, ax_l)` axes to draw into. A new 1x2 figure is created if omitted. |

* **Returns:**
  **axes** – The `(ax_n, ax_l)` axes drawn on.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) of matplotlib.axes.Axes


### *class* Potential

`Potential(scf, scale_radius, field_mass, field_pos_ho, field_mass_ho, G=43009.1, n_max=None, l_max=None)`

Bases: `_PotentialBase`

Analytical potential (SCF field + softened point-mass black holes).

Wrap a built C++ SCF potential and record its unit system.

Most callers should use [`from_particles()`](#classmethod-from_particles) rather than constructing
this directly.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scf** | *lanfear._core.SCFPotential* | The built C++ SCF expansion (field particles only). |
| **scale_radius** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Physical length used as the HO length unit. |
| **field_mass** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Total physical mass of the field (non-BH) particles; the HO mass unit. |
| **field_pos_ho** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) field-particle positions in HO units (kept for validation). |
| **field_mass_ho** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) field-particle masses in HO units (kept for validation). |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system, setting the HO velocity/time units. Defaults to the Gadget value. |
| **n_max** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Radial truncation order the expansion was built with (recorded for provenance; see [`from_particles()`](#classmethod-from_particles)). |
| **l_max** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Angular truncation order the expansion was built with (recorded for provenance; see [`from_particles()`](#classmethod-from_particles)). |



#### *classmethod* from_particles

`from_particles(particles, n_max, l_max, bh_softening=0.001, G=43009.1, binary_treatment='auto')`

Build the analytical potential from a prepared ParticleSystem.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particles** | [*ParticleSystem*](particle_system.md#class-particlesystem) | A system that has already been `prepare()`d (recentred, aligned, scale radius and pattern speed estimated). Its `pattern_speed` is inherited as the potential’s [`pattern_speed`](#property-pattern_speed--ndarray). |
| **n_max** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Radial truncation order of the HO expansion. |
| **l_max** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Angular (spherical-harmonic) truncation order of the HO expansion. |
| **bh_softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Spline (Gadget4) softening length for each separately attached black hole, in units of the scale radius. A combined SMBH binary (see `binary_treatment`) is softened with its semimajor axis instead. |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system (default Gadget). |
| **binary_treatment** | *{"auto"* *,*  *"point"* *,*  *"separate"}* *,* *optional* | How to represent a snapshot holding two BHs (see [`lanfear.binary.resolve_binary_treatment()`](#resolve_binary_treatment)). `"auto"` (default) attaches a bound binary whose semimajor axis is below its influence radius as one point mass at its centre of mass, and a wider pair as two separate softened masses; `"point"` and `"separate"` force either representation. A combined binary is softened with a softening length equal to its semimajor axis (not `bh_softening`). The binary’s properties are stored on `binary`. |

* **Returns:**
  **potential** – The analytical potential with any black holes re-attached.
* **Return type:**
  [Potential](#class-potential)


#### validate

`validate(n_shells=24, n_directions=64, r_range=None, softening=None, include_bh=False, seed=0)`

Compare the SCF potential against direct summation.

Samples `n_directions` random directions on each of `n_shells`
log-spaced radii, averaging away particle discreteness noise, and
reports the fractional agreement.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **n_shells** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of log-spaced radial shells to sample. |
| **n_directions** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of isotropic directions sampled per shell. |
| **r_range** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | `(r_min, r_max)` in *physical* units. Defaults to the 1st-99th percentile of the field-particle radii. |
| **softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Softening for the direct sum, in HO units. Defaults to a mean interparticle-spacing estimate, which tames discreteness noise. |
| **include_bh** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If True the SCF side includes the black-hole term. Left off by default so the check targets the *field* expansion, which is what the SCF is responsible for representing. |
| **seed** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Seed for the random direction sampling. |

* **Returns:**
  **result** – The per-shell and aggregate relative errors.
* **Return type:**
  [ValidationResult](#class-validationresult)


#### *classmethod* truncation_convergence

`truncation_convergence(particles, n_max_values, l_max_values, G=43009.1, **validate_kwargs)`

Validation-error-vs-truncation sweep (rebuilds the expansion).

Rebuilds the SCF potential over a range of truncation orders and records
the median SCF-vs-direct error, so convergence in `n_max` and `l_max`
can be read off directly. `n_max` is swept at the largest `l_max` and
vice versa. Each point is a full build plus [`validate()`](#validate), so use a
modest grid (and/or a particle subsample).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particles** | [*ParticleSystem*](particle_system.md#class-particlesystem) | The (prepared) system to rebuild the expansion from. |
| **n_max_values** | *sequence* *of* [*int*](https://docs.python.org/3/builtins/functions.html#int) | Radial orders to test. |
| **l_max_values** | *sequence* *of* [*int*](https://docs.python.org/3/builtins/functions.html#int) | Angular orders to test. |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system. |
| **\*\*validate_kwargs** |  | Passed to [`validate()`](#validate) (e.g. `n_shells`, `n_directions`, `seed`). |

* **Returns:**
  **sweep** – The median error along each of the two truncation sweeps.
* **Return type:**
  [TruncationSweep](#class-truncationsweep)


#### acceleration

`acceleration(points)`

Evaluate the acceleration at physical Cartesian points.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **points** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) points in physical length units. |

* **Returns:**
  **acc** – (N, 3) accelerations in HO units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### add_black_hole

`add_black_hole(mass, position, softening=0.001)`

Add a softened point mass to the potential.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **mass** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Black-hole mass in *physical* units. |
| **position** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) black-hole position in *physical* units. |
| **softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Spline (Gadget4) softening length in scale-radius (HO) units. |

* **Return type:**
  None


#### *property* core

The underlying picklable C++ potential (for the orbit drivers).

* **Returns:**
  **core** – The wrapped C++ potential object.
* **Return type:**
  lanfear._core.SCFPotential, [DiscPotential](#class-discpotential) or CompositePotential


#### *property* n_black_holes *: [int](https://docs.python.org/3/builtins/functions.html#int)*

Number of black holes attached to the potential.

* **Returns:**
  **n** – The number of softened point masses.
* **Return type:**
  [int](https://docs.python.org/3/builtins/functions.html#int)


#### *property* pattern_speed *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Angular velocity at which the figure rotates (physical units).

Inherited from `particles.pattern_speed` by `from_particles` (see
`lanfear.ParticleSystem.prepare()`), together with its uncertainty
`pattern_speed_sigma`, and may be reassigned (which clears the
uncertainty): `None`
or `"none"` makes the potential static, a number rotates it about z,
and a (3,) vector sets the full angular velocity (velocity unit /
length unit, e.g. km/s/kpc). Orbits are integrated in the inertial
frame in the potential rotating at this rate, and analysed in the
co-rotating frame (see `lanfear.analyse_family()`).

* **Returns:**
  **omega** – (3,) angular velocity; all zero for a static potential.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* pattern_speed_ho *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

The pattern speed in HO units (rad / HO time), for the C++ core.

* **Returns:**
  **omega_ho** – (3,) angular velocity in HO units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### period_to_physical

`period_to_physical(period_ho)`

Convert an HO-unit period/time to physical time units.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **period_ho** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | Time(s) in HO units. |

* **Returns:**
  **period_phys** – The same time(s) in physical units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### plot_potential_plane

`plot_potential_plane(centre, box_size, plane='xy', n_grid=150, softening=0.001, axes=None, cmap='bone', residual_cmap='RdBu_r')`

Filled-contour plot of the potential in a thin planar slice.

Evaluates the potential on a regular grid spanning `box_size` about
`centre`, in the requested coordinate plane, at zero thickness (a
true 2-D slice with the third coordinate held fixed at `centre`’s
component, not a projection or column sum). Produces a 1x2 figure:
the left panel is the fitted potential (the analytic expansion plus
any black holes, i.e. what [`potential()`](#potential) returns); the right
panel is the residual `fitted - true`, where “true” is the direct-
summation potential of the field particles plus the same analytic
black-hole term(s) (see [`validate()`](#validate)).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **centre** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) physical-unit centre of the slice. |
| **box_size** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | `(length_1, length_2)` physical-unit side lengths of the box along the plane’s two in-plane axes. |
| **plane** | *{"xy"* *,*  *"xz"* *,*  *"yz"}* *,* *optional* | Coordinate plane to slice (default `"xy"`); the third coordinate is held fixed at the corresponding component of `centre`. |
| **n_grid** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of grid points per side (default 150). |
| **softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Spline (Gadget4) softening length (scale-radius/HO units) applied to the direct-summation “true” potential (default 1e-3, matching the default softening of a separately attached black hole). |
| **axes** | *pair* *of* *matplotlib.axes.Axes* *,* *optional* | The `(ax_fit, ax_residual)` axes to draw into. A new 1x2 figure is created if omitted. |
| **cmap** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Colormap for the fitted-potential panel. |
| **residual_cmap** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Diverging colormap for the residual panel (centred on zero). |

* **Returns:**
  **axes** – The `(ax_fit, ax_residual)` axes drawn on.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) of matplotlib.axes.Axes
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `plane` is not one of `"xy"`, `"xz"`, `"yz"`.


#### potential

`potential(points)`

Evaluate the potential at physical Cartesian points.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **points** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) points in physical length units. |

* **Returns:**
  **phi** – (N,) potential values in HO units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* rotating *: [bool](https://docs.python.org/3/builtins/functions.html#bool)*

Whether the figure rotates (a non-zero [`pattern_speed`](#property-pattern_speed--ndarray)).

* **Returns:**
  **rotating** – True if any component of the pattern speed is non-zero.
* **Return type:**
  [bool](https://docs.python.org/3/builtins/functions.html#bool)


#### to_ho_state

`to_ho_state(pos_phys, vel_phys)`

Convert physical positions/velocities to HO integration states.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **pos_phys** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) positions in physical length units. |
| **vel_phys** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) velocities in physical velocity units (km/s for the default Gadget system). |

* **Returns:**
  **states** – (N, 6) `(x, y, z, vx, vy, vz)` states in HO units, ready for
  `integrate_batch`/`analyse_batch`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


Disc-adapted basis-function potential for flattened systems.

Wraps `lanfear._core.DiscPotential` (a Miyamoto-Nagai basis). The field
particles are expanded in a set of MN density-potential pairs of several radial
and vertical scales; the (non-orthonormal) coefficients solve the Galerkin
system `gram @ c = b` where `b` is the SCF particle sum and `gram` is the
fixed basis Gram matrix. The black hole is re-attached as a softened point mass
(a compact SMBH binary as one combined point mass, see [`lanfear.binary`](#module-lanfear.binary)),
exactly as for the spheroidal `Potential`.

Use this for strongly flattened / disc-like systems; use `Potential`
(Hernquist-Ostriker) for spherical-ish ones.


### *class* DiscPotential

`DiscPotential(core, scale_radius, field_mass, field_pos_ho, field_mass_ho, gram, G=43009.1)`

Bases: `_PotentialBase`

Analytical disc potential (MN basis field + softened black holes).

Wrap a built C++ disc potential and record its unit system.

Most callers should use [`from_particles()`](#classmethod-from_particles-1) rather than constructing
this directly.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **core** | *lanfear._core.DiscPotential* | The built C++ disc-basis potential (coefficients already set). |
| **scale_radius** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Physical length used as the HO length unit. |
| **field_mass** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Total physical mass of the field particles; the HO mass unit. |
| **field_pos_ho** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) field-particle positions in HO units (kept for validation). |
| **field_mass_ho** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) field-particle masses in HO units (kept for validation). |
| **gram** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (M, M) basis Gram matrix used to solve for the coefficients. |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system (default Gadget). |



#### *static* default_basis

`default_basis(pos_ho, n_radial=8, n_vert=3)`

Build a geometric grid of MN (radial, thickness) scales.

Radial scales span roughly the cylindrical extent of the particles;
thickness scales span the vertical extent. Every combination of a radial
and a vertical scale becomes one basis member.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **pos_ho** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) field positions in HO units. |
| **n_radial** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of radial (`a`) scales. |
| **n_vert** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of vertical (`b`) scales. |

* **Returns:**
  * **a** (*numpy.ndarray*) – (n_radial \* n_vert,) radial scale of each basis member.
  * **b** (*numpy.ndarray*) – (n_radial \* n_vert,) vertical scale of each basis member.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]


#### *classmethod* from_particles

`from_particles(particles, n_radial=8, n_vert=3, a_scales=None, b_scales=None, rcond=0.0001, bh_softening=0.001, G=43009.1, binary_treatment='auto')`

Build the disc potential from a prepared ParticleSystem.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particles** | [*ParticleSystem*](particle_system.md#class-particlesystem) | A system that has already been `prepare()`d (recentred, aligned, scale radius and pattern speed estimated). Its `pattern_speed` is inherited as the potential’s [`pattern_speed`](#property-pattern_speed--ndarray-1). |
| **n_radial** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of radial scales in the default basis. |
| **n_vert** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of vertical scales in the default basis. |
| **a_scales** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Explicit basis scales; if both are given they override the default basis built from the particle distribution. |
| **b_scales** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Explicit basis scales; if both are given they override the default basis built from the particle distribution. |
| **rcond** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Eigenvalue-truncation level of the (ill-conditioned) Gram solve: smaller keeps more basis modes (better fit, less stable), larger is smoother/more robust. |
| **bh_softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Spline (Gadget4) softening length for each separately attached black hole, in scale-radius units. A combined SMBH binary (see `binary_treatment`) is softened with its semimajor axis instead. |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system (default Gadget). |
| **binary_treatment** | *{"auto"* *,*  *"point"* *,*  *"separate"}* *,* *optional* | How to represent a snapshot holding two BHs (see [`lanfear.binary.resolve_binary_treatment()`](#resolve_binary_treatment)). `"auto"` (default) attaches a bound binary whose semimajor axis is below its influence radius as one point mass at its centre of mass, and a wider pair as two separate softened masses; `"point"` and `"separate"` force either representation. A combined binary is softened with a softening length equal to its semimajor axis (not `bh_softening`). The binary’s properties are stored on `binary`. |

* **Returns:**
  **potential** – The disc potential with any black holes re-attached.
* **Return type:**
  [DiscPotential](#class-discpotential)


#### validate

`validate(n_points=2000, softening=None, include_bh=False, seed=0)`

Compare the disc-basis potential to direct summation.

Probes a random subset of field-particle positions (appropriate for a
flattened geometry) and reports the fractional agreement.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **n_points** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of probe points sampled from the field particles. |
| **softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Softening for the direct sum, in HO units. Defaults to a mean interparticle-spacing estimate. |
| **include_bh** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If True the basis side includes the black-hole term. Left off by default so the check targets the field expansion. |
| **seed** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Seed for the random probe-point selection. |

* **Returns:**
  **result** – The per-point and aggregate relative errors.
* **Return type:**
  [ValidationResult](#class-validationresult)


#### acceleration

`acceleration(points)`

Evaluate the acceleration at physical Cartesian points.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **points** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) points in physical length units. |

* **Returns:**
  **acc** – (N, 3) accelerations in HO units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### add_black_hole

`add_black_hole(mass, position, softening=0.001)`

Add a softened point mass to the potential.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **mass** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Black-hole mass in *physical* units. |
| **position** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) black-hole position in *physical* units. |
| **softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Spline (Gadget4) softening length in scale-radius (HO) units. |

* **Return type:**
  None


#### *property* core

The underlying picklable C++ potential (for the orbit drivers).

* **Returns:**
  **core** – The wrapped C++ potential object.
* **Return type:**
  lanfear._core.SCFPotential, [DiscPotential](#class-discpotential) or CompositePotential


#### *property* n_black_holes *: [int](https://docs.python.org/3/builtins/functions.html#int)*

Number of black holes attached to the potential.

* **Returns:**
  **n** – The number of softened point masses.
* **Return type:**
  [int](https://docs.python.org/3/builtins/functions.html#int)


#### *property* pattern_speed *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Angular velocity at which the figure rotates (physical units).

Inherited from `particles.pattern_speed` by `from_particles` (see
`lanfear.ParticleSystem.prepare()`), together with its uncertainty
`pattern_speed_sigma`, and may be reassigned (which clears the
uncertainty): `None`
or `"none"` makes the potential static, a number rotates it about z,
and a (3,) vector sets the full angular velocity (velocity unit /
length unit, e.g. km/s/kpc). Orbits are integrated in the inertial
frame in the potential rotating at this rate, and analysed in the
co-rotating frame (see `lanfear.analyse_family()`).

* **Returns:**
  **omega** – (3,) angular velocity; all zero for a static potential.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* pattern_speed_ho *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

The pattern speed in HO units (rad / HO time), for the C++ core.

* **Returns:**
  **omega_ho** – (3,) angular velocity in HO units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### period_to_physical

`period_to_physical(period_ho)`

Convert an HO-unit period/time to physical time units.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **period_ho** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | Time(s) in HO units. |

* **Returns:**
  **period_phys** – The same time(s) in physical units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### plot_potential_plane

`plot_potential_plane(centre, box_size, plane='xy', n_grid=150, softening=0.001, axes=None, cmap='bone', residual_cmap='RdBu_r')`

Filled-contour plot of the potential in a thin planar slice.

Evaluates the potential on a regular grid spanning `box_size` about
`centre`, in the requested coordinate plane, at zero thickness (a
true 2-D slice with the third coordinate held fixed at `centre`’s
component, not a projection or column sum). Produces a 1x2 figure:
the left panel is the fitted potential (the analytic expansion plus
any black holes, i.e. what [`potential()`](#potential-1) returns); the right
panel is the residual `fitted - true`, where “true” is the direct-
summation potential of the field particles plus the same analytic
black-hole term(s) (see [`validate()`](#validate-1)).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **centre** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) physical-unit centre of the slice. |
| **box_size** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | `(length_1, length_2)` physical-unit side lengths of the box along the plane’s two in-plane axes. |
| **plane** | *{"xy"* *,*  *"xz"* *,*  *"yz"}* *,* *optional* | Coordinate plane to slice (default `"xy"`); the third coordinate is held fixed at the corresponding component of `centre`. |
| **n_grid** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of grid points per side (default 150). |
| **softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Spline (Gadget4) softening length (scale-radius/HO units) applied to the direct-summation “true” potential (default 1e-3, matching the default softening of a separately attached black hole). |
| **axes** | *pair* *of* *matplotlib.axes.Axes* *,* *optional* | The `(ax_fit, ax_residual)` axes to draw into. A new 1x2 figure is created if omitted. |
| **cmap** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Colormap for the fitted-potential panel. |
| **residual_cmap** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Diverging colormap for the residual panel (centred on zero). |

* **Returns:**
  **axes** – The `(ax_fit, ax_residual)` axes drawn on.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) of matplotlib.axes.Axes
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `plane` is not one of `"xy"`, `"xz"`, `"yz"`.


#### potential

`potential(points)`

Evaluate the potential at physical Cartesian points.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **points** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) points in physical length units. |

* **Returns:**
  **phi** – (N,) potential values in HO units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* rotating *: [bool](https://docs.python.org/3/builtins/functions.html#bool)*

Whether the figure rotates (a non-zero [`pattern_speed`](#property-pattern_speed--ndarray-1)).

* **Returns:**
  **rotating** – True if any component of the pattern speed is non-zero.
* **Return type:**
  [bool](https://docs.python.org/3/builtins/functions.html#bool)


#### to_ho_state

`to_ho_state(pos_phys, vel_phys)`

Convert physical positions/velocities to HO integration states.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **pos_phys** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) positions in physical length units. |
| **vel_phys** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) velocities in physical velocity units (km/s for the default Gadget system). |

* **Returns:**
  **states** – (N, 6) `(x, y, z, vx, vy, vz)` states in HO units, ready for
  `integrate_batch`/`analyse_batch`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


Multi-species potential: an independently-fit basis per particle species,
linearly superposed – e.g. a stellar disc embedded in a dark-matter halo.

A single basis (the spheroidal SCF of `Potential`, or the disc
basis of `DiscPotential`) fits one shape well. A galaxy built
from physically distinct components – a flattened stellar disc inside a
round-ish dark-matter halo, say – is not well represented by either alone.
[`MultiComponentPotential`](#class-multicomponentpotential) instead fits each species its own basis and
adds the results together: Poisson’s equation is linear, so the sum of the
components’ physical potentials/accelerations is the exact potential/
acceleration of the combined system.

## Unit bookkeeping

`Potential` and `DiscPotential` each work
internally in their own Hernquist-Ostriker-style units: `G = (that
component's field mass) = (that component's scale radius) = 1`. Two
components built independently are therefore expressed on different physical
scales and cannot simply be added. This class picks one shared composite unit
system – length unit `L0` (default: the half-mass radius of every species
combined) and mass unit `M0` (the combined field mass) – and rescales each
component into it. For component `i` with its own scale radius `a_i` and
field mass `M_i`:

> coord_scale_i = L0 / a_i
> phi_weight_i  = (M_i / M0) \* coord_scale_i
> acc_weight_i  = (M_i / M0) \* coord_scale_i \*\* 2

so that, writing `x_h` for a composite-HO coordinate,

> phi_h(x_h)   = sum_i phi_weight_i \* component_i.potential(x_h \* coord_scale_i)
> accel_h(x_h) = sum_i acc_weight_i \* component_i.acceleration(x_h \* coord_scale_i)

reproduce the composite-HO-normalised sum of the components’ physical fields
(see `include/lanfear/composite_potential.hpp` for the same derivation on
the C++ side, where the weighted sum is actually evaluated).


### *class* ComponentSpec

`ComponentSpec(builder, kwargs)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Which potential type (and build kwargs) to fit to one species.

Not constructed directly; use [`scf_component()`](#scf_component) or
[`disc_component()`](#disc_component).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **builder** | [*type*](https://docs.python.org/3/builtins/functions.html#type) | `Potential` or `DiscPotential` – the class whose `from_particles` builds this component. |
| **kwargs** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) | Keyword arguments forwarded to `builder.from_particles` (excluding `particles` and `G`, which [`MultiComponentPotential`](#class-multicomponentpotential) supplies itself). |



#### build

`build(particles, G)`

Fit this component to one species’ particles.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particles** | [*ParticleSystem*](particle_system.md#class-particlesystem) | The (single-species) particles to fit. |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Gravitational constant in the physical unit system. |

* **Returns:**
  **component** – The fitted single-species potential.
* **Return type:**
  [Potential](#class-potential) or [DiscPotential](#class-discpotential)


### scf_component

`scf_component(**kwargs)`

A Hernquist-Ostriker SCF component spec, for a spherical-ish species.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **\*\*kwargs** |  | Forwarded to `Potential.from_particles()`; `n_max` and `l_max` are required – there is no default truncation order. |

* **Returns:**
  **spec** – Declarative spec for [`MultiComponentPotential.from_particles()`](#classmethod-from_particles-2).
* **Return type:**
  [ComponentSpec](#class-componentspec)
* **Raises:**
  [**TypeError**](https://docs.python.org/3/builtins/exceptions.html#TypeError) – If `n_max` or `l_max` is not given.


### disc_component

`disc_component(**kwargs)`

A Miyamoto-Nagai disc-basis component spec, for a flattened species.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **\*\*kwargs** |  | Forwarded to `DiscPotential.from_particles()` (e.g. `n_radial`, `n_vert`, or explicit `a_scales`/`b_scales`). |

* **Returns:**
  **spec** – Declarative spec for [`MultiComponentPotential.from_particles()`](#classmethod-from_particles-2).
* **Return type:**
  [ComponentSpec](#class-componentspec)


### *class* ComponentInfo

`ComponentInfo(kind, scale_radius, field_mass, n_particles)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Provenance of one fitted species component.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **kind** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | The component class name (`"Potential"` or `"DiscPotential"`). |
| **scale_radius** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | The component’s own (physical) scale radius. |
| **field_mass** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | The component’s own (physical) field mass. |
| **n_particles** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Number of particles of this species that were fit. |



### *class* MultiComponentPotential

`MultiComponentPotential(core, length_unit, field_mass, field_pos_ho, field_mass_ho, G, components, sub_potentials)`

Bases: `_PotentialBase`

Linear superposition of an independently-fit potential per species.

Build with [`from_particles()`](#classmethod-from_particles-2), giving one [`ComponentSpec`](#class-componentspec) (see
[`scf_component()`](#scf_component)/[`disc_component()`](#disc_component)) per particle species present
in the snapshot – there is no default potential type, since silently
guessing wrong (e.g. treating a disc as spherical) would produce a bad fit
without warning. The result interfaces with the rest of lanfear exactly
like a single-component potential ([`core`](#property-core-2), [`to_ho_state()`](#to_ho_state-2),
[`potential()`](#potential-2)/[`acceleration()`](#acceleration-2), orbit integration/analysis,
[`validate()`](#validate-2), [`plot_potential_plane()`](#plot_potential_plane-2)), since Poisson’s equation
is linear and the composite is just the (unit-reconciled) sum of the
components – see the module docstring for the unit bookkeeping.

### Example

```default
pot = lf.MultiComponentPotential.from_particles(
    ps,
    components={
        "STAR": lf.disc_component(n_radial=8, n_vert=3),
        "DM": lf.scf_component(n_max=18, l_max=7),
    },
)
```

Wrap a built C++ composite potential and record its unit system.

Most callers should use [`from_particles()`](#classmethod-from_particles-2) rather than
constructing this directly.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **core** | *lanfear._core.CompositePotential* | The built C++ composite (each component already weighted). |
| **length_unit** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Physical length used as the shared (composite) HO length unit. |
| **field_mass** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Total physical mass of every species’ field particles combined; the shared HO mass unit. |
| **field_pos_ho** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) every species’ field-particle positions, in the composite’s HO units (kept for validation). |
| **field_mass_ho** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) every species’ field-particle masses, in the composite’s HO units (kept for validation). |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system. |
| **components** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *of* *str to ComponentInfo* | Per-species build provenance, for introspection/logging. |
| **sub_potentials** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *of* *str to* *(*[*Potential*](#class-potential) *or* [*DiscPotential*](#class-discpotential) *)* | The fitted per-species potentials, kept so [`validate_component()`](#validate_component) can delegate to each one’s own `validate()`. |



#### *classmethod* from_particles

`from_particles(particles, components, bh_softening=0.001, G=43009.1, length_unit=None, binary_treatment='auto')`

Fit one component per species and superpose them.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particles** | [*ParticleSystem*](particle_system.md#class-particlesystem) | A system that has already been `prepare()`d (recentred, aligned, pattern speed estimated). Its own `scale_radius` is not used – each component estimates its own from its species subset. Its `pattern_speed` (estimated from every species together) is inherited as the composite’s [`pattern_speed`](#property-pattern_speed--ndarray-2): all components rotate together as one figure. |
| **components** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *of* *str to ComponentSpec* | One [`scf_component()`](#scf_component)/[`disc_component()`](#disc_component) per species present in `particles.field`. Every present species must have an entry, and every entry must match a present species – there is no default potential type. |
| **bh_softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Spline (Gadget4) softening length for each separately attached black hole, in composite length-unit units. Black holes are attached once, at the composite level, not per-component. A combined SMBH binary (see `binary_treatment`) is softened with its semimajor axis instead. |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system (default Gadget). |
| **length_unit** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Physical length used as the shared HO length unit. Defaults to the Hernquist-style scale radius (`r_half / (1 + sqrt(2))`, see `ParticleSystem.estimate_scale_radius()`) of every species’ field particles combined – the same convention each individual component uses for its own scale radius, so a single-species system reduces exactly to that component’s own result. |
| **binary_treatment** | *{"auto"* *,*  *"point"* *,*  *"separate"}* *,* *optional* | How to represent a snapshot holding two BHs (see [`lanfear.binary.resolve_binary_treatment()`](#resolve_binary_treatment)). `"auto"` (default) attaches a bound binary whose semimajor axis is below its influence radius as one point mass at its centre of mass, and a wider pair as two separate softened masses; `"point"` and `"separate"` force either representation. A combined binary is softened with a softening length equal to its semimajor axis (not `bh_softening`). The binary’s properties are stored on `binary`. |

* **Returns:**
  **potential** – The superposed potential with any black holes re-attached.
* **Return type:**
  [MultiComponentPotential](#class-multicomponentpotential)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If a species present in `particles.field` has no entry in
      `components`, if `components` has an entry for a species not
      present, if a species subset is empty, or if
      `binary_treatment` is not recognised.


#### validate

`validate(n_points=2000, softening=None, include_bh=False, seed=0)`

Compare the composite potential to direct summation.

Probes a random subset of every species’ field-particle positions
combined (the general-purpose scheme, appropriate regardless of the
composite’s overall shape) and reports the fractional agreement
against the direct-summation potential of every species together –
the physically correct “truth”, since real gravity does not know
about the species split. To check one species’ own fit in isolation,
use [`validate_component()`](#validate_component).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **n_points** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of probe points sampled from the combined field particles. |
| **softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Softening for the direct sum, in composite HO units. Defaults to a mean interparticle-spacing estimate. |
| **include_bh** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If True the analytic side includes the black-hole term. Left off by default so the check targets the field components. |
| **seed** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Seed for the random probe-point selection. |

* **Returns:**
  **result** – The per-point and aggregate relative errors.
* **Return type:**
  [ValidationResult](#class-validationresult)


#### validate_component

`validate_component(label, **kwargs)`

Goodness-of-fit of one species’ own basis, in isolation.

Delegates to that species’ own fitted potential’s `validate()`,
which compares it against direct summation of *that species alone* –
useful for diagnosing which component is driving a poor composite fit
(see [`validate()`](#validate-2) for the combined, physically correct check).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **label** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Species label (a key of the `components` dict passed to [`from_particles()`](#classmethod-from_particles-2)). |
| **\*\*kwargs** |  | Passed through to that component’s `validate()` (`Potential.validate` or `DiscPotential.validate`, depending on which basis was used). |

* **Returns:**
  **result** – That component’s own per-point/shell and aggregate relative errors.
* **Return type:**
  [ValidationResult](#class-validationresult)
* **Raises:**
  [**KeyError**](https://docs.python.org/3/builtins/exceptions.html#KeyError) – If `label` is not one of this potential’s components.


#### acceleration

`acceleration(points)`

Evaluate the acceleration at physical Cartesian points.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **points** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) points in physical length units. |

* **Returns:**
  **acc** – (N, 3) accelerations in HO units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### add_black_hole

`add_black_hole(mass, position, softening=0.001)`

Add a softened point mass to the potential.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **mass** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Black-hole mass in *physical* units. |
| **position** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) black-hole position in *physical* units. |
| **softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Spline (Gadget4) softening length in scale-radius (HO) units. |

* **Return type:**
  None


#### *property* core

The underlying picklable C++ potential (for the orbit drivers).

* **Returns:**
  **core** – The wrapped C++ potential object.
* **Return type:**
  lanfear._core.SCFPotential, [DiscPotential](#class-discpotential) or CompositePotential


#### *property* n_black_holes *: [int](https://docs.python.org/3/builtins/functions.html#int)*

Number of black holes attached to the potential.

* **Returns:**
  **n** – The number of softened point masses.
* **Return type:**
  [int](https://docs.python.org/3/builtins/functions.html#int)


#### *property* pattern_speed *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Angular velocity at which the figure rotates (physical units).

Inherited from `particles.pattern_speed` by `from_particles` (see
`lanfear.ParticleSystem.prepare()`), together with its uncertainty
`pattern_speed_sigma`, and may be reassigned (which clears the
uncertainty): `None`
or `"none"` makes the potential static, a number rotates it about z,
and a (3,) vector sets the full angular velocity (velocity unit /
length unit, e.g. km/s/kpc). Orbits are integrated in the inertial
frame in the potential rotating at this rate, and analysed in the
co-rotating frame (see `lanfear.analyse_family()`).

* **Returns:**
  **omega** – (3,) angular velocity; all zero for a static potential.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* pattern_speed_ho *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

The pattern speed in HO units (rad / HO time), for the C++ core.

* **Returns:**
  **omega_ho** – (3,) angular velocity in HO units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### period_to_physical

`period_to_physical(period_ho)`

Convert an HO-unit period/time to physical time units.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **period_ho** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | Time(s) in HO units. |

* **Returns:**
  **period_phys** – The same time(s) in physical units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### plot_potential_plane

`plot_potential_plane(centre, box_size, plane='xy', n_grid=150, softening=0.001, axes=None, cmap='bone', residual_cmap='RdBu_r')`

Filled-contour plot of the potential in a thin planar slice.

Evaluates the potential on a regular grid spanning `box_size` about
`centre`, in the requested coordinate plane, at zero thickness (a
true 2-D slice with the third coordinate held fixed at `centre`’s
component, not a projection or column sum). Produces a 1x2 figure:
the left panel is the fitted potential (the analytic expansion plus
any black holes, i.e. what [`potential()`](#potential-2) returns); the right
panel is the residual `fitted - true`, where “true” is the direct-
summation potential of the field particles plus the same analytic
black-hole term(s) (see [`validate()`](#validate-2)).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **centre** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) physical-unit centre of the slice. |
| **box_size** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | `(length_1, length_2)` physical-unit side lengths of the box along the plane’s two in-plane axes. |
| **plane** | *{"xy"* *,*  *"xz"* *,*  *"yz"}* *,* *optional* | Coordinate plane to slice (default `"xy"`); the third coordinate is held fixed at the corresponding component of `centre`. |
| **n_grid** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of grid points per side (default 150). |
| **softening** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Spline (Gadget4) softening length (scale-radius/HO units) applied to the direct-summation “true” potential (default 1e-3, matching the default softening of a separately attached black hole). |
| **axes** | *pair* *of* *matplotlib.axes.Axes* *,* *optional* | The `(ax_fit, ax_residual)` axes to draw into. A new 1x2 figure is created if omitted. |
| **cmap** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Colormap for the fitted-potential panel. |
| **residual_cmap** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Diverging colormap for the residual panel (centred on zero). |

* **Returns:**
  **axes** – The `(ax_fit, ax_residual)` axes drawn on.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) of matplotlib.axes.Axes
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `plane` is not one of `"xy"`, `"xz"`, `"yz"`.


#### potential

`potential(points)`

Evaluate the potential at physical Cartesian points.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **points** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) points in physical length units. |

* **Returns:**
  **phi** – (N,) potential values in HO units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* rotating *: [bool](https://docs.python.org/3/builtins/functions.html#bool)*

Whether the figure rotates (a non-zero [`pattern_speed`](#property-pattern_speed--ndarray-2)).

* **Returns:**
  **rotating** – True if any component of the pattern speed is non-zero.
* **Return type:**
  [bool](https://docs.python.org/3/builtins/functions.html#bool)


#### to_ho_state

`to_ho_state(pos_phys, vel_phys)`

Convert physical positions/velocities to HO integration states.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **pos_phys** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) positions in physical length units. |
| **vel_phys** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) velocities in physical velocity units (km/s for the default Gadget system). |

* **Returns:**
  **states** – (N, 6) `(x, y, z, vx, vy, vz)` states in HO units, ready for
  `integrate_batch`/`analyse_batch`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


Supermassive black-hole (SMBH) binary diagnostics.

A snapshot with two BH particles may hold a bound SMBH binary. How the binary is
represented in the analytical potential depends on how compact it is compared
with its sphere of influence:

* A binary with semimajor axis `a` smaller than its influence radius
  `r_infl` (a bound, and typically hard, binary) orbits on a timescale much
  shorter than any field orbit that stays outside it. To such orbits it acts
  like a single point mass `M_1 + M_2` at its centre of mass, which is the
  most robust *static* representation: freezing the two BHs at their snapshot
  positions instead imposes a two-centre field no star ever experiences, and
  makes the result depend on the orbital phase at the snapshot.
* A wide or unbound pair (`a >= r_infl`) is not yet a binary in that sense,
  and the two BHs are kept as separate softened point masses.

The choice is made by [`resolve_binary_treatment()`](#resolve_binary_treatment) and applied when a
potential attaches its black holes (the `binary_treatment` argument of
`from_particles`). The binary’s semimajor axis is also what
`lanfear.analyse_family()` uses to flag *binary-interacting* orbits: those
whose pericentre reaches the binary (see
`lanfear.OrbitResults.binary_interacting`). No static potential can
represent such an orbit – in reality it is scattered (slingshot) by the binary
– so its classification is not trustworthy.


### check_binary_treatment

`check_binary_treatment(binary_treatment)`

Raise if `binary_treatment` is not a recognised option.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **binary_treatment** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | The value to check (see `BINARY_TREATMENTS`). |

* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `binary_treatment` is not one of `BINARY_TREATMENTS`.
* **Return type:**
  None


### influence_radius

`influence_radius(particles, bh_mass, centre=None, mass_factor=2.0)`

Radius enclosing `mass_factor` times the BH mass in field particles.

The standard N-body definition of the sphere of influence (e.g. Merritt
2013): the radius within which the enclosed field mass equals twice the
black-hole (here, binary) mass. Unlike `G M / sigma^2` it needs no
velocity-dispersion estimate. Every field (non-BH) species contributes.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particles** | [*ParticleSystem*](particle_system.md#class-particlesystem) | The system; only its field particles are used. |
| **bh_mass** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Black-hole mass (the binary’s total mass) in physical units. |
| **centre** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | (3,) centre to measure radii from. Defaults to the origin. |
| **mass_factor** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Enclosed field mass, in units of `bh_mass`, that defines the radius (default 2). |

* **Returns:**
  **r_infl** – The influence radius in physical length units; `inf` if the field
  holds less than `mass_factor * bh_mass` in total.
* **Return type:**
  [float](https://docs.python.org/3/builtins/functions.html#float)


### *class* BinaryProperties

`BinaryProperties(masses, positions, velocities, separation, semimajor_axis, eccentricity, influence_radius)`

Orbital state of a two-BH system at the snapshot.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **masses** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (2,) BH masses in physical units. |
| **positions** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (2, 3) BH positions in physical units. |
| **velocities** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (2, 3) BH velocities in physical units. |
| **separation** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Current BH separation. |
| **semimajor_axis** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Semimajor axis of the relative (Keplerian) orbit, from the two-body energy; `inf` if the pair is unbound. |
| **eccentricity** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Eccentricity of the relative orbit (> 1 if unbound). |
| **influence_radius** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Radius enclosing twice the binary mass in field particles, measured from the binary’s centre of mass (see [`influence_radius()`](#influence_radius)). |



#### *property* total_mass *: [float](https://docs.python.org/3/builtins/functions.html#float)*

Combined BH mass `M_1 + M_2`.

* **Returns:**
  **mass** – Total binary mass in physical units.
* **Return type:**
  [float](https://docs.python.org/3/builtins/functions.html#float)


#### *property* centre_of_mass *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Mass-weighted BH position.

* **Returns:**
  **pos** – (3,) centre of mass in physical units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* bound *: [bool](https://docs.python.org/3/builtins/functions.html#bool)*

Whether the two-body energy of the pair is negative.

* **Returns:**
  **bound** – True if the semimajor axis is finite.
* **Return type:**
  [bool](https://docs.python.org/3/builtins/functions.html#bool)


#### *property* compact *: [bool](https://docs.python.org/3/builtins/functions.html#bool)*

Whether the pair is a bound binary inside its sphere of influence.

This is the criterion `binary_treatment="auto"` uses to replace the
two BHs by one point mass: `a < r_infl`.

* **Returns:**
  **compact** – True if bound and `semimajor_axis < influence_radius`.
* **Return type:**
  [bool](https://docs.python.org/3/builtins/functions.html#bool)


### binary_properties

`binary_properties(particles, G=43009.1, influence_mass_factor=2.0)`

Orbital elements and influence radius of a two-BH snapshot.

The relative orbit is treated as an isolated Keplerian two-body problem
(the field’s contribution to the pair’s relative motion is neglected,
which is accurate for a bound binary, whose enclosed field mass is small).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particles** | [*ParticleSystem*](particle_system.md#class-particlesystem) | The system (physical units). |
| **G** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system (default Gadget). |
| **influence_mass_factor** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Passed to [`influence_radius()`](#influence_radius) as `mass_factor`. |

* **Returns:**
  **binary** – The binary’s properties, or None unless the system holds exactly two
  BH particles.
* **Return type:**
  [BinaryProperties](#class-binaryproperties) or None


### resolve_binary_treatment

`resolve_binary_treatment(binary, binary_treatment)`

Decide whether a two-BH system is attached as one combined point mass.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **binary** | [*BinaryProperties*](#class-binaryproperties) *or* *None* | The binary (None unless the snapshot holds exactly two BHs). |
| **binary_treatment** | *{"auto"* *,*  *"point"* *,*  *"separate"}* | `"auto"` combines the pair only when it is a bound binary with `a < r_infl` ([`BinaryProperties.compact`](#property-compact--bool)); `"point"` always combines it; `"separate"` never does. |

* **Returns:**
  **combine** – True if the two BHs should be attached as one point mass at their
  centre of mass.
* **Return type:**
  [bool](https://docs.python.org/3/builtins/functions.html#bool)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `binary_treatment` is not recognised.
