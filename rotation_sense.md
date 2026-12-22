# Rotation sense

The loop `sense` of the classification (`cls.sense`, see [Classification](classification.md))
says which way each loop goes round **its own** circulation axis, with the axis
signs fixed by `orient_axes()`. It is the default and is unchanged.

This page covers a separate, opt-in label: whether an orbit **co-rotates or
counter-rotates with a chosen reference**, such as the whole field, the stars,
the dark matter, or the stars within some radius. It applies to every orbit,
boxes included, and works when components are misaligned, e.g. a halo spinning
about a different axis from the disc.

## References

A reference is the direction `n` of the net angular momentum
`sum m x x v` of a set of particles, measured from the prepared snapshot:

```python
ps.prepare()
pot = lf.MultiComponentPotential.from_particles(ps, components={...})

ref = ps.reference_spin()                                 # whole field ("field")
ref = ps.reference_spin(family="DM")                      # one family ("DM")
ref = ps.reference_spin(family="STAR", radius=5.0, potential=pot)  # within 5
ref = ps.reference_spin(family="STAR", radius=(2.0, 8.0), potential=pot)  # shell
ref = ps.reference_spin(family="STAR", radius=5.0, geometry="cylindrical", z_max=1.0)
ref = ps.reference_spin(mask=my_mask, name="my_selection")

ref.axis, ref.angle_uncertainty, ref.significant, ref.n_particles
```

Radii are in the particles’ physical length units. `family=None` selects every
field (non-BH) particle.

**Aperture shape.** With a radius, `geometry` sets the shape:

- `"spherical"`: `inner <= r < outer`.
- `"cylindrical"`: `inner <= R < outer` and `|z| < z_max`, about the
  selection’s **own** short axis. That axis is found by iterating: start from
  the spherical aperture, take the short axis of `sum m x x^T`, re-cut the
  cylinder about it, and repeat until it settles. A disc tilted against the
  aligned frame is therefore still cut correctly. It is stored as
  `ref.cylinder_axis`. `z_max` defaults to 3 times the median `|z|` of the
  selection inside `R`, and is stored as `ref.z_max`. The default follows
  the whole selection, so a thick component of the same family (a bulge or
  stellar halo in `"STAR"`) inflates it and pulls that component into the
  cylinder: give a disc-scale `z_max` explicitly then.
- `"auto"` (default): cylindrical for families fitted with a disc basis in
  `potential` (`mn_basis_component` / `MiyamotoNagaiBasisPotential`), spherical otherwise.
  It is decided from the fit only, never from the particles’ shape, and raises
  `ValueError` if there is no potential or the selected families mix disc and
  spheroidal fits.

`window="gaussian"` weights every particle by `exp(-r^2 / 2 R^2)` instead
of cutting at `R` (spherical, no inner radius).

**Names** are generated from the selection, e.g. `"field"`, `"DM"`,
`"STAR_r<5"`, `"STAR+DM_2<=r<8"`, `"STAR_R<5_|z|<0.49"`.

**Significance.** Each component of the net spin has a Poisson uncertainty
from the particle-to-particle scatter, which also gives
`ref.angle_uncertainty`. If the spin along `n` is below `significance`
(default 3) times its uncertainty, a warning is logged and
`ref.significant` is False. Every orbit’s sense relative to it is then
`undefined`. This is typical for a dark-matter halo with little net rotation.

Options that would have no effect raise `ValueError` rather than being
ignored: `z_max` with a spherical aperture, and `geometry`, `z_max` or
`window` without a radius.

**Frame.** A reference records the frame of the particles it was measured from
(`ref.frame`, see “Frame tracking” in [Preparing the particle system](preparation.md)). It can only be
used with orbits in the same frame; anything else raises `ValueError`. This
stops a re-prepared snapshot with flipped axes from silently swapping co and
counter.

`lf.ReferenceSpec(family="STAR", radius=5.0)` holds the same arguments for
later, and `spec.resolve(ps, potential=pot)` builds the reference (see [In
the pipeline]() for its text form).
`lf.SpinReference.from_axis(axis, ps.frame, name)` is a reference along a
given direction instead, e.g. the pattern-speed axis or +z (always
significant).

## Per-orbit measures

The comparison uses the inertial angular-momentum moments `<L>` and
`<L L^T>` of each orbit (the `Lin_*` summary columns), so references can be
added after integration without re-running it:

| Method                                | Definition                                    | Meaning                                                                                                            |
|---------------------------------------|-----------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| `res.circulation_coherence()`         | `kappa = |<L>| / sqrt(tr <L L^T>)`, in [0, 1] | Whether the orbit has a net circulation at all (about 0 for a box). The<br/>same in every frame.                   |
| `res.reference_cosine(ref)`           | `<L> . n / |<L>|`                             | Which way it circulates relative to the reference.                                                                 |
| `res.reference_sign_consistency(ref)` | `<L> . n / sqrt(n^T <L L^T> n)`               | Whether `L . n` keeps its sign. A diagnostic only: a circular orbit<br/>tilted 89 degrees from `n` still scores 1. |

## Labels

```python
res.add_reference(ps.reference_spin(family="STAR", radius=5.0, potential=pot))
res.references                       # stored by name; saved with the results
sense = res.rotation_sense("STAR_R<5_|z|<0.49")
names = np.array([lf.ROTATION_SENSE_NAMES[int(s)] for s in sense])

res.rotation_sense(ref, coherence_min=0.2, perpendicular=0.5)  # the defaults
res.rotation_sense(ref, perpendicular=None)                     # co/counter only
```

`res.rotation_sense(ref)` gives each orbit a `lf.RotationSense`, in this
order:

- `undefined`: the reference’s spin is not significant (every orbit);
- `none`: a failed orbit, or coherence below `coherence_min`;
- `perpendicular`: `|cos theta| < perpendicular`, i.e. between 60 and 120
  degrees by default;
- `co` (`cos theta > 0`) or `counter` (`cos theta < 0`).

**Perpendicular orbits.** For a reference along z, a short-axis tube has
`<L>` along z and is `co` or `counter`. A long-axis (polar) tube has
`<L>` along x, about 90 degrees from the reference. It circulates, but not
about the reference, so it is `perpendicular`. Without this class its label
would come from the sign of a small, noisy `L_z`. Its sense about its own
axis is still in `cls.sense`.

**Tumbling figures.** The moments are inertial, so a box orbit in a tumbling
figure, which precesses with the pattern, has a net spin along the pattern
speed and is usually `co` relative to it. That is physical, since such
orbits carry the figure’s angular momentum, but it means that in a tumbling
figure `none` is not a synonym for “box”.

## Local references

A single reference treats the selection as having one spin axis. A *local*
reference follows a spin that turns or flips with radius instead (a
counter-rotating core, a warp): it measures the net spin in overlapping
log-normal shells, `g = exp(-ln(r / r_s)^2 / 2 width^2)` with `width = 0.35`
by default (the windows of `ps.pattern_speed_profile()`), and compares each
orbit with the direction at its own orbit-averaged radius `r_mean`:

```python
local = ps.reference_spin_profile(family="STAR", potential=pot)   # "STAR_local"
local = ps.reference_spin_profile(family="STAR", radii=[0.5, 1, 2, 4, 8],
                                  geometry="spherical")
local.radii, local.axes, local.significant, local.angle_uncertainty
axes, significant = local.axes_at([1.0, 5.0])     # direction at given radii

res.add_reference(local)
res.rotation_sense("STAR_local")                  # co with the stars around it
```

- The shells default to 12 radii spaced evenly in `ln r` from the 10th to the
  90th percentile of the selection’s radii. Give `radii` to reach further in
  or out: beyond the first and last shell the direction is held constant.
- Between shells the net angular momentum and its variance are interpolated
  in `ln r`, so the direction turns smoothly. Where the spin flips it passes
  through zero, is not significant, and orbits there are `undefined`.
- `geometry` works as for `reference_spin`. Cylindrical shells are in `R`
  about the selection’s own short axis, keeping `|z| < z_max` (default 3
  times the median `|z|`), and `"auto"` needs the potential. The orbits are
  still placed by their spherical `r_mean`, which is close to `R` for disc
  orbits.

A local reference works everywhere a reference does: `add_reference`,
`classify(references=...)`, the probabilistic classifier, and saving with
the results.

## In the classification

`classify(references=...)` adds one label scheme per reference. It takes
names of stored references, reference objects, or `"all"`. Without it,
nothing changes.

```python
res.add_reference(ps.reference_spin(family="STAR", radius=5.0, potential=pot))
res.add_reference(ps.reference_spin(family="DM"))
cls = res.classify(references="all")

cls.rotation_sense_schemes            # ("rotation_sense:STAR_R<5_|z|<0.49", "rotation_sense:DM")
cls.rotation_sense_names("DM")        # (N,) "co", "counter", ...
cls.counts("rotation_sense:DM", particles=ps)           # mass per label
cls.fractions_by(edges, scheme="rotation_sense:DM")     # versus radius
cls.crosstab("family", "rotation_sense:DM")             # per family

# Continuous versions, for binning or your own cuts:
cls.fractions_by(edges, quantity="circulation_coherence")
cls.fractions_by([-1, -0.5, 0.5, 1], quantity="reference_cosine:DM")
```

`coherence_min` and `perpendicular` are passed on from `classify()`.
`lf.classify_orbits_probabilistic(res, references="all")` also gives every
reference a probabilistic scheme (see [Probabilistic classification](probabilistic_classification.md)).

## In the pipeline

`analyse_family(references=...)` measures references before integrating, so
a bad one fails early, and stores them on the results. Specs are measured from
`reference_particles` (default the integrated `particles`). Pass the whole
prepared system when you integrate only part of it, so that `"DM"` or
`"field"` mean the whole galaxy:

```python
inner = ps.select(ps.species_mask("STAR") & ps.radius_mask(10.0))
res = lf.analyse_family(
    pot, inner, family="STAR",
    references=["field", "DM", "STAR:5", lf.ReferenceSpec(family="STAR", local=True)],
    reference_particles=ps,
)
```

References are given as `lf.ReferenceSpec` objects, references already
built, or the compact text form of `lf.ReferenceSpec.parse`, which
`run_orbits_mpi.py --reference` also takes: `FAMILY[:OPTION]...`, with
`FAMILY` a species label, several joined by `+`, or `field`:

| Option                     | Meaning                                                         |
|----------------------------|-----------------------------------------------------------------|
| `5`, `2-8`                 | Aperture radius, or inner and outer radius.                     |
| `spherical`, `cylindrical` | Aperture shape (otherwise `"auto"`, from the fitted potential). |
| `gaussian`                 | Smooth spherical window instead of a hard edge.                 |
| `z=1.0`                    | `z_max` of a cylindrical aperture.                              |
| `local`, `width=0.35`      | A local reference, and its shell width.                         |
| `name=...`                 | Label instead of the generated one.                             |

For example `field`, `DM`, `STAR:5`, `STAR+DM:2-8:spherical`,
`STAR:5:cylindrical:z=1.0` or `STAR:local`.

## Calibration

The defaults were calibrated on the static and tumbling perfect ellipsoids
and checked on synthetic systems with known kinematics (see “Rotation-sense
thresholds” in [Choosing parameters and checking convergence](tuning.md)):

- `coherence_min = 0.2` separates boxes from tubes in a static figure with a
  balanced accuracy of 0.987.
- `perpendicular = 0.5` (60–120 degrees) puts 98% of short-axis tubes and
  all inner long-axis tubes on the right side for a reference along z.
- `co`/`counter` agree with the true sense for 98.7–99.85% of the labelled
  orbits, static and tumbling. On the mocks (a 30% counter-rotating fraction,
  misaligned disc and halo spins, a counter-rotating core) the agreement is at
  least 99.8%.

## API reference

Rotation sense of orbits relative to a chosen reference spin.

A *reference* is the net angular momentum of a set of particles: the whole
field, one family (e.g. `"STAR"`), or a family within some radius. Its
direction `n` is measured from the snapshot ([`reference_spin()`](#reference_spin), also
`lanfear.ParticleSystem.reference_spin()`) and stored as a
[`SpinReference`](#class-spinreference).

Each orbit is compared with it through the inertial angular-momentum moments
`<L>` and `<L L^T>` (the `Lin_*` summary columns), so a reference can be
added after integration:

* **coherence** `kappa = |<L>| / sqrt(tr <L L^T>)` in [0, 1]: whether the
  orbit has a net circulation at all (about 0 for boxes);
* **cosine** `<L> . n / |<L>|`: which way it circulates relative to `n`;
* **sign consistency** `<L> . n / sqrt(n^T <L L^T> n)`: whether `L . n`
  keeps its sign. A diagnostic only, since it does not measure alignment.

A *local* reference ([`reference_spin_profile()`](#reference_spin_profile), a
[`ProfileReference`](#class-profilereference)) measures the spin in radial shells instead, and
compares each orbit with the direction at its own orbit-averaged radius.
[`ReferenceSpec`](#class-referencespec) holds either kind for later, and parses the compact
form used on command lines (`STAR:5`, `DM`, `STAR:local`).

`lanfear.OrbitResults.rotation_sense()` turns these into a
[`RotationSense`](#class-rotationsense) label. This is independent of the loop `sense` of
[`lanfear.classify.classify_orbits()`](classification.md#classify_orbits), which stays the default and is about
each loop’s own circulation axis.


### *class* RotationSense

`RotationSense(*values)`

Bases: [`IntEnum`](https://docs.python.org/3/library/enum.html#enum.IntEnum)

Sense of an orbit relative to a [`SpinReference`](#class-spinreference).

`NONE`: no net circulation (coherence below the threshold) or a failed
orbit. `PERPENDICULAR`: circulates about an axis roughly perpendicular to
the reference. `UNDEFINED`: the reference’s own spin is not significant.


### *class* SpinReference

`SpinReference(name, axis, net_angular_momentum, sigma, angle_uncertainty, significant, n_particles, frame, family=None, radius_inner=0.0, radius_outer=None, geometry=None, z_max=None, cylinder_axis=None, window='hard', significance=3.0)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

The net spin of a set of particles, used as a rotation-sense reference.

Build with [`reference_spin()`](#reference_spin). Vectors are in the analysis frame
`frame`, in the physical units of the particle system.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **name** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Label, e.g. `"field"`, `"DM"`, `"STAR_r<5"`. |
| **axis** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (3,) unit vector along the net angular momentum (NaN if it is zero). |
| **net_angular_momentum** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (3,) `sum w m x x v` over the selection (`w` the window weight). |
| **sigma** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (3,) Poisson uncertainty of each component. |
| **angle_uncertainty** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Uncertainty of the direction of `axis` (radians). |
| **significant** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) | Whether the net spin exceeds `significance` times its uncertainty along `axis`. |
| **n_particles** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Number of particles selected. |
| **frame** | [*Frame*](particle_system.md#class-frame) | The particles’ frame (`lanfear.ParticleSystem.frame`). |
| **family** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Species selected; `None` for the whole field. |
| **radius_inner** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Aperture radii (`radius_outer` `None`: no aperture). |
| **radius_outer** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Aperture radii (`radius_outer` `None`: no aperture). |
| **geometry** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | `"spherical"` or `"cylindrical"`; `None` without an aperture. |
| **z_max** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Half-height of a cylindrical aperture. |
| **cylinder_axis** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (3,) axis of a cylindrical aperture: the selection’s own short axis, signed along `net_angular_momentum`. |
| **window** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | `"hard"` or `"gaussian"`. |
| **significance** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Threshold used for `significant`. |



#### *classmethod* from_axis

`from_axis(axis, frame, name)`

A reference along a given direction rather than a measured spin.

For example the pattern-speed axis, or +z of the analysis frame. It is
always significant and has no uncertainty.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **axis** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (3,) direction in the analysis frame (need not be normalised). |
| **frame** | [*Frame*](particle_system.md#class-frame) | The frame `axis` is given in (e.g. `ps.frame`). |
| **name** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Label. |

* **Returns:**
  **reference** – The reference, with `n_particles = 0`.
* **Return type:**
  [SpinReference](#class-spinreference)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `axis` is zero or not finite.


#### axes_for

`axes_for(results)`

The reference direction for every orbit of `results`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **results** | *lanfear.OrbitResults* | The orbits. |

* **Returns:**
  * **axes** (*numpy.ndarray*) – (N, 3) `axis` for every orbit.
  * **significant** (*numpy.ndarray*) – (N,) `significant` for every orbit.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]


### *class* ReferenceSpec

`ReferenceSpec(family=None, radius=None, geometry='auto', z_max=None, window='hard', name=None, local=False, radii=None, width=0.35)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

A reference to build later, against particles (and a potential).

Holds the arguments of [`reference_spin()`](#reference_spin) (or, with `local=True`, of
[`reference_spin_profile()`](#reference_spin_profile)); [`resolve()`](#resolve) builds the reference.
[`parse()`](#classmethod-parse) reads the compact form used on command lines.

`radius` and `window` apply to a single reference, `radii` and
`width` to a local one; giving one to the other kind raises
`ValueError`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **family** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Species to select; `None` for the whole field. |
| **radius** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or*  *(*[*float*](https://docs.python.org/3/builtins/functions.html#float) *,* [*float*](https://docs.python.org/3/builtins/functions.html#float) *)* *,* *optional* | Aperture radius, or `(inner, outer)`. |
| **geometry** | *{"auto"* *,*  *"spherical"* *,*  *"cylindrical"}* *,* *optional* | Aperture shape (see [`reference_spin()`](#reference_spin)). |
| **z_max** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Half-height of a cylindrical aperture. |
| **window** | *{"hard"* *,*  *"gaussian"}* *,* *optional* | Aperture weighting. |
| **name** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label; generated if omitted. |
| **local** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Build a local reference ([`reference_spin_profile()`](#reference_spin_profile)) instead. |
| **radii** | *sequence* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Shell radii of a local reference. |
| **width** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Shell width of a local reference (in `ln r`). |



#### *classmethod* parse

`parse(text)`

Read a reference from its compact text form.

`FAMILY[:OPTION]...`, where `FAMILY` is a species label, several
joined by `+`, or `field`, and each option is one of:

* a radius `5` or a range `2-8` (aperture);
* `spherical` or `cylindrical` (geometry), `gaussian` (window);
* `z=1.0` (`z_max`), `name=...`;
* `local` (a local reference), `width=0.35` (its shell width).

Examples: `field`, `DM`, `STAR:5`, `STAR+DM:2-8:spherical`,
`STAR:5:cylindrical:z=1.0`, `STAR:local`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **text** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | The compact form. |

* **Returns:**
  **spec** – The parsed spec.
* **Return type:**
  [ReferenceSpec](#class-referencespec)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If an option is not recognised or repeated, or does not apply to
      the kind of reference (see the class).


#### resolve

`resolve(particles, potential=None)`

Build the reference from `particles`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particles** | [*ParticleSystem*](particle_system.md#class-particlesystem) | The prepared particles, in the frame of the orbits. |
| **potential** | [*SCFPotential*](potentials.md#class-scfpotential) *,* [*MiyamotoNagaiBasisPotential*](potentials.md#class-miyamotonagaibasispotential) *or* [*MultiComponentPotential*](potentials.md#class-multicomponentpotential) *,* *optional* | Resolves `geometry="auto"`. |

* **Returns:**
  **reference** – The measured reference (a [`ProfileReference`](#class-profilereference) if
  `local`).
* **Return type:**
  [SpinReference](#class-spinreference) or [ProfileReference](#class-profilereference)


### reference_spin

`reference_spin(particles, family=None, radius=None, geometry='auto', z_max=None, window='hard', mask=None, name=None, potential=None, significance=3.0, max_iterations=10)`

Measure the net spin of a set of particles as a reference.

Selects the whole field (`family=None`) or the given families, optionally
within an aperture, and returns the direction of their net angular
momentum about the origin.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particles** | [*ParticleSystem*](particle_system.md#class-particlesystem) | The prepared particles, in the frame the orbits are analysed in. |
| **family** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Species to select; `None` (default) for every field (non-BH) particle. |
| **radius** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or*  *(*[*float*](https://docs.python.org/3/builtins/functions.html#float) *,* [*float*](https://docs.python.org/3/builtins/functions.html#float) *)* *,* *optional* | Aperture radius, or `(inner, outer)` for a shell or annulus, in the particles’ physical length units. `None` (default): no aperture. |
| **geometry** | *{"auto"* *,*  *"spherical"* *,*  *"cylindrical"}* *,* *optional* | Aperture shape. `"spherical"` selects `inner <= r < outer`. `"cylindrical"` selects `inner <= R < outer` and `\|z\| < z_max` about the selection’s own short axis (found iteratively, so a tilted disc is cut correctly). `"auto"` (default) is cylindrical for families fitted with a disc basis in `potential` and spherical otherwise; it needs `potential`. Only `"auto"` is allowed without an aperture. |
| **z_max** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Half-height of a cylindrical aperture. Defaults to 3 times the median `\|z\|` of the selection with `inner <= R < outer`. |
| **window** | *{"hard"* *,*  *"gaussian"}* *,* *optional* | `"hard"` (default) for the aperture above; `"gaussian"` weights every particle by `exp(-r^2 / (2 radius^2))` instead (spherical, no inner radius). |
| **mask** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) extra boolean selection, combined with the others. Needs `name`. |
| **name** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label; generated from the selection if omitted. |
| **potential** | [*SCFPotential*](potentials.md#class-scfpotential) *,* [*MiyamotoNagaiBasisPotential*](potentials.md#class-miyamotonagaibasispotential) *or* [*MultiComponentPotential*](potentials.md#class-multicomponentpotential) *,* *optional* | Resolves `geometry="auto"`. |
| **significance** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | A net spin below this many times its uncertainty along the axis is flagged as not significant, with a warning (default 3). |
| **max_iterations** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Iterations of the cylindrical aperture. |

* **Returns:**
  **reference** – The measured reference.
* **Return type:**
  [SpinReference](#class-spinreference)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If an argument is not recognised, the selection is empty, `mask` is
      given without `name`, `geometry`, `z_max` or `window` is set
      without an aperture, or `geometry="auto"` cannot be resolved.


### *class* ProfileReference

`ProfileReference(name, radii, net_angular_momentum, sigma, significant, n_particles, frame, family=None, geometry='spherical', z_max=None, cylinder_axis=None, width=0.35, significance=3.0)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

A local reference: the net spin of a set of particles in radial shells.

Build with [`reference_spin_profile()`](#reference_spin_profile). Each orbit is compared with the
reference direction at its own orbit-averaged radius (`r_mean`),
interpolated between the shells, so an orbit is “co-rotating” if it turns
with the particles around it. Vectors are in the analysis frame
`frame`, in the physical units of the particle system.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **name** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Label, e.g. `"STAR_local"`. |
| **radii** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (K,) shell radii, increasing. |
| **net_angular_momentum** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (K, 3) window-weighted `sum g m x x v` of each shell. |
| **sigma** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (K, 3) Poisson uncertainty of each component. |
| **significant** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (K,) whether each shell’s spin exceeds `significance` times its uncertainty along its axis. |
| **n_particles** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Number of particles selected. |
| **frame** | [*Frame*](particle_system.md#class-frame) | The particles’ frame (`lanfear.ParticleSystem.frame`). |
| **family** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Species selected; `None` for the whole field. |
| **geometry** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | `"spherical"` (shells in `r`) or `"cylindrical"` (in `R`, with `\|z\| < z_max` about `cylinder_axis`). |
| **z_max** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Half-height of the cylindrical selection. |
| **cylinder_axis** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (3,) axis of the cylindrical selection. |
| **width** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Shell width in `ln r`. |
| **significance** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Threshold used for `significant`. |



#### *property* axes *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

(K, 3) unit spin direction of each shell (NaN where it is zero).


#### *property* angle_uncertainty *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

(K,) uncertainty of each shell’s direction (radians).


#### axes_at

`axes_at(radius)`

Reference direction and its significance at the given radii.

The net angular momentum and its variance are interpolated linearly
in `ln r` between the shells (constant beyond the first and last),
so the direction turns smoothly through a radius where the spin
flips, and is not significant there.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **radius** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) | (N,) radii (physical length units). |

* **Returns:**
  * **axes** (*numpy.ndarray*) – (N, 3) unit directions (NaN where the interpolated spin is zero).
  * **significant** (*numpy.ndarray*) – (N,) whether the interpolated spin exceeds `significance` times
    its uncertainty along it.
* **Return type:**
  [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple)[[*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray), [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)]


#### axes_for

`axes_for(results)`

The reference direction at every orbit’s orbit-averaged radius.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **results** | *lanfear.OrbitResults* | The orbits. |

* **Returns:**
  **axes, significant** – As for [`axes_at()`](#axes_at), at `r_mean` of each orbit.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


### reference_spin_profile

`reference_spin_profile(particles, family=None, radii=None, width=0.35, geometry='auto', z_max=None, mask=None, name=None, potential=None, significance=3.0, max_iterations=10)`

Measure the net spin of a set of particles in radial shells.

A local reference ([`ProfileReference`](#class-profilereference)): each shell is a log-normal
window `g = exp(-ln(r / r_s)^2 / (2 width^2))` about its radius `r_s`,
as in `lanfear.ParticleSystem.pattern_speed_profile()`, so the profile
follows a spin axis that turns or flips with radius (a warp, a
counter-rotating core).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **particles** | [*ParticleSystem*](particle_system.md#class-particlesystem) | The prepared particles, in the frame the orbits are analysed in. |
| **family** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Species to select; `None` (default) for every field particle. |
| **radii** | *array-like* *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Shell radii (physical length units). Defaults to 12 radii spaced evenly in `ln r` from the 10th to the 90th percentile of the selection’s radii. |
| **width** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Shell width in `ln r` (default 0.35). |
| **geometry** | *{"auto"* *,*  *"spherical"* *,*  *"cylindrical"}* *,* *optional* | `"spherical"` shells in `r`; `"cylindrical"` shells in `R` about the selection’s own short axis, keeping `\|z\| < z_max` (as for [`reference_spin()`](#reference_spin)). `"auto"` (default) is cylindrical for families fitted with a disc basis in `potential`, spherical otherwise, and needs `potential`. |
| **z_max** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Half-height of the cylindrical selection. Defaults to 3 times the median `\|z\|` of the selection. |
| **mask** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) extra boolean selection. Needs `name`. |
| **name** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label; `"<family>_local"` if omitted. |
| **potential** | [*SCFPotential*](potentials.md#class-scfpotential) *,* [*MiyamotoNagaiBasisPotential*](potentials.md#class-miyamotonagaibasispotential) *or* [*MultiComponentPotential*](potentials.md#class-multicomponentpotential) *,* *optional* | Resolves `geometry="auto"`. |
| **significance** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Threshold for each shell’s (and each orbit’s interpolated) significance (default 3). |
| **max_iterations** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Iterations of the cylindrical selection. |

* **Returns:**
  **reference** – The measured profile.
* **Return type:**
  [ProfileReference](#class-profilereference)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If an argument is not recognised, the selection is empty, `radii`
      is not positive and increasing, or `geometry="auto"` cannot be
      resolved.
