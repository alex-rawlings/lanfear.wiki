# Potentials

High-level potential construction, unit handling, and validation.

[`Potential`](#lanfear.potential.Potential) wraps the C++ `lanfear._core.SCFPotential`. It takes a
`ParticleSystem`, splits off the black hole(s), normalises the field
particles into Hernquist-Ostriker (HO) units, builds the SCF expansion, and
re-attaches each black hole as a softened point mass at its actual (possibly
off-centre) position.

It also provides `validate()`, which compares the analytical SCF potential
to the direct-summation potential of the simulation particles and reports the
fractional agreement – the `< X%` check in the workflow.

<a id="lanfear.potential.ValidationResult"></a>

### *class* ValidationResult

Bases: [`object`](https://docs.python.org/3/library/functions.html#object)

Summary of the SCF-vs-direct comparison (dimensionless relative errors).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **radii** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | HO-unit sample radii at which the comparison was made. |
| **rel_error** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | `\|Phi_scf - Phi_direct\| / \|Phi_direct\|` per sample point (or per shell). |
| **median** | [*float*](https://docs.python.org/3/library/functions.html#float) | Median relative error. |
| **p90** | [*float*](https://docs.python.org/3/library/functions.html#float) | 90th-percentile relative error. |
| **worst** | [*float*](https://docs.python.org/3/library/functions.html#float) | Maximum relative error. |


<a id="lanfear.potential.ValidationResult.passed"></a>

#### passed(tolerance)

Test whether the fit meets a tolerance.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **tolerance** | [*float*](https://docs.python.org/3/library/functions.html#float) | Maximum acceptable median relative error (a fraction, e.g. `0.02`). |

* **Returns:**
  **passed** – True if the median relative error is below `tolerance`.
* **Return type:**
  [bool](https://docs.python.org/3/library/functions.html#bool)

<a id="lanfear.potential.TruncationSweep"></a>

### *class* TruncationSweep

Bases: [`object`](https://docs.python.org/3/library/functions.html#object)

Validation error vs SCF truncation order (a convergence sweep).

Two one-dimensional sweeps: the radial order `n_max` is varied at fixed
(largest) `l_max`, and `l_max` is varied at fixed (largest) `n_max`.
The median SCF-vs-direct error should flatten once the expansion resolves
the field; continued improvement means the order is still too low.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **n_max_values** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | Radial orders tested (at `l_max = l_max_at_n`). |
| **l_max_at_n** | [*int*](https://docs.python.org/3/library/functions.html#int) | The `l_max` used for the `n_max` sweep. |
| **median_error_vs_n** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | Median relative error at each `n_max`. |
| **l_max_values** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | Angular orders tested (at `n_max = n_max_at_l`). |
| **n_max_at_l** | [*int*](https://docs.python.org/3/library/functions.html#int) | The `n_max` used for the `l_max` sweep. |
| **median_error_vs_l** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | Median relative error at each `l_max`. |


<a id="lanfear.potential.TruncationSweep.plot"></a>

#### plot(axes=None)

Plot the median validation error against `n_max` and `l_max`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **axes** | *pair* *of* *matplotlib.axes.Axes* *,* *optional* | The `(ax_n, ax_l)` axes to draw into. A new 1x2 figure is created if omitted. |

* **Returns:**
  **axes** – The `(ax_n, ax_l)` axes drawn on.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) of matplotlib.axes.Axes

<a id="lanfear.potential.Potential"></a>

### *class* Potential

Bases: [`object`](https://docs.python.org/3/library/functions.html#object)

Analytical potential (SCF field + softened point-mass black holes).

Wrap a built C++ SCF potential and record its unit system.

Most callers should use [`from_particles()`](#lanfear.potential.Potential.from_particles) rather than constructing
this directly.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scf** | *lanfear._core.SCFPotential* | The built C++ SCF expansion (field particles only). |
| **scale_radius** | [*float*](https://docs.python.org/3/library/functions.html#float) | Physical length used as the HO length unit. |
| **field_mass** | [*float*](https://docs.python.org/3/library/functions.html#float) | Total physical mass of the field (non-BH) particles; the HO mass unit. |
| **field_pos_ho** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) field-particle positions in HO units (kept for validation). |
| **field_mass_ho** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) field-particle masses in HO units (kept for validation). |
| **G** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system, setting the HO velocity/time units. Defaults to the Gadget value. |


<a id="lanfear.potential.Potential.core"></a>

#### *property* core

The underlying picklable C++ potential (for the orbit drivers).

* **Returns:**
  **core** – The wrapped C++ potential object.
* **Return type:**
  lanfear._core.SCFPotential

<a id="lanfear.potential.Potential.from_particles"></a>

#### *classmethod* from_particles(particles, n_max, l_max, bh_softening=0.001, G=43009.1)

Build the analytical potential from a prepared ParticleSystem.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particles** | [*ParticleSystem*](particle_system.md#lanfear.particle_system.ParticleSystem) | A system that has already been `prepare()`d (recentred, aligned, scale radius estimated). |
| **n_max** | [*int*](https://docs.python.org/3/library/functions.html#int) | Radial truncation order of the HO expansion. |
| **l_max** | [*int*](https://docs.python.org/3/library/functions.html#int) | Angular (spherical-harmonic) truncation order of the HO expansion. |
| **bh_softening** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Plummer softening for each black hole, in units of the scale radius. |
| **G** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system (default Gadget). |

* **Returns:**
  **potential** – The analytical potential with any black holes re-attached.
* **Return type:**
  [Potential](#lanfear.potential.Potential)

<a id="lanfear.potential.Potential.add_black_hole"></a>

#### add_black_hole(mass, position, softening=0.001)

Add a softened point mass to the potential.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **mass** | [*float*](https://docs.python.org/3/library/functions.html#float) | Black-hole mass in *physical* units. |
| **position** | *array-like* *of* [*float*](https://docs.python.org/3/library/functions.html#float) | (3,) black-hole position in *physical* units. |
| **softening** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Plummer softening in scale-radius (HO) units. |

* **Return type:**
  None

<a id="lanfear.potential.Potential.to_ho_state"></a>

#### to_ho_state(pos_phys, vel_phys)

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

<a id="lanfear.potential.Potential.period_to_physical"></a>

#### period_to_physical(period_ho)

Convert an HO-unit period/time to physical time units.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **period_ho** | *array-like* *of* [*float*](https://docs.python.org/3/library/functions.html#float) | Time(s) in HO units. |

* **Returns:**
  **period_phys** – The same time(s) in physical units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

<a id="lanfear.potential.Potential.n_black_holes"></a>

#### *property* n_black_holes *: [int](https://docs.python.org/3/library/functions.html#int)*

Number of black holes attached to the potential.

* **Returns:**
  **n** – The number of softened point masses.
* **Return type:**
  [int](https://docs.python.org/3/library/functions.html#int)

<a id="lanfear.potential.Potential.potential"></a>

#### potential(points)

Evaluate the potential at physical Cartesian points.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **points** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) points in physical length units. |

* **Returns:**
  **phi** – (N,) potential values in HO units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

<a id="lanfear.potential.Potential.acceleration"></a>

#### acceleration(points)

Evaluate the acceleration at physical Cartesian points.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **points** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) points in physical length units. |

* **Returns:**
  **acc** – (N, 3) accelerations in HO units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

<a id="lanfear.potential.Potential.validate"></a>

#### validate(n_shells=24, n_directions=64, r_range=None, softening=None, include_bh=False, seed=0)

Compare the SCF potential against direct summation.

Samples `n_directions` random directions on each of `n_shells`
log-spaced radii, averaging away particle discreteness noise, and
reports the fractional agreement.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **n_shells** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Number of log-spaced radial shells to sample. |
| **n_directions** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Number of isotropic directions sampled per shell. |
| **r_range** | [*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple) *of* [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | `(r_min, r_max)` in *physical* units. Defaults to the 5th-95th percentile of the field-particle radii. |
| **softening** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Softening for the direct sum, in HO units. Defaults to a mean interparticle-spacing estimate, which tames discreteness noise. |
| **include_bh** | [*bool*](https://docs.python.org/3/library/functions.html#bool) *,* *optional* | If True the SCF side includes the black-hole term. Left off by default so the check targets the *field* expansion, which is what the SCF is responsible for representing. |
| **seed** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Seed for the random direction sampling. |

* **Returns:**
  **result** – The per-shell and aggregate relative errors.
* **Return type:**
  [ValidationResult](#lanfear.potential.ValidationResult)

<a id="lanfear.potential.Potential.truncation_convergence"></a>

#### *classmethod* truncation_convergence(particles, n_max_values, l_max_values, G=43009.1, \*\*validate_kwargs)

Validation-error-vs-truncation sweep (rebuilds the expansion).

Rebuilds the SCF potential over a range of truncation orders and records
the median SCF-vs-direct error, so convergence in `n_max` and `l_max`
can be read off directly. `n_max` is swept at the largest `l_max` and
vice versa. This is more expensive than
`coefficient_power_spectrum()` (each point is a full build plus
[`validate()`](#lanfear.potential.Potential.validate)), so use a modest grid (and/or a particle subsample).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particles** | [*ParticleSystem*](particle_system.md#lanfear.particle_system.ParticleSystem) | The (prepared) system to rebuild the expansion from. |
| **n_max_values** | *sequence* *of* [*int*](https://docs.python.org/3/library/functions.html#int) | Radial orders to test. |
| **l_max_values** | *sequence* *of* [*int*](https://docs.python.org/3/library/functions.html#int) | Angular orders to test. |
| **G** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system. |
| **\*\*validate_kwargs** |  | Passed to [`validate()`](#lanfear.potential.Potential.validate) (e.g. `n_shells`, `n_directions`, `seed`). |

* **Returns:**
  **sweep** – The median error along each of the two truncation sweeps.
* **Return type:**
  [TruncationSweep](#lanfear.potential.TruncationSweep)

<a id="module-lanfear.disc_potential"></a>

Disc-adapted basis-function potential for flattened systems.

Wraps `lanfear._core.DiscPotential` (a Miyamoto-Nagai basis). The field
particles are expanded in a set of MN density-potential pairs of several radial
and vertical scales; the (non-orthonormal) coefficients solve the Galerkin
system `gram @ c = b` where `b` is the SCF particle sum and `gram` is the
fixed basis Gram matrix. The black hole is re-attached as a softened point mass,
exactly as for the spheroidal `Potential`.

Use this for strongly flattened / disc-like systems; use `Potential`
(Hernquist-Ostriker) for spherical-ish ones.

<a id="lanfear.disc_potential.DiscPotential"></a>

### *class* DiscPotential

Bases: [`object`](https://docs.python.org/3/library/functions.html#object)

Analytical disc potential (MN basis field + softened black holes).

Wrap a built C++ disc potential and record its unit system.

Most callers should use [`from_particles()`](#lanfear.disc_potential.DiscPotential.from_particles) rather than constructing
this directly.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **core** | *lanfear._core.DiscPotential* | The built C++ disc-basis potential (coefficients already set). |
| **scale_radius** | [*float*](https://docs.python.org/3/library/functions.html#float) | Physical length used as the HO length unit. |
| **field_mass** | [*float*](https://docs.python.org/3/library/functions.html#float) | Total physical mass of the field particles; the HO mass unit. |
| **field_pos_ho** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) field-particle positions in HO units (kept for validation). |
| **field_mass_ho** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) field-particle masses in HO units (kept for validation). |
| **gram** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (M, M) basis Gram matrix used to solve for the coefficients. |
| **G** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system (default Gadget). |


<a id="lanfear.disc_potential.DiscPotential.core"></a>

#### *property* core

The underlying picklable C++ potential (for the orbit drivers).

* **Returns:**
  **core** – The wrapped C++ potential object.
* **Return type:**
  lanfear._core.DiscPotential

<a id="lanfear.disc_potential.DiscPotential.default_basis"></a>

#### *static* default_basis(pos_ho, n_radial=8, n_vert=3)

Build a geometric grid of MN (radial, thickness) scales.

Radial scales span roughly the cylindrical extent of the particles;
thickness scales span the vertical extent. Every combination of a radial
and a vertical scale becomes one basis member.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **pos_ho** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) field positions in HO units. |
| **n_radial** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Number of radial (`a`) scales. |
| **n_vert** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Number of vertical (`b`) scales. |

* **Returns:**
  * **a** (*numpy.ndarray*) – (n_radial \* n_vert,) radial scale of each basis member.
  * **b** (*numpy.ndarray*) – (n_radial \* n_vert,) vertical scale of each basis member.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]

<a id="lanfear.disc_potential.DiscPotential.from_particles"></a>

#### *classmethod* from_particles(particles, n_radial=8, n_vert=3, a_scales=None, b_scales=None, rcond=0.0001, bh_softening=0.001, G=43009.1)

Build the disc potential from a prepared ParticleSystem.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particles** | [*ParticleSystem*](particle_system.md#lanfear.particle_system.ParticleSystem) | A system that has already been `prepare()`d (recentred, aligned, scale radius estimated). |
| **n_radial** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Number of radial scales in the default basis. |
| **n_vert** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Number of vertical scales in the default basis. |
| **a_scales** | *array-like* *of* [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Explicit basis scales; if both are given they override the default basis built from the particle distribution. |
| **b_scales** | *array-like* *of* [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Explicit basis scales; if both are given they override the default basis built from the particle distribution. |
| **rcond** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Eigenvalue-truncation level of the (ill-conditioned) Gram solve: smaller keeps more basis modes (better fit, less stable), larger is smoother/more robust. |
| **bh_softening** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Plummer softening for each black hole, in scale-radius units. |
| **G** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Gravitational constant in the physical unit system (default Gadget). |

* **Returns:**
  **potential** – The disc potential with any black holes re-attached.
* **Return type:**
  [DiscPotential](#lanfear.disc_potential.DiscPotential)

<a id="lanfear.disc_potential.DiscPotential.add_black_hole"></a>

#### add_black_hole(mass, position, softening=0.001)

Add a softened point mass to the potential.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **mass** | [*float*](https://docs.python.org/3/library/functions.html#float) | Black-hole mass in *physical* units. |
| **position** | *array-like* *of* [*float*](https://docs.python.org/3/library/functions.html#float) | (3,) black-hole position in *physical* units. |
| **softening** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Plummer softening in scale-radius (HO) units. |

* **Return type:**
  None

<a id="lanfear.disc_potential.DiscPotential.n_black_holes"></a>

#### *property* n_black_holes *: [int](https://docs.python.org/3/library/functions.html#int)*

Number of black holes attached to the potential.

* **Returns:**
  **n** – The number of softened point masses.
* **Return type:**
  [int](https://docs.python.org/3/library/functions.html#int)

<a id="lanfear.disc_potential.DiscPotential.to_ho_state"></a>

#### to_ho_state(pos_phys, vel_phys)

Convert physical positions/velocities to HO integration states.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **pos_phys** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) positions in physical length units. |
| **vel_phys** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) velocities in physical velocity units. |

* **Returns:**
  **states** – (N, 6) `(x, y, z, vx, vy, vz)` states in HO units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

<a id="lanfear.disc_potential.DiscPotential.potential"></a>

#### potential(points)

Evaluate the potential at physical Cartesian points.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **points** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) points in physical length units. |

* **Returns:**
  **phi** – (N,) potential values in HO units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

<a id="lanfear.disc_potential.DiscPotential.acceleration"></a>

#### acceleration(points)

Evaluate the acceleration at physical Cartesian points.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **points** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) points in physical length units. |

* **Returns:**
  **acc** – (N, 3) accelerations in HO units.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

<a id="lanfear.disc_potential.DiscPotential.validate"></a>

#### validate(n_points=2000, softening=None, include_bh=False, seed=0)

Compare the disc-basis potential to direct summation.

Probes a random subset of field-particle positions (appropriate for a
flattened geometry) and reports the fractional agreement.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **n_points** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Number of probe points sampled from the field particles. |
| **softening** | [*float*](https://docs.python.org/3/library/functions.html#float) *,* *optional* | Softening for the direct sum, in HO units. Defaults to a mean interparticle-spacing estimate. |
| **include_bh** | [*bool*](https://docs.python.org/3/library/functions.html#bool) *,* *optional* | If True the basis side includes the black-hole term. Left off by default so the check targets the field expansion. |
| **seed** | [*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional* | Seed for the random probe-point selection. |

* **Returns:**
  **result** – The per-point and aggregate relative errors.
* **Return type:**
  [ValidationResult](#lanfear.potential.ValidationResult)
