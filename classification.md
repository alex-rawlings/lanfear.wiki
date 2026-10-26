# Classification

`res.classify()` ([`lanfear.classify.classify_orbits()`](#classify_orbits)) gives every orbit
several independent labels, each answering one question, and combines them into
one named *family*. This page summarises the scheme. [Usage](usage.md) shows the
calls, [Choosing parameters and checking convergence](tuning.md) how the thresholds were calibrated, and the API reference
below gives every rule in full.

## The labels

| Attribute                                    | Values                                                                                                                                | What it answers                                                                                                                                                                                      |
|----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `cls.shape` (`OrbitShape`)                   | `box`, `short_axis_tube`, `inner_long_axis_tube`,<br/>`outer_long_axis_tube`, `intermediate_axis_tube`, `rosette`,<br/>`unclassified` | What the orbit looks like over the window: which axis it circulates<br/>about, if any. Assigned before the irregular override, so a chaotic<br/>orbit keeps a shape.                                 |
| `cls.boxlet_type` (`BoxletType`)             | `banana` (1:2), `fish` (2:3), `pretzel` (3:4), `planar`,<br/>`spatial`, `none`                                                        | Whether a box is resonant, and which resonance.                                                                                                                                                      |
| `cls.sense` (`OrbitSense`)                   | `prograde`, `retrograde`, `locked`, `librating`, `none`                                                                               | Which way a loop goes round its axis (see [Axes and sense]()); in a<br/>rotating figure, whether an orbit is fixed in the inertial frame or<br/>librates without going round the pattern-speed axis. |
| `cls.pattern_resonance` (`PatternResonance`) | `corotation`, `x1`, `x2`, `x4`, `olr`, `ultraharmonic`,<br/>`unresolved`, `none`                                                      | Rotating figures only: a resonance between the radial and body-frame<br/>azimuthal frequencies of an orbit going round the pattern-speed axis.                                                       |
| `cls.regularity` (`Regularity`)              | `regular`, `irregular` (more than three base frequencies),<br/>`diffusing` (frequency drift above `diffusion_threshold`)              | Whether the orbit is a likely chaotic one.                                                                                                                                                           |

`cls.labels` (`OrbitClass`) is the original single label (pi-box, boxlet,
the tubes, rosette, irregular), derived from the shape, boxlet type and
regularity. For coarser or finer groupings of the families, see [Condensing
families](). Every method that takes a `scheme` argument works on any label:
`"class"` (default), `"family"`, `"shape"`, `"sense"`,
`"pattern_resonance"`, `"regularity"` or `"boxlet"`.

## Families

`cls.family_name_array` combines the labels with an ordered rule table,
`lanfear.classify.FAMILY_TABLE`. The first rule that matches an orbit
names its family, and an orbit no rule matches is `"other"`:

| Family                                                             | Rule                                                                                        |
|--------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| `unclassified`                                                     | The integration failed.                                                                     |
| `irregular`                                                        | Regularity `irregular` or `diffusing`, whatever the shape.                                  |
| `pattern_locked`                                                   | Sense `locked`: barely moves in the inertial frame.                                         |
| `corotation_trapped`                                               | Librating at corotation, i.e. around the Lagrange points L4/L5.                             |
| `x1`, `x2`, `x4`, `olr`, `ultraharmonic`                           | The pattern resonance of that name.                                                         |
| `banana`, `fish`, `pretzel`, `planar_boxlet`,<br/>`spatial_boxlet` | A resonant box of that type.                                                                |
| `librating`                                                        | Avoids the pattern-speed axis without going round it.                                       |
| `pibox`                                                            | Any other box.                                                                              |
| `prograde_<shape>`, `retrograde_<shape>`                           | A tube or rosette with that sense, e.g.<br/>`prograde_short_axis_tube`.                     |
| `no_sense_<shape>`                                                 | A tube or rosette without a sense (its azimuthal frequency is zero or<br/>undefined; rare). |

Families that only exist in rotating figures come before the boxes and tubes,
so an x1 orbit is `x1` whatever its shape. A custom table adds a family
without new classification logic: prepend a `lanfear.FamilyRule` to
`lf.FAMILY_TABLE` and pass it as `res.classify(family_table=...)` (example
in [Usage](usage.md)).

## Condensing families

`cls.condense()` groups the families into coarser ones. Each family sits in
a hierarchy (`lanfear.classify.FAMILY_HIERARCHY`), and the tube, box and
pattern groups can each be opened up to their own level:
`cls.condense(tube_level=..., box_level=..., pattern_level=...)`, with 0 the
coarsest (the default) and `"full"` the families themselves.

```text
level:        0           1                        2                       3
tube_level    tube ------ short_axis_tube -------- short_axis_tube ------- prograde_short_axis_tube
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
`box`, `tube` and `pattern` exist only as condensed labels. A tube’s
level 2 differs from level 1 only for the long-axis tubes. The *pattern*
group holds the families that exist only in a rotating figure, defined by the
figure’s rotation rather than their shape (an x1 orbit is box-shaped, an x4 one
a loop), so it is kept apart from the boxes and tubes. A family that the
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

Orbit classification from integrated + frequency-analysed orbits.

Following the standard picture (e.g. Carpintero & Aguilar 1998; Frigo et al.
2021), orbits are assigned to families from three cheap, already-reduced
per-orbit quantities:

* **Angular-momentum circulation.** A tube (loop) orbit circulates about one
  principal axis, so the corresponding component of angular momentum keeps its
  sign: `circ_a = |<L_a>| / <|L_a|>` is near 1. A box circulates about none
  (all `circ_a` small). The circulating axis names the tube: z -> short-axis
  tube, x -> long-axis tube, y -> (unstable) intermediate-axis tube. Long-axis
  tubes are *inner* or *outer* by the ratio of their long-axis to circulation
  frequency, `|w_x| / sqrt(|w_y| |w_z|)` (below `inner_outer_ratio`: inner),
  calibrated on the exact families of a triaxial perfect ellipsoid. Because
  y-circulation is generically unstable, a candidate y-tube is corroborated
  against an x:z frequency lock (Frigo/Carpintero & Aguilar’s own definition
  of a y-tube) and, failing that, the boxlet resonance test below: either a
  resonant box or an outright unconfirmed orbit can mimic persistent circ_y
  over a finite window without being a real tube.
* **Shape tensor.** Its smallest-to-largest eigenvalue ratio (`planarity`)
  vanishes for a planar orbit in any orientation; it is reported as a
  diagnostic, while rosettes are identified from the 1:1:1 frequency test.
* **Fundamental frequencies.** A low-order commensurability
  `n_x w_x + n_y w_y + n_z w_z ~ 0` among the axis fundamentals marks a
  resonant box (boxlet). Requires frequency data (`analyse_family()`).
  Boxlets are subdivided ([`BoxletType`](#class-boxlettype)): a two-axis resonance is
  named by its in-plane frequency ratio (banana 1:2, fish 2:3, pretzel 3:4;
  Miralda-Escudé & Schwarzschild 1989), with its plane and the axis it is
  elongated along; a three-axis resonance is *spatial*; and an orbit with two
  independent resonances is *closed* (a periodic orbit) rather than thin.
  The default tolerance `1e-3` was chosen with a null test (frequency
  triples with the axes shuffled independently between box orbits): at
  `1e-2` about 30% of such random triples have an order <= 5
  “resonance”, against ~3% at `1e-3`, where 70–95% of the boxlets found in
  test models are genuine. Orders 6 and 7 are dominated by chance hits, so the
  search stops at order 5, except for the named pretzel (order 7), which is
  searched for explicitly.
* **Frequency diffusion.** An orbit whose leading frequencies drift by more
  than `diffusion_threshold` (Laskar) between the two halves of the
  integration is labelled irregular (chaotic). If it was re-integrated for
  longer, its drift must also fail to fall with the longer window.
* **Number of base frequencies.** An orbit whose spectrum needs more than three
  independent base frequencies is *irregular* (Frigo et al. 2021) – it is not
  confined to a regular 3-torus and is a likely-chaotic candidate. This label
  overrides the regular-family assignment and requires frequency data.

The classification runs on the compact arrays in an `OrbitResults`, so it
is trivially fast even for millions of orbits.

For a rotating figure (a non-zero `OrbitResults.pattern_speed`), every
one of these quantities – angular momentum, shape tensor, frequencies – is
measured in the co-rotating frame of the figure, where the potential is static
and each regular orbit is a steady torus (see [`lanfear.orbits`](orbits.md#module-lanfear.orbits)). The
tests above are therefore applied unchanged, with resonances meaning
resonances with the pattern. Three things matter from a static potential:

* **Precessing boxes.** In a tumbling figure a box precesses steadily about
  the rotation axis, so it winds about that axis and its angular momentum
  there keeps one sign most of the time. It still passes close to the centre,
  so a loop about the pattern-speed axis also needs a hole about it
  (`hole_thresh`, `OrbitResults.hole_fraction()`); the tumbling perfect
  ellipsoids of [Choosing parameters and checking convergence](tuning.md) show both the hole and the high `circ_thresh`
  are needed.
* **Rosettes** are tested on frame-corrected frequencies: for a loop about the
  pattern-speed axis the two in-plane fundamentals are replaced by its
  inertial azimuthal frequency (`OrbitResults.azimuthal_frequency()`).
* **Pattern-locked orbits** (`OrbitResults.pattern_locked()`) barely move
  in the inertial frame, so in the co-rotating frame their x and y share the
  frequency `|Omega_p|`. That lock is the frame rotation, so such an orbit is
  never labelled a rosette.

The thresholds were calibrated against the exact families of equilibrium
perfect ellipsoids, both static and tumbling about the short axis with
corotation at 16, 8 and 4 half-mass radii (see [Choosing parameters and checking convergence](tuning.md)). In the slowly
tumbling ones (16 and 8 half-mass radii) the families are as reliable as in a
static figure (92–94% right; 96% of the regular orbits); with corotation at 4
half-mass radii, or for orbits flagged
[`near_corotation`](#property-near_corotation--ndarray), treat them with care. Fast,
bar-like figures have been checked only against pinned orbits, not an exact
reference.

Every loop also gets a *sense* ([`OrbitSense`](#class-orbitsense)): prograde or
retrograde about its circulation axis, from the sign of its azimuthal
frequency (`OrbitResults.azimuthal_frequency()`), taken in the inertial
frame about the pattern-speed axis. What “prograde” refers to is set by the
axis signs, which `lanfear.ParticleSystem.orient_axes()` fixes so that +z
points along the pattern speed (or, for a static figure, along the net spin)
and +x along the net `L_x` (see `OrbitResults.orientation`). In a
rotating figure, pattern-locked orbits are `LOCKED`, and non-loops that keep
clear of the pattern-speed axis without going round it are `LIBRATING`
(e.g. orbits trapped around the Lagrange points L4/L5 – or a resonant box
that avoids the centre: librating alone is not corotation trapping).

In a rotating figure, orbits that go round the pattern-speed axis (loops about
it, and librating orbits) also get a *pattern resonance*
([`PatternResonance`](#class-patternresonance)), from the condition
`l Omega_R + m Omega_phi,body = 0` between the radial frequency and the
body-frame azimuthal frequency `Omega_phi,body = Omega_phi - Omega_p`,
accepted within `pattern_tol` frequency resolutions:

* corotation (`Omega_phi,body = 0`), provided the pattern speed itself
  completes `pattern_cycles` cycles in the window (otherwise corotation
  cannot be told from no rotation, and the orbit is `UNRESOLVED`); a
  librating orbit at corotation is trapped around L4/L5
  ([`OrbitClassification.corotation_trapped`](#property-corotation_trapped--ndarray));
* 2:1 (`Omega_R = 2 |Omega_phi,body|`): the families of closed loops of a
  bar-like (m = 2) figure, whose radius oscillates twice per turn in the
  co-rotating frame. Prograde in the body frame, they are `X1` (elongated
  along the long axis, the bar-supporting family) or `X2` (across it);
  retrograde, they are `X4` if also retrograde in the inertial frame and at
  the outer Lindblad resonance (`OLR`) otherwise;
* 4:1 ultraharmonic (`Omega_R = 4 |Omega_phi,body|`).

Orbits whose radial or azimuthal frequency completes fewer than
`pattern_cycles` cycles in the window are `UNRESOLVED` rather than guessed.
On rotating test models the ratio `Omega_R / |Omega_phi,body|` has a sharp
spike at exactly 2 (the trapped orbits) above a broad continuum, nearly all of
it within half a frequency resolution.

Separately from the family label, every orbit gets a *regularity*
([`Regularity`](#class-regularity): regular, irregular by its spectrum, or diffusing) and
two reliability flags: `OrbitClassification.unresolved` (a frequency one
of its labels depends on completes too few cycles in the window) and, in a
rotating figure, [`OrbitClassification.near_corotation`](#property-near_corotation--ndarray) (its own pattern
speed ratio `epsilon = |Omega_p| / |Omega_phi|` lies in
`corotation_band`, by default at or beyond corotation, `epsilon >= 0.5`,
where the classification is least reliable).

The separate labels are combined into one named *family* per orbit by an
ordered rule table (`FAMILY_TABLE`, first match wins, `"other"` if no
rule matches; `OrbitClassification.family`): e.g. `"x1"`,
`"banana"`, `"prograde_short_axis_tube"` or `"corotation_trapped"`.
Adding a family is a new [`FamilyRule`](#class-familyrule), not new classification logic.
[`OrbitClassification.condense()`](#condense) groups the families into coarser ones
(`FAMILY_HIERARCHY`): box, tube, pattern (rotating-figure families),
irregular, with the tube, box and pattern groups each opened up to a chosen
level, e.g. tubes by axis, or boxes split into pi-boxes and boxlet types.
The original family label (`OrbitClassification.labels`,
[`OrbitClass`](#class-orbitclass)) is derived from the shape, boxlet type and regularity, so
existing code keeps working; most methods take a `scheme` argument to work on
any of the labels instead (see [`OrbitClassification.view()`](#view)).

Every aggregate over orbits (counts, binned fractions, histograms, Sankey
transitions) can be **mass-weighted**: pass the
`ParticleSystem` the orbits were drawn from as `particles`,
and each orbit counts with the mass of the particle with its ID
([`particle_weights()`](#particle_weights)) instead of once. Masses are not stored with the
orbits, so the same classification can be weighted by any particle set that
contains its IDs.

Besides the family label, every orbit gets a purely geometric *shape*
([`OrbitShape`](#class-orbitshape): box, one of the tubes, or rosette), assigned before the
irregular override and without the boxlet split, so a chaotic orbit keeps the
shape it has over the integration window.

Orbits that leave the system within the integration
(`OrbitResults.runaway`, typically stars beyond corotation of a rotating
figure) would get meaningless labels, so [`classify_orbits()`](#classify_orbits) leaves them out
by default; the classification then covers fewer orbits than the results, and
is matched to them by particle ID. `drop_runaways=False` keeps them (with a
warning).

Orbits whose pericentre reaches a central SMBH binary
(`OrbitResults.binary_interacting`) are classified like any other by
default; pass `drop_binary_interacting=True` to [`classify_orbits()`](#classify_orbits) to
leave them out, since no static potential represents their scattering by the
binary.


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

Inner and outer long-axis tubes differ in `|w_x| / sqrt(|w_y| |w_z|)`:
outer tubes sit at ~0.94–0.95 for every figure shape, inner tubes lower,
by an amount that depends on the shape (~0.67 for a prolate to ~0.82 for a
near-oblate perfect ellipsoid). The cut is placed by Otsu’s method (the
split maximising the between-group variance) on the ratios of the
population’s long-axis tubes; on four perfect ellipsoids it lands within
~0.01 of the best possible cut in balanced accuracy. It is rejected when
the population does not look like a mix of the two families (see the
`_ADAPTIVE_*` acceptance constants).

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
| **\*\*kwargs** |  | Passed through to `ax.plot` for every class. Colours and line styles default to `DEFAULT_PALETTE` and `DEFAULT_LINESTYLE` (sense of the level-3 tube families); `color=...` or `ls=...` set one for every class. |

* **Returns:**
  **ax** – The axes the curves were drawn on.
* **Return type:**
  matplotlib.axes.Axes


### *class* OrbitClassification

`OrbitClassification(labels, circulation, tube_axis, planarity, resonance, resonance_order, class_names=<factory>, radius=None, radius_orbit_averaged=None, ids=None, fundamentals=None, quantities=None, shape=None, boxlet_type=None, boxlet_plane=None, boxlet_elongation=None, boxlet_closed=None, second_resonance=None, sense=None, orientation=None, pattern_resonance=None, pattern_frequency_ratio=None, regularity=None, unresolved=None, pattern_speed_ratio=None, corotation_band=(0.5, inf), inner_outer_ratio=None, inner_outer_adaptive=False, family=None, family_names=None, condensed_levels=None)`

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
| **radius** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) characteristic radius of each orbit, in *physical* length units. This is the instantaneous snapshot radius (the orbit’s radius at integration start, measured from the galaxy centre) and is the default binning radius for [`plot_class_fractions()`](#plot_class_fractions). Recorded by [`classify_orbits()`](#classify_orbits); `None` when no radius is available. |
| **radius_orbit_averaged** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) time-averaged radius `r_mean` of each orbit, in *physical* length units. Pass `quantity="radius_orbit_averaged"` to [`plot_class_fractions()`](#plot_class_fractions) to bin on the orbit-averaged radius instead of the snapshot radius. Recorded by [`classify_orbits()`](#classify_orbits); `None` when not available. |
| **ids** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) particle ID of each orbit, recorded by [`classify_orbits()`](#classify_orbits) and used by [`compare()`](#compare) to match particles between two classifications. `None` when not available. |
| **fundamentals** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N, 3) signed fundamental frequency per axis, recorded by [`classify_orbits()`](#classify_orbits) when frequency data is available and used by [`plot_frequency_map()`](#plot_frequency_map). `None` when not available. |
| **quantities** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *,* *optional* | Extra per-orbit quantities to bin on in [`fractions_by()`](#fractions_by), mapping a name to an (N,) array in *physical* units. [`classify_orbits()`](#classify_orbits) records `"energy"` (initial specific energy; the Jacobi integral for a rotating figure) and `"angular_momentum"` (`sqrt(sum_a <\|L_a\|>**2)`, the norm of the time-averaged absolute components – a lower bound on the mean `\|L\|` that, unlike `\|<L>\|`, does not vanish for boxes). `radius` and `radius_orbit_averaged` are always available by those names. |
| **shape** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) [`OrbitShape`](#class-orbitshape) values: the geometric shape of each orbit (box, tube type or rosette), assigned before the irregular override and without the boxlet split. Recorded by [`classify_orbits()`](#classify_orbits); unaffected by [`condense()`](#condense). |
| **boxlet_type** | [*numpy.ndarray*](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) *,* *optional* | (N,) [`BoxletType`](#class-boxlettype) of each boxlet (`NONE` otherwise), from its resonance vector. Like `shape` it is assigned before the irregular override, so a chaotic orbit that sits on a resonance keeps its type; combine with `labels` to select regular boxlets only. |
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
| **condensed_levels** | [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *,* *optional* | On a result of [`condense()`](#condense), the level each group was condensed to (`{"tube": ..., "box": ..., "pattern": ...}`); None otherwise. |



#### view

`view(scheme='class')`

This classification with another label scheme as its `labels`.

Every method that works on `labels` / `class_names`
([`counts()`](#counts-1), [`mask()`](#mask), [`fractions_by()`](#fractions_by), the plots,
[`compare()`](#compare), …) then works on that scheme.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **scheme** | [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *optional* | `"class"` (the [`OrbitClass`](#class-orbitclass) labels; returns `self`), `"family"`, `"shape"`, `"sense"`, `"pattern_resonance"`, `"regularity"` or `"boxlet"`. |

* **Returns:**
  **view** – A copy whose `labels`/`class_names` are those of `scheme`.
* **Return type:**
  [OrbitClassification](#class-orbitclassification)
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) – If `scheme` is unknown or was not recorded.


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
  `"tube"`/`"box"` for a condensed result).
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
| **cls** | [*OrbitClass*](#class-orbitclass) *,* [*BoxletType*](#class-boxlettype) *,* [*int*](https://docs.python.org/3/builtins/functions.html#int) *or* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) | The family to select (e.g. `OrbitClass.SHORT_AXIS_TUBE`, or a condensed family name such as `"tube"` on a condensed result, see [`condense()`](#condense)), a boxlet type (`BoxletType.BANANA`), or a name: a family name (`"boxlet"`), a boxlet type name (`"banana"`) or a detailed boxlet name (`"banana_xy"`, see [`boxlet_names`](#property-boxlet_names--ndarray)). |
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

`condense(tube_level=0, box_level=0, pattern_level=0)`

Group the families into coarser ones, opening each group to a level.

Every family of `family` sits in a hierarchy
(`FAMILY_HIERARCHY`); level 0 is the coarsest label of its group,
the deepest level the family itself:

* **tube** – 0: `tube`; 1: by axis, `short_axis_tube`,
  `long_axis_tube` (inner and outer together),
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
| **tube_level** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *or*  *"full"* *,* *optional* | Level to open each group to (default 0, the coarsest); `"full"` for its deepest level (3, 2 and 1). |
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
| **n_bootstrap** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Number of bootstrap replicates used to estimate the uncertainty. `0` (default) skips it. Each replicate resamples the orbits with replacement; this is done exactly and cheaply by drawing the cell counts from a multinomial, so it is fast even for millions of orbits. It captures sampling noise from the finite number of orbits only, not systematic effects (e.g. integration length), and the interval collapses to zero width where a class is absent. |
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

Orbits are binned by a per-orbit quantity (the characteristic radius by
default), and the fraction of orbits belonging to each class is drawn as
a curve against it (one line per class present). See
[`fractions_by()`](#fractions_by) for the numbers behind the plot.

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

Draws one bar per populated class, with the class name as a categorical
x-axis label and the bar height the number of orbits (from
[`counts()`](#counts-1)).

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
by its orbit class. In such a map regular families cluster and low-order
resonances trace straight lines, so it is a compact visual summary of the
orbital structure. Requires frequency data (the classification must come
from `analyse_family()` / `analyse_states()`).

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

Particles are matched by their ID (`ids`), so only those present
in *every* classification are compared; particles missing from any one
snapshot are dropped. This is useful for tracking how orbit families
change as a system evolves, either between two snapshots or across a
whole sequence of them (e.g. to draw a multi-column
[`ClassificationComparison.plot_sankey()`](#plot_sankey)).

No temporal order is assumed: `self` is treated as the first stage
and `other` (or each element of `other`, in order) as the
subsequent stages, purely by convention – it is left to the caller to
pass them in the order they should be compared.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **other** | [*OrbitClassification*](#class-orbitclassification) *or* *iterable* *of* [*OrbitClassification*](#class-orbitclassification) | The classification(s) to compare against. A single [`OrbitClassification`](#class-orbitclassification) compares two stages (as before); an iterable of them compares `self` followed by each item, in order, producing one stage per classification. |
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
all of them. A warning is then logged and, where the compared labels
depend on the sense, every classification is condensed so that they no
longer do ([`condense()`](#condense) with `tube_level` at most 2, which merges
the prograde and retrograde tubes, and `pattern_level=0`, since the
x1/x2 and x4/OLR resonances differ by their sense too; the box level is
kept) and the condensed labels are compared. Labels that never depend
on the sense (the class labels, shapes, boxlet types, regularity) are
compared as they are.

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
each `other`). `before`/`after` refer to the first and last stage
respectively, by convention only, and remain available as a convenience
for the common two-stage comparison.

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

Draws one node column per classification stage (`self` followed, in
order, by each `other` passed to
[`OrbitClassification.compare()`](#compare)), with ribbons between every pair
of consecutive columns whose width is proportional to the number of
particles that moved from the source family to the destination
family. Node heights are the family totals within that stage, so a
family that keeps most of its members shows one dominant self-flow.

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

`classify_orbits(results, circ_thresh=0.9, hole_thresh=0.03, freq_tol=0.01, amp_frac=0.05, resonance_max_order=5, resonance_tol=0.001, shared_line_tol=0.1, inner_outer_ratio=None, irregular_amp_frac=0.1, irregular_tol=0.02, irregular_max_order=6, diffusion_threshold=0.1, diffusion_drop=0.5, drop_binary_interacting=False, drop_runaways=True, pattern_lock_tol=0.001, libration_hole=0.1, winding_thresh=0.9, pattern_tol=1.0, pattern_cycles=3.0, resolution_cycles=3.0, corotation_band=(0.5, inf), family_table=(FamilyRule(name='unclassified', shape=(<OrbitShape.UNCLASSIFIED: 0>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='irregular', shape=None, boxlet=None, sense=None, resonance=None, regularity=(<Regularity.IRREGULAR: 2>, <Regularity.DIFFUSING: 3>)), FamilyRule(name='pattern_locked', shape=None, boxlet=None, sense=(<OrbitSense.LOCKED: 3>, ), resonance=None, regularity=None), FamilyRule(name='corotation_trapped', shape=None, boxlet=None, sense=(<OrbitSense.LIBRATING: 4>, ), resonance=(<PatternResonance.COROTATION: 2>, ), regularity=None), FamilyRule(name='x1', shape=None, boxlet=None, sense=None, resonance=(<PatternResonance.X1: 3>, ), regularity=None), FamilyRule(name='x2', shape=None, boxlet=None, sense=None, resonance=(<PatternResonance.X2: 4>, ), regularity=None), FamilyRule(name='x4', shape=None, boxlet=None, sense=None, resonance=(<PatternResonance.X4: 5>, ), regularity=None), FamilyRule(name='olr', shape=None, boxlet=None, sense=None, resonance=(<PatternResonance.OLR: 6>, ), regularity=None), FamilyRule(name='ultraharmonic', shape=None, boxlet=None, sense=None, resonance=(<PatternResonance.ULTRAHARMONIC: 7>, ), regularity=None), FamilyRule(name='banana', shape=None, boxlet=(<BoxletType.BANANA: 1>, ), sense=None, resonance=None, regularity=None), FamilyRule(name='fish', shape=None, boxlet=(<BoxletType.FISH: 2>, ), sense=None, resonance=None, regularity=None), FamilyRule(name='pretzel', shape=None, boxlet=(<BoxletType.PRETZEL: 3>, ), sense=None, resonance=None, regularity=None), FamilyRule(name='planar_boxlet', shape=None, boxlet=(<BoxletType.PLANAR: 4>, ), sense=None, resonance=None, regularity=None), FamilyRule(name='spatial_boxlet', shape=None, boxlet=(<BoxletType.SPATIAL: 5>, ), sense=None, resonance=None, regularity=None), FamilyRule(name='librating', shape=None, boxlet=None, sense=(<OrbitSense.LIBRATING: 4>, ), resonance=None, regularity=None), FamilyRule(name='pibox', shape=(<OrbitShape.BOX: 1>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='prograde_short_axis_tube', shape=(<OrbitShape.SHORT_AXIS_TUBE: 2>, ), boxlet=None, sense=(<OrbitSense.PROGRADE: 1>, ), resonance=None, regularity=None), FamilyRule(name='retrograde_short_axis_tube', shape=(<OrbitShape.SHORT_AXIS_TUBE: 2>, ), boxlet=None, sense=(<OrbitSense.RETROGRADE: 2>, ), resonance=None, regularity=None), FamilyRule(name='prograde_inner_long_axis_tube', shape=(<OrbitShape.INNER_LONG_AXIS_TUBE: 3>, ), boxlet=None, sense=(<OrbitSense.PROGRADE: 1>, ), resonance=None, regularity=None), FamilyRule(name='retrograde_inner_long_axis_tube', shape=(<OrbitShape.INNER_LONG_AXIS_TUBE: 3>, ), boxlet=None, sense=(<OrbitSense.RETROGRADE: 2>, ), resonance=None, regularity=None), FamilyRule(name='prograde_outer_long_axis_tube', shape=(<OrbitShape.OUTER_LONG_AXIS_TUBE: 4>, ), boxlet=None, sense=(<OrbitSense.PROGRADE: 1>, ), resonance=None, regularity=None), FamilyRule(name='retrograde_outer_long_axis_tube', shape=(<OrbitShape.OUTER_LONG_AXIS_TUBE: 4>, ), boxlet=None, sense=(<OrbitSense.RETROGRADE: 2>, ), resonance=None, regularity=None), FamilyRule(name='prograde_intermediate_axis_tube', shape=(<OrbitShape.INTERMEDIATE_AXIS_TUBE: 5>, ), boxlet=None, sense=(<OrbitSense.PROGRADE: 1>, ), resonance=None, regularity=None), FamilyRule(name='retrograde_intermediate_axis_tube', shape=(<OrbitShape.INTERMEDIATE_AXIS_TUBE: 5>, ), boxlet=None, sense=(<OrbitSense.RETROGRADE: 2>, ), resonance=None, regularity=None), FamilyRule(name='prograde_rosette', shape=(<OrbitShape.ROSETTE: 6>, ), boxlet=None, sense=(<OrbitSense.PROGRADE: 1>, ), resonance=None, regularity=None), FamilyRule(name='retrograde_rosette', shape=(<OrbitShape.ROSETTE: 6>, ), boxlet=None, sense=(<OrbitSense.RETROGRADE: 2>, ), resonance=None, regularity=None), FamilyRule(name='no_sense_short_axis_tube', shape=(<OrbitShape.SHORT_AXIS_TUBE: 2>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='no_sense_inner_long_axis_tube', shape=(<OrbitShape.INNER_LONG_AXIS_TUBE: 3>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='no_sense_outer_long_axis_tube', shape=(<OrbitShape.OUTER_LONG_AXIS_TUBE: 4>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='no_sense_intermediate_axis_tube', shape=(<OrbitShape.INTERMEDIATE_AXIS_TUBE: 5>, ), boxlet=None, sense=None, resonance=None, regularity=None), FamilyRule(name='no_sense_rosette', shape=(<OrbitShape.ROSETTE: 6>, ), boxlet=None, sense=None, resonance=None, regularity=None)))`

Classify the orbits in an `OrbitResults`.

**Parameters:**

| Name | Type | Description |
|---|---|---|
| **results** | *lanfear.OrbitResults* | Orbits to classify. Must carry frequency data (`fundamentals`, and ideally `lines`), as produced by `analyse_family()`; it drives the 1:1:1 rosette and boxlet-resonance tests. |
| **circ_thresh** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | `circ_a` above this counts as circulation about axis `a` (a tube; default 0.9, calibrated on static and tumbling perfect ellipsoids, see [Choosing parameters and checking convergence](tuning.md)). |
| **hole_thresh** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | For a rotating figure, the minimum hole about the pattern-speed axis (`OrbitResults.hole_fraction()`, closest approach to the axis over the mean radius) for circulation about it to count (default 0.03). Keeps out boxes, which precess steadily in a tumbling figure, and so can exceed `circ_thresh`, but pass close to the centre. Not applied to a static potential or about the other axes (where it only removes thin tubes). |
| **freq_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | A loop whose (amplitude-active) axis fundamentals are mutually equal to within this fraction is a rosette (1:1:1); a tube is 1:1:pi (two axes share a frequency, the circulation axis differs). |
| **amp_frac** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | An axis whose leading spectral amplitude exceeds this fraction of the largest is “active” (used to ignore silent axes in the 1:1:1 test). |
| **resonance_max_order** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Maximum L1 order searched for the boxlet commensurability (default 5; the named boxlets of higher order, i.e. the pretzel, are searched for as well). Also used to corroborate the intermediate-axis (y) tube branch (see Notes). |
| **resonance_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Tolerance `\|n.w\| / max\|w\|` for accepting a boxlet resonance (and, equally, the y-tube corroboration above). The default `1e-3` keeps chance commensurabilities of non-resonant boxes to a few per cent (see the module notes); `1e-2` lets ~30% of them through. |
| **shared_line_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | For a rotating figure, an orbit whose two fundamentals in the plane of rotation differ by less than this many frequency resolutions (`OrbitResults.frequency_resolution`) is never a boxlet (default 0.1). The frame rotation mixes the two in-plane coordinates of a box that precesses about the pattern-speed axis, so both spectra are led by one and the same line; their equality is the precession, not a 1:1 resonance. Independent oscillations do not agree that closely (on static models fewer than 0.5% of boxes do). 0 disables the check; ignored for a static potential. |
| **inner_outer_ratio** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *None* *,* *optional* | Long-axis (x) tubes whose ratio of long-axis to circulation frequency, `\|w_x\| / sqrt(\|w_y\| \|w_z\|)`, is below this are *inner*, the others *outer* (outer tubes sit at ~0.95 for any shape; inner ones lower, by a shape-dependent amount). None (default) places the cut from the population’s own long-axis tubes ([`adaptive_inner_outer_cut()`](#adaptive_inner_outer_cut)), falling back to `DEFAULT_INNER_OUTER_RATIO` (0.84) with a warning when the population does not look like a mix of the two families (e.g. too few long-axis tubes). The cut used is recorded in `OrbitClassification.inner_outer_ratio`. Because an adaptive cut depends on the population, pass a number to classify several populations (e.g. snapshots to be compared) with the same cut. |
| **irregular_amp_frac** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Amplitude threshold (as a fraction of an orbit’s strongest line) above which a spectral line is tested for the irregular criterion. Requires frequency data. |
| **irregular_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Relative tolerance `\|w - n.w_fund\| / max\|w_fund\|` for deciding whether a line is an integer combination of the three fundamentals. |
| **irregular_max_order** | [*int*](https://docs.python.org/3/builtins/functions.html#int) *,* *optional* | Maximum L1 order of the integer combinations tested for the irregular criterion. |
| **diffusion_threshold** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *None* *,* *optional* | An orbit whose Laskar frequency-diffusion rate (`OrbitResults.diffusion_rate()`) exceeds this value is labelled irregular (chaotic), in addition to the spectral criterion above. The default `0.1` favours purity: on tumbling perfect ellipsoids it flags ~1% of the regular orbits but only ~15–30% of the chaotic ones (Lyapunov reference, see [Choosing parameters and checking convergence](tuning.md)), so the irregular fraction is a lower bound. Lower values catch more chaos at the cost of flagging more regular orbits (e.g. 0.03: ~50% / ~2.5%). The separation depends on the integration length; inspect `np.log10(results.diffusion_rate())` (or run `scripts/choose_diffusion_threshold.py`). `None` disables the cut. |
| **diffusion_drop** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | For orbits that were re-integrated for longer (see `max_extensions` in [`lanfear.orbits.analyse_family()`](orbits.md#analyse_family)), the cut is applied to the *trend*: a regular orbit’s drift falls as the window grows, so an extended orbit is irregular only if its rate is above the threshold *and* at least `diffusion_drop` times its rate before the last extension. An extended orbit whose drift is still above the threshold but falling keeps its regular label. Orbits never extended (including all orbits of a run without extension) use the plain threshold cut. |
| **drop_binary_interacting** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If True, orbits flagged by `OrbitResults.binary_interacting` (pericentre within the central SMBH binary) are removed before classifying, so the returned classification covers only the remaining orbits (see `OrbitResults.drop_binary_interacting()`). Default False: every orbit is classified. |
| **drop_runaways** | [*bool*](https://docs.python.org/3/builtins/functions.html#bool) *,* *optional* | If True (default), orbits flagged by `OrbitResults.runaway` (leaving the system within the integration) are removed before classifying, so the returned classification covers only the remaining orbits (see `OrbitResults.drop_runaways()`); match it to other per-orbit data by `OrbitClassification.ids`. If False, every orbit is classified, with a warning if runaways are present. |
| **pattern_lock_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *or* *None* *,* *optional* | For a rotating figure, orbits flagged by `OrbitResults.pattern_locked()` with this tolerance are never rosettes (their shared x/y frequency is the frame rotation). `None` disables the check. Ignored for a static potential. |
| **libration_hole** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | For a rotating figure, a non-loop whose hole about the pattern-speed axis (`OrbitResults.hole_fraction()`) exceeds this and whose azimuth about that axis spans less than `2 pi` (`phi_*_range`) is `LIBRATING` (default 0.1). |
| **winding_thresh** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | For a rotating figure, a box (non-loop) whose winding circulation about the pattern-speed axis (`OrbitResults.winding_circulation()`) exceeds this is tested for pattern resonances (default 0.9). Bar orbits such as x1 go round the pattern axis in the body frame but pass close to the centre, so their shape is a box. Loops about another axis are not tested. |
| **pattern_tol** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Tolerance of the pattern resonances, in frequency resolutions `2 pi / t_total`: corotation if `\|Omega_phi,body\|` is below it, a `l:1` resonance if `\|Omega_R - l \|Omega_phi,body\|\|` is (default 1). |
| **pattern_cycles** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Minimum cycles of `Omega_R` and `Omega_phi,body` in the window for the 2:1 and 4:1 tests (default 3); fewer give `UNRESOLVED`. |
| **resolution_cycles** | [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | Minimum cycles in the window of every frequency an orbit’s labels depend on; orbits with fewer are flagged `OrbitClassification.unresolved` (default 3). |
| **corotation_band** | [*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *of* [*float*](https://docs.python.org/3/builtins/functions.html#float) *,* *optional* | `(low, high)` range of each orbit’s `epsilon = \|Omega_p\| / \|Omega_phi\|` flagged by [`OrbitClassification.near_corotation`](#property-near_corotation--ndarray) (default `DEFAULT_COROTATION_BAND`, `(0.5, inf)`: at or beyond corotation, calibrated on tumbling perfect ellipsoids, see [Choosing parameters and checking convergence](tuning.md)). Ignored for a static figure. |
| **family_table** | *sequence* *of* [*FamilyRule*](#class-familyrule) *,* *optional* | Ordered rules naming each orbit’s family from its labels (default `FAMILY_TABLE`; see [`assign_families()`](#assign_families)). |

* **Returns:**
  **classification** – Per-orbit family labels and the diagnostic quantities used to derive
  them (circulation, tube axis, planarity, resonance vector and order),
  the geometric shape, the sense and the boxlet subdivision.
* **Return type:**
  [OrbitClassification](#class-orbitclassification)

### Notes

An orbit whose spectrum needs more than
three base frequencies is labelled `OrbitClass.IRREGULAR` (Frigo et
al. 2021), overriding the regular-family assignment: such an orbit is not
confined to a regular 3-torus and is a likely-chaotic candidate.

An orbit whose dominant circulation is about y is only accepted as
`OrbitClass.INTERMEDIATE_AXIS_TUBE` if its x and z fundamentals also
share a 1:1 lock – Carpintero & Aguilar’s own frequency-domain definition
of a y-tube. Without that lock it is instead labelled
`OrbitClass.BOXLET` if it satisfies the boxlet commensurability test
(the generic signature of a resonant box orbit elongated along the
intermediate axis, e.g. Merritt & Valluri 1999; Poon & Merritt 2001), or
`OrbitClass.PIBOX` otherwise. Either can mimic persistent L_y
circulation over a finite integration window without being a genuine (and
generically unstable) y-tube.

## Pattern-speed sensitivity

Sensitivity of the orbit classification to the pattern speed.

A rotating figure’s pattern speed is estimated from a single snapshot with an
uncertainty (`lanfear.ParticleSystem.estimate_pattern_speed()`), and the
classification of a rotating figure depends on it. [`pattern_speed_sensitivity()`](#pattern_speed_sensitivity)
re-integrates a subsample of orbits at `Omega_p - n sigma`, `Omega_p` and
`Omega_p + n sigma` (about the rotation axis) and reports which orbits change
label. When no rotation was detected (the pattern speed was set to zero because
it was below the significance cut), the test rates are `+-n sigma` about the
short axis z, so the test asks whether an undetected rotation would matter.

Integration is expensive, so the test is opt-in and runs on a subsample; it
uses `lanfear.analyse_family()` and so runs under MPI like it.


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
| **potential** | [*Potential*](potentials.md#class-potential) *,* [*DiscPotential*](potentials.md#class-discpotential) *or* [*MultiComponentPotential*](potentials.md#class-multicomponentpotential) | The potential, with `pattern_speed` and `pattern_speed_sigma` (set when the pattern speed was estimated by `lanfear.ParticleSystem.prepare()`). |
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
