# Classification

`res.classify()` ([`lanfear.classify.classify_orbits()`](#classify_orbits)) gives every orbit
several independent labels, each answering one question, and combines them into
one named *family*. This page summarises the scheme. [Usage](usage.md) shows the
calls, [Choosing parameters and checking convergence](tuning.md) how the thresholds were calibrated, and the API reference
below gives every rule in full.

## The labels

| Attribute                                             | Values                                                                                                                                | What it answers                                                                                                                                                                                                            |
|-------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `cls.shape` (`OrbitShape`)                            | `box`, `short_axis_tube`, `inner_long_axis_tube`,<br/>`outer_long_axis_tube`, `intermediate_axis_tube`, `rosette`,<br/>`unclassified` | What the orbit looks like over the window: which axis it circulates<br/>about, if any. Assigned before the irregular override, so a chaotic<br/>orbit keeps a shape.                                                       |
| `cls.boxlet_type` (`BoxletType`)                      | `banana` (1:2), `fish` (2:3), `pretzel` (3:4), `planar`,<br/>`spatial`, `none`                                                        | Whether a box is resonant, and which resonance.                                                                                                                                                                            |
| `cls.sense` (`OrbitSense`)                            | `prograde`, `retrograde`, `locked`, `librating`, `none`                                                                               | Which way a loop goes round its axis (see [Axes and sense]()); in a<br/>rotating figure, whether an orbit is fixed in the inertial frame or<br/>librates without going round the pattern-speed axis.                       |
| `cls.pattern_resonance` (`PatternResonance`)          | `corotation`, `x1`, `x2`, `x4`, `olr`, `ultraharmonic`,<br/>`unresolved`, `none`                                                      | Rotating figures only: a resonance between the radial and body-frame<br/>azimuthal frequencies of an orbit going round the pattern-speed axis.                                                                             |
| `cls.regularity` (`Regularity`)                       | `regular`, `irregular` (more than three base frequencies),<br/>`diffusing` (frequency drift above `diffusion_threshold`)              | Whether the orbit is a likely chaotic one.                                                                                                                                                                                 |
| `cls.rotation_senses[name]` (`RotationSense`), opt-in | `co`, `counter`, `perpendicular`, `none`, `undefined`                                                                                 | Only with `classify(references=...)`: which way the orbit circulates<br/>relative to a chosen reference spin, e.g. the stars within some radius<br/>(see [Rotation sense](rotation_sense.md)). Independent of `cls.sense`. |

`cls.labels` (`OrbitClass`) is the original single label (pi-box, boxlet,
the tubes, rosette, irregular), derived from the shape, boxlet type and
regularity. For coarser or finer groupings of the families, see [Condensing
families](). Every method that takes a `scheme` argument works on any label:
`"class"` (default), `"family"`, `"shape"`, `"sense"`,
`"pattern_resonance"`, `"regularity"`, `"boxlet"`, or
`"rotation_sense:<name>"` for each reference classified against.
`cls.crosstab(rows, columns)` counts every combination of two schemes, e.g.
co- and counter-rotating orbits in each family.

## Families

`cls.family_name_array` combines the labels with an ordered rule table,
`lanfear.classify.FAMILY_TABLE`. The first rule that matches an orbit
names its family, and an orbit no rule matches is `"other"`:

| Family                                                             | Rule                                                                                               |
|--------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| `unclassified`                                                     | The integration failed.                                                                            |
| `irregular`                                                        | Regularity `irregular` or `diffusing`, whatever the shape.                                         |
| `pattern_locked`                                                   | Sense `locked`: barely moves in the inertial frame.                                                |
| `corotation_trapped`                                               | Librating at corotation, i.e. around the Lagrange points L4/L5.                                    |
| `x1`, `x2`, `x4`, `olr`, `ultraharmonic`                           | The pattern resonance of that name.                                                                |
| `banana`, `fish`, `pretzel`, `planar_boxlet`,<br/>`spatial_boxlet` | A resonant box of that type.                                                                       |
| `librating`                                                        | Avoids the pattern-speed axis without going round it.                                              |
| `pibox`                                                            | Any other box.                                                                                     |
| `prograde_<shape>`, `retrograde_<shape>`                           | A loop (tube or rosette) with that sense, e.g.<br/>`prograde_short_axis_tube`.                     |
| `no_sense_<shape>`                                                 | A loop (tube or rosette) without a sense (its azimuthal frequency is zero or<br/>undefined; rare). |

Families that only exist in rotating figures come before the boxes and loops,
so an x1 orbit is `x1` whatever its shape. A custom table adds a family
without new classification logic: prepend a `lanfear.FamilyRule` to
`lf.FAMILY_TABLE` and pass it as `res.classify(family_table=...)` (example
in [Usage](usage.md)).

## Condensing families

`cls.condense()` groups the families into coarser ones. Each family sits in
a hierarchy (`lanfear.classify.FAMILY_HIERARCHY`), and the loop (tubes and
rosettes), box and pattern groups can each be opened up to their own level:
`cls.condense(loop_level=..., box_level=..., pattern_level=...)`, with 0 the
coarsest (the default) and `"full"` the families themselves.

```text
level:        0           1                        2                       3
loop_level    loop ------ short_axis_tube -------- short_axis_tube ------- prograde_short_axis_tube
               |                                                        \- retrograde_short_axis_tube
               |                                                        \- no_sense_short_axis_tube
               |--------- long_axis_tube --------- inner_long_axis_tube -- prograde_/retrograde_/no_sense_
               |                                \- outer_long_axis_tube -- prograde_/retrograde_/no_sense_
               |--------- intermediate_axis_tube - intermediate_axis_tube  prograde_/retrograde_/no_sense_
               \--------- rosette --------------- rosette --------------- prograde_/retrograde_/no_sense_
box_level     box ------- pibox ------------------ pibox
               \--------- boxlet ----------------- banana, fish, pretzel,
                                                   planar_boxlet, spatial_boxlet
pattern_level pattern --- x1, x2, x4, olr, ultraharmonic,
                          corotation_trapped, pattern_locked, librating
(always)      irregular, unclassified, other
```

`long_axis_tube` (the inner and outer long-axis tubes together), `boxlet`,
`box`, `loop` and `pattern` exist only as condensed labels. A loop’s
level 2 differs from level 1 only for the long-axis tubes. The *pattern*
group holds the families that exist only in a rotating figure, defined by the
figure’s rotation rather than their shape (an x1 orbit is box-shaped, an x4 one
a loop), so it is kept apart from the boxes and loops. A family that the
hierarchy does not list, from a custom family table, stays its own label at
every level.

The condensed labels are computed from `cls.family`, so a condensed result
can be condensed again to other levels, finer ones included, and records its
levels in `cls.condensed_levels`. Two classifications condensed to the same
levels (with the same family table) have the same names, so they can be
compared and plotted together.

## Colours and line styles

The plots colour each family from `lf.DEFAULT_PALETTE`. Every label up to
level 2 of the hierarchy has its own colour, by group: tubes blue to purple,
boxes red to orange and magenta, the rotating-figure families yellow-green to
teal, and irregular, other and unclassified in greys. A level-3 tube family
takes the colour of its level-2 label and is told apart by its sense:

| Sense      | Line (`lf.DEFAULT_LINESTYLE`)   | Hatching (`lf.DEFAULT_HATCHING`)   |
|------------|---------------------------------|------------------------------------|
| prograde   | solid `-`                       | none                               |
| retrograde | dotted `:`                      | diagonal stripes `//`              |
| no sense   | dash-dotted `-.`                | dots `..`                          |

Line styles apply to the radial-fraction plots; hatching to the bar charts and
the Sankey diagrams. Labels up to level 2 are solid and unhatched. Pass
`color=`, `ls=` or `hatch=` to a plot to override them for every family,
or edit the dictionaries.

The colours were chosen so that each set of labels that can share a plot (one
group opened up to any level, the others at level 0) stays distinguishable
under normal vision and under simulated red-green colour blindness. The tubes,
pi-box/boxlet and the top level meet the usual thresholds. The five boxlet
types and, more so, the eight rotating-figure families are too many for one
hue family and come close to each other (the two teals, x2 and `olr`, are
the closest pair), so read those plots with the legend. With every group fully
open at once (about 20 colours), some families of different groups are close.

## Boxlet names

`cls.boxlet_names` names each boxlet by its resonance `n . w = 0` among the
axis fundamentals:

* a named two-axis boxlet is `<type>_<plane>`, e.g. `banana_xz` (the plane
  of the two resonant axes);
* any other two-axis boxlet is `<p>:<q>_<plane>`, its lower:higher in-plane
  frequency ratio, e.g. `1:3_xy`;
* a spatial (three-axis) boxlet is `resonant_<nx>_<ny>_<nz>`, e.g.
  `resonant_1_-2_1`.

`cls.boxlet_plane` is the axis normal to a two-axis resonance and
`cls.boxlet_elongation` the axis the boxlet is elongated along.
`cls.boxlet_closed` marks boxes with two independent resonances (periodic
orbits rather than thin ones). In a rotating figure, a box whose two in-plane
fundamentals are one shared line (within `shared_line_tol` frequency
resolutions) is not a 1:1 boxlet: the shared line is the box’s precession.

## Axes and sense

`lanfear.ParticleSystem.prepare()` aligns the frame with the principal
axes (x long, y intermediate, z short) and `orient_axes()`
fixes their signs, so that “prograde” means the same thing in every run:

* **+z** points along the pattern speed if the figure rotates, and otherwise
  along the net spin `L_z`;
* **+x** points along the net `L_x`.

A loop is prograde if it goes round its axis in the positive sense, from the
sign of its azimuthal frequency. About the pattern-speed axis of a rotating
figure that frequency is taken in the inertial frame. If a net `L_z` or
`L_x` is consistent with zero, `prepare()` warns that the sign of that
axis, and so prograde/retrograde about it, is arbitrary.
`cls.orientation` records which reference the results used.

In a rotating figure every quantity is measured in the frame co-rotating with
the figure, where the potential is static. Two rules differ from a static
figure: a loop about the pattern-speed axis also needs a hole about it
(`hole_thresh`), because a box precessing in a tumbling figure winds about
that axis while still passing close to the centre; and rosettes are tested on
the inertial azimuthal frequency.

## Reliability flags

These do not change any label; they mark orbits whose label is less certain.

* `cls.unresolved`: one of the orbit’s labels depends on a frequency that
  completes fewer than `resolution_cycles` (3) cycles in the window.
* `cls.near_corotation`: in a rotating figure, the orbit’s own pattern
  speed ratio `epsilon = |Omega_p| / |Omega_phi|` is in `corotation_band`
  (by default `epsilon >= 0.5`, at or beyond corotation). On the tumbling
  perfect ellipsoids, labels there are right 45–90% of the time (worst
  beyond corotation), against 95% for the unflagged orbits.
* `res.runaway`: orbits that leave the system in the window are left out of
  the classification by default (`drop_runaways`).
* `res.binary_interacting`: orbits whose pericentre reaches a central SMBH
  binary; leave them out with `drop_binary_interacting=True`.
* `cls.inconsistencies()`: counts of impossible label combinations (e.g. a
  sense on a box), all zero for a sound classification.

For a probability over the labels rather than flags, see
[Probabilistic classification](probabilistic_classification.md).

## How well it works

On equilibrium perfect ellipsoids, whose orbit families are known exactly,
the families agree with the true ones for 91–96% of orbits on four static
shapes from prolate to near-oblate. In figures tumbling about their short axis
with corotation at 16 and 8 half-mass radii (slow tumbling, as in
ellipticals) they agree for 94% and 92% (96% for the orbits that are not
chaotic). At 4 half-mass radii the agreement falls to 84%. [Choosing parameters and checking convergence](tuning.md) gives
the calibrated thresholds and the details.

## API reference

Orbit classification from integrated, frequency-analysed orbits.

Following Carpintero & Aguilar (1998) and Frigo et al. (2021), orbits are
assigned to families from a few per-orbit quantities:

* **Angular-momentum circulation.** A loop circulates about one principal
  axis, so that component of its angular momentum keeps its sign:
  `circ_a = |<L_a>| / <|L_a|>` is near 1. A box circulates about none. The
  axis names the tube: z gives a short-axis tube, x a long-axis tube and y an
  (unstable) intermediate-axis tube. Long-axis tubes are *inner* or *outer*
  by the frequency ratio `|w_x| / sqrt(|w_y| |w_z|)`. A candidate y-tube
  must also show an x:z frequency lock, or a boxlet resonance, since a
  resonant box can mimic persistent `circ_y` over a finite window.
* **Shape tensor.** Its smallest-to-largest eigenvalue ratio (`planarity`)
  is reported as a diagnostic; rosettes are found by the 1:1:1 frequency test.
* **Fundamental frequencies.** A low-order commensurability
  `n_x w_x + n_y w_y + n_z w_z ~ 0` marks a resonant box (boxlet). Boxlets
  are subdivided ([`BoxletType`](#class-boxlettype)): a two-axis resonance is named by its
  in-plane frequency ratio (banana 1:2, fish 2:3, pretzel 3:4;
  Miralda-Escudé & Schwarzschild 1989), a three-axis resonance is *spatial*,
  and an orbit with two independent resonances is *closed* (periodic).
* **Frequency diffusion.** An orbit whose leading frequencies drift by more
  than `diffusion_threshold` (Laskar) between the two halves of the
  integration is irregular.
* **Number of base frequencies.** An orbit whose spectrum needs more than three
  base frequencies is *irregular* (Frigo et al. 2021).

The classification works on the compact arrays of an `OrbitResults`,
so it is fast even for millions of orbits.

In a rotating figure (non-zero `OrbitResults.pattern_speed`) everything
is measured in the frame co-rotating with the figure, where the potential is
static. Three things differ from a static figure:

* **Precessing boxes.** A box precesses about the rotation axis, so its
  angular momentum about that axis keeps one sign most of the time. A loop
  about that axis must therefore also leave a hole around it
  (`hole_thresh`, `OrbitResults.hole_fraction()`).
* **Rosettes** are tested on frame-corrected frequencies: for a loop about the
  pattern-speed axis, the two in-plane fundamentals are replaced by its
  inertial azimuthal frequency (`OrbitResults.azimuthal_frequency()`).
* **Pattern-locked orbits** (`OrbitResults.pattern_locked()`) barely move
  in the inertial frame. Their x:y lock comes from the frame rotation, so they
  are never rosettes.

The thresholds are calibrated on perfect ellipsoids, static and tumbling (see
[Choosing parameters and checking convergence](tuning.md)). Treat orbits flagged
[`near_corotation`](#property-near_corotation--ndarray) with care.

Every loop gets a *sense* ([`OrbitSense`](#class-orbitsense)), prograde or retrograde about
its circulation axis, from the sign of its inertial azimuthal frequency. The
axis signs are fixed by `lanfear.ParticleSystem.orient_axes()` (+z along
the pattern speed or net spin, +x along the net `L_x`). In a rotating
figure, pattern-locked orbits are `LOCKED`, and non-loops that avoid the
pattern-speed axis without going round it are `LIBRATING`.

Separately, and only on request (`references=...`), every orbit can be
labelled co- or counter-rotating relative to a chosen reference spin, such as
the stars within some radius ([`lanfear.rotation_sense`](rotation_sense.md#module-lanfear.rotation_sense)). Each reference
becomes a label scheme `"rotation_sense:<name>"`.

In a rotating figure, orbits that go round the pattern-speed axis also get a
*pattern resonance* ([`PatternResonance`](#class-patternresonance)) from
`l Omega_R + m Omega_phi,body = 0`, with
`Omega_phi,body = Omega_phi - Omega_p`, accepted within `pattern_tol`
frequency resolutions:

* corotation (`Omega_phi,body = 0`), if the pattern completes
  `pattern_cycles` cycles in the window; a librating orbit at corotation is
  trapped around L4/L5 ([`OrbitClassification.corotation_trapped`](#property-corotation_trapped--ndarray));
* 2:1 (`Omega_R = 2 |Omega_phi,body|`): `X1` (prograde in the body frame,
  along the long axis) or `X2` (across it); if retrograde in the body frame,
  `X4` when also retrograde inertially and `OLR` otherwise;
* 4:1 ultraharmonic (`Omega_R = 4 |Omega_phi,body|`).

Orbits whose frequencies complete fewer than `pattern_cycles` cycles are
`UNRESOLVED`.

Each orbit also gets a *regularity* ([`Regularity`](#class-regularity)) and two reliability
flags: `OrbitClassification.unresolved` (a frequency it depends on
completes too few cycles) and [`OrbitClassification.near_corotation`](#property-near_corotation--ndarray).

The labels are combined into one named *family* per orbit by an ordered rule
table (`FAMILY_TABLE`; first match wins, `"other"` if none matches),
e.g. `"x1"`, `"banana"` or `"prograde_short_axis_tube"`.
[`OrbitClassification.condense()`](#condense) groups the families into box, loop,
pattern and irregular, each of the first three opened up to a chosen level
(`FAMILY_HIERARCHY`). The single label `OrbitClassification.labels`
([`OrbitClass`](#class-orbitclass)) comes from the shape, boxlet type and regularity; most
methods take a `scheme` argument to use another label instead (see
[`OrbitClassification.view()`](#view)). Every orbit also gets a geometric *shape*
([`OrbitShape`](#class-orbitshape)), which ignores the boxlet split and the irregular
override.

Counts, fractions, histograms and Sankey transitions can be
**mass-weighted** by passing the `ParticleSystem` the orbits
came from as `particles` (see [`particle_weights()`](#particle_weights)).

By default [`classify_orbits()`](#classify_orbits) leaves out orbits that escape during the
integration (`OrbitResults.runaway`); `drop_runaways=False` keeps
them. Orbits that reach a central SMBH binary
(`OrbitResults.binary_interacting`) are kept unless
`drop_binary_interacting=True`.


### *class* OrbitClass

`OrbitClass(*values)`

Bases: [`IntEnum`](https://docs.python.org/3/library/enum.html#enum.IntEnum)

Enumeration of orbit families assigned by [`classify_orbits()`](#classify_orbits).


### *class* OrbitShape

`OrbitShape(*values)`

Bases: [`IntEnum`](https://docs.python.org/3/library/enum.html#enum.IntEnum)

Geometric orbit shape assigned by [`classify_orbits()`](#classify_orbits).

The family label without the boxlet/π-box split and without the
irregular override (see `OrbitClassification.shape`): what the
orbit looks like over the integration window, whether or not it is
regular.


### *class* OrbitSense

`OrbitSense(*values)`

Bases: [`IntEnum`](https://docs.python.org/3/library/enum.html#enum.IntEnum)

Sense of motion assigned by [`classify_orbits()`](#classify_orbits).

`PROGRADE`/`RETROGRADE` apply to loops (tubes and rosettes), about
their circulation axis and relative to the axis signs fixed by
`lanfear.ParticleSystem.orient_axes()`. `LOCKED` and `LIBRATING`
occur only in rotating figures. Boxes (and failed orbits) have `NONE`.


### *class* PatternResonance

`PatternResonance(*values)`

Bases: [`IntEnum`](https://docs.python.org/3/library/enum.html#enum.IntEnum)

Resonance with a rotating figure assigned by [`classify_orbits()`](#classify_orbits).

See the module notes. `NONE` for orbits that are not resonant, do not go
round the pattern-speed axis, or belong to a static figure.


### *class* Regularity

`Regularity(*values)`

Bases: [`IntEnum`](https://docs.python.org/3/library/enum.html#enum.IntEnum)

Regularity assigned by [`classify_orbits()`](#classify_orbits).

`IRREGULAR`: the spectrum needs more than three base frequencies (Frigo
et al. 2021). `DIFFUSING`: the frequencies drift between the two halves
of the integration by more than `diffusion_threshold` (Laskar); it takes
precedence when both apply. Either overrides the family label with
`OrbitClass.IRREGULAR`.


### adaptive_inner_outer_cut

`adaptive_inner_outer_cut(ratio)`

Cut between inner and outer long-axis tubes from the population itself.

Outer long-axis tubes have `|w_x| / sqrt(|w_y| |w_z|)` near 0.95 for
any figure shape; inner tubes sit lower, by a shape-dependent amount. The
cut is placed by Otsu’s method (the split that maximises the between-group
variance), and rejected if the population does not look like a mix of the
two families.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ratio** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | `\|w_x\| / sqrt(\|w_y\| \|w_z\|)` of the long-axis tubes (non-finite values are ignored). |

* **Returns:**
  * **cut** (*float or None*) – The cut, or None if it was rejected.
  * **reason** (*str*) – Why it was rejected (empty if accepted).


### *class* BoxletType

`BoxletType(*values)`

Bases: [`IntEnum`](https://docs.python.org/3/library/enum.html#enum.IntEnum)

Subdivision of the boxlets (see `OrbitClassification.boxlet_type`).

A two-axis resonance `n_i w_i + n_j w_j = 0` is named by its in-plane
frequency ratio, lower:higher (Miralda-Escudé & Schwarzschild 1989); a
resonance involving all three axes is spatial.


### *class* FamilyRule

`FamilyRule(name, shape=None, boxlet=None, sense=None, resonance=None, regularity=None)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

One rule of a family table (see `FAMILY_TABLE`).

An orbit matches when every given condition holds: its label of that kind
is one of the listed values. `None` (the default) accepts any value.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **name** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Family name assigned to matching orbits (unique within a table). |
| **shape** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *of* [*OrbitShape*](#class-orbitshape) *,* *optional* |  |
| **boxlet** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *of* [*BoxletType*](#class-boxlettype) *,* *optional* |  |
| **sense** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *of* [*OrbitSense*](#class-orbitsense) *,* *optional* |  |
| **resonance** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *of* [*PatternResonance*](#class-patternresonance) *,* *optional* |  |
| **regularity** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *of* [*Regularity*](#class-regularity) *,* *optional* |  |



#### matches

`matches(arrays)`

Which orbits satisfy every condition of this rule.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **arrays** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) | `"shape"`, `"boxlet"`, `"sense"`, `"resonance"` and `"regularity"` -> (N,) integer label arrays. |

* **Returns:**
  **mask** – (N,) bool.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


### assign_families

`assign_families(arrays, table=(FamilyRule(name='unclassified', shape=(<OrbitShape.UNCLASSIFIED: 0>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='irregular', shape=None, boxlet=None, sense=None, resonance=None, regularity=(<Regularity.IRREGULAR: 2>, <Regularity.DIFFUSING: 3>)), FamilyRule(name='pattern_locked', shape=None, boxlet=None, sense=(<OrbitSense.LOCKED: 3>, ), resonance=None, regularity=None), FamilyRule(name='corotation_trapped', shape=None, boxlet=None, sense=(<OrbitSense.LIBRATING: 4>, ), resonance=(<PatternResonance.COROTATION: 2>, ), regularity=None), FamilyRule(name='x1', shape=None, boxlet=None, sense=None, resonance=(<PatternResonance.X1: 3>, ), regularity=None), FamilyRule(name='x2', shape=None, boxlet=None, sense=None, resonance=(<PatternResonance.X2: 4>, ), regularity=None), FamilyRule(name='x4', shape=None, boxlet=None, sense=None, resonance=(<PatternResonance.X4: 5>, ), regularity=None), FamilyRule(name='olr', shape=None, boxlet=None, sense=None, resonance=(<PatternResonance.OLR: 6>, ), regularity=None), FamilyRule(name='ultraharmonic', shape=None, boxlet=None, sense=None, resonance=(<PatternResonance.ULTRAHARMONIC: 7>, ), regularity=None), FamilyRule(name='banana', shape=None, boxlet=(<BoxletType.BANANA: 1>, ), sense=None, resonance=None, regularity=None), FamilyRule(name='fish', shape=None, boxlet=(<BoxletType.FISH: 2>, ), sense=None, resonance=None, regularity=None), FamilyRule(name='pretzel', shape=None, boxlet=(<BoxletType.PRETZEL: 3>, ), sense=None, resonance=None, regularity=None), FamilyRule(name='planar_boxlet', shape=None, boxlet=(<BoxletType.PLANAR: 4>, ), sense=None, resonance=None, regularity=None), FamilyRule(name='spatial_boxlet', shape=None, boxlet=(<BoxletType.SPATIAL: 5>, ), sense=None, resonance=None, regularity=None), FamilyRule(name='librating', shape=None, boxlet=None, sense=(<OrbitSense.LIBRATING: 4>, ), resonance=None, regularity=None), FamilyRule(name='pibox', shape=(<OrbitShape.BOX: 1>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='prograde_short_axis_tube', shape=(<OrbitShape.SHORT_AXIS_TUBE: 2>, ), boxlet=None, sense=(<OrbitSense.PROGRADE: 1>, ), resonance=None, regularity=None), FamilyRule(name='retrograde_short_axis_tube', shape=(<OrbitShape.SHORT_AXIS_TUBE: 2>, ), boxlet=None, sense=(<OrbitSense.RETROGRADE: 2>, ), resonance=None, regularity=None), FamilyRule(name='prograde_inner_long_axis_tube', shape=(<OrbitShape.INNER_LONG_AXIS_TUBE: 3>, ), boxlet=None, sense=(<OrbitSense.PROGRADE: 1>, ), resonance=None, regularity=None), FamilyRule(name='retrograde_inner_long_axis_tube', shape=(<OrbitShape.INNER_LONG_AXIS_TUBE: 3>, ), boxlet=None, sense=(<OrbitSense.RETROGRADE: 2>, ), resonance=None, regularity=None), FamilyRule(name='prograde_outer_long_axis_tube', shape=(<OrbitShape.OUTER_LONG_AXIS_TUBE: 4>, ), boxlet=None, sense=(<OrbitSense.PROGRADE: 1>, ), resonance=None, regularity=None), FamilyRule(name='retrograde_outer_long_axis_tube', shape=(<OrbitShape.OUTER_LONG_AXIS_TUBE: 4>, ), boxlet=None, sense=(<OrbitSense.RETROGRADE: 2>, ), resonance=None, regularity=None), FamilyRule(name='prograde_intermediate_axis_tube', shape=(<OrbitShape.INTERMEDIATE_AXIS_TUBE: 5>, ), boxlet=None, sense=(<OrbitSense.PROGRADE: 1>, ), resonance=None, regularity=None), FamilyRule(name='retrograde_intermediate_axis_tube', shape=(<OrbitShape.INTERMEDIATE_AXIS_TUBE: 5>, ), boxlet=None, sense=(<OrbitSense.RETROGRADE: 2>, ), resonance=None, regularity=None), FamilyRule(name='prograde_rosette', shape=(<OrbitShape.ROSETTE: 6>, ), boxlet=None, sense=(<OrbitSense.PROGRADE: 1>, ), resonance=None, regularity=None), FamilyRule(name='retrograde_rosette', shape=(<OrbitShape.ROSETTE: 6>, ), boxlet=None, sense=(<OrbitSense.RETROGRADE: 2>, ), resonance=None, regularity=None), FamilyRule(name='no_sense_short_axis_tube', shape=(<OrbitShape.SHORT_AXIS_TUBE: 2>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='no_sense_inner_long_axis_tube', shape=(<OrbitShape.INNER_LONG_AXIS_TUBE: 3>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='no_sense_outer_long_axis_tube', shape=(<OrbitShape.OUTER_LONG_AXIS_TUBE: 4>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='no_sense_intermediate_axis_tube', shape=(<OrbitShape.INTERMEDIATE_AXIS_TUBE: 5>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='no_sense_rosette', shape=(<OrbitShape.ROSETTE: 6>, ), boxlet=None, sense=None, resonance=None, regularity=None)))`

Name each orbit’s family from its labels with an ordered rule table.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **arrays** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) | `"shape"`, `"boxlet"`, `"sense"`, `"resonance"` and `"regularity"` -> (N,) label arrays. |
| **table** | *sequence* *of* [*FamilyRule*](#class-familyrule) *,* *optional* | Rules in priority order (default `FAMILY_TABLE`). |

* **Returns:**
  * **family** (*numpy.ndarray*) – (N,) index of the first matching rule, or `len(table)` for none.
  * **names** (*dict*) – Index -> family name, with `len(table)` -> `"other"`.
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If two rules share a name or one is called `"other"`.


### particle_weights

`particle_weights(ids, particles=None)`

Mass of the particle behind each classified orbit, matched by ID.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ids** | *array-like* | (N,) particle IDs of the classified orbits. |
| **particles** | *lanfear.ParticleSystem* *,* *optional* | A particle system containing every ID in `ids` (e.g. the one the orbits were integrated from; extra particles are ignored). None gives every orbit unit weight. |

* **Returns:**
  **weights** – (N,) particle masses (physical units of `particles`), or ones.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `ids` is None while `particles` is given, if `particles` has
      duplicate IDs, or if any ID is missing from it.


### *class* ClassFractions

`ClassFractions(edges, centres, labels, class_names, counts, fractions, lower, upper, per_bin, quantity_label, weighted=False)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Class fractions in bins of a per-orbit quantity (from [`OrbitClassification.fractions_by()`](#fractions_by)).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **edges** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) |  |
| **centres** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) |  |
| **labels** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) |  |
| **class_names** | [*Dict*](https://docs.python.org/3/library/typing.html#typing.Dict) *[*[*int*](https://docs.python.org/3/builtins/functions.html#int) *,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]* |  |
| **counts** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) |  |
| **fractions** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) |  |
| **lower** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *\|* *None* |  |
| **upper** | [*ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *\|* *None* |  |
| **per_bin** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) |  |
| **quantity_label** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) |  |
| **weighted** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) |  |



#### edges

(n_bins + 1,) bin edges.

* **Type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### centres

(n_bins,) bin centres.

* **Type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### labels

(n_classes,) integer labels of the classes present.

* **Type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### class_names

Mapping from integer label to name.

* **Type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


#### counts

(n_classes, n_bins) number of orbits per class and bin, or their total
mass if [`weighted`](#weighted).

* **Type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### fractions

(n_classes, n_bins) class fractions (NaN in empty bins if per-bin).

* **Type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)

### lower, upper

(n_classes, n_bins) bootstrap confidence bounds, `None` if no
bootstrap was requested.

* **Type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) or None


#### per_bin

Whether fractions are normalised within each bin or to the total.

* **Type:**
  [bool](https://docs.python.org/3/builtins/functions.html#bool)


#### quantity_label

Axis label describing the binned quantity.

* **Type:**
  [str](https://docs.python.org/3/builtins/stdtypes.html#str)


#### weighted

Whether orbits were weighted by their particle mass.

* **Type:**
  [bool](https://docs.python.org/3/builtins/functions.html#bool)


#### plot

`plot(ax=None, **kwargs)`

Draw one curve per class, with the bootstrap band if available.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into. A new figure and axes are created if omitted. |
| **\*\*kwargs** |  | Passed through to `ax.plot` for every class. Colours and line styles default to `DEFAULT_PALETTE` and `DEFAULT_LINESTYLE`; `color=...` or `ls=...` set one for every class. |

* **Returns:**
  **ax** – The axes the curves were drawn on.
* **Return type:**
  matplotlib.axes.Axes


### *class* OrbitClassification

`OrbitClassification(labels, circulation, tube_axis, planarity, resonance, resonance_order, class_names=<factory>, radius=None, radius_orbit_averaged=None, ids=None, fundamentals=None, quantities=None, shape=None, boxlet_type=None, boxlet_plane=None, boxlet_elongation=None, boxlet_closed=None, second_resonance=None, sense=None, orientation=None, pattern_resonance=None, pattern_frequency_ratio=None, regularity=None, unresolved=None, pattern_speed_ratio=None, corotation_band=(0.5, inf), inner_outer_ratio=None, inner_outer_adaptive=False, family=None, family_names=None, condensed_levels=None, rotation_senses=None, rotation_references=None, rotation_sense_thresholds=None)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Result of [`classify_orbits()`](#classify_orbits) (all arrays indexed like the orbits).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **labels** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) [`OrbitClass`](#class-orbitclass) integer values. |
| **circulation** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) `\|<L_a>\| / <\|L_a\|>` per axis. |
| **tube_axis** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) index (0=x, 1=y, 2=z) of the dominant circulation axis. |
| **planarity** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) `lambda_min / lambda_max` of the shape tensor. |
| **resonance** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N, 3) primitive resonance vector (all zero if none found). |
| **resonance_order** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) L1 order `\|n\|_1` of the resonance (0 if none found). |
| **class_names** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *,* *optional* | Mapping from integer label to name, used by [`names`](#property-names--ndarray) and [`counts()`](#counts-1). Defaults to the detailed `CLASS_NAMES`; a condensed result (from [`condense()`](#condense)) carries the condensed family names. |
| **radius** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) snapshot radius of each orbit from the galaxy centre, in physical units; the default binning radius of [`plot_class_fractions()`](#plot_class_fractions). |
| **radius_orbit_averaged** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) time-averaged radius of each orbit, in physical units. |
| **ids** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) particle IDs, used by [`compare()`](#compare) to match orbits. |
| **fundamentals** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N, 3) signed fundamental frequency per axis, used by [`plot_frequency_map()`](#plot_frequency_map). |
| **quantities** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *,* *optional* | Extra per-orbit quantities to bin on in [`fractions_by()`](#fractions_by), mapping a name to an (N,) array in physical units. [`classify_orbits()`](#classify_orbits) records `"energy"` (the Jacobi integral in a rotating figure) and `"angular_momentum"` (`sqrt(sum_a <\|L_a\|>**2)`, which unlike `\|<L>\|` does not vanish for boxes). `radius` and `radius_orbit_averaged` are always available. |
| **shape** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) [`OrbitShape`](#class-orbitshape) values: the geometric shape of each orbit, ignoring the boxlet split and the irregular override. |
| **boxlet_type** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) [`BoxletType`](#class-boxlettype) of each boxlet (`NONE` otherwise), from its resonance vector. Like `shape`, it ignores the irregular override. |
| **boxlet_plane** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) axis perpendicular to the plane of a two-axis resonance (2 for an x-y boxlet); -1 for spatial boxlets and non-boxlets. |
| **boxlet_elongation** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) axis the boxlet is elongated along (its lowest-frequency resonant axis); -1 for non-boxlets. |
| **boxlet_closed** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) True for boxlets with a second, independent resonance (`second_resonance`): a closed (periodic) orbit rather than a thin one. |
| **second_resonance** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N, 3) the second independent resonance vector of order >= 2 (all zero if none), for any orbit. |
| **sense** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) [`OrbitSense`](#class-orbitsense) values (see [`classify_orbits()`](#classify_orbits)). |
| **orientation** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | The axis-sign reference of the classified orbits (`OrbitResults.orientation`), which sets what “prograde” means. |
| **pattern_resonance** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) [`PatternResonance`](#class-patternresonance) values; all `NONE` for a static figure. |
| **pattern_frequency_ratio** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) `Omega_R / \|Omega_phi,body\|` of the orbits tested for a pattern resonance (NaN otherwise), for checking the tolerance. |
| **regularity** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) [`Regularity`](#class-regularity) values. |
| **unresolved** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) True where a frequency one of the orbit’s labels depends on completes fewer than `resolution_cycles` cycles in the window: an active axis fundamental (rosette and boxlet tests), the azimuthal frequency about a loop’s axis (its sense), or the frequencies of the pattern-resonance test (`PatternResonance.UNRESOLVED`). |
| **pattern_speed_ratio** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) each orbit’s `epsilon = \|Omega_p\| / \|Omega_phi\|` (`OrbitResults.pattern_speed_ratio()`); 0 for a static figure, NaN for orbits not going round the pattern-speed axis. |
| **corotation_band** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | `(low, high)` range of `epsilon` flagged by [`near_corotation`](#property-near_corotation--ndarray). |
| **inner_outer_ratio** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | The cut on `\|w_x\| / sqrt(\|w_y\| \|w_z\|)` used to split inner from outer long-axis tubes (see [`classify_orbits()`](#classify_orbits)). |
| **inner_outer_adaptive** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Whether that cut was placed adaptively from the population. |
| **family** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) family index from the family table (see [`assign_families()`](#assign_families)). |
| **family_names** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *,* *optional* | Family index -> name for `family`. |
| **condensed_levels** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *,* *optional* | On a result of [`condense()`](#condense), the level each group was condensed to (`{"loop": ..., "box": ..., "pattern": ...}`); None otherwise. |
| **rotation_senses** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *,* *optional* | Reference name -> (N,) `RotationSense` values, for the `references` given to [`classify_orbits()`](#classify_orbits); also selectable as the scheme `"rotation_sense:<name>"` (see [`view()`](#view)). None if no references were given. |
| **rotation_references** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *,* *optional* | Reference name -> the reference used (`SpinReference` or `ProfileReference`). |
| **rotation_sense_thresholds** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *,* *optional* | `(coherence_min, perpendicular)` used for `rotation_senses`. |



#### view

`view(scheme='class')`

This classification with another label scheme as its `labels`.

Every method that works on `labels` / `class_names`
([`counts()`](#counts-1), [`mask()`](#mask), [`fractions_by()`](#fractions_by), the plots,
[`compare()`](#compare), …) then works on that scheme.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | `"class"` (the [`OrbitClass`](#class-orbitclass) labels; returns `self`), `"family"`, `"shape"`, `"sense"`, `"pattern_resonance"`, `"regularity"`, `"boxlet"`, or `"rotation_sense:<name>"` for a reference given to [`classify_orbits()`](#classify_orbits) (see [`rotation_sense_schemes`](#property-rotation_sense_schemes--tuplestr-)). |

* **Returns:**
  **view** – A copy whose `labels`/`class_names` are those of `scheme`.
* **Return type:**
  [OrbitClassification](#class-orbitclassification)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `scheme` is unknown or was not recorded.


#### *property* rotation_sense_schemes *: [Tuple](https://docs.python.org/3/library/typing.html#typing.Tuple)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), ...]*

The `"rotation_sense:<name>"` schemes available (see [`view()`](#view)).


#### rotation_sense_names

`rotation_sense_names(reference)`

Per-orbit rotation-sense names relative to a reference.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **reference** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | Name of a reference given to [`classify_orbits()`](#classify_orbits). |

* **Returns:**
  **names** – (N,) `"co"`, `"counter"`, `"perpendicular"`, `"none"` or
  `"undefined"`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### crosstab

`crosstab(rows='family', columns='class', particles=None)`

Counts (or masses) of every combination of two label schemes.

For example, co- and counter-rotating orbits in each family:

```default
cls.crosstab("family", "rotation_sense:STAR_r<5")
```

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **rows** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label schemes (see [`view()`](#view)). |
| **columns** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label schemes (see [`view()`](#view)). |
| **particles** | *lanfear.ParticleSystem* *,* *optional* | If given, sum the masses of the particles matched by ID ([`particle_weights()`](#particle_weights)) instead of counting orbits. |

* **Returns:**
  **table** – Row name -> {column name -> count (int) or mass (float)}, with
  only the combinations that occur.
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


#### *property* family_name_array *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Per-orbit family names (see `family`).

* **Returns:**
  **names** – (N,) strings.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### inconsistencies

Count orbits with label combinations that should never occur.

* **Returns:**
  **counts** – Description -> number of orbits, for every check in
  `INCONSISTENCY_CHECKS` (all zero for a sound classification).
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


#### *property* regularity_names *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Per-orbit regularity names (see `regularity`).

* **Returns:**
  **names** – (N,) names from `REGULARITY_NAMES`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If no regularity was recorded.


#### *property* near_corotation *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Orbits whose pattern speed ratio lies in `corotation_band`.

Near and beyond corotation (by default `epsilon >= 0.5`) the figure’s
rotation is a strong perturbation and the classification is least
reliable. Orbits without a ratio
(static figure, or not going round the pattern-speed axis) are not
flagged.

* **Returns:**
  **mask** – (N,) True where `low <= epsilon <= high`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* pattern_resonance_names *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Per-orbit pattern-resonance names (see `pattern_resonance`).

* **Returns:**
  **names** – (N,) names from `PATTERN_RESONANCE_NAMES`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If no pattern resonances were recorded.


#### *property* corotation_trapped *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Orbits librating at corotation (trapped around L4/L5).

* **Returns:**
  **mask** – (N,) True where the sense is `LIBRATING` and the pattern
  resonance `COROTATION`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the sense or pattern resonances were not recorded.


#### *property* sense_names *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Per-orbit sense name strings (see `sense`).

* **Returns:**
  **names** – (N,) names from `SENSE_NAMES`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If no sense was recorded.


#### *property* shape_names *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Per-orbit shape name strings (see `shape`).

* **Returns:**
  **names** – (N,) names from `SHAPE_NAMES`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If no shape was recorded.


#### *property* boxlet_names *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Per-orbit boxlet name (empty string for non-boxlets).

A named two-axis boxlet is `"<type>_<plane>"` (e.g. `"banana_xy"`),
another two-axis one `"<p>:<q>_<plane>"` (lower:higher in-plane
frequency ratio, e.g. `"1:3_xz"`), and a spatial one
`"resonant_<nx>_<ny>_<nz>"`.

* **Returns:**
  **names** – (N,) strings.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If no boxlet types were recorded.


#### boxlet_counts

`boxlet_counts(detailed=False, particles=None)`

Count the boxlets (or their mass) of each type.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **detailed** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If True, count by [`boxlet_names`](#property-boxlet_names--ndarray) (type, plane and resonance) instead of by [`BoxletType`](#class-boxlettype). |
| **particles** | *lanfear.ParticleSystem* *,* *optional* | If given, sum the particle masses matched by ID instead of counting. |

* **Returns:**
  **counts** – Name -> number of boxlets (or total mass), largest first.
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


#### *property* names *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Per-orbit class name strings.

* **Returns:**
  **names** – (N,) lower-case family names (e.g. `"short_axis_tube"`, or
  `"loop"`/`"box"` for a condensed result).
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### counts

`counts(scheme='class', particles=None)`

Count the orbits (or their mass) in each family.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme to count (see [`view()`](#view); default the class labels). |
| **particles** | *lanfear.ParticleSystem* *,* *optional* | If given, sum the masses of the particles matched by ID ([`particle_weights()`](#particle_weights)) instead of counting orbits. |

* **Returns:**
  **counts** – Mapping from class name to the number of orbits in that family
  (int), or their total mass (float) when `particles` is given.
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


#### mask

`mask(cls, scheme='class')`

Boolean mask selecting orbits of a given family or boxlet type.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **cls** | [*OrbitClass*](#class-orbitclass) *,* [*BoxletType*](#class-boxlettype) *,* [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | The family to select (e.g. `OrbitClass.SHORT_AXIS_TUBE`, or a condensed family name such as `"loop"` on a condensed result, see [`condense()`](#condense)), a boxlet type (`BoxletType.BANANA`), or a name: a family name (`"boxlet"`), a boxlet type name (`"banana"`) or a detailed boxlet name (`"banana_xy"`, see [`boxlet_names`](#property-boxlet_names--ndarray)). |
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme `cls` refers to (see [`view()`](#view)), e.g. `mask("x1", scheme="family")`. Default: the class labels (with the boxlet shortcuts above). |

* **Returns:**
  **mask** – (N,) True where the orbit belongs to `cls`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `cls` is a name that matches nothing.


#### get_class_ids

`get_class_ids(cls, scheme='class')`

Particle IDs of the orbits belonging to a given family.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **cls** | [*OrbitClass*](#class-orbitclass) *,* [*BoxletType*](#class-boxlettype) *,* [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | The family or boxlet type to select (see [`mask()`](#mask)). |
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme `cls` refers to (see [`mask()`](#mask)). |

* **Returns:**
  **ids** – Particle IDs of the orbits belonging to `cls`.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If this classification carries no particle IDs.


#### condense

`condense(loop_level=0, box_level=0, pattern_level=0)`

Group the families into coarser ones, opening each group to a level.

Every family of `family` sits in a hierarchy
(`FAMILY_HIERARCHY`); level 0 is the coarsest label of its group,
the deepest level the family itself:

* **loop** (tubes and rosettes) – 0: `loop`; 1: by axis,
  `short_axis_tube`, `long_axis_tube` (inner and outer together),
  `intermediate_axis_tube`, `rosette`; 2: the long-axis tubes split
  into `inner_long_axis_tube` and `outer_long_axis_tube`; 3: split
  by sense, e.g. `prograde_short_axis_tube`.
* **box** – 0: `box`; 1: `pibox` and `boxlet`; 2: the boxlets
  split by type, `banana`, `fish`, `pretzel`, `planar_boxlet`,
  `spatial_boxlet`.
* **pattern**, the families that only exist in a rotating figure – 0:
  `pattern`; 1: `x1`, `x2`, `x4`, `olr`, `ultraharmonic`,
  `corotation_trapped`, `pattern_locked`, `librating`.

`irregular`, `unclassified` and `other` are single labels at every
level, and so is any family of a custom table that the hierarchy does
not list. The condensed labels are computed from `family`, so a
condensed result can be condensed again to any other levels (also
finer ones). Two results condensed to the same levels with the same
family table have the same names and can be compared
([`compare()`](#compare)).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **loop_level** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or*  *"full"* *,* *optional* | Level to open each group to (default 0, the coarsest); `"full"` for its deepest level (3, 2 and 1). |
| **box_level** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or*  *"full"* *,* *optional* | Level to open each group to (default 0, the coarsest); `"full"` for its deepest level (3, 2 and 1). |
| **pattern_level** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or*  *"full"* *,* *optional* | Level to open each group to (default 0, the coarsest); `"full"` for its deepest level (3, 2 and 1). |

* **Returns:**
  **condensed** – A copy whose `labels`/`class_names` are the condensed families
  ([`names`](#property-names--ndarray), [`counts()`](#counts-1), the plots and [`mask()`](#mask) with a
  name then use them), with `condensed_levels` set. All other
  arrays are carried through unchanged.
* **Return type:**
  [OrbitClassification](#class-orbitclassification)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If no family labels were recorded, or a level is out of range.


#### fractions_by

`fractions_by(edges, quantity='radius', per_bin=True, n_bootstrap=0, confidence=0.68, seed=None, scheme='class', particles=None)`

Fraction of orbits in each class within bins of a per-orbit quantity.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **edges** | *array_like* | (n_bins + 1,) monotonically increasing bin edges, in the units of `quantity`. Orbits outside the edges are ignored. |
| **quantity** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* *array_like* *,* *optional* | What to bin on: `"radius"` (snapshot radius, default), `"radius_orbit_averaged"`, `"energy"`, `"angular_momentum"` (see `quantities`), or an (N,) array of your own. |
| **per_bin** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If `True` (default), fractions are the class composition within each bin; if `False`, each class count is divided by the total number of binned orbits. |
| **n_bootstrap** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of bootstrap replicates used to estimate the uncertainty. `0` (default) skips it. Each replicate resamples the orbits with replacement (drawn as multinomial cell counts, so it stays fast). It captures sampling noise only, not systematic effects. |
| **confidence** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Central confidence level of the interval (default 0.68, ~1 sigma). |
| **seed** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*numpy.random.Generator*](https://numpy.org/doc/stable/reference/random/generator.html#numpy.random.Generator) *,* *optional* | Seed for the bootstrap. |
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme to compute fractions of (see [`view()`](#view)). |
| **particles** | *lanfear.ParticleSystem* *,* *optional* | If given, weight each orbit by the mass of the particle with its ID ([`particle_weights()`](#particle_weights)): the fractions become mass fractions, and the bootstrap resamples orbits, carrying their masses. |

* **Returns:**
  **fractions** – Fractions, counts and (if requested) bootstrap bounds.
* **Return type:**
  [ClassFractions](#class-classfractions)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `edges` or `quantity` are malformed, or `confidence` is not
      in (0, 1).


#### plot_class_fractions

`plot_class_fractions(edges, per_bin=True, ax=None, quantity='radius', n_bootstrap=0, confidence=0.68, seed=None, scheme='class', particles=None, **kwargs)`

Plot the relative frequency of each orbit class in bins.

One curve per class against a binned per-orbit quantity (the radius by
default). See [`fractions_by()`](#fractions_by) for the numbers.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **edges** | *array_like* | (n_bins + 1,) monotonically increasing bin edges, in the units of the binned quantity (*physical* units for the built-in ones). |
| **per_bin** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Normalisation of the frequencies. If `True` (default), each class count in a bin is divided by the number of orbits in that bin, so the curves give the class composition within each bin (summing to 1 across classes). If `False`, counts are divided by the total number of binned orbits, so the curves give each class’s share of the whole population. |
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into. A new figure and axes are created if omitted. |
| **quantity** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* *array_like* *,* *optional* | What to bin on; see [`fractions_by()`](#fractions_by). Default `"radius"`. |
| **n_bootstrap** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | If > 0, shade the bootstrap confidence band of each curve. |
| **confidence** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Confidence level of the band (default 0.68). |
| **seed** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*numpy.random.Generator*](https://numpy.org/doc/stable/reference/random/generator.html#numpy.random.Generator) *,* *optional* | Seed for the bootstrap. |
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme to plot (see [`view()`](#view); default the class labels). |
| **particles** | *lanfear.ParticleSystem* *,* *optional* | If given, plot mass fractions, weighting each orbit by the mass of the particle with its ID (see [`fractions_by()`](#fractions_by)). |
| **\*\*kwargs** |  | Passed through to `ax.plot` for every class. Pass `color=...` to override `DEFAULT_PALETTE` for all classes at once. |

* **Returns:**
  **ax** – The axes the curves were drawn on.
* **Return type:**
  matplotlib.axes.Axes
* **Raises:**
  * [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the quantity is unavailable, or `quantity`/`edges` are
        malformed.
  * [**ImportError**](https://docs.python.org/3/builtins/exceptions.html#ImportError) – If matplotlib is not installed.


#### plot_class_histograms

`plot_class_histograms(ax=None, scheme='class', particles=None, **kwargs)`

Bar chart of the number of orbits in each class.

One bar per populated class (see [`counts()`](#counts-1)).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into. A new figure and axes are created if omitted. |
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme to count (see [`view()`](#view); default the class labels). |
| **particles** | *lanfear.ParticleSystem* *,* *optional* | If given, bar heights are the total mass of each class (particles matched by ID) instead of orbit counts. |
| **\*\*kwargs** |  | Passed through to `ax.bar`. Pass `color=...` to override `DEFAULT_PALETTE`. |

* **Returns:**
  **ax** – The axes the bars were drawn on.
* **Return type:**
  matplotlib.axes.Axes


#### plot_frequency_map

`plot_frequency_map(ax=None, colourmap=None, marker_size=6.0, alpha=0.8, legend=True, by='class', resonance_lines=False, max_lines=8)`

Frequency map: scatter of the fundamental-frequency ratios by class.

Each orbit is plotted at `(|w_x| / |w_z|, |w_y| / |w_z|)` and coloured
by class. Regular families cluster and resonances trace straight lines.
Requires frequency data.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into. A new figure and axes are created if omitted. |
| **colourmap** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Name of a matplotlib colormap; each class takes the colour at its integer label, so colours are stable across plots. Defaults to `DEFAULT_PALETTE` when omitted. |
| **marker_size** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Scatter marker size (points\*\*2). |
| **alpha** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Marker opacity (helps with dense, overlapping points). |
| **legend** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Whether to draw the class legend. |
| **by** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Colour by orbit class (default), by [`BoxletType`](#class-boxlettype) with all non-boxlets in one grey group (`"boxlet"`), or by any other label scheme (`"family"`, `"shape"`, `"sense"`, …; see [`view()`](#view)). |
| **resonance_lines** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | Overlay the resonance lines `n_x X + n_y Y + n_z = 0` (with `X = \|w_x\|/\|w_z\|`, `Y = \|w_y\|/\|w_z\|`) of the most common boxlet resonance vectors. |
| **max_lines** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Maximum number of resonance lines drawn (most common first). |

* **Returns:**
  **ax** – The axes the points were drawn on.
* **Return type:**
  matplotlib.axes.Axes
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If the classification carries no frequency data, or `by` is not
      recognised.


#### compare

`compare(other, scheme='class')`

Compare per-particle classifications across two or more snapshots.

Particles are matched by ID (`ids`); only those present in
every classification are compared. `self` is the first stage and
`other` (in order) the following ones.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **other** | [*OrbitClassification*](#class-orbitclassification) *or* *iterable* *of* [*OrbitClassification*](#class-orbitclassification) | The classification(s) to compare against. A single [`OrbitClassification`](#class-orbitclassification) gives two stages; an iterable gives one stage per item, after `self`. |
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Label scheme to compare (see [`view()`](#view)), applied to every classification; default the class labels. |

* **Returns:**
  **comparison** – Per-particle labels/names at each stage for the matched
  particles, a mask of which particles changed family at any point
  in the sequence, and the family transitions between consecutive
  stages.
* **Return type:**
  [ClassificationComparison](#class-classificationcomparison)

### Notes

If the classifications’ axis signs were fixed differently
(`orientation`), prograde and retrograde do not mean the same in
all of them. A warning is logged and, if the labels depend on the
sense, every classification is first condensed to `loop_level` at
most 2 and `pattern_level=0`, keeping the box level.

* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `other` is an empty iterable, if any classification carries
      no particle IDs, if the classifications use different class
      schemes (e.g. comparing a full classification against a
      condensed one), or if their axis signs differ and the labels are
      the sense or the pattern resonances themselves (`scheme="sense"`
      or `"pattern_resonance"`), which cannot be condensed.
**Parameters:**

| Name | Type | Description |
|---|---|---|
| **other** | [*OrbitClassification*](#class-orbitclassification) *\|* [*Iterable*](https://docs.python.org/3/library/typing.html#typing.Iterable) *[*[*OrbitClassification*](#class-orbitclassification) *]* |  |
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) |  |

* **Return type:**
  [*ClassificationComparison*](#class-classificationcomparison)


### *class* ClassificationComparison

`ClassificationComparison(ids, labels, names, changed, class_names)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Per-particle comparison of two or more [`OrbitClassification`](#class-orbitclassification) stages.

Produced by [`OrbitClassification.compare()`](#compare). All per-particle arrays
are aligned and indexed identically, ordered by matched particle ID.
`labels`/`names`/`class_names` hold one entry per stage, in the
order passed to [`OrbitClassification.compare()`](#compare) (`self` first, then
each `other`). `before`/`after` refer to the first and last stage.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ids** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (M,) particle IDs present in every stage, sorted ascending. |
| **labels** | [*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *of* [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | One (M,) array of integer class labels per stage. |
| **names** | [*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *of* [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | One (M,) array of class-name strings per stage, corresponding to `labels`. |
| **changed** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (M,) boolean, `True` where a particle’s family name differs between any two consecutive stages. |
| **class_names** | [*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *of* [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) | One label-to-name mapping per stage (used to build the transition matrices). |



#### *property* n_matched *: [int](https://docs.python.org/3/builtins/functions.html#int)*

Number of particles present in every stage.

* **Returns:**
  **n_matched** – Count of matched particles.
* **Return type:**
  [int](https://docs.python.org/3/builtins/functions.html#int)


#### *property* n_stages *: [int](https://docs.python.org/3/builtins/functions.html#int)*

Number of classification stages being compared.

* **Returns:**
  **n_stages** – `2` for a plain before/after comparison, more for a comparison
  built from an iterable of classifications.
* **Return type:**
  [int](https://docs.python.org/3/builtins/functions.html#int)


#### *property* fraction_changed *: [float](https://docs.python.org/3/builtins/functions.html#float)*

Fraction of matched particles that changed family at any point.

* **Returns:**
  **fraction_changed** – `changed.sum() / n_matched` (0.0 if no particles matched).
* **Return type:**
  [float](https://docs.python.org/3/builtins/functions.html#float)


#### *property* labels_before *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Integer class labels at the first stage (see `labels`).


#### *property* labels_after *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Integer class labels at the last stage (see `labels`).


#### *property* names_before *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Class names at the first stage (see `names`).


#### *property* names_after *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Class names at the last stage (see `names`).


#### *property* class_names_before *: [Dict](https://docs.python.org/3/library/typing.html#typing.Dict)[[int](https://docs.python.org/3/builtins/functions.html#int), [str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

Label-to-name mapping at the first stage (see `class_names`).


#### *property* class_names_after *: [Dict](https://docs.python.org/3/library/typing.html#typing.Dict)[[int](https://docs.python.org/3/builtins/functions.html#int), [str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

Label-to-name mapping at the last stage (see `class_names`).


#### transition_matrix

`transition_matrix(stage=0, particles=None)`

Count matrix of family transitions between two consecutive stages.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **stage** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Index of the earlier stage in the pair to compare (`0` is `self` vs the first `other` passed to [`OrbitClassification.compare()`](#compare)). Defaults to `0`, the only valid value for a plain two-stage (before/after) comparison. |
| **particles** | *lanfear.ParticleSystem* *,* *optional* | If given, sum the masses of the matched particles (by ID, see [`particle_weights()`](#particle_weights)) instead of counting them. |

* **Returns:**
  * **row_names** (*list of str*) – Class names of stage `stage`, one per matrix row.
  * **col_names** (*list of str*) – Class names of stage `stage + 1`, one per matrix column.
  * **matrix** (*numpy.ndarray*) – `(len(row_names), len(col_names))` integer counts (float masses
    when `particles` is given), where `matrix[i, j]` is the number
    of particles classified as `row_names[i]` at stage `stage` and
    `col_names[j]` at stage `stage + 1`.
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `stage` does not index a valid consecutive stage pair.


#### plot_sankey

`plot_sankey(ax=None, colourmap=None, node_width=0.03, alpha=0.6, stage_labels=None, particles=None)`

Draw a Sankey diagram of the family flow across two or more stages.

One node column per stage, with ribbons between consecutive columns
whose width is the number of particles moving from one family to
another. Node heights are the family totals of each stage.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ax** | *matplotlib.axes.Axes* *,* *optional* | Axes to draw into. A new figure and axes are created if omitted. |
| **colourmap** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Name of a matplotlib colormap used to colour the families; each ribbon takes the colour of its source family. Defaults to `DEFAULT_PALETTE` when omitted. |
| **node_width** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Width of the node bars as a fraction of the horizontal span. |
| **alpha** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Opacity of the flow ribbons. |
| **stage_labels** | *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | One label per stage, drawn above its node column. Defaults to `["this", "other"]` for a two-stage comparison, or `["stage 0", "stage 1", ...]` for more stages. |
| **particles** | *lanfear.ParticleSystem* *,* *optional* | If given, ribbon widths and node totals are particle masses (matched by ID) rather than particle counts. |

* **Returns:**
  **ax** – The axes the diagram was drawn on.
* **Return type:**
  matplotlib.axes.Axes
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `stage_labels` is given and does not have one entry per
      stage.


### classify_orbits

`classify_orbits(results, circ_thresh=0.9, hole_thresh=0.03, freq_tol=0.01, amp_frac=0.05, resonance_max_order=5, resonance_tol=0.001, shared_line_tol=0.1, inner_outer_ratio=None, irregular_amp_frac=0.1, irregular_tol=0.02, irregular_max_order=6, diffusion_threshold=0.1, diffusion_drop=0.5, drop_binary_interacting=False, drop_runaways=True, pattern_lock_tol=0.001, libration_hole=0.1, winding_thresh=0.9, pattern_tol=1.0, pattern_cycles=3.0, resolution_cycles=3.0, corotation_band=(0.5, inf), family_table=(FamilyRule(name='unclassified', shape=(<OrbitShape.UNCLASSIFIED: 0>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='irregular', shape=None, boxlet=None, sense=None, resonance=None, regularity=(<Regularity.IRREGULAR: 2>, <Regularity.DIFFUSING: 3>)), FamilyRule(name='pattern_locked', shape=None, boxlet=None, sense=(<OrbitSense.LOCKED: 3>, ), resonance=None, regularity=None), FamilyRule(name='corotation_trapped', shape=None, boxlet=None, sense=(<OrbitSense.LIBRATING: 4>, ), resonance=(<PatternResonance.COROTATION: 2>, ), regularity=None), FamilyRule(name='x1', shape=None, boxlet=None, sense=None, resonance=(<PatternResonance.X1: 3>, ), regularity=None), FamilyRule(name='x2', shape=None, boxlet=None, sense=None, resonance=(<PatternResonance.X2: 4>, ), regularity=None), FamilyRule(name='x4', shape=None, boxlet=None, sense=None, resonance=(<PatternResonance.X4: 5>, ), regularity=None), FamilyRule(name='olr', shape=None, boxlet=None, sense=None, resonance=(<PatternResonance.OLR: 6>, ), regularity=None), FamilyRule(name='ultraharmonic', shape=None, boxlet=None, sense=None, resonance=(<PatternResonance.ULTRAHARMONIC: 7>, ), regularity=None), FamilyRule(name='banana', shape=None, boxlet=(<BoxletType.BANANA: 1>, ), sense=None, resonance=None, regularity=None), FamilyRule(name='fish', shape=None, boxlet=(<BoxletType.FISH: 2>, ), sense=None, resonance=None, regularity=None), FamilyRule(name='pretzel', shape=None, boxlet=(<BoxletType.PRETZEL: 3>, ), sense=None, resonance=None, regularity=None), FamilyRule(name='planar_boxlet', shape=None, boxlet=(<BoxletType.PLANAR: 4>, ), sense=None, resonance=None, regularity=None), FamilyRule(name='spatial_boxlet', shape=None, boxlet=(<BoxletType.SPATIAL: 5>, ), sense=None, resonance=None, regularity=None), FamilyRule(name='librating', shape=None, boxlet=None, sense=(<OrbitSense.LIBRATING: 4>, ), resonance=None, regularity=None), FamilyRule(name='pibox', shape=(<OrbitShape.BOX: 1>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='prograde_short_axis_tube', shape=(<OrbitShape.SHORT_AXIS_TUBE: 2>, ), boxlet=None, sense=(<OrbitSense.PROGRADE: 1>, ), resonance=None, regularity=None), FamilyRule(name='retrograde_short_axis_tube', shape=(<OrbitShape.SHORT_AXIS_TUBE: 2>, ), boxlet=None, sense=(<OrbitSense.RETROGRADE: 2>, ), resonance=None, regularity=None), FamilyRule(name='prograde_inner_long_axis_tube', shape=(<OrbitShape.INNER_LONG_AXIS_TUBE: 3>, ), boxlet=None, sense=(<OrbitSense.PROGRADE: 1>, ), resonance=None, regularity=None), FamilyRule(name='retrograde_inner_long_axis_tube', shape=(<OrbitShape.INNER_LONG_AXIS_TUBE: 3>, ), boxlet=None, sense=(<OrbitSense.RETROGRADE: 2>, ), resonance=None, regularity=None), FamilyRule(name='prograde_outer_long_axis_tube', shape=(<OrbitShape.OUTER_LONG_AXIS_TUBE: 4>, ), boxlet=None, sense=(<OrbitSense.PROGRADE: 1>, ), resonance=None, regularity=None), FamilyRule(name='retrograde_outer_long_axis_tube', shape=(<OrbitShape.OUTER_LONG_AXIS_TUBE: 4>, ), boxlet=None, sense=(<OrbitSense.RETROGRADE: 2>, ), resonance=None, regularity=None), FamilyRule(name='prograde_intermediate_axis_tube', shape=(<OrbitShape.INTERMEDIATE_AXIS_TUBE: 5>, ), boxlet=None, sense=(<OrbitSense.PROGRADE: 1>, ), resonance=None, regularity=None), FamilyRule(name='retrograde_intermediate_axis_tube', shape=(<OrbitShape.INTERMEDIATE_AXIS_TUBE: 5>, ), boxlet=None, sense=(<OrbitSense.RETROGRADE: 2>, ), resonance=None, regularity=None), FamilyRule(name='prograde_rosette', shape=(<OrbitShape.ROSETTE: 6>, ), boxlet=None, sense=(<OrbitSense.PROGRADE: 1>, ), resonance=None, regularity=None), FamilyRule(name='retrograde_rosette', shape=(<OrbitShape.ROSETTE: 6>, ), boxlet=None, sense=(<OrbitSense.RETROGRADE: 2>, ), resonance=None, regularity=None), FamilyRule(name='no_sense_short_axis_tube', shape=(<OrbitShape.SHORT_AXIS_TUBE: 2>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='no_sense_inner_long_axis_tube', shape=(<OrbitShape.INNER_LONG_AXIS_TUBE: 3>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='no_sense_outer_long_axis_tube', shape=(<OrbitShape.OUTER_LONG_AXIS_TUBE: 4>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='no_sense_intermediate_axis_tube', shape=(<OrbitShape.INTERMEDIATE_AXIS_TUBE: 5>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='no_sense_rosette', shape=(<OrbitShape.ROSETTE: 6>, ), boxlet=None, sense=None, resonance=None, regularity=None)), references=None, coherence_min=0.2, perpendicular=0.5)`

Classify the orbits in an `OrbitResults`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **results** | *lanfear.OrbitResults* | Orbits to classify, with frequency data (`fundamentals` and ideally `lines`) from `analyse_family()`. |
| **circ_thresh** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | `circ_a` above this counts as circulation about axis `a` (default 0.9). |
| **hole_thresh** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | For a rotating figure, the minimum hole about the pattern-speed axis (`OrbitResults.hole_fraction()`, closest approach to the axis over the mean radius) for circulation about it to count (default 0.03). This keeps out precessing boxes, which pass close to the centre. Not applied in a static potential. |
| **freq_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | A loop whose (amplitude-active) axis fundamentals are mutually equal to within this fraction is a rosette (1:1:1); a tube is 1:1:pi (two axes share a frequency, the circulation axis differs). |
| **amp_frac** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | An axis whose leading spectral amplitude exceeds this fraction of the largest is “active” (used to ignore silent axes in the 1:1:1 test). |
| **resonance_max_order** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Maximum L1 order searched for a boxlet resonance (default 5). The pretzel (order 7) is searched for as well. |
| **resonance_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Tolerance `\|n.w\| / max\|w\|` for accepting a boxlet resonance (default `1e-3`; larger values admit many chance resonances). |
| **shared_line_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | For a rotating figure, an orbit whose two fundamentals in the plane of rotation differ by less than this many frequency resolutions (`OrbitResults.frequency_resolution`) is never a boxlet (default 0.1), since that equality comes from the precession of the box. 0 disables the check; ignored in a static potential. |
| **inner_outer_ratio** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *None* *,* *optional* | Long-axis tubes with `\|w_x\| / sqrt(\|w_y\| \|w_z\|)` below this are *inner*, the others *outer*. None (default) places the cut from the population ([`adaptive_inner_outer_cut()`](#adaptive_inner_outer_cut)), falling back to `DEFAULT_INNER_OUTER_RATIO` with a warning. The cut used is recorded in `OrbitClassification.inner_outer_ratio`. Pass a number to classify several snapshots with the same cut. |
| **irregular_amp_frac** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Amplitude threshold (as a fraction of an orbit’s strongest line) above which a spectral line is tested for the irregular criterion. Requires frequency data. |
| **irregular_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Relative tolerance `\|w - n.w_fund\| / max\|w_fund\|` for deciding whether a line is an integer combination of the three fundamentals. |
| **irregular_max_order** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Maximum L1 order of the integer combinations tested for the irregular criterion. |
| **diffusion_threshold** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *None* *,* *optional* | An orbit whose Laskar frequency-diffusion rate (`OrbitResults.diffusion_rate()`) exceeds this value is labelled irregular. The default `0.1` rarely flags regular orbits but misses many chaotic ones, so the irregular fraction is a lower bound. Inspect `np.log10(results.diffusion_rate())` to choose a value. `None` disables the cut. |
| **diffusion_drop** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | For orbits that were re-integrated for longer (`max_extensions` in [`lanfear.orbits.analyse_family()`](orbits.md#analyse_family)), a regular orbit’s drift should fall as the window grows. Such an orbit is irregular only if its rate is above the threshold *and* at least `diffusion_drop` times its rate before the last extension. |
| **drop_binary_interacting** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If True, leave out orbits flagged by `OrbitResults.binary_interacting` (default False). |
| **drop_runaways** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If True (default), leave out orbits flagged by `OrbitResults.runaway`; match the result to other per-orbit data by `OrbitClassification.ids`. If False, runaways are classified with a warning. |
| **pattern_lock_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *None* *,* *optional* | For a rotating figure, orbits flagged by `OrbitResults.pattern_locked()` with this tolerance are never rosettes (their shared x/y frequency is the frame rotation). `None` disables the check. Ignored for a static potential. |
| **libration_hole** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | For a rotating figure, a non-loop whose hole about the pattern-speed axis (`OrbitResults.hole_fraction()`) exceeds this and whose azimuth about that axis spans less than `2 pi` (`phi_*_range`) is `LIBRATING` (default 0.1). |
| **winding_thresh** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | For a rotating figure, a box (non-loop) whose winding circulation about the pattern-speed axis (`OrbitResults.winding_circulation()`) exceeds this is tested for pattern resonances (default 0.9). This catches bar orbits such as x1, which are box-shaped. |
| **pattern_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Tolerance of the pattern resonances, in frequency resolutions `2 pi / t_total`: corotation if `\|Omega_phi,body\|` is below it, a `l:1` resonance if `\|Omega_R - l \|Omega_phi,body\|\|` is (default 1). |
| **pattern_cycles** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Minimum cycles of `Omega_R` and `Omega_phi,body` in the window for the 2:1 and 4:1 tests (default 3); fewer give `UNRESOLVED`. |
| **resolution_cycles** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Minimum cycles in the window of every frequency an orbit’s labels depend on; orbits with fewer are flagged `OrbitClassification.unresolved` (default 3). |
| **corotation_band** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | `(low, high)` range of each orbit’s `epsilon = \|Omega_p\| / \|Omega_phi\|` flagged by [`OrbitClassification.near_corotation`](#property-near_corotation--ndarray) (default `DEFAULT_COROTATION_BAND`, at or beyond corotation). Ignored for a static figure. |
| **family_table** | *sequence* *of* [*FamilyRule*](#class-familyrule) *,* *optional* | Ordered rules naming each orbit’s family from its labels (default `FAMILY_TABLE`; see [`assign_families()`](#assign_families)). |
| **references** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *lanfear.SpinReference* *,* *lanfear.ProfileReference* *or* *sequence* *of* *them* *,* *optional* | Rotation-sense references to label every orbit against (see `OrbitResults.rotation_sense()`): names of references stored on `results`, reference objects in its frame, or `"all"` for every stored one. Each becomes a scheme `"rotation_sense:<name>"` and adds `"reference_cosine:<name>"` and `"circulation_coherence"` to `OrbitClassification.quantities`. None (default) adds nothing and leaves every other label unchanged. |
| **coherence_min** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Coherence below which an orbit has no net circulation (default `DEFAULT_COHERENCE_MIN`). |
| **perpendicular** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *None* *,* *optional* | `\|cos theta\|` below which an orbit is perpendicular to a reference (default `DEFAULT_PERPENDICULAR`); None disables the class. |

* **Returns:**
  **classification** – Per-orbit family labels and the diagnostic quantities used to derive
  them (circulation, tube axis, planarity, resonance vector and order),
  the geometric shape, the sense and the boxlet subdivision.
* **Return type:**
  [OrbitClassification](#class-orbitclassification)

### Notes

An orbit whose spectrum needs more than three base frequencies is
`OrbitClass.IRREGULAR` (Frigo et al. 2021), whatever its shape.

An orbit circulating about y is only an
`OrbitClass.INTERMEDIATE_AXIS_TUBE` if its x and z fundamentals are
locked 1:1. Otherwise it is a `OrbitClass.BOXLET` if it is resonant,
and a `OrbitClass.PIBOX` if not.

## Pattern-speed sensitivity

Sensitivity of the orbit classification to the pattern speed.

A rotating figure’s pattern speed is estimated from a single snapshot with an
uncertainty (`lanfear.ParticleSystem.estimate_pattern_speed()`), and the
classification of a rotating figure depends on it. [`pattern_speed_sensitivity()`](#pattern_speed_sensitivity)
re-integrates a subsample of orbits at `Omega_p - n sigma`, `Omega_p` and
`Omega_p + n sigma` (about the rotation axis) and reports which orbits change
label. If no rotation was detected, the test uses `+-n sigma` about the short
axis, to see whether an undetected rotation would matter.

The test runs on a subsample, and under MPI like `lanfear.analyse_family()`.


### *class* PatternSpeedSensitivity

`PatternSpeedSensitivity(ids, pattern_speeds, axis, delta, classifications, flips, runaway_changed)`

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

Result of [`pattern_speed_sensitivity()`](#pattern_speed_sensitivity).

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **ids** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) particle IDs of the tested orbits. |
| **pattern_speeds** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (3, 3) pattern-speed vectors of the three runs (physical units): `Omega - delta`, `Omega`, `Omega + delta`. |
| **axis** | [*int*](https://docs.python.org/3/builtins/functions.html#int) | Axis the pattern speed was varied about (0=x, 1=y, 2=z). |
| **delta** | [*float*](https://docs.python.org/3/builtins/functions.html#float) | Size of the variation, `n_sigma` times the uncertainty about `axis` (physical units). |
| **classifications** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *of* [*OrbitClassification*](#class-orbitclassification) | The three classifications, in the order of `pattern_speeds`, aligned on `ids`. |
| **flips** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) | Label name (`"labels"`, `"shape"`, `"sense"`, `"pattern_resonance"`, `"regularity"`) -> (N,) bool, True where either varied run disagrees with the nominal one. |
| **runaway_changed** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | (N,) True where the orbit runs away in some but not all runs. |



#### *property* flipped *: [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)*

Orbits whose family label or runaway status changes.

* **Returns:**
  **mask** – (N,) True where the family label (`OrbitClassification.labels`)
  differs between runs, or the orbit runs away in only some of them.
* **Return type:**
  [numpy.ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray)


#### *property* flip_fractions *: [Dict](https://docs.python.org/3/library/typing.html#typing.Dict)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), [float](https://docs.python.org/3/builtins/functions.html#float)]*

Fraction of the tested orbits that flip, per label kind.

* **Returns:**
  **fractions** – Label name -> fraction of orbits flipping, plus `"runaway"` and
  `"any"` ([`flipped`](#property-flipped--ndarray)).
* **Return type:**
  [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)


### pattern_speed_sensitivity

`pattern_speed_sensitivity(potential, particles, family='STAR', n_sigma=1.0, subsample=1000, seed=0, n_periods=50, n_samples=2048, comm='auto', root=0, classify_kwargs=None, **analyse_kwargs)`

How many orbit labels change when the pattern speed changes by `n_sigma`.

Integrates a random subsample of the family three times, at
`Omega - delta`, `Omega` and `Omega + delta`, with `delta = n_sigma`
times the pattern-speed uncertainty about the rotation axis (the axis of
the largest component; z if the pattern speed is zero, i.e. the rotation
was below the estimator’s significance cut), and classifies each run.
The potential’s pattern speed is restored afterwards.

Collective under MPI: every rank must call it; `potential` and
`particles` need only be valid on `root`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **potential** | [*SCFPotential*](potentials.md#class-scfpotential) *,* [*MiyamotoNagaiBasisPotential*](potentials.md#class-miyamotonagaibasispotential) *or* [*MultiComponentPotential*](potentials.md#class-multicomponentpotential) | The potential, with `pattern_speed` and `pattern_speed_sigma` (set when the pattern speed was estimated by `lanfear.ParticleSystem.prepare()`). |
| **particles** | *lanfear.ParticleSystem* | The prepared particle system. |
| **family** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* *sequence* *of* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | Species to sample (see `lanfear.analyse_family()`). |
| **n_sigma** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Size of the variation in units of the uncertainty (default 1). |
| **subsample** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* *None* *,* *optional* | Number of orbits to test (default 1000); None tests the whole family. |
| **seed** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Seed of the subsample draw. |
| **n_periods** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Integration settings (see `lanfear.analyse_family()`). |
| **n_samples** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Integration settings (see `lanfear.analyse_family()`). |
| **comm** | *None* *,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *or* *mpi4py.MPI.Comm* *,* *optional* | Communicator selector (see `lanfear.analyse_family()`). |
| **root** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Rank holding the inputs and receiving the result. |
| **classify_kwargs** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *,* *optional* | Passed to `lanfear.OrbitResults.classify()` for every run (`drop_runaways` is always False, so the runs stay aligned; runaway changes are reported separately). |
| **\*\*analyse_kwargs** |  | Passed to `lanfear.analyse_family()`. |

* **Returns:**
  **sensitivity** – The result on `root`; None on other ranks.
* **Return type:**
  [PatternSpeedSensitivity](#class-patternspeedsensitivity) or None
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – On every rank, if the potential has no usable pattern-speed
      uncertainty.
